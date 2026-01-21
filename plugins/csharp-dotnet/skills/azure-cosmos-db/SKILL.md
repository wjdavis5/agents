---
name: azure-cosmos-db
description: Master Azure Cosmos DB design including partition key strategies, consistency levels, throughput management, and .NET SDK integration. Use for globally distributed NoSQL database operations.
---

# Azure Cosmos DB

Comprehensive guidance for designing and operating Azure Cosmos DB with partition strategies, consistency levels, and optimal .NET SDK usage.

## When to Use This Skill

- Designing globally distributed databases
- Implementing partition key strategies
- Optimizing throughput and costs
- Choosing consistency levels
- Integrating Cosmos DB with .NET applications
- Implementing change feed processing
- Managing multi-region deployments

## Core Concepts

### 1. Partition Keys
Choose based on:
- Even distribution of data
- Query patterns
- Transaction requirements

### 2. Consistency Levels
- Strong: Linearizable reads
- Bounded Staleness: Configurable lag
- Session: Consistent within session (default)
- Consistent Prefix: Reads never see out-of-order writes
- Eventual: Lowest latency, highest availability

### 3. Request Units (RUs)
Normalized cost of database operations

## Quick Start

```bash
# Create Cosmos DB account
az cosmosdb create \
  --name mycosmosdb \
  --resource-group myapp-rg \
  --locations regionName=eastus failoverPriority=0

# Create database
az cosmosdb sql database create \
  --account-name mycosmosdb \
  --resource-group myapp-rg \
  --name mydb

# Create container
az cosmosdb sql container create \
  --account-name mycosmosdb \
  --resource-group myapp-rg \
  --database-name mydb \
  --name orders \
  --partition-key-path "/customerId" \
  --throughput 400
```

## .NET SDK Integration

### Pattern 1: Basic CRUD Operations

```csharp
using Microsoft.Azure.Cosmos;

var client = new CosmosClient(endpoint, key);
var database = client.GetDatabase("mydb");
var container = database.GetContainer("orders");

// Create
var order = new Order { Id = Guid.NewGuid().ToString(), CustomerId = "C123" };
var response = await container.CreateItemAsync(order, new PartitionKey(order.CustomerId));

// Read
var readResponse = await container.ReadItemAsync<Order>(order.Id, new PartitionKey(order.CustomerId));

// Update
order.Status = "Shipped";
await container.ReplaceItemAsync(order, order.Id, new PartitionKey(order.CustomerId));

// Delete
await container.DeleteItemAsync<Order>(order.Id, new PartitionKey(order.CustomerId));
```

### Pattern 2: Querying with LINQ

```csharp
var query = container.GetItemLinqQueryable<Order>()
    .Where(o => o.CustomerId == "C123" && o.Status == "Pending")
    .OrderByDescending(o => o.CreatedDate);

await foreach (var order in query.ToFeedIterator())
{
    Console.WriteLine($"Order: {order.Id}");
}
```

### Pattern 3: SQL Query

```csharp
var query = new QueryDefinition(
    "SELECT * FROM orders o WHERE o.customerId = @customerId AND o.total > @minTotal")
    .WithParameter("@customerId", "C123")
    .WithParameter("@minTotal", 100);

var iterator = container.GetItemQueryIterator<Order>(query);
while (iterator.HasMoreResults)
{
    var response = await iterator.ReadNextAsync();
    foreach (var order in response)
    {
        Console.WriteLine($"Order: {order.Id}, Total: {order.Total}");
    }
}
```

### Pattern 4: Batch Operations (Transactional)

```csharp
var batch = container.CreateTransactionalBatch(new PartitionKey("C123"));
batch.CreateItem(new Order { Id = "1", CustomerId = "C123" });
batch.CreateItem(new OrderItem { Id = "2", CustomerId = "C123" });
batch.DeleteItem("3");

var batchResponse = await batch.ExecuteAsync();
if (batchResponse.IsSuccessStatusCode)
{
    Console.WriteLine("Batch succeeded");
}
```

### Pattern 5: Change Feed Processor

```csharp
var leaseContainer = database.GetContainer("leases");

var changeFeedProcessor = container.GetChangeFeedProcessorBuilder<Order>("orderProcessor", HandleChangesAsync)
    .WithInstanceName("worker1")
    .WithLeaseContainer(leaseContainer)
    .WithStartTime(DateTime.UtcNow.AddHours(-1))
    .Build();

await changeFeedProcessor.StartAsync();

static async Task HandleChangesAsync(
    ChangeFeedProcessorContext context,
    IReadOnlyCollection<Order> changes,
    CancellationToken cancellationToken)
{
    foreach (var order in changes)
    {
        await ProcessOrderChangeAsync(order);
    }
}
```

### Pattern 6: Optimistic Concurrency

```csharp
// Read with ETag
var response = await container.ReadItemAsync<Order>(orderId, new PartitionKey(customerId));
var order = response.Resource;
var etag = response.ETag;

// Update with If-Match
order.Status = "Processing";
var requestOptions = new ItemRequestOptions { IfMatchEtag = etag };

try
{
    await container.ReplaceItemAsync(order, order.Id, new PartitionKey(order.CustomerId), requestOptions);
}
catch (CosmosException ex) when (ex.StatusCode == HttpStatusCode.PreconditionFailed)
{
    // Handle conflict - item was modified
}
```

### Pattern 7: Bulk Operations

```csharp
var clientOptions = new CosmosClientOptions
{
    AllowBulkExecution = true,
    MaxRetryAttemptsOnRateLimitedRequests = 10
};
var client = new CosmosClient(endpoint, key, clientOptions);

var tasks = new List<Task>();
foreach (var order in orders)
{
    tasks.Add(container.CreateItemAsync(order, new PartitionKey(order.CustomerId)));
}
await Task.WhenAll(tasks);
```

### Pattern 8: Managed Identity

```csharp
using Azure.Identity;

var client = new CosmosClient(
    "https://mycosmosdb.documents.azure.com:443/",
    new DefaultAzureCredential());
```

### Pattern 9: Dependency Injection

```csharp
// Program.cs
builder.Services.AddSingleton<CosmosClient>(sp =>
{
    var configuration = sp.GetRequiredService<IConfiguration>();
    var endpoint = configuration["CosmosDb:Endpoint"];
    var key = configuration["CosmosDb:Key"];
    
    return new CosmosClient(endpoint, key, new CosmosClientOptions
    {
        SerializerOptions = new CosmosSerializationOptions
        {
            PropertyNamingPolicy = CosmosPropertyNamingPolicy.CamelCase
        },
        ConnectionMode = ConnectionMode.Direct,
        ConsistencyLevel = ConsistencyLevel.Session
    });
});

builder.Services.AddScoped<IOrderRepository, CosmosOrderRepository>();
```

### Pattern 10: Stored Procedures

```csharp
// Create stored procedure
var sprocBody = @"
function createOrder(order) {
    var collection = getContext().getCollection();
    collection.createDocument(
        collection.getSelfLink(),
        order,
        function(err, doc) {
            if (err) throw err;
            getContext().getResponse().setBody(doc.id);
        });
}";

await container.Scripts.CreateStoredProcedureAsync(
    new StoredProcedureProperties
    {
        Id = "createOrder",
        Body = sprocBody
    });

// Execute stored procedure
var result = await container.Scripts.ExecuteStoredProcedureAsync<string>(
    "createOrder",
    new PartitionKey("C123"),
    new[] { order });
```

## Partition Key Strategies

### Good Partition Keys
- High cardinality (many unique values)
- Even distribution of data
- Supports common query patterns

### Examples
```csharp
// E-commerce: customerId, productId
// IoT: deviceId, sensorId  
// Multi-tenant: tenantId
// Social: userId
// Time-series: date (with rotation)
```

### Hierarchical Partition Keys (.NET SDK v3.29+)

```csharp
await container.CreateItemAsync(
    item,
    new PartitionKeyBuilder()
        .Add(tenantId)
        .Add(userId)
        .Build());
```

## Performance Optimization

### 1. Index Policies

```bash
az cosmosdb sql container update \
  --account-name mycosmosdb \
  --resource-group myapp-rg \
  --database-name mydb \
  --name orders \
  --idx '{
    "indexingMode": "consistent",
    "includedPaths": [{"path": "/*"}],
    "excludedPaths": [{"path": "/largeField/?"}]
  }'
```

### 2. Configure Throughput

```csharp
// Database-level throughput (shared)
await database.ReplaceThroughputAsync(ThroughputProperties.CreateAutoscaleThroughput(4000));

// Container-level throughput
await container.ReplaceThroughputAsync(ThroughputProperties.CreateManualThroughput(400));
```

### 3. Query Optimization

```csharp
var query = new QueryDefinition("SELECT * FROM c WHERE c.status = @status")
    .WithParameter("@status", "Active");

var options = new QueryRequestOptions
{
    MaxItemCount = 100,
    PartitionKey = new PartitionKey("C123") // Cross-partition queries are expensive
};

var iterator = container.GetItemQueryIterator<Order>(query, requestOptions: options);
```

## Best Practices

1. **Choose partition keys carefully** - impacts performance and cost
2. **Use Session consistency** for most scenarios
3. **Index only what you query** to reduce RU costs
4. **Avoid cross-partition queries** when possible
5. **Use bulk operations** for large imports
6. **Monitor RU consumption** and adjust throughput
7. **Use change feed** for real-time processing
8. **Implement retry logic** for rate limiting (429 errors)
9. **Use managed identity** for authentication
10. **Design for horizontal scale** from the start

## Monitoring

```bash
# View metrics
az monitor metrics list \
  --resource /subscriptions/.../providers/Microsoft.DocumentDB/databaseAccounts/mycosmosdb \
  --metric TotalRequestUnits,ProvisionedThroughput

# Enable diagnostic logs
az monitor diagnostic-settings create \
  --name cosmosdb-logs \
  --resource /subscriptions/.../providers/Microsoft.DocumentDB/databaseAccounts/mycosmosdb \
  --logs '[{"category": "DataPlaneRequests", "enabled": true}]' \
  --workspace /subscriptions/.../resourceGroups/myapp-rg/providers/Microsoft.OperationalInsights/workspaces/myworkspace
```

## Resources

- **Cosmos DB Documentation**: https://learn.microsoft.com/azure/cosmos-db/
- **.NET SDK**: https://learn.microsoft.com/azure/cosmos-db/sql/sql-api-sdk-dotnet-standard
- **Partitioning**: https://learn.microsoft.com/azure/cosmos-db/partitioning-overview
- **Performance Tips**: https://learn.microsoft.com/azure/cosmos-db/performance-tips-dotnet-sdk-v3

## Best Practices Summary

1. **Design partition keys** for even distribution and query patterns
2. **Use Session consistency** as default
3. **Optimize indexing** to reduce costs
4. **Avoid cross-partition queries** for performance
5. **Monitor RU consumption** and use autoscale
6. **Use change feed** for event-driven architectures
7. **Implement bulk operations** for high throughput
8. **Use managed identity** for secure access
9. **Handle rate limiting** with retry policies
10. **Design for global distribution** from the start
