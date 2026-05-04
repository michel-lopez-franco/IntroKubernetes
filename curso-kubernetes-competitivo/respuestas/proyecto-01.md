# Respuesta Proyecto 01

## Validacion esperada

```bash
kubectl -n k8s-lab get deploy web
kubectl -n k8s-lab get pods -l app=web
kubectl -n k8s-lab get endpoints web
```

Debes ver 3 Pods en `Running` y el Service `web` debe tener endpoints.

## Imagen rota

Si cambias `nginx:1.25` por `nginx:no-existe`, veras algo como:

```text
ImagePullBackOff
ErrImagePull
```

Diagnostico:

```bash
kubectl -n k8s-lab describe pod <pod>
```

Solucion:

```bash
kubectl -n k8s-lab set image deploy/web web=nginx:1.25
kubectl -n k8s-lab rollout status deploy/web
```

## Escalado

```bash
kubectl -n k8s-lab scale deploy/web --replicas=2
kubectl -n k8s-lab get pods -l app=web
```

La idea importante: no modificas Pods directamente; modificas el estado deseado del Deployment.

