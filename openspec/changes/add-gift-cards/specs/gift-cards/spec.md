# Spec Delta

## Purpose

Lets a buyer pay for an order with a gift card and get the money back to it on a refund.

## ADDED Requirements

### Requirement: Paying with a gift card
The shop SHALL take the price of an order from the gift card first and charge the bank card only for what is left.

#### Scenario: The gift card covers a part
- **WHEN** a buyer pays a book for 12.50 with a gift card that holds 5.00
- **THEN** the gift card holds 0.00 and the bank card is charged 7.50

#### Scenario: The gift card covers everything
- **WHEN** a buyer pays a book for 12.50 with a gift card that holds 20.00
- **THEN** the gift card holds 7.50 and the bank card is not charged

### Requirement: An unknown gift card
The shop SHALL refuse a gift card code that it does not know, and MUST NOT charge the bank card in that request.

#### Scenario: A mistyped code
- **WHEN** a buyer pays with a code that no gift card has
- **THEN** the answer is 422 and nothing is charged

### Requirement: An expired gift card
The shop SHALL refuse a gift card that was not used for a year, and MUST NOT charge the bank card in that request.

#### Scenario: A gift card from last year
- **WHEN** a buyer pays with a gift card that was last used thirteen months ago
- **THEN** the answer is 422 and nothing is charged

### Requirement: A refused bank card gives the balance back
The shop SHALL return the amount to the gift card in the same request when the bank card is refused or Stripe does not answer.

#### Scenario: Stripe refuses the bank card
- **WHEN** the gift card paid 5.00 and Stripe refuses the rest
- **THEN** the gift card holds 5.00 again and the answer is 402

### Requirement: Paying once
The shop SHALL take the balance of a gift card once for a cart, however many requests arrive for it.

#### Scenario: A double click
- **WHEN** two requests pay the same cart with the same gift card at the same moment
- **THEN** one order exists and the gift card was charged once

### Requirement: The buyer sees what the gift card paid
The answer of the payment and the order card SHALL show the amount that the gift card paid.

#### Scenario: A part was paid by the gift card
- **WHEN** an order of 12.50 was paid with 5.00 from a gift card
- **THEN** the order card shows "Gift card 5.00" under the name of the book
