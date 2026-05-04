# Proyecto 03: Reverse proxy con Ingress

## Objetivo

Exponer dos servicios internos usando un solo punto de entrada HTTP.

## Requisito

Necesitas un Ingress Controller. En Minikube:

```bash
minikube addons enable ingress
```

En Kind puedes instalar ingress-nginx desde sus manifiestos oficiales.

## Arquitectura

```mermaid
flowchart LR
  USER["curl / browser"] --> ING["Ingress app.local"]
  ING --> WEB["Service web"]
  ING --> API["Service api"]
  WEB --> WEP["Pods web"]
  API --> APIP["Pods api"]
```

## Pasos

```bash
kubectl apply -f web.yaml
kubectl apply -f api.yaml
kubectl apply -f ingress.yaml
kubectl -n k8s-lab get ingress,svc,pods
```

Prueba con header:

```bash
curl -H "Host: app.local" http://localhost/
curl -H "Host: app.local" http://localhost/api
```

Si tu Ingress Controller no escucha en `localhost`, usa la IP que muestre tu entorno local.

## Retos

1. Enruta `/` a `web`.
2. Enruta `/api` a `api`.
3. Cambia el host a `demo.local`.
4. Rompe el nombre de un Service en el Ingress y diagnostica.

## Respuesta

Ver [respuestas/proyecto-03.md](../../respuestas/proyecto-03.md).

