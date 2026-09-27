Major payment gateways treat reusing an idempotency key with different parameters as a client error. Instead of returning the old response, Stripe will reject it with a 400 Bad Request error

idempotency key is not a user profile attribute, a session token, or a password. It is a unique token tied to one specific, distinct operation or attempt. Every time a user clicks "Pay Now" for a new purchase, the frontend must generate a brand new idempotency key. You only reuse the same idempotency key in one specific scenario: When a network request fails or times out, and the client needs to retry sending the exact same request.

- Few scenarios -- 

- Scenario 1: Successful Payment, but Server Crashed Before Responding (The Retry)
The First Attempt:

The user clicks "Pay Now" for a backpack. The frontend generates Key-123 and sends it.

Your server receives Key-123, successfully charges the mock gateway, saves the payment as SUCCEEDED in the database, and caches it in Redis.

The Crash: Just as the server writes the HTTP 201 response back to the network, the server process crashes or the network drops.

The Client Experience: The client app waits for a response, hits a timeout, and assumes the request failed.

The Client Retries:

Because the client app's checkout screen hasn't closed (it's waiting for a response), its retry logic or the user clicking "Retry" triggers the exact same request again, carrying Key-123.

What the Server Does: The server (now back online) receives the request with Key-123.

It checks Redis/Database.

It finds that Key-123 already exists and points to a completed transaction.

It bypasses the gateway entirely and immediately returns the cached success payload (HTTP 200/201) to the client.

Result: The user is not charged a second time, and they successfully get their receipt.

- Scenario 2: Buying the Same Product 1 Minute Later (After a Successful, Fully Acknowledged Transaction)
Now let's look at what happens when the first transaction completely succeeded—the server responded, the client got the receipt, and the success screen was displayed.

The First Purchase Completes Successfully:

User buys Backpack A using Key-123.

Server processes it, caches it, and successfully sends back the receipt response.

The frontend app receives the success response, clears the checkout form, unmounts the checkout component, and redirects the user to the "Order Success" page.

The 1-Minute Later Action:

Exactly 1 minute later, the user navigates back to the store, finds the exact same backpack (Backpack B), adds it to the cart, and clicks "Pay Now" again.

How the Frontend Behaves: Because the user is interacting with a completely new checkout session/form, the frontend's code runs its initialization logic again and generates a brand-new idempotency key: Key-456.

What the Server Does:

The server receives the request with Key-456.

It checks Redis/Database for Key-456. It finds nothing because it's a brand-new key.

It proceeds to charge the payment gateway for this second purchase, creates a new database record, and returns a new receipt.

Result: The user successfully buys the second backpack and gets charged twice for two separate orders, which is the correct behavior for two intentional purchases.

upon receiving a success event, all state of the page gets cleared to fresh. but this is not cleared until success event is reached. From a frontend architecture perspective, the checkout component holds onto its local state (including the generated idempotency key, loading spinners, and form data) as long as the transaction is unresolved, failed, or retrying.

Here is how that lifecycle looks in code logic:

Idle / Typing: User enters details. A unique idempotencyKey is generated and stored in the component's state.

"Pay Now" Clicked (In Flight):

The button disables to prevent double-clicking.

A loading spinner appears.

The request is sent with that exact idempotencyKey.

If Network Drops / Times Out / Fails:

The app catches the error.

The form data and the same idempotencyKey are preserved.

The UI shows a "Retry" button. Because the state wasn't cleared, clicking "Retry" sends the exact same key again.

If Success Event Arrives:

Now the app finally acts: it clears the form, wipes the state, and redirects the user away from the checkout page to a success/receipt screen.

That particular checkout session is dead and gone. If the user ever wants to buy something else later, a brand-new component mounts and generates a brand-new key.

you won’t see a literal "Retry Payment" button on apps like Amazon, Uber, or Netflix.
Top-tier consumer apps use automatic background retries instead of forcing the user to manually click a retry button.

Whether the retry is triggered manually by a user clicking a button or automatically by the frontend HTTP client, the backend doesn't care. Your Express/Redis/Prisma backend handles both scenarios identically: as long as the incoming request carries that same Idempotency-Key, your database is protected from duplicate charges.