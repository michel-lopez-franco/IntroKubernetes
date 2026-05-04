# Proyecto 01: Pods y Deployments

## Objetivo

Crear una aplicacion web simple, escalarla, romperla de forma controlada y recuperarla.

## Archivos

- `namespace.yaml`
- `deployment.yaml`
- `service.yaml`

## Pasos

```bash
kubectl apply -f namespace.yaml
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl -n k8s-lab get deploy,rs,pods,svc
```

Prueba local:

```bash
kubectl -n k8s-lab port-forward svc/web 8080:80
curl http://localhost:8080
```

Escala la app:

```bash
kubectl -n k8s-lab scale deploy/web --replicas=5
kubectl -n k8s-lab get pods -l app=web
```

## Retos

1. Cambia la imagen a una version inexistente y observa el error.
2. Restaura la imagen correcta.
3. Cambia las replicas de 3 a 2.
4. Ejecuta un rollout restart.

## Respuesta

Ver [respuestas/proyecto-01.md](../../respuestas/proyecto-01.md).

