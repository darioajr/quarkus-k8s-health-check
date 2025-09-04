# Kubernetes Deployment for Code with Quarkus

Este diretório contém os manifestos Kubernetes para fazer deploy da aplicação Quarkus.

## Pré-requisitos

1. Cluster Kubernetes funcionando
2. kubectl configurado
3. Docker para build da imagem
4. (Opcional) NGINX Ingress Controller para acesso externo

## Como fazer o deploy

### 1. Build da aplicação e imagem Docker

```bash
# Build da aplicação Quarkus
./mvnw package

# Build da imagem Docker
docker build -f Dockerfile -t quarkus/code-with-quarkus:latest .

# Se usando um registry remoto, faça push da imagem
# docker tag quarkus/code-with-quarkus:latest your-registry/code-with-quarkus:latest
# docker push your-registry/code-with-quarkus:latest
```

### 2. Deploy no Kubernetes

```bash
# Deploy usando kubectl
kubectl apply -f k8s/
```

### 3. Verificar o deploy

```bash
# Verificar pods
kubectl get pods -l app=code-with-quarkus

# Verificar serviços
kubectl get services

# Verificar logs
kubectl logs -l app=code-with-quarkus
```

## Acesso à aplicação

### LoadBalancer Service (Docker Desktop)
A aplicação está exposta via LoadBalancer service e pode ser acessada em:

- **URL principal**: http://localhost:8080/hello
- **NodePort alternativo - uso em qualquer node do cluster**: http://localhost:30080/hello
- **Health check**: http://localhost:8080/q/health

### Endpoints disponíveis
- `/hello` - Endpoint principal da aplicação
- `/q/health` - Health check geral
- `/q/health/live` - Liveness probe
- `/q/health/ready` - Readiness probe

## Recursos criados

- **Deployment**: `code-with-quarkus` - 2 réplicas da aplicação
- **LoadBalancer Service**: `code-with-quarkus-loadbalancer` - Exposição externa na porta 8080
- **ConfigMap**: `code-with-quarkus-config` - Configurações da aplicação

## Health Checks

A aplicação inclui health checks do Quarkus:
- Liveness: `/q/health/live`
- Readiness: `/q/health/ready` 
- Startup: `/q/health/started`

## Recursos e Limites

- **Requests**: 256Mi RAM, 250m CPU
- **Limits**: 512Mi RAM, 500m CPU

## Personalização

Para personalizar o deployment:
1. Edite os arquivos YAML conforme necessário
2. Ajuste o `kustomization.yaml` para seu ambiente
3. Reaplique com `kubectl apply -k k8s/`
