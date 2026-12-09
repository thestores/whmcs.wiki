# How it works

This page tells the story of one certificate, from the moment your client pays until it is renewed or cancelled. Read it once before you sell: it explains why most settings exist, and it answers the questions resellers ask most often in their first weeks.

> **Two ideas to remember**
> 1. **The certificate is bought the moment WHMCS creates the service.** TheSSLStore charges your partner account right then, before your client has entered any details.
> 2. **Renewals count from the end of the order, never from the certificate's own expiry date.** An order (1, 2 or 3 years) is covered by several shorter certificates, each reissued inside the order.

## The story of one SSL certificate

**1. Your client orders and pays.** They pick a product in your WHMCS cart, choose 1, 2 or 3 years and, where offered, extra domains (SANs). WHMCS creates the invoice.

**2. WHMCS creates the service, and the plugin buys the certificate.** When the invoice is paid, WHMCS creates the service (the product's **Auto Setup** decides when). At that moment the plugin buys the certificate from TheSSLStore, without any details yet. TheSSLStore charges your partner account now, and the plugin stores a **certificate token** for the order. Your client gets the "Configuration Required" e-mail.

> **Watch out** If Auto Setup is "as soon as an order is placed", you pay TheSSLStore for orders your client never pays. Imported products start with "after the first payment"; keep it that way.

**3. Your client configures the certificate.** In your client area they paste a CSR (or let the plugin generate one), add the extra domains and choose how to prove each domain is theirs. See [Client Area](Client-Area).

**4. The certificate authority validates.** DigiCert or Sectigo checks each domain by e-mail, DNS record or a file on the website, and for OV/EV certificates the organization too. See [Domain Validation](Domain-Validation).

**5. The plugin delivers.** Every 5 minutes the **Order status sync** job asks TheSSLStore what changed. As soon as the certificate is issued, the plugin stores it, e-mails it to your client and shows the download buttons. On cPanel hosting, [AutoInstall SSL](AutoInstall-SSL) also installs it.

**6. Reissues during the order.** Certificates today are valid for a shorter time than the order your client paid for. Inside the order, the certificate is reissued at no cost as often as needed: when it nears its end, when the client changes server or key, or adds domains. Your client gets a "Reissue" reminder, and AutoInstall services reissue on their own.

**7. The order ends, and it renews.** Up to 30 days before the **order** ends, the plugin creates the renewal invoice. Why at most 30? A certificate authority carries over no more than 30 days of the old certificate into the new one, so a client who renewed earlier would lose the difference.
- **Paid:** the plugin renews with the same details (CSR, domains, contacts), and your client gets "Certificate Autorenewed".
- **Not paid:** WHMCS terminates the service with its own "Terminate after X days" rule, and the plugin cancels the order at TheSSLStore.

See [Renewals](Renewals) for the details.

**8. Cancellation, expiry, revocation.** If your client or you cancel, the plugin sends the cancellation to TheSSLStore and closes the service. If a certificate expires without renewal, or the certificate authority revokes it, the sync notices and closes the service too.

## The other lane: subscriptions

ACME and Automate products are **yearly subscriptions** instead of certificate orders. Your client's own ACME client (ACME) or the AutoInstall SSL agent (Automate) requests the certificates inside the subscription.

The big difference: **TheSSLStore renews a subscription and charges your account on the renewal date by itself.** So the money must reach you **before** that date. The plugin creates the renewal invoice early, and if it is still unpaid when due, cancels the subscription before it renews, so you are never charged for a year your client did not pay. See [ACME and Automate](ACME-and-Plan-Automate).

## Who does what

| Step | Your client | You | The plugin (automatically) |
|------|------------|-----|---------------------------|
| Order and pay | Orders, pays | Sets products and prices | |
| Purchase | | Keeps the partner account funded | Buys the certificate on service creation |
| Configure | Enters CSR, domains, method | Can help from the admin tab | Places the order details at TheSSLStore |
| Validate | Approves e-mail, adds DNS record or file | Can change the method | Rechecks, shows the details |
| Deliver | Downloads, installs | | Stores, e-mails, installs (AutoInstall) |
| Renew | Pays the renewal invoice | Chooses renewal settings | Invoices, reminds, renews |

## Live and Sandbox

Everything above happens in **Live** mode. In **Sandbox** mode ([Settings - API](Settings-API)) the same steps run against the TheSSLStore sandbox with your sandbox Partner Code and Auth Token: no real orders and no charges. Use it to rehearse, then switch back to Live before you sell. See [About TheSSLStore](About-TheSSLStore#the-sandbox).

## What runs in the background

All automatic work is done by scheduled jobs started by **one cron line every 5 minutes**. Without that line, certificates arrive late and renewals are not invoiced. See [CRON Jobs](CRON-Jobs).

## Related pages

- [Quick Start](Quick-Start) - set everything up and run a test order
- [Certificate Lifecycle](Certificate-Lifecycle) - every stage in detail, with statuses
- [Renewals](Renewals) - invoices, reminders and unpaid renewals
- [About TheSSLStore](About-TheSSLStore) - your partner account and the sandbox
- [Glossary](Glossary) - the words used in this wiki
