# Ordering and configuration

This page covers the first three stages of the [certificate lifecycle](Certificate-Lifecycle): the client orders and pays, the plugin buys the certificate from TheSSLStore, and the client tells it what to secure. Getting these right saves you most support tickets: a clear order form, the CSR generator switched on and sensible contact settings mean the client can finish the setup alone in a couple of minutes.

## Recommended setup

- Keep the product's **Auto Setup** on **Automatically setup the product as soon as the first payment is received**. This is what the plugin sets on import.
- Switch on **Enable CSR Generator** in [Settings > SSL Certificates](Settings-SSL-Certificates), so clients who do not know what a CSR is can still finish the order. It is **off by default**.
- For DV products, consider using the client's details as administrative and technical contact automatically (also in Settings > SSL Certificates): a DV certificate needs no organization data.
- Keep a buffer on the balance of your TheSSLStore partner account and set the low balance warning in [Settings > Finance](Settings-Finance). The purchase happens on service creation; without funds it fails.

## 1. Order and payment

The client orders the product in the WHMCS cart, chooses the billing cycle (1, 2 or 3 years) and, where offered, additional domains (SANs). For DigiCert FLEX products the client also chooses the **Main domain**: a standard domain or a wildcard domain (priced extra). WHMCS creates the invoice. When the client pays, WHMCS creates the service according to the product's **Auto Setup** setting.

> **Default** - Imported products use **Automatically setup the product as soon as the first payment is received**. You can change it per product on the [Products](Products) page.

> **Watch out** - "As soon as an order is placed" buys the certificate from TheSSLStore before the client has paid, so your balance pays for orders that may never be paid.

## 2. The plugin buys the certificate

When WHMCS creates the service ("Module Create"), the plugin:

1. Buys the certificate from TheSSLStore **at once, without its details**. TheSSLStore charges your partner account now, and the plugin receives a **certificate token**.
2. Sets the service to **Awaiting Configuration**.
3. E-mails the client "Configuration Required" with the link to the configuration page.

Why buy first? The order number and token exist straight away, so the client can complete the order wherever is easiest for them, and the price you paid is fixed.

**The certificate token.** It is shown to the client and on the [admin service tab](Admin-Service-Tab). With it, the client can complete the order in cPanel, Plesk and other plugins that accept the token instead of the WHMCS client area: those plugins submit the details, validate the domains and install the certificate. The client page asks them to keep it private, because anyone who has it can manage the certificate.

**If the purchase fails** (for example your balance is too low), nothing is stored, WHMCS keeps the service **Pending** and shows the error. Top up and click **Module Create** on the service again. The low balance warning in [Settings > Finance](Settings-Finance) helps you avoid this.

## 3. The client configures the certificate

The client opens the service in the client area (see the screenshots on [Client Area](Client-Area#step-by-step-an-ssl-certificate)) and follows the four steps shown at the top: **Order paid**, **Enter details**, **Validate domain**, **Certificate issued**. In **Enter details** they choose:

- **How to install** (only when the client has a cPanel hosting service with you):
  - **Autoinstall (via cPanel)** - the plugin creates the CSR, validates where possible and installs the certificate. cPanel/WHM only; see [AutoInstall SSL](AutoInstall-SSL).
  - **Manual Enrollment** - works with any server; the client pastes a CSR or lets the plugin generate one, and installs the certificate themselves.
- **CSR** - paste their own, or tick **Generate CSR automatically** and enter the common name. The generate option appears only when the **CSR generator** is enabled in [Settings > SSL Certificates](Settings-SSL-Certificates). Without it, a client without a CSR cannot submit the form.
- **Additional domains (SANs)**, up to the number paid for. A note says whether the www name of the main domain is included automatically or must be added. On single-domain products without SANs (for example RapidSSL or PositiveSSL) the certificate authority adds the www name (or the name without www) by itself.
- **Domain validation method** per domain: the methods the product offers at TheSSLStore, which differ between DigiCert and Sectigo brands. See [Domain Validation](Domain-Validation#the-methods).
- **Validation scope** - only for single-domain DigiCert products, and only when you switch on **Let clients choose the DCV scope** in [Settings > SSL Certificates](Settings-SSL-Certificates) (off by default): whether DigiCert validates the base domain (one validation also covers the names under it) or only the exact name ordered.
- **Signature algorithm** - only for DigiCert OV and EV products: SHA-256 (recommended) or SHA-384. With an ECC key the certificate authority always signs with SHA-384.
- **Contacts**: the administrative contact, and for OV/EV the organization: one of the client's saved organizations, or a new one (see [Organizations](#organizations-ov-and-ev)).
- **Web server** - only when you ask for it in Settings; it does not change the certificate.
- The **subscriber agreement** of the certificate authority, when required.

On submit, the plugin completes the order at TheSSLStore and the service moves to validation. For OV and EV certificates the client also gets the "Organization Validation Required" e-mail. Your own code can react through the hook described in [Customization](Customization#hooks).

### Organizations (OV and EV)

Every client has their own list of organizations.

- On an OV or EV order the form offers the client's saved organizations, or **Add a new organization** with the organization details (name, assumed name, division, DUNS, address, phone) and the organization contact. A new organization is saved to the client's list for the next order.
- Clients manage the list on **My Organizations** in the client area (see [Client Area](Client-Area#ssl-summary-and-menu)).
- **DigiCert OV and EV products:** the organization is created at DigiCert through TheSSLStore the first time it is used, and later orders refer to it, so DigiCert does not need the same details again for every order. Sandbox and live organizations are kept apart. For **Sectigo and the other brands**, the organization details are sent with each order.
- Admin area: the client summary page (*Clients > View/Search Clients > the client*) has an **OV / EV organizations** box with the client's list (with the **DigiCert ID** and the validations of each organization) and a **Remove** button per organization. Removing it takes it off the client's list only; it stays at DigiCert. With **Link a DigiCert organization** you add an organization that already exists at DigiCert to the client's list by its ID.
- Organizations the client used with the old TheSSLStore WHMCS module are taken over the first time the client's list is read.

### The private key of a generated CSR

When the plugin generates the CSR, the next page says "Your certificate order has been submitted" and offers **Download Private Key**.

> **Watch out** - The key can be downloaded **within one hour, in the same browser session**, and only for this service. Tell your clients to save it right away. The plugin also keeps an encrypted copy, used only for **Install on server** on your cPanel servers, and deletes it when the service is cancelled or terminated.

## Clients who do not finish

The dashboard lists services still awaiting configuration under **Needs your attention**, with **View orders**, so you can remind those clients. The certificate is already paid for at TheSSLStore, so a gentle reminder is worth it.

## Common questions

**Can I configure the certificate for the client?** The configuration form is in the client area. You can log in as the client from WHMCS and fill it in, or give the client the certificate token for a plugin that accepts it.

**The client entered a wrong domain - what now?** Let them reissue with a CSR for the right domain (see [Reissue](Issue-Install-Reissue#reissue)). If the certificate authority does not accept the change, contact TheSSLStore support with the order number.

**Why does the form refuse to submit?** Read the message: a CSR without a valid domain, more SANs than paid for, a wildcard name on a non-wildcard product (or on a FLEX product ordered with a standard main domain), no approver address for a domain, the agreement not accepted, or no CSR while the generator is off. More in [Troubleshooting: Orders and Validation](Troubleshooting-Orders-and-Validation).

## Related pages

- [Domain Validation](Domain-Validation)
- [Issue, Install and Reissue](Issue-Install-Reissue)
- [Settings > SSL Certificates](Settings-SSL-Certificates)
