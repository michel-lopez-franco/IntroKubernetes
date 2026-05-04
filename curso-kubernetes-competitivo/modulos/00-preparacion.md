# 00. Preparacion del entorno

## Meta

Tener un cluster local listo para practicar y saber validar que Kubernetes responde.

## Conceptos clave

- **Cluster**: conjunto de nodos donde Kubernetes ejecuta workloads.
- **Nodo**: maquina fisica o virtual.
- **Control plane**: cerebro del cluster.
- **Worker node**: donde corren los Pods.
- **kubectl**: cliente para hablar con la API de Kubernetes.
- **Namespace**: separacion logica de recursos.

## Instalacion sugerida

Elige una opcion:

- **Kind**: ideal para aprender y crear clusters descartables.
- **Minikube**: muy amigable para practicar addons como Ingress.
- **Docker Desktop Kubernetes**: comodo si ya lo tienes instalado.

Comandos de validacion:

```bash
kubectl version --client
kubectl cluster-info
kubectl get nodes
kubectl get namespaces
```

## Primer namespace

```bash
kubectl create namespace k8s-lab
kubectl config set-context --current --namespace=k8s-lab
```

## Diagrama mental

```mermaid
flowchart TB
  DEV["Tu terminal"] --> KUBECTL["kubectl"]
  KUBECTL --> API["Kubernetes API Server"]
  API --> ETCD["etcd<br/>estado deseado"]
  API --> SCHED["Scheduler"]
  SCHED --> NODE["Worker node"]
  NODE --> POD["Pod"]
```

## Practica

1. Crea el namespace `k8s-lab`.
2. Lista los recursos del namespace.
3. Cambia el contexto actual para no escribir `-n k8s-lab` siempre.

## Checklist

- Puedes ejecutar `kubectl get nodes`.
- Tienes un namespace `k8s-lab`.
- Entiendes que Kubernetes intenta reconciliar estado deseado contra estado real.

