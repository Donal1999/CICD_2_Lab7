# CICD_2_Lab7

What is the difference between a producer, a queue and a consumer?

A producer can publish an event without knowing which service will handle it or whether that
consumer is currently available. A queue holds pending work while the consumer works a managable rate. The consumer
processes the event/ message that is stored in the queue at a managable rate. 

When the worker was stopped, why did the Ready count increase?

The worker was in the middle of processing unacknowledged messages when it stopped, causing the meassages to return to the queue.

What changed in RabbitMQ Management while the worker was processing a message?

The message status is changed from ready to  unacknowledged.

Why is await useful when a FastAPI endpoint communicates with RabbitMQ?

Await prevents FastAPI from freezing while waiting for rabbitmq connection or message publication. 

What does HTTP 202 Accepted tell the client, and what does it not guarantee?

Server received the request and queued it. Not guaranteed to processing will succeed or when it wil finish.

What changed when you set prefetch_count=2? Did the worker actually process two orders at the same time?

rabbitmq delivered 2 unacked meassages to worker. no it did not process the two orders at the same time. 

With two consumers using prefetch_count=1, what did the Consumers and Unacknowledged counts show?

Consumers count 2 
unacked count 2 

What happened when one worker stopped before acknowledging an order? Why can the same message be delivered twice?

rabbitmq returns the message to the queue with a ready state. the other worker sees that the message ,that was returned form the worker that stopped, is in the queue 
with a ready state. That is how a message can be delivered twice

In your own words, what does an event loop do while an async function is awaiting a network operation?

While an async function is awaiting a network operation, the event loop pauses that function, delegates the waiting to the operating system, and immediately switches to running other ready tasks until the network response arrives.