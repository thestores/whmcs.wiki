# TheSSLStore Plugin for WHMCS

Sell SSL certificates from your own WHMCS, under your own brand, at your own prices.

The TheSSLStore Plugin connects WHMCS to your TheSSLStore partner account. Your clients order and pay in WHMCS like for any other product. The plugin buys the certificate from TheSSLStore, guides your client through setup and domain validation, and delivers the certificate. After that it takes care of reissues, renewals and reminders, so you don't have to do them by hand.

TheSSLStore sells certificates of the major certificate authorities: DigiCert, Sectigo (Comodo), GeoTrust, Thawte and RapidSSL. See [About TheSSLStore](About-TheSSLStore).

**Latest version:** 2.12.0 (18 December 2026). Download `TheSSLStore_Plugin_2.12.0.zip` from the [releases on GitHub](https://github.com/thestores/whmcs/releases).
**Requires:** PHP 8.1+ and WHMCS 8.6+, works with WHMCS 9.x ([Requirements](Requirements)).

![TheSSLStore Plugin dashboard](https://raw.githubusercontent.com/wiki/thestores/whmcs/images/dashboard.png)
*The plugin dashboard: certificates in progress, sales and margin, and the health of the scheduled jobs.*

## Where do you want to start?

| You are... | Start here |
|----------|-----------|
| **New to the plugin** and want to sell your first certificate | 1. [How It Works](How-It-Works) (5-minute read)<br>2. [Quick Start](Quick-Start) (install, connect, price and test in about 15 minutes)<br>3. [Best Practices](Best-Practices) |
| **Moving from the old TheSSLStore WHMCS module** (thesslstorefullv2) | 1. [Migration from the Legacy Module](Migration-from-the-Legacy-Module)<br>2. [Best Practices](Best-Practices) |
| **New to TheSSLStore** and want to know what the partner account gives you | [About TheSSLStore](About-TheSSLStore) |
| **Running it day to day** and looking for an answer | [Troubleshooting](Troubleshooting), [Settings](Settings), or the topic in the sidebar |
| **Not sure what a word means** (order, service, DCV, SAN, token) | [Glossary](Glossary) |

## What the plugin takes care of for you

- **Catalogue and prices.** It imports TheSSLStore products into WHMCS and keeps your prices above your partner cost with an automatic margin, a minimum profit, rounding and below-cost alerts. See [Pricing](Pricing).
- **The whole certificate journey.** Purchase on payment, a guided setup form for your client, every validation method (e-mail, DNS, HTTP/HTTPS file), automatic delivery, reissues, renewals and expiry reminders. See [Certificate Lifecycle](Certificate-Lifecycle).
- **Less support work.** Clients check validation, download every certificate format and reissue on their own. On cPanel hosting, [AutoInstall SSL](AutoInstall-SSL) installs and reissues certificates by itself.
- **More than SSL.** [ACME and Automate](ACME-and-Plan-Automate) subscriptions, [S/MIME](S-MIME-Certificates), [code signing](Code-Signing), [document signing](Document-Signing), [X9 PKI for TLS](X9-PKI), [CodeGuard](CodeGuard) website backup, [mark certificates (VMC / CMC)](Mark-Certificates) and [HackerGuardian PCI scanning](HackerGuardian-PCI).
- **Safe testing.** A **Sandbox** mode sends every request to the TheSSLStore sandbox, so you can rehearse orders without real purchases. See [Settings - API](Settings-API).
- **Visibility.** A [dashboard](Dashboard), [reports](Reports-and-Statistics), a certificate log per order, and e-mail alerts when something needs you.

## Need help?

- Check [Troubleshooting](Troubleshooting) first.
- The **Help** panel on the plugin dashboard shows the TheSSLStore support contacts: support@thesslstore.com, phone 727-388-4240.
- **Send report** on the dashboard e-mails the plugin's activity log and your system details to TheSSLStore support (apisupport@thesslstore.com), so they can help you faster.
