# Coffee O'Clock — : Online ordering and delivery tracking
 Builds on staff access, menu, and inventory from the earlier
milestones. Customers can browse available menu items, place a home-delivery
order, pay cash on delivery, and track progress using their order code and
phone number. Staff can review recent orders and advance them through the
delivery statuses. The customer and staff screens use larger text and
responsive layouts.

## Features

- Public online menu with quantity selection and delivery checkout.
- Menu search and category filters, with a live basket count and estimated
  subtotal that updates as customers choose items.
- Local food photographs for menu items; photo sources and license                                          details are listed in `assets/images/menu/ATTRIBUTION.md`.
- Server-calculated order totals and a saved item/price snapshot for each
  order.
- Cash-on-delivery orders; online payments are not included.
- A unique order code and private tracking lookup that also requires the
  customer's phone number.
- Staff order list with validated status progression: received, confirmed,
  preparing, out for delivery, delivered, or cancelled.
- Status history visible to the customer in the tracking page.
- Approximate remaining delivery time adjusts to the latest order status;
  customers can refresh tracking for the latest estimate.
- Staff can edit sample menu details, prices, current stock levels, units, and
  reorder points before using the system with real cafe data.
- Seven-day sales overview for delivered orders, including net sales and coupon
  savings.
- Staff-managed percentage and fixed-value coupons, plus the seeded
  `WELCOME10` first-order demo code.
- Customer accounts with private order history and loyalty points. Delivered
  orders earn 1 point per ৳100; 100 points redeem for ৳10, up to 20% of the
  discounted subtotal.
- Table reservation requests with a 24-guest capacity per hourly slot, plus
  staff confirmation and cancellation controls.
- Staff-configured menu recipes that automatically deduct ingredient stock
  when orders are placed and return it if an order is cancelled.
- Existing staff sign-in, menu management, inventory, and stock-purchase
  features.
- Larger text, buttons, form controls, and responsive order/menu layouts.
- Sixteen example cafe menu items and starting stock levels are seeded
  idempotently by `database/schema.sql`. Menu cards use the bundled item
  photos or category illustrations.

## Important scope note

Inventory is deducted only for menu items with staff-configured recipes.
Configure each recipe using the ingredient quantity required for one serving;
items without recipes do not affect stock. Reservations are requests until
staff confirms them. The order form uses cash on delivery and does not connect
to a payment provider.
The menu prices and opening quantities inserted by the schema are
demonstration examples, not verified Coffee O'Clock business data. Review and
correct them before using the system for real cafe operations.

## Run from VS Code with XAMPP

1. Start **MySQL** in the XAMPP Control Panel and leave it running.
2. Open `http://localhost/phpmyadmin`.
3. Import `database/schema.sql` to create or retain the
   shared `coffee_oclock` database and adds the order tables without deleting
   earlier staff, menu, or stock records.
4. Import `database/update-4.sql` to add the new rewards, coupon, reservation,
   recipe, and stock-movement tables. It is safe to import again.
5. Open the `Update-3` folder in VS Code. In a terminal opened in that folder,
   create a staff account if needed:

   ```powershell
   C:\xampp\php\php.exe scripts\create-user.php
   ```

6. Start the website from the `Update-3` folder:

   ```powershell
   C:\xampp\php\php.exe -S 127.0.0.1:8003
   ```

7. Open `http://127.0.0.1:8003/shop.php` for customer ordering.
   Open `http://127.0.0.1:8003/` for staff sign-in and
   `http://127.0.0.1:8003/track-order.php` to track an order.
   `http://127.0.0.1:8003/reserve.php` is the table booking page, and
   `http://127.0.0.1:8003/customer-account.php` manages customer rewards.
   Stop the server with `Ctrl+C` when finished.

Staff must sign in on the same host and port as the running server to manage
orders. Advance each order in sequence: confirm it, mark it preparing, mark
it out for delivery, then mark it delivered. Customers track using the order
code shown after checkout and the same phone number submitted with the order.

The local database defaults are host `127.0.0.1`, database `coffee_oclock`,
user `root`, and a blank password. Configure `COFFEE_DB_HOST`,
`COFFEE_DB_NAME`, `COFFEE_DB_USER`, and `COFFEE_DB_PASSWORD` in the terminal
before starting PHP if your MySQL settings differ.

## Checks

```powershell
C:\xampp\php\php.exe tests\validation-test.php
Get-ChildItem -Recurse -Filter *.php | ForEach-Object {
    C:\xampp\php\php.exe -l $_.FullName
}
```

See `docs/order-flow.md` for the customer order and tracking flow.
