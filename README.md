# k8s-homelab

Self-managed Kubernetes-кластер (kubeadm + Calico) на одном публичном узле.
Полный путь от манифеста до реального stateful-сервиса под автоматическим HTTPS - вместе с
edge-слоем Cloudflare перед кластером.

> **Статус честно.** Кластер живой и обслуживается, но это личная инфраструктура, а не прод с
> пользовательским трафиком и SLA. Все домены (`example.com`), IP узла (`<NODE_IP>`), email и
> значения Secret в репозитории - **плейсхолдеры**; реальные подставляются на кластере.

---

## Что развёрнуто

**Uptime Kuma** - сервис мониторинга, перенесённый с docker-compose в Kubernetes. Данные лежат на PersistentVolume и переживают пересоздание пода; HTTPS выпускается и продлевается автоматически. Оригинал на исходном хосте оставался работать как источник истины во время миграции.

Инфраструктура под ним:

- **Кластер** - kubeadm + Calico, один узел (bare-metal / VPS).
- **Вход** - ingress-nginx в режиме `hostNetwork` (слушает 80/443 прямо на узле).
- **TLS** - cert-manager + Let's Encrypt: HTTP-01 и DNS-01 (за прокси), автовыпуск и автопродление.
- **Хранилище** - local-path-provisioner, динамические PVC.
- **Edge** - Cloudflare-прокси в режиме Full (strict) с восстановлением реального IP клиента.

**n8n в queue-режиме** ([`07-n8n-queue-mode/`](./07-n8n-queue-mode)) - многосервисная stateful-нагрузка:
Postgres и Redis как StatefulSet, n8n main + масштабируемые воркеры, общий Secret, зависимости
через initContainer. Манифесты сняты с живого кластера, где связка работает больше месяца.

**Что ещё крутится на этом же кластере**, но манифесты не публикуются - содержат боевые данные
или конфигурацию под конкретного потребителя: open-webui, стенд Android-устройств, окружение
под CI-деплой. Кластер несёт постоянную нагрузку, а не поднят под демонстрацию.

---

## Путь запроса

```
браузер → kuma.example.com → DNS: anycast Cloudflare
        → Cloudflare edge ──────────── плечо 1 TLS (браузер ↔ CF)
        → узел:443 ────────────────── плечо 2 TLS (CF ↔ origin, Full strict)
        → ingress-nginx (hostNetwork)
        → routing по Host → Service → под Uptime Kuma

TLS:     cert-manager выпускает и продлевает Let's Encrypt автоматически.
         За прокси — DNS-01, чтобы продление не зависело от HTTP-пути (см. 06-cloudflare/).
Real-IP: контроллер доверяет X-Forwarded-For только из диапазонов Cloudflare,
         иначе клиентский IP спуфится кем угодно в обход прокси.
Данные:  /app/data на PVC, не в эфемерной ФС пода.
```

---

## Структура

| Папка | Что демонстрирует |
|---|---|
| `01-configmap/` | ConfigMap + декларативные манифесты (`apply -f`), монтирование конфигурации томом |
| `02-secret/` | Secret через `envFrom` и как том; base64 ≠ шифрование (реальная защита — RBAC + encryption-at-rest) |
| `03-ingress/` | ingress-nginx, host-based L7-маршрутизация, `hostNetwork` для 80/443 на bare-metal |
| `04-cert-manager/` | Автоматический TLS, ClusterIssuer, дисциплина staging → prod |
| `05-uptime-kuma/` | Реальный stateful-сервис: PVC, `strategy: Recreate`, Ingress + авто-HTTPS |
| `06-cloudflare/` | Кластер за прокси: режим Full (strict), восстановление real-IP клиента, продление серта через DNS-01 |
| `07-n8n-queue-mode/` | Многосервисный stateful: 2 StatefulSet (Postgres, Redis) + main + масштабируемые воркеры, headless Service, initContainer вместо `depends_on`, общий ключ шифрования |

В каждой папке — манифесты и короткий README с сутью шага.

---

## Стек

Kubernetes (kubeadm) · Calico · ingress-nginx · cert-manager · local-path-provisioner · Let's Encrypt · Cloudflare

---

## Как я отлаживаю

Заметки из реальной настройки — подход важнее команд:

- **Изоляция по слоям, а не догадки.** DNS (`dig`) → доезд до контроллера (`curl -H "Host:"` по IP, минуя DNS) → биндинг портов (`ss -ltnp`) → контроллер и бэкенд (`logs`, `endpoints`). Работает по IP, но не по домену → проблема в DNS; не работает и по IP → в ingress/контроллере.
- **TLS — всегда staging-issuer первым.** У боевого Let's Encrypt жёсткие лимиты; staging обкатывает пайплайн без риска блокировки, переключение на prod — только по зелёному результату.
- **502/503 на Ingress** → `kubectl get endpoints <svc>` пустые → рассинхрон лейблов селектора, до пода не доходит.
- **`hostNetwork: true`** обязательно вместе с `dnsPolicy: ClusterFirstWithHostNet`, иначе контроллер теряет кластерный DNS.
- **Ошибка авторизации не различает «не тот токен» и «токен без права».** Cloudflare отдал `10000 Authentication error` на создание TXT — рефлекс перевыпустить токен неверен. Проверять по операциям: чтение зоны ok → чтение DNS ok → POST fail, значит не хватает `DNS:Edit`. Право правится на существующем токене, Secret ротировать не надо.
- **Флип DNS-записи авторитетно мгновенный, резолверы лагают.** «У меня ещё по-старому» после переключения — это TTL и кеш по пути, а не незавершённое переключение. Проверять `dig` против авторитетного сервера, а не по своему браузеру.

---

## Что осознанно вне охвата

Чтобы репозиторий не читался как заявка на большее:

- **Один узел.** Нет HA control-plane, нет отказоустойчивости на уровне ноды: падение узла = падение всего.
- **Хранилище локальное.** `local-path-provisioner` привязывает PVC к узлу; распределённого хранилища (Ceph/Longhorn) нет.
- **Нет observability-стека.** Prometheus/Grafana/Loki не поставлены — это следующий заход, и об этом честнее сказать, чем изобразить наличие.
- **Нет GitOps.** Применение декларативное, но императивно запускаемое (`kubectl apply`), без ArgoCD/Flux.
- **Не прод.** Пользовательского трафика, SLA и дежурства нет.

---

## Порядок применения (пример)

```bash
# базовые объекты
kubectl apply -f 01-configmap/
kubectl apply -f 02-secret/

# ingress-контроллер (ingress-nginx) — установить и перевести на hostNetwork (см. 03-ingress/README)
kubectl apply -f 03-ingress/

# cert-manager — установить, затем issuers и TLS-ingress (см. 04-cert-manager/README)
kubectl apply -f 04-cert-manager/

# реальный сервис (предварительно — провижинер хранилища, см. 05-uptime-kuma/README)
kubectl apply -f 05-uptime-kuma/

# edge-слой: real-IP и DNS-01 issuer (только если домен переведён на Cloudflare-прокси)
# токен создавать императивно, не из файла — см. 06-cloudflare/README
kubectl apply -f 06-cloudflare/ingress-nginx-real-ip-configmap.yaml
kubectl apply -f 06-cloudflare/clusterissuer-dns01-cloudflare.yaml

# многосервисная stateful-нагрузка — свой порядок и свой секрет, см. 07-n8n-queue-mode/README
```

---

## Заметки по безопасности

- Реальных секретов в репозитории нет: значения Secret иллюстративные (демонстрируют, что `base64 ≠ шифрование`).
- IP узла, домены и email — плейсхолдеры; реальные значения не публикуются.
- Токен Cloudflare — скоуплен до `Zone:DNS:Edit` + `Zone:Zone:Read` на одну зону, не Global API Key: глобальный ключ даёт доступ ко всему аккаунту и не отзывается точечно.
- `X-Forwarded-For` принимается **только** из диапазонов Cloudflare. Доверие этому заголовку от всех — это возможность для любого, кто достучится до узла в обход прокси, подставить себе любой IP и обойти whitelist и rate-limit.
