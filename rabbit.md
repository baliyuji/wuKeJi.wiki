https://www.rabbitmq.com/tutorials/amqp-concepts.html

---

[TOC]

---

![](https://www.rabbitmq.com/img/tutorials/intro/hello-world-example-routing.png)

# Exchanges and Exchange Types

Exchanges take a message and route it into zero or more queues.

|Name|Default pre-declared names|
|---|---|
|Direct exchange|(Empty string) and amq.direct|
|Fanout exchange|amq.fanout|
|Topic exchange|amq.topic|
|Headers exchange|amq.match (and amq.headers in RabbitMQ)|

Besides the exchange type, exchanges are declared with a number of attributes, the most important of which are:

- `Name`
- `Durability` (exchanges survive broker restart)
- `Auto-delete` (exchange is deleted when last queue is unbound from it)

## Default Exchange

The default exchange is a **direct exchange with no name** (empty string) pre-declared by the broker.  every queue that is created is **automatically bound to it** with a routing key which is the same as the queue name.

## Direct Exchange

A direct exchange delivers messages to queues **based on the message routing key**. Here is how it works:

1. A queue binds to the exchange with a routing key K
1. When a new message with routing key R arrives at the direct exchange, the exchange routes it to the queue if K = R

## Fanout Exchange

A fanout exchange routes messages **to all of the queues that are bound to it** and the **routing key is ignored**.

## Topic Exchange

Topic exchanges route messages to one or many queues based on **matching between a message routing key and the pattern** that was used to bind a queue to an exchange.

## Headers Exchange

A headers exchange is designed for routing on multiple attributes that are more easily expressed as message headers than a routing key. Headers exchanges **ignore the routing key** attribute. Instead, the **attributes used for routing are taken from the headers attribute**.

It is possible to bind a queue to a headers exchange using **more than one header for matching**. 

- When the "x-match" argument is set to "any", just one matching header value is sufficient.
- Alternatively, setting "x-match" to "all" mandates that all the values must match.

Note that headers beginning with the string x- will **not be used** to evaluate matches.

# Queues

store messages that are consumed by applications. 

- `Name`
- `Durable` (the queue will survive a broker restart)
- `Exclusive` (used by only one connection and the queue will be deleted when that connection closes)
- `Auto-delete` (queue that has had at least one consumer is deleted when last consumer unsubscribes)

Before a queue can be used it **has to be declared**. 
- Declaring a queue will cause it to **be created if it does not already exist**. 
- The declaration will have **no effect if the queue does already exist and its attributes are the same** as those in the declaration. 
- When the existing queue **attributes are not the same** as those in the declaration a channel-level exception with code `406 (PRECONDITION_FAILED)` will be raised.

## Queue Names

Applications **may pick queue names** or **ask the broker to generate a name** for them. Queue names may be **up to 255 bytes of UTF-8 characters**. 

An AMQP 0-9-1 broker **can generate a unique queue name** on behalf of an app. To use this feature, **pass an empty string** as the queue name argument. The generated name will be **returned to the client** with queue declaration response.

Queue names starting with `amq.` are **reserved** for internal use by the broker. Attempts to declare a queue with a name that violates this rule will result in a channel-level exception with reply code `403 (ACCESS_REFUSED)`.

## Queue Durability

Durable queues are persisted to disk and thus **survive broker restarts**. Queues that are not durable are called transient.

Durability of a queue **does not make messages that are routed to that queue durable**. If broker is taken down and then brought back up, durable queue will be re-declared during broker startup, however, **only persistent messages will be recovered**.

# Bindings

Bindings are rules that exchanges use (among other things) to **route messages to queues**. Bindings may have an **optional routing key** attribute used by some exchange types.

Having this layer of indirection enables routing scenarios that are impossible or very hard to implement using publishing directly to queues and also eliminates certain amount of duplicated work application developers have to do.

If AMQP message cannot be routed to any queue it is either **dropped or returned to the publisher**, depending on message attributes the publisher has set.

# Consumers

Storing messages in queues is useless unless applications can consume them.

- Have messages delivered to them ("push API")
- Fetch messages as needed ("pull API")

Each consumer (subscription) has an identifier called a **consumer tag**. It can be used to unsubscribe from messages. Consumer tags are just strings.

## Message Acknowledgements

### automatic acknowledgement model
    
After broker sends a message to an application (using either `basic.deliver` or `basic.get-ok` AMQP methods).

### explicit acknowledgement model

After the application sends back an acknowledgement (using `basic.ack` AMQP method).

## Negative Acknowledgements

Messages are rejected with the `basic.reject` AMQP method. 

- there is **no way** to reject multiple messages as you can do with acknowledgements. 
- However, RabbitMQ provides an AMQP 0-9-1 **extension** known as negative acknowledgements or nacks. 

## Prefetching Messages

For cases when multiple consumers share a queue, it is useful to be able to specify **how many messages each consumer can be sent at once before sending the next acknowledgement**. This can be used as a simple load balancing technique or to **improve throughput** if messages tend to be published in batches.

Note that RabbitMQ **only supports channel-level prefetch-count**, not connection or size based prefetching.

# Message Attributes and Payload

Messages in the AMQP model have **attributes**.

- Content type
- Content encoding
- **Routing key**
- **Delivery mode (persistent or not)**
- Message priority
- Message publishing timestamp
- Expiration period
- Publisher application id

Some attributes are optional and known as **headers**. They are similar to X-Headers in HTTP.

AMQP messages also have a **payload** (the data that they carry), which AMQP brokers treat as an opaque byte array. 

- The broker will **not inspect or modify** the payload. 
- It is possible for messages to contain only attributes and **no payload**.

Messages may be published as **persistent**, which makes the AMQP broker **persist them to disk**.

# Connections

AMQP 0-9-1 connections are typically **long-lived**. AMQP 0-9-1 is an application level protocol that **uses TCP for reliable delivery**. Connections use authentication and **can be protected using TLS**. When an application no longer needs to be connected to the server, it **should gracefully close** its AMQP 0-9-1 connection instead of abruptly closing the underlying TCP connection.

# Channels

AMQP 0-9-1 connections are **multiplexed** with channels that can be thought of as "lightweight connections that share a single TCP connection".

Every protocol operation performed by a client **happens on a channel**. Communication on a particular channel is completely **separate** from communication on another channel, therefore every protocol method also carries a **channel ID** (a.k.a. channel number), an integer that both the broker and clients use to figure out which channel the method is for.

A channel **only exists in the context of a connection** and never on its own. When a connection is closed, so are all channels on it.

For applications that use multiple threads/processes for processing, it is very common to open a new **channel per thread/process** and not share channels between them.

# Virtual Hosts

To make it possible for a single broker to host multiple **isolated** "environments" (groups of users, exchanges, queues and so on), AMQP includes the concept of virtual hosts (vhosts). AMQP clients specify what vhosts they want to use during AMQP connection negotiation.