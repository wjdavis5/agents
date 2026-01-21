---
name: azure-postgres
description: Master Azure Database for PostgreSQL operations including Flexible Server configuration, high availability, backup strategies, and connection pooling. Use for PostgreSQL database management in Azure.
---

# Azure Database for PostgreSQL

Comprehensive guidance for Azure Database for PostgreSQL Flexible Server configuration, high availability, performance optimization, and .NET integration.

## When to Use This Skill

- Deploying PostgreSQL databases in Azure
- Configuring Flexible Server options
- Implementing high availability and disaster recovery
- Optimizing connection pooling and performance
- Managing database migrations
- Integrating with .NET applications using Npgsql and EF Core

## Quick Start

```bash
# Create PostgreSQL Flexible Server
az postgres flexible-server create \
  --name mypostgres \
  --resource-group myapp-rg \
  --location eastus \
  --admin-user myadmin \
  --admin-password 'P@ssw0rd123!' \
  --sku-name Standard_D2ds_v4 \
  --tier GeneralPurpose \
  --version 14 \
  --storage-size 128 \
  --high-availability Enabled

# Create database
az postgres flexible-server db create \
  --resource-group myapp-rg \
  --server-name mypostgres \
  --database-name mydb

# Configure firewall
az postgres flexible-server firewall-rule create \
  --resource-group myapp-rg \
  --name mypostgres \
  --rule-name AllowAllAzureIPs \
  --start-ip-address 0.0.0.0 \
  --end-ip-address 0.0.0.0
```

## .NET Integration with Npgsql and EF Core

### Pattern 1: Setup with Entity Framework Core

```bash
dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL
```

```csharp
// Program.cs
builder.Services.AddDbContext<ApplicationDbContext>(options =>
    options.UseNpgsql(
        builder.Configuration.GetConnectionString("PostgreSQL"),
        npgsqlOptions =>
        {
            npgsqlOptions.EnableRetryOnFailure(
                maxRetryCount: 5,
                maxRetryDelay: TimeSpan.FromSeconds(30),
                errorCodesToAdd: null);
            npgsqlOptions.CommandTimeout(60);
            npgsqlOptions.UseQuerySplittingBehavior(QuerySplittingBehavior.SplitQuery);
        }));

// Connection string
"Host=mypostgres.postgres.database.azure.com;Database=mydb;Username=myadmin;Password=***;SSL Mode=Require;"
```

### Pattern 2: Connection Pooling

```csharp
// Connection string with pooling
var connectionString = "Host=mypostgres.postgres.database.azure.com;Database=mydb;Username=myadmin;Password=***;SSL Mode=Require;Minimum Pool Size=10;Maximum Pool Size=100;Connection Lifetime=300;";

// Or configure in appsettings.json
{
  "ConnectionStrings": {
    "PostgreSQL": "Host=mypostgres.postgres.database.azure.com;Database=mydb;Username=myadmin;Password=***;SSL Mode=Require;Pooling=true;Minimum Pool Size=5;Maximum Pool Size=50;"
  }
}
```

### Pattern 3: Migrations

```bash
# Install EF tools
dotnet tool install --global dotnet-ef

# Add migration
dotnet ef migrations add InitialCreate --context ApplicationDbContext

# Update database
dotnet ef database update

# Generate SQL script
dotnet ef migrations script --output migration.sql
```

### Pattern 4: PostgreSQL-Specific Features

```csharp
// JSON columns
public class Order
{
    public int Id { get; set; }
    public JsonDocument Metadata { get; set; } // System.Text.Json
}

modelBuilder.Entity<Order>()
    .Property(o => o.Metadata)
    .HasColumnType("jsonb");

// Array types
public class Product
{
    public int Id { get; set; }
    public string[] Tags { get; set; }
}

// Full-text search
var results = await _context.Products
    .Where(p => EF.Functions.ToTsVector("english", p.Description)
        .Matches(EF.Functions.WebSearchToTsQuery("english", searchTerm)))
    .ToListAsync();

// Range types
var orders = await _context.Orders
    .Where(o => NpgsqlRange.Contains(
        new NpgsqlRange<DateTime>(startDate, endDate),
        o.OrderDate))
    .ToListAsync();
```

### Pattern 5: High Availability Configuration

```bash
# Enable zone-redundant HA
az postgres flexible-server update \
  --resource-group myapp-rg \
  --name mypostgres \
  --high-availability ZoneRedundant

# Configure standby zone
az postgres flexible-server update \
  --resource-group myapp-rg \
  --name mypostgres \
  --standby-zone 2

# Force failover (for testing)
az postgres flexible-server restart \
  --resource-group myapp-rg \
  --name mypostgres \
  --failover Forced
```

### Pattern 6: Backup and Restore

```bash
# Configure backup retention (7-35 days)
az postgres flexible-server update \
  --resource-group myapp-rg \
  --name mypostgres \
  --backup-retention 14

# Point-in-time restore
az postgres flexible-server restore \
  --resource-group myapp-rg \
  --name mypostgres-restored \
  --source-server mypostgres \
  --restore-time "2024-01-15T10:30:00Z"

# Geo-restore
az postgres flexible-server geo-restore \
  --resource-group myapp-rg-backup \
  --name mypostgres-geo-restored \
  --source-server /subscriptions/.../resourceGroups/myapp-rg/providers/Microsoft.DBforPostgreSQL/flexibleServers/mypostgres \
  --location westus
```

### Pattern 7: Performance Tuning

```bash
# Update server parameters
az postgres flexible-server parameter set \
  --resource-group myapp-rg \
  --server-name mypostgres \
  --name max_connections \
  --value 200

az postgres flexible-server parameter set \
  --resource-group myapp-rg \
  --server-name mypostgres \
  --name shared_buffers \
  --value 524288  # 512MB in 8KB pages

az postgres flexible-server parameter set \
  --resource-group myapp-rg \
  --server-name mypostgres \
  --name work_mem \
  --value 8192  # 8MB in KB
```

**Useful PostgreSQL parameters:**
- `max_connections`: Maximum concurrent connections
- `shared_buffers`: Memory for caching data (25% of RAM)
- `effective_cache_size`: Estimate of OS cache (75% of RAM)
- `work_mem`: Memory per query operation
- `maintenance_work_mem`: Memory for maintenance operations

### Pattern 8: Monitoring and Diagnostics

```bash
# Enable query store
az postgres flexible-server parameter set \
  --resource-group myapp-rg \
  --server-name mypostgres \
  --name pg_qs.query_capture_mode \
  --value ALL

# View slow queries
az postgres flexible-server parameter set \
  --resource-group myapp-rg \
  --server-name mypostgres \
  --name log_min_duration_statement \
  --value 1000  # Log queries slower than 1 second

# Enable diagnostic logging
az monitor diagnostic-settings create \
  --name postgres-diagnostics \
  --resource /subscriptions/.../resourceGroups/myapp-rg/providers/Microsoft.DBforPostgreSQL/flexibleServers/mypostgres \
  --logs '[{"category": "PostgreSQLLogs", "enabled": true}]' \
  --metrics '[{"category": "AllMetrics", "enabled": true}]' \
  --workspace /subscriptions/.../resourceGroups/myapp-rg/providers/Microsoft.OperationalInsights/workspaces/myworkspace
```

### Pattern 9: Security Configuration

```bash
# Enable SSL enforcement
az postgres flexible-server update \
  --resource-group myapp-rg \
  --name mypostgres \
  --ssl-enforcement Enabled

# Configure private endpoint
az network private-endpoint create \
  --name postgres-private-endpoint \
  --resource-group myapp-rg \
  --vnet-name myVNet \
  --subnet private-subnet \
  --private-connection-resource-id $(az postgres flexible-server show --name mypostgres --resource-group myapp-rg --query id -o tsv) \
  --group-id postgresqlServer \
  --connection-name postgres-connection

# Enable Azure AD authentication
az postgres flexible-server ad-admin create \
  --resource-group myapp-rg \
  --server-name mypostgres \
  --display-name "DB Admin" \
  --object-id <aad-object-id>
```

### Pattern 10: Read Replicas

```bash
# Create read replica
az postgres flexible-server replica create \
  --replica-name mypostgres-replica \
  --resource-group myapp-rg \
  --source-server mypostgres \
  --location westus

# Configure read-only connection in .NET
var readOnlyConnection = "Host=mypostgres-replica.postgres.database.azure.com;...";
builder.Services.AddDbContext<ReadOnlyDbContext>(options =>
    options.UseNpgsql(readOnlyConnection));
```

## Advanced .NET Patterns

### Dapper for High Performance

```csharp
using Dapper;
using Npgsql;

public class OrderRepository
{
    private readonly string _connectionString;

    public async Task<IEnumerable<Order>> GetOrdersAsync(int customerId)
    {
        using var connection = new NpgsqlConnection(_connectionString);
        return await connection.QueryAsync<Order>(
            "SELECT * FROM orders WHERE customer_id = @customerId",
            new { customerId });
    }

    public async Task<int> BulkInsertAsync(IEnumerable<Order> orders)
    {
        using var connection = new NpgsqlConnection(_connectionString);
        return await connection.ExecuteAsync(
            @"INSERT INTO orders (customer_id, total, status) 
              VALUES (@CustomerId, @Total, @Status)",
            orders);
    }
}
```

### COPY for Bulk Operations

```csharp
using Npgsql;

public async Task BulkCopyAsync(IEnumerable<Order> orders)
{
    await using var connection = new NpgsqlConnection(_connectionString);
    await connection.OpenAsync();

    await using var writer = await connection.BeginBinaryImportAsync(
        "COPY orders (customer_id, total, status, order_date) FROM STDIN (FORMAT BINARY)");

    foreach (var order in orders)
    {
        await writer.StartRowAsync();
        await writer.WriteAsync(order.CustomerId);
        await writer.WriteAsync(order.Total);
        await writer.WriteAsync(order.Status);
        await writer.WriteAsync(order.OrderDate);
    }

    await writer.CompleteAsync();
}
```

## Best Practices

1. **Use connection pooling** with appropriate min/max settings
2. **Enable high availability** for production workloads
3. **Configure appropriate server parameters** for workload
4. **Use read replicas** for read-heavy workloads
5. **Implement proper indexing** based on query patterns
6. **Monitor slow queries** and optimize
7. **Use JSONB** for semi-structured data
8. **Enable SSL** for encrypted connections
9. **Configure automated backups** with geo-redundancy
10. **Use Azure AD authentication** when possible

## Performance Tips

```sql
-- Create indexes
CREATE INDEX CONCURRENTLY idx_orders_customer ON orders(customer_id);
CREATE INDEX idx_orders_date ON orders(order_date DESC);

-- Analyze query performance
EXPLAIN ANALYZE SELECT * FROM orders WHERE customer_id = 123;

-- Update table statistics
ANALYZE orders;

-- Vacuum to reclaim space
VACUUM ANALYZE orders;
```

## Resources

- **Azure PostgreSQL Documentation**: https://learn.microsoft.com/azure/postgresql/
- **Npgsql**: https://www.npgsql.org/
- **EF Core PostgreSQL**: https://www.npgsql.org/efcore/

## Best Practices Summary

1. **Configure connection pooling** for optimal performance
2. **Enable zone-redundant HA** for production
3. **Use read replicas** for read-heavy workloads
4. **Tune server parameters** based on workload
5. **Monitor slow queries** and create indexes
6. **Use JSONB** for flexible schema needs
7. **Enable automated backups** with geo-redundancy
8. **Implement SSL/TLS** for security
9. **Use Azure AD** authentication when possible
10. **Monitor and optimize** resource utilization
