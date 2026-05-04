# 02. Redes: Services, DNS y Endpoints

## Meta

Aprender como se comunican los Pods y por que un Service no es simplemente "un puerto".

## Conceptos clave

- Cada Pod tiene IP propia, pero es efimera.
- Un Service da una identidad estable para un conjunto de Pods.
- `ClusterIP` expone dentro del cluster.
- `NodePort` expone en un puerto de cada nodo.
- `LoadBalancer` pide un balanceador externo al proveedor.
- DNS interno resuelve nombres como `api.k8s-lab.svc.cluster.local`.
- Endpoints muestran que Pods reciben trafico para un Service.

## Ejemplo minimo: Service para un Deployment

Primero necesitas Pods con una label:

```yaml
metadata:
  labels:
    app: nginx
```

Luego el Service selecciona esos Pods:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 80
```

Aplicar:

```bash
kubectl apply -f ejemplos-basicos/02-deployment/deployment.yaml
kubectl apply -f ejemplos-basicos/03-service/service.yaml
kubectl get svc nginx-service
kubectl get endpoints nginx-service
```

La verificacion mas importante es `endpoints`. Si esta vacio, el Service no tiene Pods destino.

## Diferencia entre port, targetPort y containerPort

- `containerPort`: documenta el puerto donde escucha el contenedor.
- `targetPort`: puerto del Pod al que el Service enviara trafico.
- `port`: puerto estable del Service.

Ejemplo: `Service :80 -> Pod :5678`.

```yaml
ports:
  - port: 80
    targetPort: 5678
```

## Flujo de trafico interno

```mermaid
sequenceDiagram
  participant Client as Pod cliente
  participant DNS as CoreDNS
  participant SVC as Service api
  participant EP as Endpoints
  participant Pod as Pod api
  Client->>DNS: api
  DNS-->>Client: ClusterIP
  Client->>SVC: HTTP :80
  SVC->>EP: Selecciona endpoint
  EP->>Pod: targetPort 8080
```

## Tipos de Service

| Tipo | Uso | Acceso |
| --- | --- | --- |
| ClusterIP | Comunicacion interna | Solo cluster |
| NodePort | Laboratorio o exposicion simple | IP nodo + puerto |
| LoadBalancer | Produccion cloud | IP externa |
| ExternalName | Alias DNS externo | DNS |

## Practica

Primero ejecuta el ejemplo basico:

```bash
kubectl apply -f ejemplos-basicos/03-service/service.yaml
kubectl get endpoints nginx-service
```

Ve al [Proyecto 02](../proyectos/02-redes-services/README.md).

## Comandos de diagnostico

```bash
kubectl get svc
kubectl get endpoints
kubectl describe svc api
kubectl run debug --rm -it --image=curlimages/curl -- sh
nslookup api
curl http://api
```
