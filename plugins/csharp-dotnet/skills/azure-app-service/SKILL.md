---
name: azure-app-service
description: Master Azure App Service deployment, configuration, deployment slots, scaling, and performance optimization. Use when deploying web apps, managing App Service Plans, or optimizing application performance.
---

# Azure App Service

Comprehensive guidance for deploying and managing applications on Azure App Service, including deployment strategies, slot management, scaling, and performance optimization.

## When to Use This Skill

- Deploying web applications to Azure App Service
- Configuring App Service settings and environment variables
- Managing deployment slots for blue-green deployments
- Implementing auto-scaling rules
- Optimizing App Service performance
- Configuring custom domains and SSL certificates
- Setting up App Service Plans and pricing tiers
- Troubleshooting App Service issues

## Core Concepts

### 1. App Service Plans

App Service Plans define the compute resources for your apps:

- **Free/Shared**: Development and testing
- **Basic**: Small production workloads
- **Standard**: Production workloads with auto-scaling
- **Premium**: Enhanced performance and features
- **Isolated**: Dedicated network isolation

### 2. Deployment Slots

Deployment slots enable zero-downtime deployments:

- Create staging environments
- Test changes before production
- Swap slots instantly
- Rollback quickly if issues occur
- Different configurations per slot

### 3. Scaling Options

- **Vertical Scaling**: Change App Service Plan tier (scale up/down)
- **Horizontal Scaling**: Add more instances (scale out/in)
- **Auto-scaling**: Automatic based on metrics or schedule

## Quick Start

### Deploy .NET Application

```bash
# Login to Azure
az login

# Create resource group
az group create --name myapp-rg --location eastus

# Create App Service Plan
az appservice plan create \
  --name myapp-plan \
  --resource-group myapp-rg \
  --sku B1 \
  --is-linux

# Create Web App
az webapp create \
  --name myapp \
  --resource-group myapp-rg \
  --plan myapp-plan \
  --runtime "DOTNET|8.0"

# Deploy application
az webapp deploy \
  --resource-group myapp-rg \
  --name myapp \
  --src-path ./publish.zip \
  --type zip
```

## Fundamental Patterns

### Pattern 1: Basic Deployment

```bash
# Build and publish .NET app
dotnet publish -c Release -o ./publish

# Create zip file
cd publish && zip -r ../publish.zip . && cd ..

# Deploy to App Service
az webapp deploy \
  --resource-group myapp-rg \
  --name myapp \
  --src-path ./publish.zip \
  --type zip
```

### Pattern 2: Deployment Slots

```bash
# Create staging slot
az webapp deployment slot create \
  --name myapp \
  --resource-group myapp-rg \
  --slot staging

# Deploy to staging slot
az webapp deploy \
  --resource-group myapp-rg \
  --name myapp \
  --slot staging \
  --src-path ./publish.zip \
  --type zip

# Swap staging to production
az webapp deployment slot swap \
  --resource-group myapp-rg \
  --name myapp \
  --slot staging \
  --target-slot production
```

### Pattern 3: Configuration Management

```bash
# Set application settings
az webapp config appsettings set \
  --name myapp \
  --resource-group myapp-rg \
  --settings \
    "ASPNETCORE_ENVIRONMENT=Production" \
    "ConnectionStrings__DefaultConnection=Server=..." \
    "AppSettings__ApiKey=@Microsoft.KeyVault(SecretUri=https://...)"

# Set connection strings
az webapp config connection-string set \
  --name myapp \
  --resource-group myapp-rg \
  --connection-string-type SQLAzure \
  --settings DefaultConnection="Server=..."

# Enable Always On
az webapp config set \
  --name myapp \
  --resource-group myapp-rg \
  --always-on true

# Configure runtime version
az webapp config set \
  --name myapp \
  --resource-group myapp-rg \
  --linux-fx-version "DOTNETCORE|8.0"
```

### Pattern 4: Auto-scaling Rules

```bash
# Create autoscale setting
az monitor autoscale create \
  --resource-group myapp-rg \
  --resource myapp-plan \
  --resource-type Microsoft.Web/serverfarms \
  --name myapp-autoscale \
  --min-count 1 \
  --max-count 10 \
  --count 2

# Add scale-out rule (CPU > 70%)
az monitor autoscale rule create \
  --resource-group myapp-rg \
  --autoscale-name myapp-autoscale \
  --condition "Percentage CPU > 70 avg 5m" \
  --scale out 1

# Add scale-in rule (CPU < 30%)
az monitor autoscale rule create \
  --resource-group myapp-rg \
  --autoscale-name myapp-autoscale \
  --condition "Percentage CPU < 30 avg 5m" \
  --scale in 1
```

### Pattern 5: Custom Domain and SSL

```bash
# Add custom domain
az webapp config hostname add \
  --webapp-name myapp \
  --resource-group myapp-rg \
  --hostname www.example.com

# Bind SSL certificate
az webapp config ssl bind \
  --certificate-thumbprint <thumbprint> \
  --ssl-type SNI \
  --name myapp \
  --resource-group myapp-rg

# Enable HTTPS only
az webapp update \
  --name myapp \
  --resource-group myapp-rg \
  --https-only true
```

## Advanced Patterns

### Pattern 6: Continuous Deployment

```bash
# Configure GitHub deployment
az webapp deployment source config \
  --name myapp \
  --resource-group myapp-rg \
  --repo-url https://github.com/user/repo \
  --branch main \
  --manual-integration

# Configure local git deployment
az webapp deployment source config-local-git \
  --name myapp \
  --resource-group myapp-rg

# Get deployment credentials
az webapp deployment list-publishing-credentials \
  --name myapp \
  --resource-group myapp-rg
```

### Pattern 7: Managed Identity

```bash
# Enable system-assigned managed identity
az webapp identity assign \
  --name myapp \
  --resource-group myapp-rg

# Enable user-assigned managed identity
az webapp identity assign \
  --name myapp \
  --resource-group myapp-rg \
  --identities /subscriptions/.../resourcegroups/.../providers/Microsoft.ManagedIdentity/userAssignedIdentities/myidentity
```

**Using Managed Identity in .NET**:

```csharp
using Azure.Identity;
using Azure.Security.KeyVault.Secrets;

var client = new SecretClient(
    new Uri("https://myvault.vault.azure.net/"),
    new DefaultAzureCredential());

var secret = await client.GetSecretAsync("MySecret");
```

### Pattern 8: Application Insights Integration

```bash
# Enable Application Insights
az monitor app-insights component create \
  --app myapp-insights \
  --location eastus \
  --resource-group myapp-rg \
  --application-type web

# Link to App Service
az webapp config appsettings set \
  --name myapp \
  --resource-group myapp-rg \
  --settings \
    "APPLICATIONINSIGHTS_CONNECTION_STRING=$(az monitor app-insights component show --app myapp-insights --resource-group myapp-rg --query connectionString -o tsv)"
```

### Pattern 9: Backup and Restore

```bash
# Create backup
az webapp config backup create \
  --resource-group myapp-rg \
  --webapp-name myapp \
  --container-url "https://storage.blob.core.windows.net/backups?sv=..." \
  --backup-name backup-$(date +%Y%m%d)

# List backups
az webapp config backup list \
  --resource-group myapp-rg \
  --webapp-name myapp

# Restore from backup
az webapp config backup restore \
  --resource-group myapp-rg \
  --webapp-name myapp \
  --backup-name backup-20240101
```

### Pattern 10: Virtual Network Integration

```bash
# Create VNet integration
az webapp vnet-integration add \
  --name myapp \
  --resource-group myapp-rg \
  --vnet MyVNet \
  --subnet app-subnet

# Configure private endpoints
az network private-endpoint create \
  --name myapp-endpoint \
  --resource-group myapp-rg \
  --vnet-name MyVNet \
  --subnet private-subnet \
  --private-connection-resource-id $(az webapp show --name myapp --resource-group myapp-rg --query id -o tsv) \
  --group-id sites \
  --connection-name myapp-connection
```

## Deployment Strategies

### Blue-Green Deployment

```bash
# 1. Deploy to staging slot
az webapp deploy \
  --resource-group myapp-rg \
  --name myapp \
  --slot staging \
  --src-path ./new-version.zip

# 2. Warm up staging slot (optional)
curl https://myapp-staging.azurewebsites.net/health

# 3. Swap to production
az webapp deployment slot swap \
  --resource-group myapp-rg \
  --name myapp \
  --slot staging

# 4. Rollback if needed
az webapp deployment slot swap \
  --resource-group myapp-rg \
  --name myapp \
  --slot staging
```

### Canary Deployment

```bash
# Configure traffic routing (e.g., 10% to staging)
az webapp traffic-routing set \
  --resource-group myapp-rg \
  --name myapp \
  --distribution staging=10

# Monitor metrics

# Increase traffic gradually
az webapp traffic-routing set \
  --resource-group myapp-rg \
  --name myapp \
  --distribution staging=50

# Complete rollout
az webapp deployment slot swap \
  --resource-group myapp-rg \
  --name myapp \
  --slot staging
```

## Performance Optimization

### 1. Enable Caching

```csharp
// Startup.cs or Program.cs
builder.Services.AddResponseCaching();
builder.Services.AddOutputCache();

app.UseResponseCaching();
app.UseOutputCache();
```

### 2. Configure Connection Pooling

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=...;Database=...;Max Pool Size=100;Min Pool Size=10;"
  }
}
```

### 3. Use Local Cache

```bash
# Enable local cache for better performance
az webapp config appsettings set \
  --name myapp \
  --resource-group myapp-rg \
  --settings WEBSITE_LOCAL_CACHE_OPTION=Always
```

## Monitoring and Diagnostics

### Enable Diagnostic Logs

```bash
# Enable application logging
az webapp log config \
  --name myapp \
  --resource-group myapp-rg \
  --application-logging azureblobstorage \
  --level information \
  --docker-container-logging filesystem

# Stream logs
az webapp log tail \
  --name myapp \
  --resource-group myapp-rg

# Download logs
az webapp log download \
  --name myapp \
  --resource-group myapp-rg \
  --log-file logs.zip
```

## Best Practices

### 1. Use Deployment Slots
- Test changes in staging before production
- Implement zero-downtime deployments
- Quick rollback capability

### 2. Enable Auto-scaling
- Handle traffic spikes automatically
- Optimize costs during low traffic
- Set appropriate min/max instance counts

### 3. Configure Health Checks
- Monitor application health
- Automatic instance replacement
- Integration with load balancer

### 4. Use Managed Identity
- Eliminate credential management
- Secure access to Azure resources
- Simplify authentication

### 5. Implement Caching
- Response caching for static content
- Distributed caching for session state
- CDN for static assets

### 6. Monitor Performance
- Application Insights for telemetry
- Log Analytics for log aggregation
- Alerts for critical issues

### 7. Secure Your App
- HTTPS only
- Custom domain with SSL
- IP restrictions
- Virtual network integration

## Common Issues and Solutions

### Issue: High CPU or Memory Usage
- Scale up to higher tier
- Enable auto-scaling
- Optimize application code
- Check for memory leaks

### Issue: Slow Response Times
- Enable Application Insights
- Analyze slow requests
- Optimize database queries
- Use caching strategies

### Issue: Deployment Failures
- Check deployment logs
- Verify app settings
- Ensure sufficient disk space
- Review startup commands

## Resources

- **App Service Documentation**: https://learn.microsoft.com/azure/app-service/
- **Deployment Best Practices**: https://learn.microsoft.com/azure/app-service/deploy-best-practices
- **Scaling Best Practices**: https://learn.microsoft.com/azure/app-service/manage-scale-up
- **Security Best Practices**: https://learn.microsoft.com/azure/app-service/security-recommendations

## Best Practices Summary

1. **Use deployment slots** for zero-downtime deployments
2. **Enable auto-scaling** for production workloads
3. **Implement health checks** for reliability
4. **Use managed identity** for secure access
5. **Enable Application Insights** for monitoring
6. **Configure HTTPS only** with custom domains
7. **Use local cache** for better performance
8. **Implement proper logging** for troubleshooting
9. **Set up alerts** for critical metrics
10. **Regular backups** for disaster recovery
