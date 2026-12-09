# Prisma

what is prisma, what are migrations,generate? what is its script?, db driver adapter?

one of the classic nightmares of distributed systems (often called a partial failure or dual-write problem).
Imagine your code calls a third-party payment gateway (like Stripe), the gateway charges the customer's card, but right after that, your local Postgres database crashes or drops the connection before you can save the payment record.

two identical requests sneak past Redis simultaneously (a race condition)

Structured a mock gateway adapter(internal utility function) instead of external sandbox api. more details in gemini response(text for ctrl+f = give hints for creating a mock gateway pattern)

# Docker issues

- services depend on rabbitmq which starts late thus services throw error. checked ping status for healthcheck but later checked exact port and then only mark as service_healthy

- docker env var and code env var mismatch; entered exact url and let .env contain only the host and not url; prisma specifically required entire url so coded it that way in both docker and local machine.

# Idempotency

an operation is idempotent if performing it multiple times produces the same result as performing it once; it hurts when client sends payment which is processed by backend and succeeds but the success responds fails to reach frontend which assumes payment to be failed and thus client retries leading to duplicate payments. thus retries are dangerous in distributed systems; standard solution is an idempotency key; backend uses this key to recognize whether it has already processed this logical payment request; even if the client sends the same request ten times, the backend should create only one logical payment; [since my app doesnt call an actual gateway, I havent created the next feature:] an idempotency table can be created when the syst outgrows single table(payment in my case), operation requests—specifically when you need to protect multiple API endpoints, handle complex multi-table transactions; can add application layer idempotency key checks before finalizing txn. this breaks if two requests arrive simultaneously. thus db unique constraints are preferred and even if both requests try to insert simultaneously, only one can win; thus idempotency checks must be maintained at mutliple levels. can also row level locking to coordinate access to existing records; 

what happens if the same key is used with different request data? this breaks the principle- the same key should represent the same logical operation, not different operations. must use Request fingerprinting(When the key is first used, the server often stores a hash ("fingerprint") of the request parameters—such as the payload/body, HTTP method, and endpoint path), when the same key arrives again, the server compares the incoming request's fingerprint against the stored one. if they differ, it flags an idempotency mismatch error

What if the server crashes during payment processing? since no gateway, didnt simulate but industry standard simulation: backend creates an idempotency record with status PROCESSING -> backend sends a payment request to an external payment gateway -> gateway successfully charges the customer -> backend crashes before updating the database to SUCCESS and the db gets stuck at PROCESSING. if the client retries, what should happen? cant simply process the payment again and also cant blindly return success because your database doesn't know the actual outcome. thus we use __Payment state reconciliation__(process of resolving ambiguous or out-of-sync payment states caused by network timeouts, crashes, or retries so that a request produces one accurate financial outcome). in such scenarios, should check the payment status with the payment gateway using its transaction reference and update the state accordingly. if gateway cannot determine the result, keep it in a pending/reconciliation state and retry the status check later. can also pass a idempotency key to the payment gateway if it supports one. this creates another layer of protection; in distributed systems, guaranteeing exactly-once execution(an operation, event, or task takes effect one time and one time only—with no data loss and no duplicate side effects) across independent services is extremely difficult. thus idempotency is preferred;

idempotency key working: 
Scenario 1: Successful Payment, but Server Crashed Before Responding (The Retry); Because the client app's checkout screen hasn't closed (it's waiting for a response), its retry logic or the user clicking "Retry" triggers the exact same request again, carrying the same key(modern apps automatically keep retrying). sv finds key exists with complete txn and returns success thus client not charged twice; 

Scenario 2: Buying the Same Product 1 Minute Later (After a Successful, Fully Acknowledged Transaction)
Now let's look at what happens when the first transaction completely succeeded—the server responded, the client got the receipt, and the success screen was displayed; after success from sv, frontend app receives the success response, clears the checkout form, unmounts the checkout component, and redirects the user to the "Order Success" page. 1min later, user navigates back to the store, finds the exact same backpack and clicks pay now. bcoz this is a new session/form, a brand new key is generated and thus a new txn is 

## Failure modes: where it can break

| Scenario | What happens today | Planned fix |
| --- | --- | --- |
| Payment succeeds but the order update fails (crash or DB error) | Order stays `PENDING_PAYMENT` while the payment is recorded | Reconciliation job that fixes stuck orders |
| Gateway times out after charging | Order is marked `FAILED` though the charge may have happened | Add an `UNKNOWN` state and query the gateway by key before failing |
| Gateway charges but the payment insert fails | No record of the charge, and a retry with the same key charges again | Insert a `PENDING` payment row first, then charge, then update it |
| Two requests with the same key arrive at the same instant | Both can reach the gateway before the unique constraint rejects one | Claim the key first with a `PENDING` row or a Redis `SET NX` lock |
| Outbox worker publishes, then the status update fails | Event is published again (at-least-once delivery) | Consumer de-duplicates by `payment_id` |
| Several outbox workers running | They can pick up the same rows | `SELECT ... FOR UPDATE SKIP LOCKED` |
| Consumer throws on a bad message | `nack` with requeue loops forever | Dead-letter queue with retry and backoff |
| RabbitMQ connection drops | No reconnect logic; events stay `PENDING` until the service restarts | Reconnect with backoff |
| Payment service is slow or down | Order request hangs: no timeout, retry or circuit breaker on the HTTP call | Timeout, retry and circuit breaker |
| Failed payments | Not stored, so there is no audit trail | Record every attempt and its outcome |
| Notification events panel | Held in memory, lost on restart | Persist events |

## Roadmap

- Reconciliation job for orders stuck in `PENDING_PAYMENT`
- Refunds (the `REFUNDED` status already exists) and `payment.failed` / `payment.refunded` events
- Dead-letter queue, consumer de-duplication table, and extra consumers (analytics, accounting ledger)
- JWT authentication, input validation (zod), amounts as integer minor units, rate limiting at Nginx