# 05 — Uptime Kuma (реальный stateful-сервис, первый PVC)

Перенос реального сервиса мониторинга с docker-compose в Kubernetes.
Оригинал на исходном хосте оставлен работать как источник истины во время миграции.

Новое здесь — **персистентное хранилище**: `/app/data` лежит на PVC и переживает
пересоздание пода. Без PVC данные обнулились бы при рестарте.

Предусловие на голом kubeadm — провижинер хранилища (StorageClass по умолчанию нет):

```bash
kubectl apply -f https://raw.githubusercontent.com/rancher/local-path-provisioner/v0.0.36/deploy/local-path-storage.yaml
kubectl patch storageclass local-path \
  -p '{"metadata":{"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'
```

**Доказательство персистентности:** удалить под -> Deployment пересоздаёт его ->
данные (админ, мониторы) на месте, потому что лежат на PVC, а не в эфемерной ФС пода.

`strategy: Recreate` — для одно-реплик stateful с RWO-томом: RollingUpdate завис бы,
пытаясь поднять новый под на уже занятом томе.
