# Mosaic Kitchen

A restaurant menu and ordering prototype built in a single HTML file. Diners can browse cuisines, adjust quantities and review an order total in rupees.

## Try the cart

Open [index.html](index.html) locally. Select Masala Dosa twice. At ₹89 per serving, the cart should show two items and ₹178. Remove one serving to check that the total returns to ₹89.

## How it works

- `renderTabs` and `renderMenu` build the menu from the dish data.
- `addToCart` and `changeQty` update the quantity for a dish ID.
- `updateCartUI` recalculates the item count and total after each change.

The checkout form displays a local confirmation. It does not send an order to a restaurant or process payment.
