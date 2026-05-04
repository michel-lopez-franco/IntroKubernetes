# 04. Configuracion, almacenamiento y observabilidad

## Meta

Separar configuracion del contenedor, persistir datos cuando haga falta y observar el sistema.

## Configuracion

- **ConfigMap**: configuracion no sensible.
- **Secret**: datos sensibles codificados en base64, no cifrados por defecto.
- **env**: variables de entorno.
- **volumeMount**: archivos montados dentro del contenedor.

## Ejemplo minimo: ConfigMap

```bash
kubectl apply -f ejemplos-basicos/04-configmap/configmap.yaml
kubectl apply -f ejemplos-basicos/04-configmap/deployment.yaml
kubectl logs deploy/app-config
```

La app lee `APP_MESSAGE` desde el ConfigMap. Si cambias el ConfigMap y lo inyectas como variable de entorno, reinicia el Deployment:

```bash
kubectl rollout restart deploy/app-config
```

## Ejemplo minimo: Secret

```bash
kubectl apply -f ejemplos-basicos/05-secret/secret.yaml
kubectl apply -f ejemplos-basicos/05-secret/deployment.yaml
kubectl logs deploy/app-secret
```

No imprimas secretos reales en logs. Este ejemplo solo confirma que la variable existe.

## Almacenamiento

- **emptyDir**: temporal, vive mientras vive el Pod.
- **PersistentVolumeClaim**: solicitud de almacenamiento.
- **StorageClass**: provisionamiento dinamico.

## Observabilidad minima

```mermaid
flowchart TB
  APP["App Pods"] --> LOGS["kubectl logs"]
  APP --> METRICS["metrics-server / Prometheus"]
  APP --> EVENTS["kubectl events"]
  APP --> PROBES["liveness/readiness/startup probes"]
```

## Practica

Primero ejecuta:

```bash
kubectl apply -f ejemplos-basicos/06-probes/deployment.yaml
kubectl describe pod -l app=app-probes
```

Ve al [Proyecto 04](../proyectos/04-observabilidad/README.md).

## Comandos clave

```bash
kubectl logs deploy/api
kubectl logs deploy/api --previous
kubectl describe pod <pod>
kubectl top pods
kubectl get events --sort-by=.lastTimestamp
```
