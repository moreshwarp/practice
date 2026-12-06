# Paylane Checkout (demo)

A front-end checkout and payment page: order summary, card / UPI / netbanking tabs, live card formatting, Luhn validation, processing, success and failure states, dark mode.

Demo only. No real payments are processed. See the "connect to a real gateway" section in `index.html` for wiring it to Stripe, Razorpay, etc. (hosted fields + server-side keys + webhooks).

Test cards: `4242 4242 4242 4242` succeeds, `4000 0000 0000 0002` is declined.
