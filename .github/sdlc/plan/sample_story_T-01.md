# T-01: Product catalogue and shopping cart (web)

Source ID: T-01
Source type: text user story (with requester notes)
Figma: not provided
Screenshots: /assets/screenshots/image.png
Requested by: Product Owner
Date: 2026-10-30

## User story

As a shopper, I want to browse products, open a product's details, add products to a cart, and review my cart on its own page, so that I can see what I plan to buy and how much it costs.

## Requester notes (what the app must do)

1. **Home / product list page**
   - Header with the store name "Demo Store", a link to the product list, and a cart button showing the total item count.
   - Grid of product cards. Each card: image, name, price, "View details" button, "Add to cart" button.
2. **Product details page**
   - Opens from "View details" or from the card image.
   - Shows image, name, price, a short description (one to three sentences), a quantity selector (1 to 10, default 1) and an "Add to cart" button.
   - A "Back to products" link.
3. **Add to cart**
   - Adds the selected quantity of that product. From a product card, the quantity is 1.
   - If the product is already in the cart, its quantity increases. No duplicate rows.
   - Shows a confirmation message "Added to cart" for about 3 seconds.
   - The cart button count updates at once.
   - A product line cannot go above 10. If it would, keep it at 10 and show "Maximum 10 per product".
4. **Cart page**
   - Opens from the cart button.
   - One row per product: image, name, unit price, quantity selector (1 to 10), line subtotal, "Remove" button.
   - Changing quantity or removing a row updates the subtotals, the total and the cart count at once.
   - Shows the cart total.
   - "Continue shopping" link back to the product list.
5. **Empty cart**
   - If the cart has no items, show "Your cart is empty" and a "Browse products" button.
6. **Loading and errors**
   - While products or the cart load, show a loading indicator.
   - If products or the cart fail to load or save, show "Something went wrong. Please try again." with a "Retry" button.
   - If a product ID in the URL does not exist, show "Product not found" and a link back to the list.

## Data

- Six sample products, served by the backend. The data is synthetic.

| ID | Name | Price (INR) | Description |
|---|---|---|---|
| P-001 | Cotton T-Shirt | 499 | Soft everyday cotton tee. |
| P-002 | Denim Jeans | 1499 | Classic straight-fit jeans. |
| P-003 | Running Shoes | 2999 | Lightweight shoes for daily runs. |
| P-004 | Canvas Backpack | 1199 | Roomy backpack with laptop sleeve. |
| P-005 | Steel Water Bottle | 399 | Keeps drinks cold for 12 hours. |
| P-006 | Wireless Earbuds | 1999 | Compact earbuds with charging case. |

- Images: placeholder images are fine.
- Currency: Indian Rupee, shown as ₹ with no decimals (₹1,499).
- The cart is kept on the server per browser session, with no login. It must survive a page refresh in the same browser.

## Platform

- Web only, at desktop and mobile browser widths.
- Supported browsers: latest Chrome, Edge, Firefox and Safari.
- No offline mode.

## Out of scope

Checkout, payment, login and accounts, order history, search, filters, discounts and coupons, stock and inventory, reviews, wishlists, admin screens, email.

## Requester's acceptance notes

- From the list, a shopper can open any product's details page.
- Adding a product shows the confirmation and updates the cart count.
- Adding the same product twice gives one cart row with the combined quantity.
- The cart page shows correct unit prices, quantities, subtotals and total.
- Quantity changes and removals update all totals immediately.
- The cart survives a page refresh.
- An empty cart shows the empty message and the browse button.
- Load and save failures show the error message and Retry.
- A product line never goes above 10.

## Not decided (agents must not choose)

- Frontend and backend stack, and database: decided at CP-03.
- Visual design (colours, fonts, spacing): no design source. A3 proposes a baseline for CP-02.
