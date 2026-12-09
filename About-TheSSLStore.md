# About TheSSLStore

The TheSSLStore Plugin is the WHMCS side of your partnership with TheSSLStore. This page explains, for a WHMCS host, what TheSSLStore provides, what you need from your partner account, and how the plugin uses it.

## What TheSSLStore is for you

TheSSLStore is a reseller of digital certificates and website security products. As a TheSSLStore partner (reseller) you buy those products at your partner cost and sell them to your own clients under your own brand and prices.

Through TheSSLStore you sell certificates of the major certificate authorities:

| Certificate authority | Brands you will see in the catalogue |
|-----------------------|--------------------------------------|
| DigiCert | DigiCert, GeoTrust, Thawte, RapidSSL |
| Sectigo | Sectigo, Comodo (for example PositiveSSL, EssentialSSL, InstantSSL) |

The certificate authority validates and issues the certificate. TheSSLStore places the order, and the plugin does everything in between for you and your clients.

## Your partner account

The plugin works with one TheSSLStore partner account. From that account you need:

| What | Where it goes in the plugin | Notes |
|------|-----------------------------|-------|
| **Partner Code** and **Auth Token** | **Live Partner Code** and **Live Auth Token** in [Settings - API](Settings-API) (or the [setup wizard](Setup-Wizard)) | Found in the API settings of the TheSSLStore partner area. Keep the Auth Token secret: whoever has it can order on your account. |
| Sandbox **Partner Code** and **Auth Token** | **Sandbox Partner Code** and **Sandbox Auth Token** | Optional. Separate test credentials for the TheSSLStore sandbox. |
| Funds | - | Every order is paid from your account. Your costs are in USD. |

Once saved, a token is never shown again in the plugin; the field shows `************`.

## How the plugin uses your account

| The plugin... | When |
|---------------|------|
| reads the product catalogue and your costs | on import, in the nightly [catalogue sync](Catalogue-Sync) and in the daily price update |
| places the order | when WHMCS creates the service, that is after your client paid (see [How It Works](How-It-Works)) |
| submits the CSR, domains, contacts and validation method | when your client (or you) completes the setup form |
| checks the order status, validation and issued certificate | every 5 minutes, through the [cron](CRON-Jobs) |
| reissues, renews and cancels | when your client, you or the renewal rules ask for it |
| reads your balance | every hour, for the low-balance warning in [Settings - Finance](Settings-Finance) |

The Finance settings page shows the balance as TheSSLStore reports it, and whether your account is prepaid, works on credit or is paid by monthly invoice.

> **Watch out** The plugin buys at the moment WHMCS creates the service. Keep a buffer on the account: when the funds run out, the purchase is refused and your client's service waits as Pending until you top up and run **Create** again.

## The sandbox

TheSSLStore runs a sandbox: a test copy of its ordering system. Orders placed there are not real and are not charged.

- To use it, enter the sandbox Partner Code and Auth Token and set **Operation Mode** to **Sandbox** in [Settings - API](Settings-API). The connection test then reports "TheSSLStore API (sandbox): connected".
- In Sandbox mode **every** request of the plugin goes to the sandbox, also for real clients' orders. Use it while your products are hidden, cancel the test services before you switch back, and set **Operation Mode** to **Live** before you sell.
- The sandbox is for rehearsing the flow. A real low-cost order in Live mode is the only way to see real validation and a real certificate.

See [Quick Start](Quick-Start#step-8-place-a-test-order-5-min-plus-validation-time).

## What you can sell through the plugin

All of these can be imported on the [Products](Products) page:

| Product line | What it includes | Page |
|--------------|------------------|------|
| TLS/SSL certificates | More than 80 products: DigiCert (Basic, Secure Site, Secure Site Pro, Standard, EV, multi-domain, wildcard, FLEX), GeoTrust (QuickSSL Premium, True BusinessID, DV FLEX), Thawte (SSL123, SSL Web Server), RapidSSL, Sectigo (DV, OV, EV, multi-domain/UCC, wildcard), Comodo (PositiveSSL, EssentialSSL, InstantSSL, Elite, Enterprise SSL) | [Products](Products) |
| X9 PKI for TLS | Sold by TheSSLStore as a single-domain certificate for now | [X9 PKI for TLS](X9-PKI) |
| ACME subscriptions | Sectigo and PositiveSSL DV ACME | [ACME and Automate](ACME-and-Plan-Automate) |
| Automate subscriptions | RapidSSL and GeoTrust Automate (also wildcard), installed by AutoInstall SSL | [ACME and Automate](ACME-and-Plan-Automate) |
| S/MIME | Sectigo/Comodo Personal Authentication (Basic, Pro, Enterprise), DigiCert Class 1 S/MIME and Client Premium | [S/MIME Certificates](S-MIME-Certificates) |
| Code signing | DigiCert, Sectigo and Comodo, standard and EV | [Code Signing](Code-Signing) |
| Document signing | DigiCert, for individuals or organizations | [Document Signing](Document-Signing) |
| CodeGuard | Website backup: Basic, Professional, Business, Premium, Team | [CodeGuard](CodeGuard) |
| Mark certificates | DigiCert VMC and CMC | [Mark Certificates](Mark-Certificates) |
| HackerGuardian PCI | PCI compliance scanning | [HackerGuardian PCI](HackerGuardian-PCI) |

The plugin does **not** sell LEI codes, Public IP SSL, SiteLock or cWatch, even where TheSSLStore lists them.

## Support

| What | Contact |
|------|---------|
| TheSSLStore support | support@thesslstore.com, phone 727-388-4240. Both are also shown in the **Help** panel on the plugin [dashboard](Dashboard). |
| Activity report | **Send report** on the dashboard e-mails the plugin's activity log and your system details to apisupport@thesslstore.com. |
| A failed migration | **Download error report** on the Migration page and send it to TheSSLStore support. See [Migration from the Legacy Module](Migration-from-the-Legacy-Module). |
| Plugin releases | [github.com/thestores/whmcs/releases](https://github.com/thestores/whmcs/releases). The plugin checks there once a day; see [Updating the Module](Updating-the-Module). |

## Related pages

- [How It Works](How-It-Works)
- [Quick Start](Quick-Start)
- [Settings - API](Settings-API)
- [Glossary](Glossary)
