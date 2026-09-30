# Prisma

what is prisma, what are migrations,generate? what is its script?, db driver adapter?

one of the classic nightmares of distributed systems (often called a partial failure or dual-write problem).
Imagine your code calls a third-party payment gateway (like Stripe), the gateway charges the customer's card, but right after that, your local Postgres database crashes or drops the connection before you can save the payment record.

two identical requests sneak past Redis simultaneously (a race condition)

Structured a mock gateway adapter(internal utility function) instead of external sandbox api. more details in gemini response(text for ctrl+f = give hints for creating a mock gateway pattern)

# Docker issues

- services depend on rabbitmq which starts late thus services throw error. checked ping status for healthcheck but later checked exact port and then only mark as service_healthy

- docker env var and code env var mismatch; entered exact url and let .env contain only the host and not url; prisma specifically required entire url so coded it that way in both docker and local machine.