# Overview
Masstransit RabbitMQ Configuration First is a RabbitMQ Consumer Client based on Masstransit. 

# Prerequisite
.Net Core 3.1 or above

# Installation
 
# Usage
**1. Basic Usage**
* Add consumer configuration in appsetting.json.
```C#  
"UnpaidOrderCancellationConsumerConfig": {
	"BaseSetting": {
		"Queue": "CancelUnpaidOrder",
		"BindExchange": {
          "Name": "OrderPlaced"
        },
		"PrefetchCount": 20
	}
}
```
`BaseSetting` Options:
| **Property** | **Child Property** | **Type** | **Allow Nulls** | **Default** | **Meaning** |
| --- | --- | --- | --- | --- | --- |
| Queue |  | `string` | No |  | Name of queue that consumer is supposed to listen to |
| BindExchange |  | `ExchangeConfiguration` | Yes | `null` | If not null, binding from `BindExchange.Name` to `Queue` will be created |
|  | Name | `string` | No |  | Name of `BindExchange` |
|  | Type | `string` | Yes | `fanout` | Type of `BindExchange` |
|  | Arguments | `Dictionary<string, string>` | Yes | `null` | Arguments of `BindExchange` |
| PrefetchCount |  | `int` | Yes | `CPU count` | The number of unacknowledged messages that can be processed concurrently |

* Add consumer implementing `IConsumer<in TMessage>`
```C#
public class OrderCancellationConsumer: IConsumer<OrderPlacedContract> {
    // DI goes here
    public OrderCancellationConsumer() {}

    public async Task Consume(ConsumeContext<OrderPlacedContract> context) {
        // Business logic goes here
    }
}
```

* Add related services and register consumer in `ConfigureServices` method.
```C#
...
services.AddMassTransit(x = > {
    // Add consumers
    x.AddConsumer<OrderCancellationConsumer>();
    // x.AddConsumer<OtherConsumer>();

    x.UsingRabbitMq((context, cfg) = > {
        cfg.Host("Host", "Port", "VirtualHost", h = > {
            h.Username("UserName");
            h.Password("Password");
        });

        // Configure consumers
        var UnpaidOrderCancellationConsumerConfig =
            configuration.GetSection("UnpaidOrderCancellationConsumerConfig")
                .Get<ConsumerConfiguration>();
        cfg.ConfigureConsumer<OrderCancellationConsumer, OrderPlacedContract>(
            UnpaidOrderCancellationConsumerConfig , context);

        // cfg.ConfigureConsumer<OtherConsumer, OtheroMessageContract>(
        //    otherConsumerConfig, context);
    });
});
services.AddMassTransitHostedService();
...
```

**2. Advanced Features**

Clients can easily enable advanced features by populating AdvancedSettings option into consumer configuration above.
```C#
"UnpaidOrderCancellationConsumerConfig": {
	// BaseSetting goes here
	
	// Enable advanced features
	"AdvancedSettings": {}
}
```
> Enable **In-Process Retry** by populating Retry option into `AdvancedSettings`.
```C#
"Retry" : { 
    "Limit" : 3, 
    "DelaySeconds" : 60
}
```
> Enable  **Re-delivery** implemented by `Dead Letter Exchange` by populating `Redelivery` option into `AdvancedSettings`.
```C#
"Redelivery" : { 
    "Limit" : 3, 
    "DelaySeconds" : 60
}
```
> Enable `Delay Specified Duration Firstly` before consuming the messages:
* Define filter implementing `IDelayFirstFilter<in TMessageEntity>` if needed.
```C#
public class UnpaidOrderFilter : IDelayFirstFilter<OrderPlacedContract> {
    // DI goes here
    
    public async Task<bool> IsFiltered(OrderPlacedContract message) {
        return message.IsPaid;
    }
}
```
* Register filter in `ConfigureServices` method if needed.
```C#
...
 services.RegisterDelayFirstFilters();
...
```
* Populating `DelayFirst` option into `AdvancedSettings`. 
```C# 
"DelayFirst" : { 
    "Filter" : "UnpaidOrderFilter", // Optinal. If needed, it must be the class name of the defined filter above 
    "DelaySeconds" : 60
}
```
