# 03 — Ingress (host-based L7 routing)

ingress-nginx как единый вход; маршрутизация по имени хоста на разные Service.

На bare-metal с одним публичным IP контроллер переключается на `hostNetwork`,
чтобы биндить 80/443 прямо на узле (тогда A-запись домена -> IP узла попадает
на контроллер на стандартных портах):

```bash
kubectl -n ingress-nginx patch deployment ingress-nginx-controller \
  --type merge \
  -p '{"spec":{"template":{"spec":{"hostNetwork":true,"dnsPolicy":"ClusterFirstWithHostNet"}}}}'
```

`dnsPolicy: ClusterFirstWithHostNet` обязателен вместе с hostNetwork, иначе
контроллер теряет кластерный DNS.
