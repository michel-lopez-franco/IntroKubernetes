# Proyecto 02: Redes y Services

## Objetivo

Crear dos aplicaciones internas y probar comunicacion por DNS de Kubernetes.

## Archivos

- `api.yaml`
- `client.yaml`

## Arquitectura

```mermaid
flowchart LR
  CLIENT["Pod client"] --> DNS["CoreDNS"]
  DNS --> SVC["Service api:80"]
  SVC --> POD["Pod api:5678"]
```

## Pasos

```bash
kubectl apply -f api.yaml
kubectl apply -f client.yaml
kubectl -n k8s-lab get pods,svc,endpoints
```

Entra al cliente:

```bash
kubectl -n k8s-lab exec -it deploy/client -- sh
```

Dentro:

```sh
nslookup api
curl http://api
curl http://api.k8s-lab.svc.cluster.local
```

## Retos

1. Cambia el selector del Service para que no coincida y revisa endpoints.
2. Repara el selector.
3. Cambia `targetPort` a un puerto incorrecto y observa el fallo.

## Respuesta

Ver [respuestas/proyecto-02.md](../../respuestas/proyecto-02.md).

