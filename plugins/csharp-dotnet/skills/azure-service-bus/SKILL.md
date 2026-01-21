---
name: azure-service-bus
description: Master Azure Service Bus messaging patterns including queues, topics/subscriptions, message handling, dead-lettering, and managed identity integration. Use for reliable asynchronous messaging.
---

# Azure Service Bus

Comprehensive guidance for implementing Azure Service Bus messaging patterns with queues, topics, and reliable message processing in .NET applications.

## When to Use This Skill

- Implementing asynchronous messaging between services
- Building event-driven architectures
- Decoupling microservices communication
- Processing messages with guaranteed delivery
- Implementing pub/sub patterns with topics
- Handling message retries and dead-lettering
- Building reliable distributed systems

## Core Concepts

### 1. Queues vs Topics

**Queues**: Point-to-point messaging (single consumer)
**Topics/Subscriptions**: Pub/sub messaging (multiple consumers)

### 2. Message Sessions

Enable ordered processing and state management

### 3. Dead-Letter Queue

Store messages that can't be processed

## Quick Start

```bash
# Create Service Bus namespace
az servicebus namespace create \
  --name myservicebus \
  --resource-group myapp-rg \
  --location eastus \
  --sku Standard

# Create queue
az servicebus queue create \
  --name orders \
  --namespace-name myservicebus \
  --resource-group myapp-rg \
  --max-delivery-count 5 \
  --lock-duration PT5M

# Create topic
az servicebus topic create \
  --name events \
  --namespace-name myservicebus \
  --resource-group myapp-rg

# Create subscription
az servicebus topic subscription create \
  --name email-processor \
  --topic-name events \
  --namespace-name myservicebus \
  --resource-group myapp-rg
```

## .NET Integration

### Pattern 1: Send Messages to Queue

```csharp
using Azure.Messaging.ServiceBus;

var client = new ServiceBusClient(connectionString);
var sender = client.CreateSender("orders");

try
{
    var message = new ServiceBusMessage(JsonSerializer.Serialize(order))
    {
        MessageId = Guid.NewGuid().ToString(),
        ContentType = "application/json",
        CorrelationId = correlationId
    };

    await sender.SendMessageAsync(message);
}
finally
{
    await sender.DisposeAsync();
    await client.DisposeAsync();
}
```

### Pattern 2: Receive Messages from Queue

```csharp
var client = new ServiceBusClient(connectionString);
var processor = client.CreateProcessor("orders", new ServiceBusProcessorOptions
{
    MaxConcurrentCalls = 10,
    AutoCompleteMessages = false,
    MaxAutoLockRenewalDuration = TimeSpan.FromMinutes(5)
});

processor.ProcessMessageAsync += async args =>
{
    try
    {
        var order = JsonSerializer.Deserialize<Order>(args.Message.Body);
        await ProcessOrderAsync(order);
        
        // Complete the message
        await args.CompleteMessageAsync(args.Message);
    }
    catch (Exception ex)
    {
        // Dead-letter the message
        await args.DeadLetterMessageAsync(args.Message, 
            "ProcessingError", 
            ex.Message);
    }
};

processor.ProcessErrorAsync += args =>
{
    _logger.LogError(args.Exception, "Error processing message");
    return Task.CompletedTask;
};

await processor.StartProcessingAsync();
```

### Pattern 3: Topic Publishing and Subscription

```csharp
// Publisher
var sender = client.CreateSender("events");
var message = new ServiceBusMessage(JsonSerializer.Serialize(@event))
{
    Subject = "OrderCreated",
    ApplicationProperties = { ["EventType"] = "OrderCreated" }
};
await sender.SendMessageAsync(message);

// Subscriber
var processor = client.CreateProcessor("events", "email-processor");
processor.ProcessMessageAsync += async args =>
{
    var eventType = args.Message.ApplicationProperties["EventType"].ToString();
    if (eventType == "OrderCreated")
    {
        await SendEmailAsync(args.Message.Body);
        await args.CompleteMessageAsync(args.Message);
    }
};
```

### Pattern 4: Message Sessions (Ordered Processing)

```csharp
// Send with session
var message = new ServiceBusMessage(data)
{
    SessionId = customerId.ToString() // All messages for same customer use same session
};
await sender.SendMessageAsync(message);

// Receive with session
var sessionProcessor = client.CreateSessionProcessor("orders", new ServiceBusSessionProcessorOptions
{
    MaxConcurrentSessions = 5,
    SessionIdleTimeout = TimeSpan.FromMinutes(1)
});

sessionProcessor.ProcessMessageAsync += async args =>
{
    var sessionState = await args.GetSessionStateAsync();
    // Process message in order within session
    await args.CompleteMessageAsync(args.Message);
};
```

### Pattern 5: Managed Identity

```csharp
using Azure.Identity;

var client = new ServiceBusClient(
    "myservicebus.servicebus.windows.net",
    new DefaultAzureCredential());

var sender = client.CreateSender("orders");
await sender.SendMessageAsync(new ServiceBusMessage("Hello"));
```

```bash
# Grant access to managed identity
az role assignment create \
  --role "Azure Service Bus Data Sender" \
  --assignee-object-id <managed-identity-id> \
  --scope /subscriptions/.../resourceGroups/myapp-rg/providers/Microsoft.ServiceBus/namespaces/myservicebus
```

### Pattern 6: Dead-Letter Queue Processing

```csharp
var dlqProcessor = client.CreateProcessor("orders", 
    new ServiceBusProcessorOptions());

// Access dead-letter queue
var dlqReceiver = client.CreateReceiver("orders", 
    new ServiceBusReceiverOptions 
    { 
        SubQueue = SubQueue.DeadLetter 
    });

await foreach (var message in dlqReceiver.ReceiveMessagesAsync())
{
    _logger.LogWarning("Dead-letter message: {MessageId}, Reason: {Reason}", 
        message.MessageId, 
        message.DeadLetterReason);
    
    // Optionally reprocess or log
    await dlqReceiver.CompleteMessageAsync(message);
}
```

### Pattern 7: Scheduled Messages

```csharp
var scheduledTime = DateTimeOffset.UtcNow.AddHours(1);
var sequenceNumber = await sender.ScheduleMessageAsync(
    message, 
    scheduledTime);

// Cancel scheduled message
await sender.CancelScheduledMessageAsync(sequenceNumber);
```

### Pattern 8: Message Filtering with Subscription Rules

```csharp
// Create subscription with filter
var ruleManager = client.CreateRuleManager("events", "email-processor");

await ruleManager.CreateRuleAsync(new CreateRuleOptions
{
    Name = "OrderFilter",
    Filter = new SqlRuleFilter("EventType = 'OrderCreated' OR EventType = 'OrderUpdated'")
});
```

### Pattern 9: Batch Processing

```csharp
// Send batch
var batch = await sender.CreateMessageBatchAsync();
foreach (var order in orders)
{
    var message = new ServiceBusMessage(JsonSerializer.Serialize(order));
    if (!batch.TryAddMessage(message))
    {
        await sender.SendMessagesAsync(batch);
        batch = await sender.CreateMessageBatchAsync();
        batch.TryAddMessage(message);
    }
}
if (batch.Count > 0)
{
    await sender.SendMessagesAsync(batch);
}
```

### Pattern 10: Dependency Injection Setup

```csharp
// Program.cs
builder.Services.AddSingleton<ServiceBusClient>(sp =>
{
    var configuration = sp.GetRequiredService<IConfiguration>();
    var connectionString = configuration["ServiceBus:ConnectionString"];
    return new ServiceBusClient(connectionString);
});

builder.Services.AddSingleton<IMessagePublisher, ServiceBusPublisher>();
builder.Services.AddHostedService<OrderProcessorService>();

// OrderProcessorService
public class OrderProcessorService : BackgroundService
{
    private readonly ServiceBusClient _client;
    private ServiceBusProcessor _processor;

    public OrderProcessorService(ServiceBusClient client)
    {
        _client = client;
    }

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        _processor = _client.CreateProcessor("orders");
        _processor.ProcessMessageAsync += ProcessMessageAsync;
        _processor.ProcessErrorAsync += ProcessErrorAsync;
        
        await _processor.StartProcessingAsync(stoppingToken);
    }

    public override async Task StopAsync(CancellationToken cancellationToken)
    {
        await _processor.StopProcessingAsync(cancellationToken);
        await _processor.DisposeAsync();
    }
}
```

## Best Practices

1. **Use managed identity** for authentication
2. **Implement idempotent message handlers** for reliability
3. **Set appropriate message TTL** to prevent queue buildup
4. **Monitor dead-letter queues** regularly
5. **Use sessions** for ordered processing when needed
6. **Configure auto-lock renewal** for long-running operations
7. **Implement proper error handling** and retry logic
8. **Use correlation IDs** for message tracking
9. **Set appropriate prefetch counts** for performance
10. **Monitor queue metrics** and set up alerts

## Monitoring

```bash
# View queue metrics
az monitor metrics list \
  --resource /subscriptions/.../resourceGroups/myapp-rg/providers/Microsoft.ServiceBus/namespaces/myservicebus/queues/orders \
  --metric ActiveMessages,DeadLetterMessages

# Create alert for dead-letter messages
az monitor metrics alert create \
  --name high-deadletter \
  --resource-group myapp-rg \
  --scopes /subscriptions/.../resourceGroups/myapp-rg/providers/Microsoft.ServiceBus/namespaces/myservicebus \
  --condition "avg DeadLetterMessages > 10" \
  --window-size 5m \
  --evaluation-frequency 1m
```

## Resources

- **Service Bus Documentation**: https://learn.microsoft.com/azure/service-bus-messaging/
- **.NET SDK**: https://learn.microsoft.com/dotnet/api/azure.messaging.servicebus
- **Best Practices**: https://learn.microsoft.com/azure/service-bus-messaging/service-bus-performance-improvements

## Best Practices Summary

1. Use **managed identity** for secure authentication
2. Implement **idempotent handlers** to handle duplicate messages
3. Configure **dead-letter queues** and monitor them
4. Use **message sessions** for ordered processing
5. Set **appropriate TTL** on messages
6. Implement **proper error handling** and logging
7. Use **correlation IDs** for distributed tracing
8. Configure **auto-lock renewal** for long operations
9. **Monitor metrics** and set up alerts
10. Use **batch operations** for better performance
