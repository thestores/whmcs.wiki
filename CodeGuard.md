# CodeGuard

CodeGuard is a website backup service: it keeps copies of your clients' websites so they can restore them when something goes wrong. TheSSLStore sells it in several plans (Basic, Professional, Business, Premium and Team), and the plugin sells it from your TheSSLStore partner account next to your certificates.

Import the CodeGuard plans you want on the [Products](Products) page like any other product.

## How it works for the client

- When WHMCS creates the service, the plugin orders the licence right away from the client's name and e-mail address; there is nothing for the client to fill in. The client gets "CodeGuard Licence Ready".
- The service page shows the licence status, product, subscription period and contact, the licence figures (storage, backup period, last backup) and **Open CodeGuard dashboard**. The client adds their websites inside the CodeGuard dashboard. The client can change the contact.
- If ordering the licence failed, the service waits and the client page offers to order again.

## Renewal

A CodeGuard licence is billed like a subscription, as [ACME and Automate subscriptions](ACME-and-Plan-Automate) are:

- TheSSLStore renews the licence by itself on its renewal date and charges your partner account until the licence is deleted.
- The service's next due date follows the licence's renewal date at TheSSLStore.
- The renewal invoice is created by the subscription settings in [Settings > Automated SSL](Settings-Automated-SSL) (Renewals, Subscription Billing).
- **Paid:** nothing more to do; TheSSLStore renews the licence itself, the plugin makes no call to TheSSLStore.
- **Not paid:** the day before the renewal date the plugin deletes the licence at TheSSLStore, so you are not charged for another period, terminates the service and cancels the open renewal invoice (WHMCS 9: with a credit note, as the admin's Cancel does).

## Plan changes, suspension and termination

Importing CodeGuard products adds WHMCS upgrade paths from each plan to every dearer plan, so clients can move up a plan. Plan changes, suspension (and unsuspension) and termination are carried out at TheSSLStore. Terminate deletes the licence.

## Admin service tab

The [module tab](Admin-Service-Tab) shows the TheSSLStore order, the licence status, the subscription period, the contact and the licence figures.

## From the legacy module

CodeGuard licences of the legacy TheSSLStore WHMCS module are taken over by the [migration](Migration-from-the-Legacy-Module) and continue as described above.

## Related pages

- [Other Products](Other-Products)
- [Settings > Automated SSL](Settings-Automated-SSL)
- [Renewals](Renewals)
