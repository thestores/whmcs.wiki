# Other products

SSL certificates are only part of what your clients need. From the same TheSSLStore partner account you can also sell S/MIME certificates for e-mail, code signing and document signing certificates, X9 PKI certificates for financial networks, CodeGuard website backup, HackerGuardian PCI scanning and mark certificates (VMC / CMC) for logos in e-mail. Most of these have their own client page, because the client enters different details (an e-mail address, an organization, a delivery address) and no web server CSR is needed.

You import them on the [Products](Products) page like any other product.

## At a glance

| Product | Good for | Brands | Client enters | Delivered as |
|---------|----------|--------|---------------|--------------|
| [S/MIME](S-MIME-Certificates) | Signing and encrypting e-mail | Sectigo / Comodo (Personal Authentication), DigiCert | E-mail address(es), organization for OV | Certificate collected by e-mail, or for the client's own CSR |
| [Code signing](Code-Signing) | Signing software and drivers | DigiCert, Sectigo, Comodo | Organization, administrator, delivery | Hardware token shipped, existing token (DigiCert), or own HSM |
| [Document signing](Document-Signing) | Signing PDF and Office documents | DigiCert | Organization, administrator, delivery | Hardware token shipped, or the client's existing token |
| [X9 PKI](X9-PKI) | TLS between banks, payment networks and their partners (X9 Financial PKI) | DigiCert | As an OV SSL certificate | SSL certificate (single domain) |
| [CodeGuard](CodeGuard) | Website backup | CodeGuard | Nothing | Licence and dashboard link |
| [HackerGuardian PCI](HackerGuardian-PCI) | PCI compliance scans of a merchant's servers | Sectigo HackerGuardian | Organization, administrator | Scan account login |
| [Mark certificates](Mark-Certificates) | Company logo in e-mail inboxes (BIMI) | DigiCert | Organization, logo, trademark - on the certificate authority's page | Mark certificate |

The yearly subscriptions for automated certificates are described on [ACME and Automate subscriptions](ACME-and-Plan-Automate).

## Tips for selling them

- **Price the extras honestly.** Code signing tokens and shipping are a one-time charge on top of the certificate, because TheSSLStore charges you for them; the plugin adds this for you. Document signing tokens and their shipping are free.
- **Set expectations for OV products.** S/MIME OV, code signing, document signing and mark certificates involve organization checks that take days, not minutes. Say so in the product description.
- **Check the client e-mails** for these products on the [Emails](Email-Templates) page before you start selling them.
- **Try them in the sandbox first.** With **Operation Mode** set to **Sandbox** in [Settings > API](Settings-API) you can walk through each order form without real orders. See [About TheSSLStore](About-TheSSLStore).

## Related pages

- [Products](Products)
- [Admin Service Tab](Admin-Service-Tab#other-product-types)
- [Email Templates](Email-Templates)
- [About TheSSLStore](About-TheSSLStore)
