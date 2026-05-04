# Respuesta Proyecto 04

## ConfigMap y reinicio

Las variables de entorno tomadas desde ConfigMap se leen al iniciar el contenedor. Si cambias el ConfigMap, normalmente debes reiniciar los Pods:

```bash
kubectl -n k8s-lab rollout restart deploy/api-observable
kubectl -n k8s-lab rollout status deploy/api-observable
```

## Logs

```bash
kubectl -n k8s-lab logs deploy/api-observable
```

Si un contenedor reinicio, revisa logs previos:

```bash
kubectl -n k8s-lab logs deploy/api-observable --previous
```

## Readiness rota

Si la readiness probe falla, los Pods pueden seguir `Running`, pero el Service deja de enviarles trafico. Revisa:

```bash
kubectl -n k8s-lab get endpoints api-observable
kubectl -n k8s-lab describe pod <pod>
```

Esta diferencia es clave: `Running` no significa "listo para recibir trafico".

