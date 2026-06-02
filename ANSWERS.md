# Assignment Answers

## 1.

The current code stores orders in a variable `ORDERS` array in `orders.service.ts`.
This is fine for testing but in production this means every time the server restarts,
all data is wiped. Also if multiple users hit the API at the same time, there could
be conflicts since everyone is reading/writing the same array in memory.

I would move to a database like PostgreSQL where orders and garments are stored in
proper tables. I would also separate the database logic from the service logic — so
`OrdersService` just calls something like `ordersRepo.findAll()` instead of touching
the data directly. This way if we switch databases later, we only change one place.

## 2.

Right now if you call `GET /api/orders/ORD-9999` (an id that doesn't exist), the
endpoint returns `{ error: "Order with id ORD-9999 not found" }` with a 200 OK
status. That's misleading — 200 means success, but we're actually returning an error.

The fix is to throw a proper `NotFoundException` from NestJS so the response comes
back as 404. That way the frontend or any API client can just check the status code
instead of parsing the body to find out if something went wrong. It also makes the
API behave the way developers expect.

## 3.

In `App.tsx` the fetch call is hardcoded inside `useEffect` with the full URL
`http://localhost:3001/api/orders`. For a small app this is okay, but if the
dashboard grows with filters, pagination, and more endpoints, we'd end up copy
pasting fetch logic everywhere and it becomes hard to manage.

A cleaner approach is to move all API calls to a separate `api.ts` file with
functions like `getOrders()` and `getOrderById(id)`. Components then just call
those functions. If we want to go further, a library like React Query handles
loading states, caching, and refetching automatically which would replace the
manual `loading` and `error` states we have now in `App.tsx`.

## 4.

Looking at the `Order` and `Garment` interfaces, a few things seem missing for
a real dry cleaning business. On the `Order` side there is no customer phone
number or email, so staff have no way to notify the customer when clothes are
ready. There is also no expected pickup date or payment status, which any real
POS system would need.

On the `Garment` side there is no field for fabric type, color, or cleaning
instructions like "dry clean only" or "do not iron". These matter a lot for a
laundry business. I would also add a price field per garment and a notes field
for any special requests the customer mentions at drop-off.

## 5.

The main risk with AI generated code is that it usually handles the happy path
well but misses edge cases. For example in this codebase, `findOne` returns
`undefined` when no order is found, and the controller returns a plain error
object instead of throwing a proper HTTP exception. That kind of thing looks
fine at first glance but causes issues in production.

Before shipping I would manually test edge cases like empty orders list, invalid
IDs, and garments with unexpected status values. I would also read through every
function carefully because sometimes the logic looks correct but the variable
names are misleading. Writing basic unit tests for `OrdersService` methods would
also help catch bugs early.

## 6.

With the current REST setup the only way to show real time updates is to keep
calling `GET /api/orders` every few seconds (polling). This works but it wastes
resources because we're making requests even when nothing has changed.

A better approach is Server-Sent Events (SSE). The server pushes an update to
the client whenever a garment status changes, so the frontend doesn't have to
keep asking. NestJS supports this with the `@Sse()` decorator and the frontend
can listen using the browser's built in `EventSource`. The tradeoff is SSE is
one way only — if we ever need the client to send messages back in real time,
we would need to switch to WebSockets instead.