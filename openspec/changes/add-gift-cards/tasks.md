# Tasks

## 1. Balances

- [ ] 1.1 Add the table `gift_cards` and the column `payments.gift_amount` to `db/schema.sql`, and verify that the schema loads
- [ ] 1.2 Add `GiftCards.js` with `take` and `giveBack`, and verify with a test that a balance never goes below zero
- [ ] 1.3 Add the column `gift_cards.last_used` and the nightly job that empties old gift cards, and verify with a test that a card used a year ago is refused

## 2. Paying

- [ ] 2.1 Take the balance in `OrderService.pay` before Stripe and give it back when Stripe refuses, and verify both with tests
- [ ] 2.2 Answer 422 for an unknown code in `routes.js` and add `giftAmount` to the answer, and verify with a test of the endpoint
- [ ] 2.3 Return money to the gift card in `RefundService`, and verify the order of the two refunds with a test

## 3. The order card

- [ ] 3.1 Show the amount of the gift card in `web/OrderCard.js`, and verify it on the page with the mock answer
