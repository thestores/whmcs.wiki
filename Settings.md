# Settings

Settings decide how the plugin behaves for you and your clients: what you charge, how the client is guided through the order, when renewal invoices go out, and what is logged. You find them in **Addons > TheSSLStore Plugin > Settings**. The menu on the left has nine screens.

Most defaults are safe, but a few have real consequences for your money or your clients. Go through **Set these first** once, before you sell your first certificate.

## Set these first

| # | Where | What to check | Why it matters |
|---|-------|---------------|----------------|
| 1 | [API Settings](Settings-API) | **Operation Mode** = Live, with your live Partner Code and Auth Token | In Sandbox mode every order goes to the TheSSLStore sandbox: nothing real is issued and nothing is charged. Switch to Live before you sell. |
| 2 | [Finance](Settings-Finance) | **Default margin**, **Minimum profit**, **Price rounding** | The Default margin is **0** until you set it. The daily price update then prices every automatic product at your cost, so you earn nothing. Set it **before** you import products. |
| 3 | [SSL Certificates: Renewals](Settings-SSL-Renewals) | **Create Automatic Renewal Invoice** = Yes, **Send Expiration Notifications** (e.g. `30,14,7,1`), the Renew buttons | Reminders are **off** until you enter days. |
| 4 | [SSL Certificates](Settings-SSL-Certificates) | **Enable CSR Generator** = Yes | It is off by default. Clients who don't know what a CSR is then can't finish their order. |
| 5 | [CRON](Settings-CRON) | The cron line is scheduled and the panel says the jobs run | Without cron, nothing is delivered, renewed or repriced. |
| 6 | [Finance: Reseller balance](Settings-Finance#reseller-balance) | A low-balance threshold | Orders stop when your TheSSLStore partner balance runs out. |
| 7 | [Automated SSL](Settings-Automated-SSL) | Only if you sell ACME, Automate (AutoInstall) subscriptions or AutoInstall on cPanel | TheSSLStore charges you for a subscription renewal on the renewal day, whether your client has paid or not. |

> **Tip:** the dashboard shows a **Next steps after module installation** panel with links to the most important of these screens until you have done them.

## The nine screens

| Screen | In one line |
|--------|-------------|
| [API Settings](Settings-API) | Your TheSSLStore partner account: live and sandbox credentials, and the operation mode. |
| [General](Settings-General) | Client area pages, the admin area, and what terminating a service does. |
| [SSL Certificates](Settings-SSL-Certificates) | How clients configure and validate a certificate: CSR generator, subscriber agreement, download formats, client messages. |
| [SSL Certificates: Renewals](Settings-SSL-Renewals) | Renewal invoices, reminders, Renew buttons, and how a paid renewal is placed (the lower half of the SSL Certificates screen). |
| [Automated SSL](Settings-Automated-SSL) | AutoInstall on cPanel, and the renewal of ACME and Automate subscriptions. |
| [Products](Settings-Products) | What the nightly catalogue sync may change by itself. |
| [Finance](Settings-Finance) | Margin and pricing rules, below-cost protection, renewal prices, currency, reseller balance. |
| [Email notifications](Settings-Email-Notifications) | Every plugin e-mail, with an on/off switch. |
| [CRON](Settings-CRON) | The cron line, and how often each job runs. |
| [Logs](Settings-Logs) | What is logged, and a debug mode for one order. |

## How the screens work

- Each screen is one form with a **save bar** at the bottom. It says **Unsaved changes** while you have changed something; **Save changes** stores the form.
- If you try to leave a screen with unsaved changes, the browser asks first.
- Fields that belong to a switch appear only while that switch is on.
- The **?** next to a field explains it in a sentence.
- **Migrated from the legacy TheSSLStore WHMCS module?** Your old settings were copied in. The defaults on these pages are those of a **new** installation.

## Related pages

- [Quick Start](Quick-Start): the first-day path through these screens.
- [Go-Live Checklist](Go-Live-Checklist)
- [Pricing Strategy](Pricing-Strategy) and [Renewals](Renewals): the story behind the Finance and Renewals settings.
