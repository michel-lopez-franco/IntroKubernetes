# Respuesta Proyecto 03

## Validacion esperada

```bash
kubectl -n k8s-lab describe ingress app
kubectl -n k8s-lab get svc web-ingress api-ingress
kubectl -n k8s-lab get endpoints web-ingress api-ingress
```

El Ingress debe apuntar a Services existentes y cada Service debe tener endpoints.

## Flujo correcto

```text
Cliente -> Ingress Controller -> Ingress rule -> Service -> Pod
```

El recurso Ingress no procesa trafico por si mismo. Si no hay Ingress Controller, las reglas existen pero nadie las implementa.

## Service inexistente

Si el backend del Ingress apunta a un Service que no existe, `kubectl describe ingress app` mostrara el problema en eventos o en la seccion de backends. Tambien puedes revisar logs del controlador:

```bash
kubectl logs -n ingress-nginx deploy/ingress-nginx-controller
```

## Host cambiado

Si cambias el host a `demo.local`, debes probar con:

```bash
curl -H "Host: demo.local" http://localhost/
```

El header `Host` es parte de la regla L7; no basta con cambiar solo el dominio visualmente.

