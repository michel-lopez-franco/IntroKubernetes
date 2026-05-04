# Curso Kubernetes Competitivo

Ruta practica para aprender Kubernetes desde cero hasta un nivel capaz de disenar, depurar y defender arquitecturas reales. El curso esta pensado para avanzar construyendo proyectos pequenos, no solo leyendo teoria.

## Objetivo

Al terminar deberias poder:

- Entender Pods, Deployments, ReplicaSets, Services, ConfigMaps, Secrets, Volumes, Ingress, NetworkPolicies y probes.
- Explicar como viaja una peticion desde Internet hasta un contenedor.
- Construir reverse proxies con Ingress y NGINX.
- Depurar problemas de DNS, puertos, selectors, endpoints, readiness y conectividad.
- Prepararte para entrevistas, pruebas tecnicas y escenarios tipo CKA/CKAD.

## Ruta recomendada

1. [Guia paso a paso: de un Pod a un sistema completo](GUIA-PASO-A-PASO.md)
2. [Preparacion del entorno](modulos/00-preparacion.md)
3. [Fundamentos: Pods y Deployments](modulos/01-fundamentos-pods-deployments.md)
4. [Redes: Services, DNS y Endpoints](modulos/02-redes-services-dns.md)
5. [Reverse proxy: Ingress y NGINX](modulos/03-reverse-proxy-ingress.md)
6. [Configuracion, almacenamiento y observabilidad](modulos/04-config-storage-observabilidad.md)
7. [Proyecto final competitivo](modulos/05-proyecto-final-competitivo.md)

## Ejemplos basicos por concepto

Estos ejemplos son pequenos a proposito. Usalos antes de entrar a los proyectos:

- [Pod](ejemplos-basicos/01-pod/pod.yaml)
- [Deployment](ejemplos-basicos/02-deployment/deployment.yaml)
- [Service](ejemplos-basicos/03-service/service.yaml)
- [ConfigMap](ejemplos-basicos/04-configmap/configmap.yaml)
- [Secret](ejemplos-basicos/05-secret/secret.yaml)
- [Probes](ejemplos-basicos/06-probes/deployment.yaml)
- [Ingress](ejemplos-basicos/07-ingress/ingress.yaml)
- [NetworkPolicy](ejemplos-basicos/08-network-policy/network-policy.yaml)

## Proyectos

- [Proyecto 01: Pods y Deployments](proyectos/01-pods-deployments/README.md)
- [Proyecto 02: Redes y Services](proyectos/02-redes-services/README.md)
- [Proyecto 03: Reverse proxy con Ingress](proyectos/03-reverse-proxy-ingress/README.md)
- [Proyecto 04: Observabilidad basica](proyectos/04-observabilidad/README.md)
- [Proyecto 05: Stack competitivo](proyectos/05-stack-competitivo/README.md)

## Como estudiar

Primero sigue la [Guia paso a paso](GUIA-PASO-A-PASO.md). Despues lee cada modulo, ejecuta el proyecto asociado y revisa la respuesta. Si algo falla, no borres el cluster de inmediato: usa `kubectl describe`, `kubectl logs`, `kubectl get endpoints`, `kubectl exec` y `kubectl events` para entender el error.

## Herramientas sugeridas

- Docker Desktop, Rancher Desktop, Minikube o Kind.
- `kubectl`.
- Un editor con soporte Markdown y YAML.
- Opcional: Helm, K9s, stern y Lens/OpenLens.

## Mapa general

```mermaid
flowchart LR
  U["Usuario"] --> DNS["DNS publico o /etc/hosts"]
  DNS --> LB["LoadBalancer / NodePort"]
  LB --> ING["Ingress Controller<br/>Reverse proxy"]
  ING --> SVC["Service<br/>ClusterIP"]
  SVC --> PODS["Pods de la app"]
  PODS --> DB["Base de datos interna"]
  PODS --> CM["ConfigMap"]
  PODS --> SEC["Secret"]
```
