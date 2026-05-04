# Proyecto 05: Stack competitivo

## Objetivo

Construir un sistema completo y practicar diagnostico como si fuera una prueba tecnica.

## Componentes

- `web`: frontend HTTP.
- `api`: backend HTTP.
- `redis`: cache interna.
- `postgres`: base de datos interna con volumen persistente.
- `ingress`: reverse proxy HTTP.
- `network-policy`: reglas basicas de red.

## Arquitectura

```mermaid
flowchart LR
  USER["Usuario"] --> ING["Ingress app.local"]
  ING --> WEB["Service web"]
  ING --> API["Service api"]
  API --> REDIS["Service redis"]
  API --> PG["Service postgres"]
  WEB --> WP["Pods web"]
  API --> AP["Pods api"]
  REDIS --> RP["Pod redis"]
  PG --> STS["StatefulSet postgres"]
  STS --> PVC["PVC"]
```

## Orden de aplicacion

```bash
kubectl apply -f namespace.yaml
kubectl apply -f secret.yaml
kubectl apply -f postgres.yaml
kubectl apply -f redis.yaml
kubectl apply -f api.yaml
kubectl apply -f web.yaml
kubectl apply -f ingress.yaml
kubectl apply -f network-policy.yaml
```

## Validacion

```bash
kubectl -n k8s-final get pods,svc,ingress,pvc
kubectl -n k8s-final get endpoints
kubectl -n k8s-final describe ingress stack
```

Prueba:

```bash
curl -H "Host: app.local" http://localhost/
curl -H "Host: app.local" http://localhost/api
```

## Retos competitivos

1. La API debe tener 3 replicas.
2. Postgres no debe exponerse fuera del cluster.
3. Redis solo debe aceptar trafico desde la API.
4. El Ingress debe enrutar `/` a web y `/api` a api.
5. Todos los Services deben tener endpoints.
6. La API debe tener readiness y liveness probes.
7. Debes poder explicar el camino completo de una peticion HTTP.

## Respuesta

Ver [respuestas/proyecto-05.md](../../respuestas/proyecto-05.md).

