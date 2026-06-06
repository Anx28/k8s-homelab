# k8s-homelab

Self-managed Kubernetes-кластер (kubeadm + Calico) на одном публичном узле.
Полный путь от приложения до автоматического HTTPS и персистентного хранилища, с реально работающим сервисом мониторинга.

> Все домены (`example.com`), IP узла (`<NODE_IP>`), email и значения Secret в этом репозитории — **плейсхолдеры**. На реальном кластере подставляются настоящие значения.

---

## Что развёрнуто

**Uptime Kuma** — сервис мониторинга, перенесённый с docker-compose в Kubernetes. Данные лежат на PersistentVolume и переживают пересоздание пода; HTTPS выпускается и продлевается автоматически. Оригинал на исходном хосте оставался работать как источник истины во время миграции.

Инфраструктура под ним:

- **Кластер** — kubeadm + Calico, один узел (bare-metal / VPS).
- **Вход** — ingress-nginx в режиме `hostNetwork` (слушает 80/443 прямо на узле).
- **TLS** — cert-manager + Let's Encrypt (HTTP-01), автонастройка и автопродление.
- **Хранилище** — local-path-provisioner, динамические PVC.

---

## Путь запроса

```
браузер → kuma.example.com → DNS (A-запись на узел)
        → узел:443 → ingress-nginx (hostNetwork)
        → routing по Host → Service → под Uptime Kuma

TLS:    cert-manager автоматически выпускает и обновляет сертификат Let's Encrypt
Данные: /app/data на PVC, не в эфемерной ФС пода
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

В каждой папке — манифесты и короткий README с сутью шага.

---

## Стек

Kubernetes (kubeadm) · Calico · ingress-nginx · cert-manager · local-path-provisioner · Let's Encrypt

---

## Как я отлаживаю

Заметки из реальной настройки — подход важнее команд:

- **Изоляция по слоям, а не догадки.** DNS (`dig`) → доезд до контроллера (`curl -H "Host:"` по IP, минуя DNS) → биндинг портов (`ss -ltnp`) → контроллер и бэкенд (`logs`, `endpoints`). Работает по IP, но не по домену → проблема в DNS; не работает и по IP → в ingress/контроллере.
- **TLS — всегда staging-issuer первым.** У боевого Let's Encrypt жёсткие лимиты; staging обкатывает пайплайн без риска блокировки, переключение на prod — только по зелёному результату.
- **502/503 на Ingress** → `kubectl get endpoints <svc>` пустые → рассинхрон лейблов селектора, до пода не доходит.
- **`hostNetwork: true`** обязательно вместе с `dnsPolicy: ClusterFirstWithHostNet`, иначе контроллер теряет кластерный DNS.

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
```

---

## Заметки по безопасности

- Реальных секретов в репозитории нет: значения Secret иллюстративные (демонстрируют, что `base64 ≠ шифрование`).
- IP узла, домены и email — плейсхолдеры; реальные значения не публикуются.
