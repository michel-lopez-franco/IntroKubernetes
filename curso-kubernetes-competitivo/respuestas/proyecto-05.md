# Respuesta Proyecto 05

## Estado saludable

```bash
kubectl -n k8s-final get pods
kubectl -n k8s-final get svc
kubectl -n k8s-final get endpoints
kubectl -n k8s-final get ingress
kubectl -n k8s-final get pvc
```

Esperado:

- `api` con 3 Pods.
- `web` con 2 Pods.
- `redis` con 1 Pod.
- `postgres-0` en `Running`.
- Services `web`, `api`, `redis`, `postgres`.
- Endpoints no vacios para todos los Services.
- PVC ligado para Postgres.

## Camino de una peticion

```text
Cliente -> Ingress Controller -> Ingress stack -> Service api/web -> Endpoint -> Pod
```

Para `/api`, el backend es el Service `api`. Para `/`, el backend es el Service `web`.

## Por que Postgres no tiene Ingress

Ingress trabaja principalmente con HTTP/HTTPS. Postgres usa TCP propio y debe permanecer interno. Si se necesita exposicion externa, se disena con cuidado usando VPN, bastion, private networking o un LoadBalancer TCP restringido.

## NetworkPolicies

Las politicas incluidas protegen Redis y Postgres permitiendo entrada solo desde Pods con `app: api`.

Importante: para que NetworkPolicy funcione, el CNI del cluster debe soportarla. Algunos entornos locales no la aplican por defecto.

## Diagnostico rapido

Service sin endpoints:

```bash
kubectl -n k8s-final describe svc <service>
kubectl -n k8s-final get pods --show-labels
```

Ingress no enruta:

```bash
kubectl -n k8s-final describe ingress stack
kubectl logs -n ingress-nginx deploy/ingress-nginx-controller
```

Pod reiniciando:

```bash
kubectl -n k8s-final describe pod <pod>
kubectl -n k8s-final logs <pod> --previous
```

Problema de DNS:

```bash
kubectl -n k8s-final run debug --rm -it --image=curlimages/curl -- sh
nslookup api
nslookup postgres
```

