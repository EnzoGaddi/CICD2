# CICD2
Labs from 7 to 9 

1. What is the difference between a producer, a queue and a consumer?
A producer creates and sends messages (here, the FastAPI app). A queue stores them in RabbitMQ until they can be handled. A consumer receives and processes them (the worker).

2. When the worker was stopped, why did the Ready count increase?
The API kept publishing orders, but nothing was consuming them. They waited in the queue as Ready, meaning available but not yet delivered.

3. What changed in RabbitMQ Management while the worker was processing a message?
The message moved from Ready to Unacked, because it had been delivered but not yet acknowledged. After the worker acknowledged it, it was removed and Unacked dropped again.

4. What does HTTP 202 Accepted tell the client, and what does it not guarantee?
It says the request was accepted for processing. It doesn't guarantee that processing has finished, or that it will succeed.

5. Why is await useful when a FastAPI endpoint communicates with RabbitMQ?
Talking to RabbitMQ involves waiting on the network. await pauses only that endpoint, so the server can handle other requests in the meantime.

6. What changed when you set prefetch_count=2? Did the worker actually process two orders at the same time?
Up to two messages could be Unacked at once. However, the worker still processed one order at a time, with the second waiting in the worker. Prefetch limits how many unacknowledged messages are delivered; it doesn't create concurrency.

7. With two consumers using prefetch_count=1, what did the Consumers and Unacknowledged counts show?
Consumers showed 2, and Unacked reached 2 when both were busy, one message each. Two orders could be processed in parallel, with the rest staying Ready.

8. What happened when one worker stopped before acknowledging an order? Why can the same message be delivered twice?
RabbitMQ requeued the order and delivered it to another worker. It can't tell whether the work was completed before the connection was lost, so it sends the message again. Consumers should therefore handle duplicates safely (be idempotent).

9. In your own words, what does an event loop do while an async function is awaiting a network operation?
It sets that function aside and runs other tasks that are ready. When the network response arrives, it resumes the function where it left off.
