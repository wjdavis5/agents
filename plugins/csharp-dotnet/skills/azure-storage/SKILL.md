---
name: azure-storage
description: Master Azure Storage account management including Blob, Table, Queue, and File storage, access tiers, lifecycle policies, and managed identity integration. Use for cloud storage operations.
---

# Azure Storage

Comprehensive guidance for Azure Storage services including Blob storage, Queue storage, Table storage, and File shares with .NET SDK integration.

## When to Use This Skill

- Storing files and documents in Blob storage
- Implementing message queuing with Queue storage
- Storing structured NoSQL data in Table storage
- Sharing files with File storage
- Managing access tiers and lifecycle policies
- Implementing secure access with SAS tokens and managed identity

## Quick Start

```bash
# Create storage account
az storage account create \
  --name mystorageaccount \
  --resource-group myapp-rg \
  --location eastus \
  --sku Standard_LRS \
  --kind StorageV2

# Create blob container
az storage container create \
  --name documents \
  --account-name mystorageaccount \
  --public-access off
```

## Blob Storage

### Pattern 1: Blob Upload/Download

```csharp
using Azure.Storage.Blobs;
using Azure.Storage.Blobs.Models;

var blobServiceClient = new BlobServiceClient(connectionString);
var containerClient = blobServiceClient.GetBlobContainerClient("documents");

// Upload blob
var blobClient = containerClient.GetBlobClient("file.pdf");
await blobClient.UploadAsync("local-file.pdf", overwrite: true);

// Upload with metadata
var metadata = new Dictionary<string, string>
{
    { "author", "John Doe" },
    { "category", "invoices" }
};
await blobClient.UploadAsync("file.pdf", new BlobUploadOptions
{
    Metadata = metadata,
    HttpHeaders = new BlobHttpHeaders { ContentType = "application/pdf" }
});

// Download blob
await blobClient.DownloadToAsync("downloaded-file.pdf");

// Download to stream
using var stream = new MemoryStream();
await blobClient.DownloadToAsync(stream);
```

### Pattern 2: Managed Identity

```csharp
using Azure.Identity;

var blobServiceClient = new BlobServiceClient(
    new Uri("https://mystorageaccount.blob.core.windows.net"),
    new DefaultAzureCredential());
```

```bash
# Grant access to managed identity
az role assignment create \
  --role "Storage Blob Data Contributor" \
  --assignee-object-id <managed-identity-id> \
  --scope /subscriptions/.../resourceGroups/myapp-rg/providers/Microsoft.Storage/storageAccounts/mystorageaccount
```

### Pattern 3: SAS Tokens

```csharp
using Azure.Storage.Sas;

// Generate SAS token for blob
var sasBuilder = new BlobSasBuilder
{
    BlobContainerName = "documents",
    BlobName = "file.pdf",
    Resource = "b",
    StartsOn = DateTimeOffset.UtcNow,
    ExpiresOn = DateTimeOffset.UtcNow.AddHours(1)
};

sasBuilder.SetPermissions(BlobSasPermissions.Read);

var sasToken = blobClient.GenerateSasUri(sasBuilder);

// Account SAS for multiple services
var accountSasBuilder = new AccountSasBuilder
{
    Services = AccountSasServices.Blobs | AccountSasServices.Files,
    ResourceTypes = AccountSasResourceTypes.All,
    ExpiresOn = DateTimeOffset.UtcNow.AddDays(1),
    Protocol = SasProtocol.Https
};

accountSasBuilder.SetPermissions(AccountSasPermissions.Read | AccountSasPermissions.Write);
```

### Pattern 4: Blob Lifecycle Management

```bash
# Configure lifecycle policy
az storage account management-policy create \
  --account-name mystorageaccount \
  --resource-group myapp-rg \
  --policy @policy.json
```

**policy.json:**
```json
{
  "rules": [{
    "name": "moveToArchive",
    "enabled": true,
    "type": "Lifecycle",
    "definition": {
      "filters": {
        "blobTypes": ["blockBlob"],
        "prefixMatch": ["logs/"]
      },
      "actions": {
        "baseBlob": {
          "tierToCool": { "daysAfterModificationGreaterThan": 30 },
          "tierToArchive": { "daysAfterModificationGreaterThan": 90 },
          "delete": { "daysAfterModificationGreaterThan": 365 }
        }
      }
    }
  }]
}
```

### Pattern 5: Blob Versioning and Soft Delete

```bash
# Enable versioning
az storage account blob-service-properties update \
  --account-name mystorageaccount \
  --enable-versioning true

# Enable soft delete
az storage account blob-service-properties update \
  --account-name mystorageaccount \
  --enable-delete-retention true \
  --delete-retention-days 7
```

## Queue Storage

### Pattern 6: Queue Operations

```csharp
using Azure.Storage.Queues;

var queueClient = new QueueClient(connectionString, "orders");
await queueClient.CreateIfNotExistsAsync();

// Send message
await queueClient.SendMessageAsync("Order data", timeToLive: TimeSpan.FromHours(1));

// Receive messages
var messages = await queueClient.ReceiveMessagesAsync(maxMessages: 10);
foreach (var message in messages.Value)
{
    Console.WriteLine($"Message: {message.MessageText}");
    
    // Process and delete
    await queueClient.DeleteMessageAsync(message.MessageId, message.PopReceipt);
}

// Peek messages (without dequeuing)
var peekedMessages = await queueClient.PeekMessagesAsync(maxMessages: 10);

// Update message visibility
await queueClient.UpdateMessageAsync(
    message.MessageId,
    message.PopReceipt,
    visibilityTimeout: TimeSpan.FromMinutes(5));
```

## Table Storage

### Pattern 7: Table Operations

```csharp
using Azure.Data.Tables;

var tableClient = new TableClient(connectionString, "Customers");
await tableClient.CreateIfNotExistsAsync();

// Insert entity
var customer = new TableEntity("USA", "C123")
{
    { "Name", "John Doe" },
    { "Email", "john@example.com" },
    { "Created", DateTime.UtcNow }
};
await tableClient.AddEntityAsync(customer);

// Query entities
var queryResults = tableClient.QueryAsync<TableEntity>(
    filter: $"PartitionKey eq 'USA' and Timestamp gt datetime'2024-01-01'");

await foreach (var entity in queryResults)
{
    Console.WriteLine($"{entity.GetString("Name")} - {entity.GetString("Email")}");
}

// Update entity
customer["Email"] = "newemail@example.com";
await tableClient.UpdateEntityAsync(customer, ETag.All);

// Delete entity
await tableClient.DeleteEntityAsync("USA", "C123");
```

## File Storage

### Pattern 8: File Share Operations

```csharp
using Azure.Storage.Files.Shares;

var shareClient = new ShareClient(connectionString, "myshare");
await shareClient.CreateIfNotExistsAsync();

// Create directory
var directoryClient = shareClient.GetDirectoryClient("documents");
await directoryClient.CreateIfNotExistsAsync();

// Upload file
var fileClient = directoryClient.GetFileClient("report.pdf");
using var fileStream = File.OpenRead("local-report.pdf");
await fileClient.CreateAsync(fileStream.Length);
await fileClient.UploadAsync(fileStream);

// Download file
using var downloadStream = await fileClient.OpenReadAsync();
using var outputStream = File.Create("downloaded-report.pdf");
await downloadStream.CopyToAsync(outputStream);

// List files
await foreach (var item in directoryClient.GetFilesAndDirectoriesAsync())
{
    Console.WriteLine($"{item.Name} - IsDirectory: {item.IsDirectory}");
}
```

## Advanced Patterns

### Pattern 9: Dependency Injection

```csharp
// Program.cs
builder.Services.AddSingleton(x =>
{
    var configuration = x.GetRequiredService<IConfiguration>();
    return new BlobServiceClient(
        new Uri(configuration["Storage:BlobEndpoint"]),
        new DefaultAzureCredential());
});

builder.Services.AddSingleton(x =>
{
    var configuration = x.GetRequiredService<IConfiguration>();
    return new QueueServiceClient(
        new Uri(configuration["Storage:QueueEndpoint"]),
        new DefaultAzureCredential());
});

builder.Services.AddScoped<IDocumentStorage, BlobDocumentStorage>();
```

### Pattern 10: Change Feed

```csharp
using Azure.Storage.Blobs.ChangeFeed;

var changeFeedClient = blobServiceClient.GetChangeFeedClient();

// Read changes from a specific time
var startTime = DateTimeOffset.UtcNow.AddDays(-1);
await foreach (var page in changeFeedClient.GetChangesAsync(start: startTime).AsPages())
{
    foreach (var changeFeedEvent in page.Values)
    {
        Console.WriteLine($"Event: {changeFeedEvent.EventType} - Blob: {changeFeedEvent.Subject}");
    }
}
```

## Best Practices

1. **Use managed identity** instead of connection strings
2. **Implement retry policies** for transient failures
3. **Use appropriate access tiers** (Hot/Cool/Archive)
4. **Enable soft delete** for accidental deletion protection
5. **Configure lifecycle policies** for cost optimization
6. **Use blob indexing** for searchability
7. **Implement concurrent access** with optimistic concurrency
8. **Monitor storage metrics** and set up alerts
9. **Use CDN** for frequently accessed content
10. **Implement proper security** with private endpoints

## Security Configuration

```bash
# Disable public access
az storage account update \
  --name mystorageaccount \
  --resource-group myapp-rg \
  --allow-blob-public-access false

# Enable encryption with customer-managed keys
az storage account update \
  --name mystorageaccount \
  --resource-group myapp-rg \
  --encryption-key-source Microsoft.Keyvault \
  --encryption-key-vault "https://myvault.vault.azure.net" \
  --encryption-key-name "mykey"

# Configure private endpoint
az network private-endpoint create \
  --name storage-private-endpoint \
  --resource-group myapp-rg \
  --vnet-name myVNet \
  --subnet private-subnet \
  --private-connection-resource-id $(az storage account show --name mystorageaccount --resource-group myapp-rg --query id -o tsv) \
  --group-id blob \
  --connection-name storage-blob-connection
```

## Monitoring

```bash
# Enable diagnostic logs
az monitor diagnostic-settings create \
  --name storage-diagnostics \
  --resource /subscriptions/.../resourceGroups/myapp-rg/providers/Microsoft.Storage/storageAccounts/mystorageaccount \
  --logs '[{"category": "StorageRead", "enabled": true}, {"category": "StorageWrite", "enabled": true}]' \
  --metrics '[{"category": "Transaction", "enabled": true}]' \
  --workspace /subscriptions/.../resourceGroups/myapp-rg/providers/Microsoft.OperationalInsights/workspaces/myworkspace
```

## Resources

- **Azure Storage Documentation**: https://learn.microsoft.com/azure/storage/
- **.NET SDK**: https://learn.microsoft.com/dotnet/api/overview/azure/storage
- **Best Practices**: https://learn.microsoft.com/azure/storage/blobs/storage-performance-checklist

## Best Practices Summary

1. **Use managed identity** for secure access
2. **Configure lifecycle policies** for cost optimization
3. **Enable soft delete** and versioning for data protection
4. **Use appropriate access tiers** based on usage patterns
5. **Implement retry logic** for resilience
6. **Monitor storage metrics** and set alerts
7. **Use private endpoints** for security
8. **Enable encryption** at rest and in transit
9. **Optimize blob naming** for performance
10. **Use CDN** for static content delivery
