# 05. Proyecto final competitivo

## Meta

Construir un sistema completo con frontend, API, cache, base de datos, reverse proxy, configuracion, health checks y politicas de red.

## Sistema objetivo

```mermaid
flowchart LR
  USER["Usuario"] --> ING["Ingress NGINX"]
  ING --> WEB["Service web"]
  ING --> API["Service api"]
  WEB --> WEBP["Pods web"]
  API --> APIP["Pods api"]
  APIP --> REDIS["Service redis"]
  APIP --> PG["Service postgres"]
  REDIS --> RP["Pod redis"]
  PG --> PGP["StatefulSet postgres"]
  PGP --> PVC["PVC datos"]
```

## Competencias que debes demostrar

- Separar workloads stateless y stateful.
- Exponer solo lo necesario.
- Usar Ingress para HTTP.
- Mantener base de datos interna.
- Configurar probes reales.
- Aplicar NetworkPolicies.
- Diagnosticar fallos sin reiniciar todo.

## Practica

Ve al [Proyecto 05](../proyectos/05-stack-competitivo/README.md).

## Preguntas de entrevista

1. Que diferencia hay entre Service e Ingress?
2. Por que un Service puede existir sin endpoints?
3. Que pasa si `targetPort` no coincide con el puerto real de la app?
4. Como harias rollback de un Deployment?
5. Por que una base de datos no deberia exponerse via Ingress?
6. Que diferencia hay entre readiness y liveness?
7. Como investigas un `CrashLoopBackOff`?

