# Respuesta Proyecto 02

## Validacion esperada

```bash
kubectl -n k8s-lab get endpoints api
```

Debe mostrar IPs de los Pods `api`. Si aparece vacio, el Service no encontro Pods compatibles con su selector.

## DNS interno

Desde el Pod `client`, estos nombres deben resolver:

```sh
api
api.k8s-lab
api.k8s-lab.svc
api.k8s-lab.svc.cluster.local
```

## Selector roto

Si cambias:

```yaml
selector:
  app: api-rota
```

El Service existira, pero sin endpoints. El sintoma comun es timeout o conexion rechazada.

Solucion:

```yaml
selector:
  app: api
```

## targetPort incorrecto

Si el contenedor escucha en `5678` pero el Service apunta a `8080`, Kubernetes enviara trafico a un puerto donde no hay proceso escuchando. El Service puede tener endpoints y aun asi fallar.

