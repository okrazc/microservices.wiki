# Patterns
## Rate Limiting pattern

Many services use a [throttling pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/throttling) to control the resources they consume, imposing limits on the rate at which other applications or services can access them. You can use a rate limiting pattern to help you avoid or minimize throttling errors related to these throttling limits and to help you more accurately predict throughput.

A rate limiting pattern is appropriate in many scenarios, but it is particularly helpful for large-scale repetitive automated tasks such as batch processing.


## Saga distributed transactions pattern

The [Saga design pattern](https://learn.microsoft.com/en-us/azure/architecture/reference-architectures/saga/saga) is a way to manage data consistency across microservices in distributed transaction scenarios. A saga is a sequence of transactions that updates each service and publishes a message or event to trigger the next transaction step. If a step fails, the saga executes compensating transactions that counteract the preceding transactions.

A rate limiting pattern is appropriate in many scenarios, but it is particularly helpful for large-scale repetitive automated tasks such as batch processing.
## Sidecar pattern

[Sidecar pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/sidecar) consists of deploying components of an application into a separate process or container to provide isolation and encapsulation. This pattern can also enable applications to be composed of heterogeneous components and technologies.

This pattern is named Sidecar because it resembles a sidecar attached to a motorcycle. In the pattern, the sidecar is attached to a parent application and provides supporting features for the application. The sidecar also shares the same lifecycle as the parent application, being created and retired alongside the parent. The sidecar pattern is sometimes referred to as the sidekick pattern and is a decomposition pattern.

## Sharding pattern
[Sharding Pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/sharding) is when we divide a data store into a set of horizontal partitions or shards. This can improve scalability when storing and accessing large volumes of data.

## Saga distributed transactions pattern

The [Saga design pattern](https://learn.microsoft.com/en-us/azure/architecture/reference-architectures/saga/saga) is a way to manage data consistency across microservices in distributed transaction scenarios. A saga is a sequence of transactions that updates each service and publishes a message or event to trigger the next transaction step. If a step fails, the saga executes compensating transactions that counteract the preceding transactions.

## Strangler Fig pattern

To implement [Strangler FIg pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/strangler-fig) incrementally migrate a legacy system by gradually replacing specific pieces of functionality with new applications and services. As features from the legacy system are replaced, the new system eventually replaces all of the old system's features, strangling the old system and allowing you to decommission it.

## Federated Identity pattern

[Federated Identity pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/federated-identity) delegate authentication to an external identity provider. This can simplify development, minimize the requirement for user administration, and improve the user experience of the application.

## Circuit Breaker

[Circuit Breaker pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/circuit-breaker) handles faults that might take a variable amount of time to recover from, when connecting to a remote service or resource. This can improve the stability and resiliency of an application.

## Gateway Routing pattern

[Gateway Routing pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/gateway-routing): Route requests to multiple services or multiple service instances using a single endpoint. The pattern is useful when you want to:
Expose multiple services on a single endpoint and route to the appropriate service based on the request
Expose multiple instances of the same service on a single endpoint for load balancing or availability purposes
Expose differing versions of the same service on a single endpoint and route traffic across the different versions