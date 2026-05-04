# Guia paso a paso: de un Pod a un sistema completo

Esta guia explica Kubernetes con una regla simple: un concepto, un ejemplo minimo, una verificacion y un error comun. No avances al siguiente paso hasta poder explicar que recurso creaste, que problema resuelve y como lo depurarias.

## Nivel 0: antes de crear recursos

Kubernetes funciona con estado deseado. Tu declaras "quiero 3 replicas de esta aplicacion" y el control plane intenta que el estado real coincida.

Valida tu cluster:

```bash
kubectl get nodes
kubectl get namespaces
```

Crea un namespace de laboratorio:

```bash
kubectl create namespace k8s-paso-a-paso
kubectl config set-context --current --namespace=k8s-paso-a-paso
```

## Nivel 1: Pod

Un **Pod** es la unidad minima que Kubernetes ejecuta. Normalmente contiene un contenedor principal. La IP del Pod es temporal: si el Pod muere y se crea otro, puede cambiar.

Ejemplo:

```bash
kubectl apply -f ejemplos-basicos/01-pod/pod.yaml
kubectl get pods
kubectl describe pod nginx-pod
kubectl port-forward pod/nginx-pod 8080:80
```

Prueba:

```bash
curl http://localhost:8080
```

Que aprendiste:

- El Pod corre un contenedor.
- Puedes inspeccionarlo con `describe`.
- Puedes ver logs con `kubectl logs nginx-pod`.
- No es ideal administrarlo directamente en produccion.

Error comun:

```text
ImagePullBackOff
```

Significa que Kubernetes no pudo descargar la imagen. Revisa el nombre, tag, credenciales o acceso a red.

## Nivel 2: Deployment

Un **Deployment** administra Pods por ti. Si un Pod muere, crea otro. Si cambias la imagen, hace rollout. Es la forma normal de desplegar aplicaciones stateless.

Ejemplo:

```bash
kubectl apply -f ejemplos-basicos/02-deployment/deployment.yaml
kubectl get deploy,rs,pods
kubectl rollout status deploy/nginx-deployment
```

Escala:

```bash
kubectl scale deploy/nginx-deployment --replicas=3
kubectl get pods -l app=nginx
```

Que aprendiste:

- Tu no creas cada Pod manualmente.
- El Deployment crea un ReplicaSet.
- El ReplicaSet mantiene el numero deseado de Pods.

Error comun:

Si `spec.selector.matchLabels` no coincide con `template.metadata.labels`, el Deployment no puede administrar sus Pods correctamente.

## Nivel 3: Service

Un **Service** da una direccion estable para llegar a Pods. Los Pods cambian, el Service permanece.

Ejemplo:

```bash
kubectl apply -f ejemplos-basicos/03-service/service.yaml
kubectl get svc
kubectl get endpoints nginx-service
kubectl port-forward svc/nginx-service 8081:80
```

Prueba:

```bash
curl http://localhost:8081
```

Que aprendiste:

- El Service usa labels para encontrar Pods.
- `port` es el puerto del Service.
- `targetPort` es el puerto del contenedor.
- `endpoints` te dice a que Pods enviara trafico.

Error comun:

Service sin endpoints. Casi siempre es selector incorrecto o Pods no listos.

## Nivel 4: DNS interno

Kubernetes crea DNS para Services. Un Pod puede llamar a otro usando el nombre del Service.

Ejemplo:

```bash
kubectl run curl --image=curlimages/curl:8.7.1 --command -- sleep 3600
kubectl exec -it curl -- sh
```

Dentro del Pod:

```sh
nslookup nginx-service
curl http://nginx-service
```

Que aprendiste:

- No necesitas saber la IP del Pod.
- Dentro del mismo namespace basta con `nginx-service`.
- El nombre completo seria `nginx-service.k8s-paso-a-paso.svc.cluster.local`.

## Nivel 5: ConfigMap

Un **ConfigMap** separa configuracion no sensible de la imagen del contenedor.

Ejemplo:

```bash
kubectl apply -f ejemplos-basicos/04-configmap/configmap.yaml
kubectl apply -f ejemplos-basicos/04-configmap/deployment.yaml
kubectl logs deploy/app-config
```

Que aprendiste:

- La configuracion cambia sin reconstruir imagenes.
- Si se usa como variable de entorno, el Pod debe reiniciarse para leer nuevos valores.

## Nivel 6: Secret

Un **Secret** almacena datos sensibles para inyectarlos como variables o archivos. No es una caja fuerte por si solo: por defecto el contenido esta codificado, no necesariamente cifrado.

Ejemplo:

```bash
kubectl apply -f ejemplos-basicos/05-secret/secret.yaml
kubectl apply -f ejemplos-basicos/05-secret/deployment.yaml
kubectl logs deploy/app-secret
```

Que aprendiste:

- No hardcodees passwords en Deployments.
- En produccion se complementa con cifrado en etcd y gestores externos.

## Nivel 7: probes

Las **probes** ayudan a Kubernetes a saber si una app esta viva y lista.

Ejemplo:

```bash
kubectl apply -f ejemplos-basicos/06-probes/deployment.yaml
kubectl get pods
kubectl describe pod -l app=app-probes
```

Que aprendiste:

- `readinessProbe`: controla si el Pod recibe trafico.
- `livenessProbe`: controla si el contenedor debe reiniciarse.
- Un Pod puede estar `Running` pero no `Ready`.

## Nivel 8: Ingress y reverse proxy

Un **Ingress** declara reglas HTTP. El **Ingress Controller** es el proxy real que recibe trafico y lo envia a Services.

Ejemplo:

```bash
kubectl apply -f ejemplos-basicos/07-ingress/ingress.yaml
kubectl get ingress
kubectl describe ingress nginx-ingress
```

Prueba:

```bash
curl -H "Host: nginx.local" http://localhost/
```

Que aprendiste:

- Ingress trabaja con host y path.
- Ingress apunta a Services, no directamente a Pods.
- Sin Ingress Controller, el objeto Ingress no enruta trafico.

## Nivel 9: NetworkPolicy

Una **NetworkPolicy** limita trafico entre Pods. Sirve para que no todo pueda hablar con todo.

Ejemplo:

```bash
kubectl apply -f ejemplos-basicos/08-network-policy/network-policy.yaml
kubectl get networkpolicy
```

Que aprendiste:

- Las politicas dependen del CNI. No todos los clusters locales las aplican.
- Se seleccionan Pods destino con `podSelector`.
- Se permiten fuentes con `from`.

## Nivel 10: sistema completo

Cuando ya entiendes cada pieza, ve al [Proyecto 05](proyectos/05-stack-competitivo/README.md). Ahi aparecen juntas:

- Frontend.
- API.
- Redis.
- Postgres.
- Services.
- Ingress.
- Secret.
- PVC.
- NetworkPolicies.

La meta final no es memorizar YAML. Es poder responder: "si esta peticion falla, donde miro primero y por que".

