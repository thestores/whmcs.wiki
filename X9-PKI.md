# X9 PKI for TLS

DigiCert X9 PKI for TLS certificates are issued from the X9 Financial PKI, a certificate hierarchy run for the financial industry under ASC X9 rules, separate from the public web PKI that browsers trust. Banks, payment processors and their partners use it for server and mutual TLS between systems that agree to trust the X9 root. The plugin sells X9 PKI like an OV SSL certificate: same order flow, same validation, same files.

## When to sell it

- Your clients connect to banks, card schemes or payment networks that ask for an X9 certificate, often for mutual TLS (client and server authentication).
- Not for public websites: browsers do not trust the X9 root, so visitors would see a certificate warning. For a website, sell a public OV or EV certificate instead.

## Recommended setup

- Import **X9 PKI for TLS** from [Products](Products) when your TheSSLStore partner account offers it.
- TheSSLStore sells X9 PKI as a **single-domain certificate** for now: the plugin imports it without additional-domain options, because TheSSLStore does not accept additional names on X9 orders yet.
- Tell clients in the product description that the certificate is meant for X9 partners, not for browsers, and that it covers one domain, to avoid orders by mistake. See [Pricing Strategy](Pricing-Strategy).

## What the client does

1. Orders and pays for the product.
2. Configures the certificate like any OV certificate (see [Ordering and Configuration](Ordering-and-Configuration)): a CSR (or a generated one), the domain validation method, the contacts and the organization (one of their saved organizations or a new one).
3. Validates the domain (see [Domain Validation](Domain-Validation)) and answers DigiCert's organization validation call or e-mail.
4. Downloads the issued certificate from the service page, as for any SSL certificate (see [Issue, Install and Reissue](Issue-Install-Reissue)).

## Product rules

| Rule | X9 PKI |
|---|---|
| Validation | OV: domain validation and organization validation |
| Additional domains | No: single domain only for now |
| Wildcard names | No |
| Term | As TheSSLStore lists it for your account |
| Reissue | Yes, from the client area or the [admin service tab](Admin-Service-Tab) |
| AutoInstall SSL | Not recommended: the certificate is not meant for public web servers |

## Common questions

**Why does a browser show a warning for an X9 certificate?**
Browsers do not include the X9 root. That is by design: X9 certificates are trusted only by the systems of the X9 partners that install the root.

**The client needs more than one name. What can they do?**
For now, order one X9 certificate per name. TheSSLStore does not accept additional names on X9 orders yet.

## Related pages

- [Other Products](Other-Products)
- [Ordering and Configuration](Ordering-and-Configuration)
- [Domain Validation](Domain-Validation)
