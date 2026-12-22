# Cancellation, expiry and revocation

Every order ends at some point: the client cancels, you terminate an unpaid service, the certificate expires without renewal, or the certificate authority revokes it. This page explains what the plugin does in each case, so the WHMCS service and the TheSSLStore order always end together and you do not keep paying for orders nobody uses. It is stage 9 of the [certificate lifecycle](Certificate-Lifecycle).

## Recommended setup

- Keep **Cancel Vendor Order On Terminate** on in [Settings > General](Settings-General) (the default). Terminating a service in WHMCS then cancels the order at TheSSLStore too. Turn it off only if you cancel orders in your TheSSLStore partner account by hand.
- Set **Terminate after X days** in WHMCS (**System Settings > Automation Settings**). The plugin itself never terminates unpaid certificates.

## Cancellation

| Who | How |
|-----|-----|
| Client | **Cancel Certificate** on the service page. The dialog warns that an issued certificate stops working and cannot be used again. With **Clients Cancel Certificates At Once** off in [Settings > General](Settings-General), the button opens the WHMCS cancellation request instead, and the order is cancelled when the service is terminated. |
| Admin | **Cancel Order** in the module buttons of the service (see [Admin Service Tab](Admin-Service-Tab)). |
| WHMCS termination | Terminating the service (by hand or by WHMCS's **Terminate after X days**) cancels the order at TheSSLStore when **Cancel Vendor Order On Terminate** is on. |

The plugin sends the cancellation request to TheSSLStore. When TheSSLStore accepts the request without an error, the cancellation is done:

- the service is set to Cancelled;
- the stored private keys are removed (the key kept for **Install on server** and the AutoInstall copy);
- no more renewal invoices or client actions are possible: downloads, reissue and validation are turned off, and the client page says the certificate is no longer available.

A certificate that was bought but never configured (the client did not enter the details yet) is cancelled the same way.

> **Tip** - Whether and how much money TheSSLStore returns to your partner account is between you and TheSSLStore; the plugin does not track it.

Subscriptions (ACME, Automate) have their own rules, for example a subscription whose auto-renewal was stopped cannot be cancelled early. See [ACME and Automate](ACME-and-Plan-Automate#cancellation).

## Expiry and revocation (automatic)

The order status sync also notices when an order ends at TheSSLStore:

| Event | What the plugin does |
|-------|---------------------|
| Certificate expired and not renewed | The service is terminated; the client gets "Certificate Expired". |
| Certificate revoked by the certificate authority | The service is cancelled (no more invoices, reissue or renewal); the client gets "Certificate Revoked". |

Both are written to the WHMCS Activity Log.

## Common questions

**I terminated a service by mistake.** With Cancel Vendor Order On Terminate on, the TheSSLStore order was cancelled too and cannot be reopened. The client needs a new order.

**Can a client revoke a certificate from the client area?** The client can cancel the order (**Cancel Certificate**). Revocation for other reasons (for example a compromised key) is handled by TheSSLStore support.

**What happens to a cancelled certificate's history?** The service, its Certificate Log entries and the client's certificates-by-domain history stay in WHMCS.

## Related pages

- [Renewals](Renewals#unpaid-renewals)
- [Admin Service Tab](Admin-Service-Tab)
- [Settings > General](Settings-General)
