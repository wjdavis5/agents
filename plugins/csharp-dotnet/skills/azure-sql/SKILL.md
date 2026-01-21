---
name: azure-sql
description: Master Azure SQL Database deployment, migrations, performance tuning, indexing, and security configuration. Use for relational database operations in Azure.
---

# Azure SQL Database

Comprehensive guidance for Azure SQL Database administration, deployment, performance tuning, and .NET integration with Entity Framework Core.

## When to Use This Skill

- Deploying Azure SQL databases
- Migrating on-premises databases to Azure
- Performance tuning and query optimization
- Implementing security best practices
- Managing database schemas and migrations
- Configuring high availability and disaster recovery
- Integrating with .NET applications

## Quick Start

```bash
# Create SQL Server
az sql server create \
  --name mysqlserver \
  --resource-group myapp-rg \
  --location eastus \
  --admin-user sqladmin \
  --admin-password 'P@ssw0rd123!'

# Create database
az sql db create \
  --name mydb \
  --resource-group myapp-rg \
  --server mysqlserver \
  --service-objective S0

# Configure firewall
az sql server firewall-rule create \
  --resource-group myapp-rg \
  --server mysqlserver \
  --name AllowAzureServices \
  --start-ip-address 0.0.0.0 \
  --end-ip-address 0.0.0.0
```

## Entity Framework Core Integration

### Pattern 1: Database Setup

```csharp
// Program.cs
builder.Services.AddDbContext<ApplicationDbContext>(options =>
    options.UseSqlServer(
        builder.Configuration.GetConnectionString("DefaultConnection"),
        sqlOptions =>
        {
            sqlOptions.EnableRetryOnFailure(
                maxRetryCount: 5,
                maxRetryDelay: TimeSpan.FromSeconds(30),
                errorNumbersToAdd: null);
            sqlOptions.CommandTimeout(60);
        }));

// ApplicationDbContext.cs
public class ApplicationDbContext : DbContext
{
    public ApplicationDbContext(DbContextOptions<ApplicationDbContext> options)
        : base(options) { }

    public DbSet<Order> Orders => Set<Order>();
    public DbSet<Customer> Customers => Set<Customer>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<Order>(entity =>
        {
            entity.HasKey(e => e.Id);
            entity.HasIndex(e => e.CustomerId);
            entity.HasIndex(e => e.OrderDate);
            entity.Property(e => e.Total).HasPrecision(18, 2);
        });
    }
}
```

### Pattern 2: Migrations

```bash
# Add migration
dotnet ef migrations add InitialCreate

# Update database
dotnet ef database update

# Generate SQL script
dotnet ef migrations script --output migration.sql

# Apply in production
dotnet ef database update --connection "Server=..."
```

### Pattern 3: Performance Optimization

```csharp
// Use AsNoTracking for read-only queries
var orders = await _context.Orders
    .AsNoTracking()
    .Where(o => o.Status == "Pending")
    .ToListAsync();

// Eager loading to avoid N+1
var ordersWithCustomers = await _context.Orders
    .Include(o => o.Customer)
    .Include(o => o.OrderItems)
    .ToListAsync();

// Projection for specific fields
var orderSummaries = await _context.Orders
    .Select(o => new { o.Id, o.Total, CustomerName = o.Customer.Name })
    .ToListAsync();

// Batch operations
await _context.Orders.Where(o => o.Status == "Old").ExecuteDeleteAsync();
await _context.Orders.Where(o => o.Status == "Pending")
    .ExecuteUpdateAsync(setters => setters.SetProperty(o => o.Status, "Processing"));
```

### Pattern 4: Raw SQL

```csharp
// Execute raw SQL query
var orders = await _context.Orders
    .FromSqlRaw("SELECT * FROM Orders WHERE CustomerId = {0}", customerId)
    .ToListAsync();

// Execute stored procedure
var result = await _context.Database
    .ExecuteSqlRawAsync("EXEC ProcessOrders @Status = {0}", "Pending");

// Use interpolated strings (parameterized automatically)
var status = "Pending";
var orders = await _context.Orders
    .FromSql($"SELECT * FROM Orders WHERE Status = {status}")
    .ToListAsync();
```

## Database Configuration

### Pattern 5: Connection Strings

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=tcp:mysqlserver.database.windows.net,1433;Database=mydb;User ID=sqladmin;Password=***;Encrypt=True;TrustServerCertificate=False;Connection Timeout=30;"
  }
}
```

### Pattern 6: Managed Identity

```bash
# Enable managed identity on Azure resource
az webapp identity assign --name myapp --resource-group myapp-rg

# Grant SQL access
az sql server ad-admin create \
  --resource-group myapp-rg \
  --server-name mysqlserver \
  --display-name myapp \
  --object-id <managed-identity-object-id>
```

```csharp
// Connection string with managed identity
var connectionString = "Server=tcp:mysqlserver.database.windows.net;Database=mydb;Authentication=Active Directory Managed Identity;";

builder.Services.AddDbContext<ApplicationDbContext>(options =>
    options.UseSqlServer(connectionString));
```

### Pattern 7: Performance Tuning

```sql
-- Create indexes
CREATE NONCLUSTERED INDEX IX_Orders_CustomerId 
ON Orders(CustomerId) 
INCLUDE (OrderDate, Total);

CREATE NONCLUSTERED INDEX IX_Orders_Status_Date 
ON Orders(Status, OrderDate);

-- Update statistics
UPDATE STATISTICS Orders WITH FULLSCAN;

-- Query performance insights
SELECT TOP 10
    qs.execution_count,
    qs.total_elapsed_time / qs.execution_count AS avg_elapsed_time,
    SUBSTRING(qt.text, (qs.statement_start_offset/2)+1,
        ((CASE qs.statement_end_offset
            WHEN -1 THEN DATALENGTH(qt.text)
            ELSE qs.statement_end_offset
        END - qs.statement_start_offset)/2) + 1) AS query_text
FROM sys.dm_exec_query_stats qs
CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) qt
ORDER BY qs.total_elapsed_time / qs.execution_count DESC;
```

### Pattern 8: High Availability

```bash
# Enable zone redundancy
az sql db update \
  --resource-group myapp-rg \
  --server mysqlserver \
  --name mydb \
  --zone-redundant true

# Configure geo-replication
az sql db replica create \
  --name mydb \
  --resource-group myapp-rg \
  --server mysqlserver \
  --partner-server mysqlserver-secondary \
  --partner-resource-group myapp-rg-secondary

# Initiate failover
az sql db replica set-primary \
  --name mydb \
  --resource-group myapp-rg-secondary \
  --server mysqlserver-secondary
```

### Pattern 9: Backup and Restore

```bash
# Point-in-time restore
az sql db restore \
  --dest-name mydb-restored \
  --resource-group myapp-rg \
  --server mysqlserver \
  --source-database mydb \
  --time "2024-01-15T10:30:00Z"

# Long-term retention
az sql db ltr-policy set \
  --resource-group myapp-rg \
  --server mysqlserver \
  --database mydb \
  --weekly-retention P4W \
  --monthly-retention P12M \
  --yearly-retention P5Y \
  --week-of-year 1
```

### Pattern 10: Security Configuration

```bash
# Enable Advanced Data Security
az sql server tde-key set \
  --resource-group myapp-rg \
  --server mysqlserver \
  --server-key-type AzureKeyVault \
  --kid "https://myvault.vault.azure.net/keys/mykey"

# Enable auditing
az sql server audit-policy update \
  --resource-group myapp-rg \
  --name mysqlserver \
  --state Enabled \
  --blob-storage-target-state Enabled \
  --storage-account mystorage \
  --retention-days 90

# Configure firewall
az sql server firewall-rule create \
  --resource-group myapp-rg \
  --server mysqlserver \
  --name AllowClientIP \
  --start-ip-address 1.2.3.4 \
  --end-ip-address 1.2.3.4
```

## Best Practices

1. **Use connection pooling** (enabled by default in EF Core)
2. **Implement retry logic** for transient failures
3. **Use parameterized queries** to prevent SQL injection
4. **Create appropriate indexes** based on query patterns
5. **Use AsNoTracking** for read-only queries
6. **Monitor DTU/vCore usage** and scale appropriately
7. **Enable automatic tuning** for performance
8. **Use managed identity** instead of SQL authentication
9. **Implement proper backup strategy**
10. **Monitor with Query Performance Insight**

## Monitoring

```bash
# View metrics
az monitor metrics list \
  --resource /subscriptions/.../resourceGroups/myapp-rg/providers/Microsoft.Sql/servers/mysqlserver/databases/mydb \
  --metric cpu_percent,dtu_consumption_percent,storage_percent

# Enable diagnostic logs
az monitor diagnostic-settings create \
  --name sql-diagnostics \
  --resource /subscriptions/.../resourceGroups/myapp-rg/providers/Microsoft.Sql/servers/mysqlserver/databases/mydb \
  --logs '[{"category": "QueryStoreRuntimeStatistics", "enabled": true}]' \
  --workspace /subscriptions/.../resourceGroups/myapp-rg/providers/Microsoft.OperationalInsights/workspaces/myworkspace
```

## Resources

- **Azure SQL Documentation**: https://learn.microsoft.com/azure/azure-sql/
- **EF Core**: https://learn.microsoft.com/ef/core/
- **Performance Best Practices**: https://learn.microsoft.com/azure/azure-sql/database/performance-guidance

## Best Practices Summary

1. **Use managed identity** for authentication
2. **Implement retry logic** for resilience
3. **Create proper indexes** for query performance
4. **Use AsNoTracking** for read queries
5. **Monitor performance** with built-in tools
6. **Enable automatic tuning** and recommendations
7. **Configure geo-replication** for DR
8. **Use connection pooling** effectively
9. **Implement proper backup** strategy
10. **Secure with firewall** and encryption
