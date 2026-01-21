---
name: azure-key-vault
description: Master Azure Key Vault secrets, keys, and certificates management including access policies, RBAC, and integration with Azure services and .NET applications. Use for secure secrets management.
---

# Azure Key Vault

Comprehensive guidance for Azure Key Vault secrets management, access control, and integration with .NET applications for secure credential and key storage.

## When to Use This Skill

- Storing application secrets and connection strings
- Managing encryption keys
- Handling SSL/TLS certificates
- Implementing secure configuration management
- Integrating with Azure services using managed identity
- Rotating secrets and keys
- Implementing least-privilege access control

## Quick Start

```bash
# Create Key Vault
az keyvault create \
  --name mykeyvault \
  --resource-group myapp-rg \
  --location eastus \
  --enable-rbac-authorization false

# Add secret
az keyvault secret set \
  --vault-name mykeyvault \
  --name "ConnectionString" \
  --value "Server=...;Database=...;"

# Get secret
az keyvault secret show \
  --vault-name mykeyvault \
  --name "ConnectionString"
```

## .NET SDK Integration

### Pattern 1: Basic Secret Operations

```csharp
using Azure.Identity;
using Azure.Security.KeyVault.Secrets;

var client = new SecretClient(
    new Uri("https://mykeyvault.vault.azure.net/"),
    new DefaultAzureCredential());

// Set secret
await client.SetSecretAsync("DatabasePassword", "P@ssw0rd123!");

// Get secret
KeyVaultSecret secret = await client.GetSecretAsync("DatabasePassword");
Console.WriteLine($"Secret value: {secret.Value}");

// Update secret
await client.SetSecretAsync("DatabasePassword", "NewP@ssw0rd456!");

// Delete secret
var deleteOperation = await client.StartDeleteSecretAsync("DatabasePassword");
await deleteOperation.WaitForCompletionAsync();

// Purge secret (permanent deletion)
await client.PurgeDeletedSecretAsync("DatabasePassword");
```

### Pattern 2: Configuration Integration

```csharp
using Azure.Extensions.AspNetCore.Configuration.Secrets;
using Azure.Identity;

var builder = WebApplication.CreateBuilder(args);

// Add Key Vault to configuration
var keyVaultEndpoint = new Uri(builder.Configuration["KeyVault:Endpoint"]);
builder.Configuration.AddAzureKeyVault(
    keyVaultEndpoint,
    new DefaultAzureCredential());

// Access secrets through IConfiguration
var connectionString = builder.Configuration["ConnectionString"];
var apiKey = builder.Configuration["ApiKey"];
```

**appsettings.json:**
```json
{
  "KeyVault": {
    "Endpoint": "https://mykeyvault.vault.azure.net/"
  }
}
```

### Pattern 3: Managed Identity Setup

```bash
# Enable system-assigned managed identity on App Service
az webapp identity assign \
  --name myapp \
  --resource-group myapp-rg

# Grant Key Vault access to managed identity
az keyvault set-policy \
  --name mykeyvault \
  --object-id <managed-identity-object-id> \
  --secret-permissions get list

# Or use RBAC (recommended)
az role assignment create \
  --role "Key Vault Secrets User" \
  --assignee-object-id <managed-identity-object-id> \
  --scope /subscriptions/.../resourceGroups/myapp-rg/providers/Microsoft.KeyVault/vaults/mykeyvault
```

### Pattern 4: Secret Versioning

```csharp
// Get specific version
var secretVersion = await client.GetSecretAsync("DatabasePassword", version: "abc123...");

// List all versions
await foreach (var secretProperties in client.GetPropertiesOfSecretVersionsAsync("DatabasePassword"))
{
    Console.WriteLine($"Version: {secretProperties.Version}, Created: {secretProperties.CreatedOn}");
}

// Get latest version (default)
var latestSecret = await client.GetSecretAsync("DatabasePassword");
```

### Pattern 5: Keys Management

```csharp
using Azure.Security.KeyVault.Keys;
using Azure.Security.KeyVault.Keys.Cryptography;

var keyClient = new KeyClient(
    new Uri("https://mykeyvault.vault.azure.net/"),
    new DefaultAzureCredential());

// Create RSA key
var keyOptions = new CreateRsaKeyOptions("MyEncryptionKey")
{
    KeySize = 2048,
    ExpiresOn = DateTimeOffset.UtcNow.AddYears(1)
};
var key = await keyClient.CreateRsaKeyAsync(keyOptions);

// Create EC key
var ecKeyOptions = new CreateEcKeyOptions("MySigningKey")
{
    CurveName = KeyCurveName.P256
};
await keyClient.CreateEcKeyAsync(ecKeyOptions);

// Encrypt/Decrypt with key
var cryptoClient = new CryptographyClient(key.Value.Id, new DefaultAzureCredential());

var plaintext = Encoding.UTF8.GetBytes("Sensitive data");
var encryptResult = await cryptoClient.EncryptAsync(EncryptionAlgorithm.RsaOaep, plaintext);
var decryptResult = await cryptoClient.DecryptAsync(EncryptionAlgorithm.RsaOaep, encryptResult.Ciphertext);

// Sign/Verify
var data = Encoding.UTF8.GetBytes("Data to sign");
var digest = SHA256.HashData(data);
var signResult = await cryptoClient.SignAsync(SignatureAlgorithm.ES256, digest);
var verifyResult = await cryptoClient.VerifyAsync(SignatureAlgorithm.ES256, digest, signResult.Signature);
```

### Pattern 6: Certificates Management

```csharp
using Azure.Security.KeyVault.Certificates;

var certificateClient = new CertificateClient(
    new Uri("https://mykeyvault.vault.azure.net/"),
    new DefaultAzureCredential());

// Create self-signed certificate
var policy = new CertificatePolicy("CN=myapp.example.com", SubjectAlternativeNames.FromDomainNames(new[] { "myapp.example.com" }))
{
    IssuerName = WellKnownIssuerNames.Self,
    KeyType = CertificateKeyType.Rsa,
    ReuseKey = true,
    KeyUsage = { CertificateKeyUsage.DigitalSignature, CertificateKeyUsage.KeyEncipherment }
};

var certOperation = await certificateClient.StartCreateCertificateAsync("my-certificate", policy);
var certificate = await certOperation.WaitForCompletionAsync();

// Import existing certificate
var certBytes = File.ReadAllBytes("certificate.pfx");
var importOptions = new ImportCertificateOptions("imported-cert", certBytes)
{
    Password = "cert-password"
};
await certificateClient.ImportCertificateAsync(importOptions);

// Get certificate with private key (for use in applications)
var certWithPolicy = await certificateClient.GetCertificateAsync("my-certificate");
```

### Pattern 7: App Service Integration

```bash
# Reference Key Vault secret in App Service settings
az webapp config appsettings set \
  --name myapp \
  --resource-group myapp-rg \
  --settings \
    "DatabasePassword=@Microsoft.KeyVault(SecretUri=https://mykeyvault.vault.azure.net/secrets/DatabasePassword/)" \
    "ApiKey=@Microsoft.KeyVault(VaultName=mykeyvault;SecretName=ApiKey)"
```

**.NET Access:**
```csharp
// Secrets are automatically resolved from Key Vault
var dbPassword = builder.Configuration["DatabasePassword"];
var apiKey = builder.Configuration["ApiKey"];
```

### Pattern 8: Dependency Injection

```csharp
// Program.cs
builder.Services.AddSingleton<SecretClient>(sp =>
{
    var configuration = sp.GetRequiredService<IConfiguration>();
    var keyVaultUrl = configuration["KeyVault:Endpoint"];
    return new SecretClient(new Uri(keyVaultUrl), new DefaultAzureCredential());
});

builder.Services.AddSingleton<ISecretsService, KeyVaultSecretsService>();

// SecretsService implementation
public class KeyVaultSecretsService : ISecretsService
{
    private readonly SecretClient _secretClient;
    private readonly IMemoryCache _cache;

    public KeyVaultSecretsService(SecretClient secretClient, IMemoryCache cache)
    {
        _secretClient = secretClient;
        _cache = cache;
    }

    public async Task<string> GetSecretAsync(string secretName)
    {
        return await _cache.GetOrCreateAsync($"secret:{secretName}", async entry =>
        {
            entry.AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(30);
            var secret = await _secretClient.GetSecretAsync(secretName);
            return secret.Value.Value;
        });
    }
}
```

### Pattern 9: Secret Rotation

```csharp
public class SecretRotationService : BackgroundService
{
    private readonly SecretClient _secretClient;
    private readonly ILogger<SecretRotationService> _logger;

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            try
            {
                // Check secrets approaching expiration
                await foreach (var secretProperties in _secretClient.GetPropertiesOfSecretsAsync(stoppingToken))
                {
                    if (secretProperties.ExpiresOn.HasValue &&
                        secretProperties.ExpiresOn.Value < DateTimeOffset.UtcNow.AddDays(30))
                    {
                        _logger.LogWarning("Secret {Name} expires on {Date}", 
                            secretProperties.Name, 
                            secretProperties.ExpiresOn);
                        
                        // Trigger rotation workflow
                        await RotateSecretAsync(secretProperties.Name, stoppingToken);
                    }
                }
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "Error during secret rotation check");
            }

            await Task.Delay(TimeSpan.FromHours(24), stoppingToken);
        }
    }

    private async Task RotateSecretAsync(string secretName, CancellationToken cancellationToken)
    {
        // Implementation depends on secret type
        var newSecretValue = GenerateNewSecret();
        await _secretClient.SetSecretAsync(secretName, newSecretValue, cancellationToken);
    }
}
```

### Pattern 10: Backup and Restore

```bash
# Backup Key Vault (requires specific permissions)
az keyvault secret backup \
  --vault-name mykeyvault \
  --name "DatabasePassword" \
  --file secret-backup.blob

# Restore secret
az keyvault secret restore \
  --vault-name mykeyvault \
  --file secret-backup.blob

# Recover deleted secret (soft delete must be enabled)
az keyvault secret recover \
  --vault-name mykeyvault \
  --name "DatabasePassword"
```

## Access Control

### Using Access Policies (Classic)

```bash
# Grant permissions to user
az keyvault set-policy \
  --name mykeyvault \
  --upn user@example.com \
  --secret-permissions get list set delete

# Grant permissions to service principal
az keyvault set-policy \
  --name mykeyvault \
  --spn <application-id> \
  --secret-permissions get list \
  --key-permissions encrypt decrypt \
  --certificate-permissions get
```

### Using RBAC (Recommended)

```bash
# Enable RBAC
az keyvault update \
  --name mykeyvault \
  --resource-group myapp-rg \
  --enable-rbac-authorization true

# Assign roles
az role assignment create \
  --role "Key Vault Secrets Officer" \
  --assignee user@example.com \
  --scope /subscriptions/.../resourceGroups/myapp-rg/providers/Microsoft.KeyVault/vaults/mykeyvault

# Built-in roles:
# - Key Vault Administrator
# - Key Vault Secrets Officer
# - Key Vault Secrets User
# - Key Vault Certificates Officer
# - Key Vault Crypto Officer
```

## Security Best Practices

### 1. Enable Soft Delete and Purge Protection

```bash
az keyvault update \
  --name mykeyvault \
  --resource-group myapp-rg \
  --enable-soft-delete true \
  --enable-purge-protection true
```

### 2. Configure Network Security

```bash
# Restrict to specific networks
az keyvault network-rule add \
  --name mykeyvault \
  --resource-group myapp-rg \
  --ip-address 1.2.3.4

# Enable private endpoint
az network private-endpoint create \
  --name keyvault-private-endpoint \
  --resource-group myapp-rg \
  --vnet-name myVNet \
  --subnet private-subnet \
  --private-connection-resource-id $(az keyvault show --name mykeyvault --resource-group myapp-rg --query id -o tsv) \
  --group-id vault \
  --connection-name keyvault-connection
```

### 3. Enable Logging

```bash
az monitor diagnostic-settings create \
  --name keyvault-diagnostics \
  --resource /subscriptions/.../resourceGroups/myapp-rg/providers/Microsoft.KeyVault/vaults/mykeyvault \
  --logs '[{"category": "AuditEvent", "enabled": true}]' \
  --metrics '[{"category": "AllMetrics", "enabled": true}]' \
  --workspace /subscriptions/.../resourceGroups/myapp-rg/providers/Microsoft.OperationalInsights/workspaces/myworkspace
```

## Best Practices

1. **Use managed identity** for application access
2. **Enable RBAC** for fine-grained access control
3. **Enable soft delete and purge protection** for production
4. **Use separate Key Vaults** per environment (dev/staging/prod)
5. **Implement secret rotation** for sensitive credentials
6. **Monitor access logs** for security auditing
7. **Use private endpoints** for network isolation
8. **Cache secrets** appropriately to reduce API calls
9. **Set expiration dates** on secrets and keys
10. **Follow least privilege** principle for access

## Monitoring

```csharp
// Custom monitoring for Key Vault access
public class KeyVaultMonitoringClient : SecretClient
{
    private readonly ILogger _logger;
    private readonly SecretClient _innerClient;

    public async Task<KeyVaultSecret> GetSecretAsync(string name)
    {
        _logger.LogInformation("Accessing Key Vault secret: {SecretName}", name);
        
        var stopwatch = Stopwatch.StartNew();
        try
        {
            var secret = await _innerClient.GetSecretAsync(name);
            _logger.LogInformation("Retrieved secret {SecretName} in {ElapsedMs}ms", 
                name, stopwatch.ElapsedMilliseconds);
            return secret;
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Failed to retrieve secret {SecretName}", name);
            throw;
        }
    }
}
```

## Resources

- **Key Vault Documentation**: https://learn.microsoft.com/azure/key-vault/
- **.NET SDK**: https://learn.microsoft.com/dotnet/api/overview/azure/security.keyvault.secrets-readme
- **Best Practices**: https://learn.microsoft.com/azure/key-vault/general/best-practices

## Best Practices Summary

1. **Use managed identity** for secure, credential-free access
2. **Enable RBAC** for granular permissions
3. **Enable soft delete** and purge protection
4. **Separate vaults** by environment
5. **Implement secret rotation** policies
6. **Monitor and audit** all access
7. **Use private endpoints** for security
8. **Cache secrets** to optimize performance
9. **Set expiration dates** on all secrets
10. **Follow least privilege** access model
