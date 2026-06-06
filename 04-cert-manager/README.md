# 04 — Автоматический HTTPS (cert-manager + Let's Encrypt)

cert-manager сам выпускает и продлевает TLS-сертификаты (HTTP-01 challenge)
и кладёт их в Secret, который подхватывает Ingress.

**Дисциплина staging -> prod.** У боевого Let's Encrypt жёсткие лимиты, поэтому
весь путь обкатывается на staging-issuer (сертификат невалидный, но пайплайн
проверяется), и только при зелёном результате аннотация Ingress переключается
на `letsencrypt-prod`:

```bash
kubectl annotate ingress web-ingress \
  cert-manager.io/cluster-issuer=letsencrypt-prod --overwrite
kubectl delete secret web-tls        # дать перевыпустить боевой
kubectl get certificate -w           # ждём READY=True
```

HTTP-01 требует открытого порта 80 и DNS на IP узла.
