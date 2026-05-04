# Proyecto 04: Observabilidad basica

## Objetivo

Configurar una app con variables de entorno, probes y comandos de diagnostico.

## Arquitectura

```mermaid
flowchart TB
  CM["ConfigMap"] --> APP["Deployment api-observable"]
  APP --> SVC["Service api-observable"]
  APP --> LOG["Logs"]
  APP --> EVENTS["Events"]
  APP --> PROBES["Readiness / Liveness"]
```

## Pasos

```bash
kubectl apply -f configmap.yaml
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl -n k8s-lab rollout status deploy/api-observable
```

Prueba:

```bash
kubectl -n k8s-lab port-forward svc/api-observable 8081:80
curl http://localhost:8081
```

## Retos

1. Cambia el texto del ConfigMap y aplica cambios.
2. Fuerza un restart para que el Deployment recargue variables de entorno.
3. Revisa logs.
4. Rompe la readiness probe y observa como desaparecen endpoints.

## Respuesta

Ver [respuestas/proyecto-04.md](../../respuestas/proyecto-04.md).

