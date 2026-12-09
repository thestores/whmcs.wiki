# Import existing orders

## What this is for

Maybe you ordered certificates for clients directly in your TheSSLStore partner account before you had the plugin, or by hand for a special case. Those clients can't see their certificates in WHMCS, and nobody reminds them to renew. The **Import** page (**More > Import**) fixes that: each TheSSLStore order becomes a WHMCS service of the client you choose. From then on the plugin syncs, renews and reissues it like any other service, and the renewal revenue stays in your WHMCS.

You can import one order at a time, or many from a CSV file.

> **Moving from the old TheSSLStore WHMCS module?** Don't use Import for that. The [migration](Migration-from-the-Legacy-Module) moves everything at once, including settings and subscriptions.

![Import page](https://raw.githubusercontent.com/wiki/thestores/whmcs/images/import.png)
*Single order and From CSV tabs, with the CSV template download.*

## Before you import

- **The product must be imported first.** The TheSSLStore product of the order must be a WHMCS product of the plugin ([Products](Products)). Otherwise the import of that order fails with a log entry.
- **The API must be connected** (setup wizard finished).
- **Use the same mode as the order.** An order placed in the TheSSLStore sandbox can only be imported while the plugin runs in sandbox mode, and a live order only in live mode ([Settings – API](Settings-API)).
- An order that is already linked to a WHMCS service is not imported again.

## How to import a single order

1. Open the **Single Order** tab.
2. Enter the **Order ID**: the TheSSLStore order ID of the certificate. For services the plugin ordered, the same number is shown as **TheSSLStore Item ID** on the [admin service tab](Admin-Service-Tab).
3. Choose the **Client**.
4. Optional: **Attach To Existing Service ID** - the ID of an existing service of that client (with a TheSSLStore Plugin product) to link the order to, instead of creating a new service.
5. Choose the **Payment Method** of the new service.
6. **Generate Invoice**: on creates an invoice for the service (without sending the invoice e-mail); off imports it without an invoice. **Recommended: off** for orders the client already paid you for.
7. Click **Import**.

## How to import from CSV

1. Open the **From CSV** tab and click **Download CSV Template**.
2. Fill in one row per order. The columns are:

   | Column | Content |
   |--------|---------|
   | API order ID | The TheSSLStore order ID. |
   | Customer ID | The WHMCS client ID. |
   | Payment method | The system name of the WHMCS payment method, for example `banktransfer`. |
   | Service ID | Optional: an existing service to attach the order to. |

   Example:

   ```csv
   API order ID,Customer ID,Payment method,Service ID
   1234567,12,banktransfer,
   1234568,15,paypal,301
   ```

3. Choose the file, set **Generate Invoice**, and click **Import**.

## After the import

- "Import completed successfully", or "Errors occurred during import, please check logs for details": open [Logs](Certificate-Log-and-Logs) and search for the order ID.
- Open an imported service and check the [admin service tab](Admin-Service-Tab): order ID, status and validity. Click **Sync Certificate** if anything looks out of date.
- Check the billing cycle, price and next due date of the new service in WHMCS before its first renewal.
- The client does not get a "Configuration Required" e-mail for an imported order.

## Common questions

**The import says the product is not found.** Import the TheSSLStore product on the [Products](Products) page first, then import the order again.

**Will the client be invoiced again straight away?** Not if you leave **Generate Invoice** off. The next invoice is the normal renewal invoice before the order ends; check the next due date of the imported service so that it matches the order's end.

**Can I import an order into a service that already exists?** Yes: enter its ID in **Attach To Existing Service ID** (or the Service ID column of the CSV).

**The order was placed with the old TheSSLStore WHMCS module.** Use the [migration](Migration-from-the-Legacy-Module) instead: it also takes over the WHMCS services, contacts and settings of the old module.

## Related pages

- [Products](Products)
- [Admin Service Tab](Admin-Service-Tab)
- [Renewals](Renewals)
