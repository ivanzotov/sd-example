# Proposal

## Why

Buyers ask to give a book as a present without choosing it. Today an order can only be paid with a bank card, so the shop has nothing to sell them.

## What Changes

- A buyer can pay an order with a gift card, fully or in part. The bank card pays what is left.
- The answer of `POST /orders` says how much the gift card paid.
- The order card shows the part paid by the gift card.
- A refund returns money to where it came from: first to the bank card, then to the gift card.

## Capabilities

### New Capabilities

- `gift-cards`: paying an order with a gift card and returning money to it.

### Modified Capabilities

None.

## Impact

`OrderService.pay`, `RefundService`, `POST /orders`, the order card of the website, and a new table for the balances of gift cards. Stripe is called for a smaller amount, or not at all.
