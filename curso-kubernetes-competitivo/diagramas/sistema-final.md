# Diagramas del sistema final

## Vista de alto nivel

```mermaid
flowchart LR
  USER["Usuario"] --> DNS["DNS / Host header"]
  DNS --> PROXY["Ingress Controller<br/>Reverse proxy"]
  PROXY --> RULES["Ingress rules"]
  RULES --> WEB["web Service"]
  RULES --> API["api Service"]
  API --> REDIS["redis Service"]
  API --> POSTGRES["postgres Service"]
  WEB --> WEBP["web Pods"]
  API --> APIP["api Pods"]
  REDIS --> REDISP["redis Pod"]
  POSTGRES --> PGP["postgres-0"]
```

## Capa de red Kubernetes

```mermaid
flowchart TB
  POD["Pod IP efimera"] --> SVC["Service IP estable"]
  SVC --> EP["EndpointSlice / Endpoints"]
  EP --> READY["Solo Pods Ready"]
  READY --> CONTAINER["containerPort"]
```

## Diferencia entre Service e Ingress

```mermaid
flowchart LR
  EXT["Trafico externo HTTP"] --> ING["Ingress L7<br/>host/path/TLS"]
  ING --> SVC["Service L4<br/>IP estable/puerto"]
  SVC --> POD["Pod"]
```

