# Glossary

The words used across this wiki, in plain language. When a word has a menu label in the plugin, the label is in **bold**.

| Word | What it means |
|------|---------------|
| **ACME** | A standard protocol that lets software (for example Certbot) request and renew certificates automatically. An ACME subscription gives your client an ACME account. See [ACME and Automate](ACME-and-Plan-Automate). |
| **Approver e-mail** | The address (for example `admin@example.com`) the certificate authority writes to when a domain is validated by e-mail. |
| **Auth Token** | The secret half of your TheSSLStore API credentials, used together with the Partner Code. There is one for Live and one for the sandbox. |
| **Auto Setup** | The WHMCS product setting that decides when WHMCS creates the service. Because the plugin buys the certificate at that moment, "after the first payment" is the right choice. |
| **AutoInstall SSL** | The plugin's automatic installation on cPanel hosting: it creates the key and CSR, validates, installs, reissues and renews. See [AutoInstall SSL](AutoInstall-SSL). |
| **Automate** | A yearly subscription (for example RapidSSL Automate or GeoTrust Automate) where the AutoInstall SSL agent installs and renews the certificate on the client's server. See [ACME and Automate](ACME-and-Plan-Automate). |
| **CA (certificate authority)** | The company that issues the certificate. Through TheSSLStore: DigiCert (with GeoTrust, RapidSSL and Thawte) and Sectigo (including the Comodo brands such as PositiveSSL). |
| **CA bundle** | The intermediate certificates that link the certificate to a trusted root. Servers need it next to the certificate. |
| **CAA record** | A DNS record that lists which certificate authorities may issue for a domain. If it leaves out the product's authority, nothing can be issued. |
| **Certificate** | The file that is installed on the server. Valid for a shorter time than the order; reissued inside it. |
| **Certificate token** | A code for a bought but not yet configured certificate. Your client and you see it on the service until the order details are submitted. |
| **Configurable options** | WHMCS options on a product. The plugin uses them for extra domains (SANs), wildcard SANs and, for code signing, the delivery choice. |
| **Cron** | A scheduled task on your server. The plugin needs one cron line every 5 minutes. See [CRON Jobs](CRON-Jobs). |
| **CSR** | Certificate Signing Request: a block of text made with the private key, containing the domain. The client pastes it, or the plugin's CSR generator makes it. |
| **DCV** | Domain Control Validation: proof that the client controls a domain, by e-mail, DNS record or a file on the website. See [Domain Validation](Domain-Validation). |
| **DV / OV / EV** | Validation levels. DV checks the domain only (minutes). OV also checks the organization, EV checks it more strictly (days). |
| **EAB keys** | External Account Binding: the key pair that connects an ACME client to the ACME account. |
| **Lead (days)** | How many days before the order ends the renewal invoice is created. At most 30. |
| **Margin** | The percentage the plugin adds to your partner cost to calculate the selling price. |
| **Markup** | An extra percentage (or discount) for chosen clients or products, added at checkout. See [Markups](Client-Markups). |
| **Module Create** | The WHMCS action that creates a service at the provider. For this plugin it buys the certificate. |
| **Operation Mode** | **Live** or **Sandbox** in [Settings - API](Settings-API). It decides whether the plugin works with your real TheSSLStore account or with the sandbox. |
| **Order** | What the client paid for: 1, 2 or 3 years of a product. Renewals count from the end of the order. |
| **Partner account** | Your account with TheSSLStore. It pays for every order. See [About TheSSLStore](About-TheSSLStore). |
| **Partner Code** | The public half of your TheSSLStore API credentials, used together with the Auth Token. |
| **Partner cost** | What TheSSLStore charges you for a product and term, in USD. |
| **Payment term** | Days between the creation of a renewal invoice and its due date. |
| **Private key** | The secret half of the certificate. It must stay on the client's server; whoever has it can use the certificate. |
| **Reissue** | A new certificate inside the same order, at no cost: new key, changed domains, or because the old certificate nears its end. |
| **Renewal** | A new order period after the current one ends, paid by the client. |
| **Sandbox** | TheSSLStore's test environment. Orders placed there are not real and are not charged. |
| **SAN** | Subject Alternative Name: an extra domain on the same certificate. "Additional SAN" options let clients buy more. |
| **Service** | The WHMCS record of what the client bought (one per order). The plugin adds its own tab to it. See [Admin Service Tab](Admin-Service-Tab). |
| **Subscription** | A yearly ACME or Automate product that TheSSLStore renews and charges by itself on the renewal date. |
| **Wildcard** | A certificate for all subdomains of one level, written `*.example.com`. Validated by DNS or e-mail only. |

## Related pages

- [How It Works](How-It-Works)
- [Quick Start](Quick-Start)
- [About TheSSLStore](About-TheSSLStore)
