---
name: azure-container-apps
description: Master Azure Container Apps deployment, scaling rules, revision management, and networking. Use when deploying containerized applications with microservices architecture on Azure.
---

# Azure Container Apps

Comprehensive guidance for deploying and managing containerized applications on Azure Container Apps with automatic scaling, revision management, and advanced networking.

## When to Use This Skill

- Deploying containerized microservices
- Implementing event-driven scaling
- Managing multiple revisions
- Configuring ingress and networking
- Building serverless container applications
- Implementing Dapr-enabled applications
- Setting up container app environments

## Core Concepts

### 1. Container Apps Environment

Shared boundary for container apps:
- Virtual network integration
- Log Analytics workspace
- Shared Dapr components
- Common scale rules

### 2. Revisions

Immutable snapshots of container app versions:
- Traffic splitting between revisions
- Blue-green deployments
- A/B testing
- Automatic revision management

### 3. Scaling Rules

- HTTP-based scaling
- CPU/Memory scaling
- Custom metric scaling (KEDA)
- Event-driven scaling (Service Bus, Storage Queue)

## Quick Start

```bash
# Create environment
az containerapp env create \
  --name myapp-env \
  --resource-group myapp-rg \
  --location eastus

# Create container app
az containerapp create \
  --name myapp \
  --resource-group myapp-rg \
  --environment myapp-env \
  --image mcr.microsoft.com/azuredocs/containerapps-helloworld:latest \
  --target-port 80 \
  --ingress external \
  --min-replicas 1 \
  --max-replicas 10
```

## Fundamental Patterns

### Pattern 1: .NET Container App Deployment

```bash
# Build and push Docker image
docker build -t myregistry.azurecr.io/myapp:v1 .
docker push myregistry.azurecr.io/myapp:v1

# Create container app
az containerapp create \
  --name myapp \
  --resource-group myapp-rg \
  --environment myapp-env \
  --image myregistry.azurecr.io/myapp:v1 \
  --target-port 8080 \
  --ingress external \
  --registry-server myregistry.azurecr.io \
  --registry-identity system \
  --env-vars \
    "ASPNETCORE_ENVIRONMENT=Production" \
    "ConnectionStrings__Database=secretref:connection-string"
```

### Pattern 2: Scaling Rules

```bash
# HTTP concurrent requests scaling
az containerapp create \
  --name myapp \
  --resource-group myapp-rg \
  --environment myapp-env \
  --image myapp:latest \
  --min-replicas 1 \
  --max-replicas 20 \
  --scale-rule-name http-scale \
  --scale-rule-type http \
  --scale-rule-http-concurrency 50

# Azure Service Bus queue scaling
az containerapp create \
  --name processor \
  --resource-group myapp-rg \
  --environment myapp-env \
  --image processor:latest \
  --min-replicas 0 \
  --max-replicas 30 \
  --scale-rule-name queue-scale \
  --scale-rule-type azure-servicebus \
  --scale-rule-metadata \
    "queueName=myqueue" \
    "namespace=myservicebus" \
    "messageCount=5" \
  --scale-rule-auth "connection=connection-string"
```

### Pattern 3: Revision Management

```bash
# Create new revision
az containerapp update \
  --name myapp \
  --resource-group myapp-rg \
  --image myapp:v2 \
  --revision-suffix v2

# Split traffic (blue-green)
az containerapp ingress traffic set \
  --name myapp \
  --resource-group myapp-rg \
  --revision-weight myapp--v1=80 myapp--v2=20

# Activate/deactivate revision
az containerapp revision deactivate \
  --name myapp \
  --resource-group myapp-rg \
  --revision myapp--v1
```

### Pattern 4: Secrets and Configuration

```bash
# Add secrets
az containerapp secret set \
  --name myapp \
  --resource-group myapp-rg \
  --secrets \
    connection-string="Server=..." \
    api-key="secret-value"

# Reference secrets in environment variables
az containerapp update \
  --name myapp \
  --resource-group myapp-rg \
  --set-env-vars \
    "ConnectionStrings__DefaultConnection=secretref:connection-string" \
    "ApiKey=secretref:api-key"
```

### Pattern 5: Dapr Integration

```bash
# Create Dapr-enabled app
az containerapp create \
  --name myapp \
  --resource-group myapp-rg \
  --environment myapp-env \
  --image myapp:latest \
  --enable-dapr \
  --dapr-app-id myapp \
  --dapr-app-port 8080 \
  --dapr-app-protocol http
```

**.NET with Dapr**:

```csharp
using Dapr.Client;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddDaprClient();

var app = builder.Build();

app.MapPost("/orders", async (Order order, DaprClient daprClient) =>
{
    await daprClient.PublishEventAsync("pubsub", "orders", order);
    return Results.Ok();
});
```

## Advanced Patterns

### Pattern 6: Virtual Network Integration

```bash
# Create VNet and subnet
az network vnet create \
  --resource-group myapp-rg \
  --name myapp-vnet \
  --address-prefix 10.0.0.0/16

az network vnet subnet create \
  --resource-group myapp-rg \
  --vnet-name myapp-vnet \
  --name container-subnet \
  --address-prefix 10.0.0.0/23

# Create environment with VNet
az containerapp env create \
  --name myapp-env \
  --resource-group myapp-rg \
  --location eastus \
  --infrastructure-subnet-resource-id $(az network vnet subnet show --resource-group myapp-rg --vnet-name myapp-vnet --name container-subnet --query id -o tsv) \
  --internal-only
```

### Pattern 7: Managed Identity

```bash
# Enable system-assigned identity
az containerapp identity assign \
  --name myapp \
  --resource-group myapp-rg \
  --system-assigned

# Use in .NET
using Azure.Identity;

var credential = new DefaultAzureCredential();
var client = new BlobServiceClient(
    new Uri("https://storage.blob.core.windows.net"),
    credential);
```

### Pattern 8: Custom Domain and Certificates

```bash
# Add custom domain
az containerapp hostname add \
  --name myapp \
  --resource-group myapp-rg \
  --hostname www.example.com

# Bind certificate
az containerapp hostname bind \
  --name myapp \
  --resource-group myapp-rg \
  --hostname www.example.com \
  --environment myapp-env \
  --certificate-id /subscriptions/.../certificates/mycert
```

### Pattern 9: Multi-Container App

```yaml
# container-app.yaml
properties:
  configuration:
    ingress:
      external: true
      targetPort: 80
  template:
    containers:
    - name: main-app
      image: myapp:latest
      resources:
        cpu: 0.5
        memory: 1Gi
    - name: sidecar
      image: sidecar:latest
      resources:
        cpu: 0.25
        memory: 0.5Gi
```

```bash
az containerapp create \
  --name myapp \
  --resource-group myapp-rg \
  --environment myapp-env \
  --yaml container-app.yaml
```

### Pattern 10: Jobs (Scheduled Tasks)

```bash
# Create scheduled job
az containerapp job create \
  --name nightly-job \
  --resource-group myapp-rg \
  --environment myapp-env \
  --trigger-type Schedule \
  --cron-expression "0 2 * * *" \
  --image processor:latest \
  --cpu 0.5 \
  --memory 1Gi \
  --replica-timeout 600
```

## Best Practices

1. **Use environment variables** for configuration
2. **Implement health probes** for reliability
3. **Configure appropriate scaling rules** for workload
4. **Use secrets** for sensitive data
5. **Enable Application Insights** for monitoring
6. **Implement proper logging** to stdout/stderr
7. **Use managed identity** for Azure resource access
8. **Configure resource limits** to prevent issues
9. **Use revision management** for safe deployments
10. **Implement proper networking** with VNet integration

## Resources

- **Container Apps Documentation**: https://learn.microsoft.com/azure/container-apps/
- **Scaling**: https://learn.microsoft.com/azure/container-apps/scale-app
- **Dapr Integration**: https://learn.microsoft.com/azure/container-apps/dapr-overview

## Best Practices Summary

1. Use **environment-specific configurations** with secrets
2. Implement **health probes** for liveness and readiness
3. Configure **appropriate scaling** based on workload patterns
4. Use **Dapr** for microservices communication
5. Enable **diagnostic logging** and monitoring
6. Implement **blue-green deployments** with revisions
7. Use **VNet integration** for secure networking
8. Configure **resource limits** appropriately
9. Use **managed identities** for authentication
10. Implement **proper container security** practices
