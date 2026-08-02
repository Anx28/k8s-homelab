# 06-cloudflare — кластер за Cloudflare-прокси

Что меняется, когда домен переключается с «серого» (DNS-only) на «оранжевое» (proxied) облако,
и что после этого надо починить в кластере, чтобы он остался в прод-качестве.

## Суть переключения

**DNS-only (серое):** Cloudflare отдаёт A-запись с реальным IP узла, трафик идёт мимо CF.
**Proxied (оранжевое):** Cloudflare встаёт reverse-proxy в середину. Всё остальное - следствие:

```
до:    браузер → DNS(origin IP) ────────────────→ узел:443 → ingress-nginx → Service → под
после: браузер → DNS(anycast CF) → Cloudflare edge → узел:443 → ingress-nginx → Service → под
                                   └─ плечо 1 TLS ─┘└──── плечо 2 TLS ────┘
```

Переворот проверяется **с сервера**, а не по ощущению «сайт открылся»:

```bash
dig +short <домен>          # anycast-адреса Cloudflare вместо IP узла
curl -sI https://<домен> | grep -iE 'cf-ray|^server'   # cf-ray: ..., server: cloudflare
```

Флип авторитетно мгновенный, но резолверы по пути держат старый ответ по TTL - «у меня ещё
по-старому» это кеш, а не незавершённый флип.

## Режим TLS: Full (strict), выбран осознанно

Два плеча шифруются независимо, и режим CF определяет, что происходит на **втором**:

| Режим | Плечо CF↔origin | Почему не он |
|---|---|---|
| Flexible | HTTP | Origin форсит `308 → https` → петля `ERR_TOO_MANY_REDIRECTS`. Исключён механически, не по вкусу |
| Full | HTTPS, серт не проверяется | Самоподписанный сойдёт → MITM между CF и origin не закрыт |
| **Full (strict)** | HTTPS + валидация серта | Origin отдаёт валидный Let's Encrypt (см. `04-cert-manager/`) → плечо закрыто |

Full (strict) здесь бесплатен: валидный серт на origin уже есть. Смысл: **прокси перед кластером
не должен быть местом, где шифрование заканчивается.**

## Проблема 1: origin слепнет на клиента

После флипа каждый запрос приходит с IP edge-ноды Cloudflare (`104.x`), а не пользователя.
Ломаются логи, rate-limit, IP-whitelist.

Чинится на контроллере: доверять `X-Forwarded-For` / `CF-Connecting-IP`, но **только от
Cloudflare**. Доверять этим заголовкам от кого угодно - это подарить любому возможность
подставить себе любой IP. Отсюда `proxy-real-ip-cidr` = диапазоны CF, и ничего больше.

Манифест: [`ingress-nginx-real-ip-configmap.yaml`](./ingress-nginx-real-ip-configmap.yaml)

Диапазоны не хардкодятся из головы - Cloudflare их публикует и меняет:

```bash
curl -s https://www.cloudflare.com/ips-v4 | paste -sd, -
```

Проверка после правки: в логах контроллера появляется реальный адрес клиента, не `104.x`.

## Проблема 2: продление сертификата за прокси

HTTP-01 валидация ходит по пути `/.well-known/acme-challenge/` - то есть **через прокси**.
Это лишняя зависимость на ровном месте: правило на edge, режим, кеш - любое из этого может
сломать продление, и узнаешь об этом через 90 дней.

DNS-01 не зависит от HTTP-пути вообще: cert-manager кладёт TXT-запись в зону через Cloudflare
API. Побочно открывает wildcard-сертификаты, которые HTTP-01 не умеет.

Манифесты: [`clusterissuer-dns01-cloudflare.yaml`](./clusterissuer-dns01-cloudflare.yaml) +
[`cloudflare-api-token-secret.yaml`](./cloudflare-api-token-secret.yaml)

## Грабля: `10000 Authentication error` при создании TXT

Симптом: cert-manager не может создать TXT-запись, в событиях Challenge - `10000 Authentication
error`. Выглядит как «неправильный токен», и первый рефлекс - перевыпустить его.

Локализация - дёргать Cloudflare API по правам по одному, а не гадать:

```bash
curl -s -H "Authorization: Bearer $TOKEN" https://api.cloudflare.com/client/v4/zones            # ok
curl -s -H "Authorization: Bearer $TOKEN" https://api.cloudflare.com/client/v4/zones/$ZONE/dns_records   # ok (чтение)
curl -s -X POST -H "Authorization: Bearer $TOKEN" ... /dns_records   # FAIL ← вот здесь
```

Читать зону мог, писать - нет. У токена стоял `Zone:DNS:Read` вместо `Zone:DNS:Edit`.
Правится **право на существующем токене**, значение не меняется → Secret в кластере ротировать
не пришлось.

Класс проблемы: **общий код ошибки авторизации не различает «не тот токен» и «токен без нужного
права»**. Различает - только проверка по операциям.

## Токен: минимальные права

```
Zone : DNS  : Edit     ← создать/удалить TXT для ACME-челленджа
Zone : Zone : Read     ← найти zone_id
Zone Resources: только нужная зона
```

Не Global API Key. Глобальный ключ даёт доступ ко всему аккаунту и не отзывается точечно.
