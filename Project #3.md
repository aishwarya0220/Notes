# Prisma

what is prisma, what are migrations,generate? what is its script?, db driver adapter?

one of the classic nightmares of distributed systems (often called a partial failure or dual-write problem).
Imagine your code calls a third-party payment gateway (like Stripe), the gateway charges the customer's card, but right after that, your local Postgres database crashes or drops the connection before you can save the payment record.

two identical requests sneak past Redis simultaneously (a race condition)

