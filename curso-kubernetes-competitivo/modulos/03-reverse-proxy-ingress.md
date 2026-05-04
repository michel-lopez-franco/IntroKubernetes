# 03. Reverse proxy: Ingress y NGINX

## Meta

Entender como Kubernetes recibe trafico HTTP/HTTPS desde fuera del cluster y lo enruta a Services internos.

## Que es un reverse proxy

Un reverse proxy recibe peticiones en nombre de una o varias aplicaciones. Puede decidir el backend usando host, path, headers, TLS, reglas de reescritura, limites y timeouts.

En Kubernetes, normalmente la pieza real que hace de reverse proxy es un **Ingress Controller**. El recurso **Ingress** solo declara reglas.

## Ejemplo minimo

Antes de crear un Ingress necesitas:

- Un Deployment con Pods.
- Un Service que apunte a esos Pods.
- Un Ingress Controller instalado.

Ejemplo de regla:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: nginx-ingress
spec:
  ingressClassName: nginx
  rules:
    - host: nginx.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: nginx-service
                port:
                  number: 80
```

Aplicar:

```bash
kubectl apply -f ejemplos-basicos/07-ingress/ingress.yaml
kubectl get ingress
kubectl describe ingress nginx-ingress
```

La regla se lee asi: si llega una peticion HTTP con host `nginx.local` y path `/`, mandala al Service `nginx-service` puerto `80`.

## Arquitectura

```mermaid
flowchart LR
  B["Browser"] --> H["Host<br/>app.local"]
  H --> IC["Ingress Controller<br/>NGINX"]
  IC --> IR["Ingress rules"]
  IR --> FE["Service frontend"]
  IR --> API["Service api"]
  FE --> FEP["Pods frontend"]
  API --> APIP["Pods api"]
```

## Ingress vs Service

| Recurso | Responsabilidad |
| --- | --- |
| Service | Identidad estable y balanceo L4 dentro del cluster |
| Ingress | Reglas HTTP/HTTPS L7 |
| Ingress Controller | Proxy real que implementa las reglas |

## Rutas frecuentes

- `app.local/` -> frontend.
- `app.local/api` -> backend.
- `api.app.local/` -> backend.
- TLS termina en el Ingress Controller.

## Practica

Ve al [Proyecto 03](../proyectos/03-reverse-proxy-ingress/README.md).

## Diagnostico

```bash
kubectl get ingress
kubectl describe ingress app
kubectl logs -n ingress-nginx deploy/ingress-nginx-controller
kubectl get svc -n ingress-nginx
curl -H "Host: app.local" http://localhost/
```
