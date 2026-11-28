# CONTEXT

> Purpose: business context, users, and expected behavior of the shop (target state).
> Content: domain, pages, user flows, business rules, glossary. No technology, no changelog.
> Style: terse bullets, greppable headers. Raw source: `requirements/initial-requirements.md`. Tech: `docs/ARCHITECTURE.md`. Open questions: `docs/ASSUMPTIONS.md` (IDs `A#`). UI design source: Figma Make file (`gain.json` `ux_project`).

## Purpose

- Sample shopping cart app: browse products, build a cart, submit an order, view the order.
- Main goal: learning. Show a software engineer starting the AI journey how a full product builds together end to end with AI agents.
- Scope is initial: 4 pages. More may follow (unspecified).

## Status

- Greenfield. Nothing built yet. Behavior below is target. Build state: `agents/IMPLEMENTATION.md`.
- Business decisions confirmed by user 2026-11-28 (ASSUMPTIONS A1-A5, A11, A15).

## Actors

- Shopper: guest only; no sign-in in v1. One anonymous cart per browser, survives page reloads.
- Learner (project owner): builds the app with AI agents; quality of the walkthrough matters as much as features.

## Pages

### Home page

- Landing page. Lists catalog products.
- Each product shows: images, category, name, description, ranking, price.
- Shopper can add any listed product to the cart; Home "Add to cart" adds the product's default variant.

### Product details page

- One product in detail: images, category, name, ranking, description, price, other properties (e.g. color, sizes).
- Shopper picks options (color, size) = variant, sets quantity, adds to cart.

### Cart page

- Lists cart items plus a pre-order summary.
- Each item shows: product image, name, description, price, quantity, remove icon.
- Shopper can increase (+) and decrease (-) quantity, and remove an item entirely (remove icon).
- Summary shows subtotal and total.
- Shopper submits the order from this page.

### Order details page

- Shows order number.
- Each purchased item shows: product image, name, description, price, quantity.
- Shows order subtotal and total.

## User flows

### Browse and add

1. Land on Home -> see products.
2. Add default variant from Home, or open Product details -> pick color/size -> set quantity -> add.

### Review cart

1. Open Cart -> see items + summary.
2. Increase/decrease quantity or remove items; summary reflects changes.

### Submit order

1. Submit from Cart -> stock reserved -> simulated payment -> order created with an order number -> cart cleared.
2. Stock unavailable or payment failed -> no order; reservation released; cart kept. What shopper sees: A30.
3. Shopper sees Order details (navigation after submit, order history: A16).

## Business rules

### Totals and money

- Subtotal = sum of item price x quantity.
- Total = Subtotal in v1 (no tax, shipping, discount). Subtotal and Total stay separate fields.
- Currency: USD only. Amounts have 2 decimals.

### Cart

- Cart item = product variant (product + color + size) with a quantity.
- Quantity: + and -, minimum 1; remove icon deletes the item. (Requirements state only increase; decrease added by user.)

### Stock

- Stock is tracked per variant (follows from cart item = variant).
- Add / increase is blocked when the variant is unavailable (stock 0). Quantity vs partial stock: A30.
- At submit, stock is reserved for all cart items before payment. Payment fails -> reservation released. Payment succeeds -> reservation committed.
- Rationale: reserve before payment avoids overselling and refunds.

### Payment

- Simulated (mock) payment only; no real payment provider.
- Succeeds by default; can be forced to fail to demo the failure path.

### Open

- See `docs/ASSUMPTIONS.md`: ranking scale (A14), order number format (A17), post-submit navigation and history (A16), price snapshot (A21), cart expiry (A26), Home filters (A20).

## Glossary

- Catalog: set of products offered by the shop.
- Ranking: product rating shown on Home and Product details (scale undefined, A14).
- Variant: product + color + size; the unit added to the cart and stocked. Each product has a default variant.
- Cart item: one variant in the cart with its quantity.
- Reservation: stock held at submit until payment result.
- Subtotal: sum of item price x quantity before adjustments.
- Total: amount due; equals Subtotal in v1.
- Order: submitted cart; identified by an order number.
