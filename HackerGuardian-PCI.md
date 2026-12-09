# HackerGuardian PCI scanning

Merchants that take card payments must have their internet-facing servers scanned regularly to stay PCI DSS compliant. HackerGuardian PCI scanning (by Sectigo) does these scans and produces the compliance reports. TheSSLStore sells it, and the plugin sells it from your TheSSLStore partner account: the client gets a scan account and runs the scans in the scan control centre.

## The products

| Product | IP addresses to scan |
|---------|---------------------|
| HackerGuardian PCI Scan Control Center | 5 |
| HackerGuardian PCI Enterprise Edition | 20 |

Import the ones you want on the [Products](Products) page; they appear there under the names TheSSLStore gives them. The term follows the billing cycle of the service, within the terms TheSSLStore lists for the product.

## Who it is for

- Clients who run an online shop or another payment page on their own servers and are asked by their bank or payment provider for PCI scan reports.
- The client adds the IP addresses to scan themselves, in the scan control centre. Nothing is installed on their servers through WHMCS.

## What the client does

1. After payment the client gets "HackerGuardian PCI Configuration Required" and opens the service.
2. They enter the **Organization** the scans are for: name, address, city and country (phone, second address line, state / region and postal code optional).
3. They enter the **Administrator** of the scan account: title, first and last name, e-mail and phone. Notices from the scanning service go to this e-mail address.
4. **Create scan account**. The account is created at once.

> **Watch out** - The organization name can have only one scan account at the scanning service. Once used, the name cannot be used for another account, also not after a cancellation or refund. If the name is already taken, the client sees: "An organization with this name already has a scan account at the scanning service". Ask clients to check the name before they submit.

## After the order

- The client gets "HackerGuardian PCI Scan Account Ready" with the sign-in page and the username. The e-mail does not contain the password.
- The service page shows **Scan control centre login**: the **Username** and the **Password** (with **Show** and **Copy**), the **Sign-in page** and **Open scan control centre**. The client can change the password after signing in.
- The **Scan account** card shows the organization, the administrator and the **Scanning period**.
- In the scan control centre the client adds the IP addresses to scan, runs the scans and gets the PCI compliance reports.

TheSSLStore hands out the login only once, when the account is created. The plugin keeps it encrypted with the order and shows it to the client and to you. If no login came with the order, the client page says "The login was not received with the order. Please contact support."

The service's next due date follows the end of the scanning period.

## Admin service tab

The [module tab](Admin-Service-Tab) shows:

| Field | Meaning |
|-------|---------|
| Configuration Status | Whether the client has created the scan account. |
| TheSSLStore Order | The order at TheSSLStore. |
| Vendor Status | The status of the scan account, with when it was ordered and last read. |
| Organization | The organization of the scan account. |
| Administrator | Name and e-mail of the administrator. |
| Scanning Period | Start and end of the scanning period. |
| Scan Control Centre Login | The username, the password (click to show) and the sign-in page. |

## Renewal

> **Watch out** - A scan account is **not renewed automatically**. When the client pays the renewal invoice, the plugin keeps the account and its login, and writes an error to the module log: "the scan account can not be renewed automatically yet". Renew the account with TheSSLStore by hand. The client page has no **Renew** button for these services.

## Cancellation

Cancelling the order (**Cancel Order**, or a termination with **Cancel Vendor Order On Terminate** on) cancels the order at TheSSLStore. The organization name stays registered at the scanning service (see above).

## E-mails

| E-mail | When |
|--------|------|
| HackerGuardian PCI Configuration Required | The service was paid and the client must create the scan account. |
| HackerGuardian PCI Scan Account Ready | The scan account was created. Contains the sign-in page and the username, not the password. |

See [Email Templates](Email-Templates).

## Common questions

**Where does the client enter the IP addresses?** In the scan control centre, after signing in. The plugin does not ask for them.

**The client lost the password. Where is it?** On the service page in the client area and on the admin service tab. If the client changed it in the scan control centre, the plugin does not know the new one; they manage it there.

**Are PCI orders of the legacy TheSSLStore WHMCS module migrated?** No. The [migration](Migration-from-the-Legacy-Module) lists them as not supported.

## Related pages

- [Other Products](Other-Products)
- [Email Templates](Email-Templates)
- [Admin Service Tab](Admin-Service-Tab)
