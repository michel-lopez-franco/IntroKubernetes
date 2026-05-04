# 01. Fundamentos: Pods y Deployments

## Meta

Entender la unidad minima de ejecucion y como Kubernetes mantiene aplicaciones vivas.

## Conceptos clave

- **Pod**: unidad minima ejecutable. Kubernetes no ejecuta contenedores sueltos; los ejecuta dentro de Pods.
- **Deployment**: controlador para aplicaciones stateless. Mantiene replicas, permite updates y rollback.
- **ReplicaSet**: objeto creado por el Deployment para mantener cierto numero de Pods.
- **Selector**: regla que dice que Pods pertenecen a un controlador o Service.
- **Labels**: pares clave-valor usados para seleccionar y organizar recursos.
- **Readiness probe**: decide si el Pod puede recibir trafico desde un Service.
- **Liveness probe**: decide si Kubernetes debe reiniciar un contenedor.

## Paso 1: crear un Pod manual

Un Pod directo sirve para aprender, probar una imagen o depurar. No es la forma ideal para produccion porque si quieres replicas, rollouts o rollback tendrias que administrarlo a mano.

Archivo minimo:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: nginx
spec:
  containers:
    - name: nginx
      image: nginx:1.25
      ports:
        - containerPort: 80
```

Aplicar y verificar:

```bash
kubectl apply -f ejemplos-basicos/01-pod/pod.yaml
kubectl get pod nginx-pod
kubectl describe pod nginx-pod
kubectl logs nginx-pod
```

Probar desde tu maquina:

```bash
kubectl port-forward pod/nginx-pod 8080:80
curl http://localhost:8080
```

## Paso 2: pasar de Pod a Deployment

Un Deployment expresa una intencion mas completa: "quiero esta app, con esta imagen y este numero de replicas".

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:1.25
          ports:
            - containerPort: 80
```

Aplicar:

```bash
kubectl apply -f ejemplos-basicos/02-deployment/deployment.yaml
kubectl get deploy,rs,pods
```

La relacion es:

```text
Deployment -> ReplicaSet -> Pods
```

## Paso 3: escalar

```bash
kubectl scale deploy/nginx-deployment --replicas=3
kubectl get pods -l app=nginx
```

Kubernetes crea o elimina Pods hasta llegar al numero deseado.

## Paso 4: actualizar imagen

```bash
kubectl set image deploy/nginx-deployment nginx=nginx:1.26
kubectl rollout status deploy/nginx-deployment
kubectl rollout history deploy/nginx-deployment
```

Si algo sale mal:

```bash
kubectl rollout undo deploy/nginx-deployment
```

## Paso 5: entender readiness y liveness

`Running` solo significa que el contenedor esta ejecutandose. `Ready` significa que Kubernetes lo considera disponible para recibir trafico.

Ejemplo mental:

- Una app arranca pero todavia esta cargando configuracion: `Running`, no `Ready`.
- Una app se quedo bloqueada: puede requerir `livenessProbe` para reiniciar.
- Una app funciona pero su dependencia no esta lista: puede fallar `readinessProbe` temporalmente.

## Flujo

```mermaid
flowchart LR
  DEP["Deployment"] --> RS["ReplicaSet"]
  RS --> P1["Pod app-1"]
  RS --> P2["Pod app-2"]
  RS --> P3["Pod app-3"]
  DEP -. rollout .-> IMG["Nueva imagen"]
```

## Comandos importantes

```bash
kubectl apply -f pod.yaml
kubectl apply -f deployment.yaml
kubectl get pods
kubectl get deploy,rs,pods
kubectl describe pod <pod>
kubectl logs <pod>
kubectl rollout status deploy/web
kubectl rollout history deploy/web
kubectl rollout undo deploy/web
```

## Practica

Primero ejecuta los ejemplos:

```bash
kubectl apply -f ejemplos-basicos/01-pod/pod.yaml
kubectl apply -f ejemplos-basicos/02-deployment/deployment.yaml
```

Despues ve al [Proyecto 01](../proyectos/01-pods-deployments/README.md).

## Errores comunes

- `selector.matchLabels` no coincide con `template.metadata.labels`.
- Imagen inexistente: `ImagePullBackOff`.
- App escucha en un puerto distinto al definido en `containerPort`.
- Readiness probe apunta a una ruta que devuelve error.
