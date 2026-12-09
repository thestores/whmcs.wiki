# Code signing

Code signing certificates let your clients sign software, so operating systems and browsers show their verified company name instead of an "unknown publisher" warning. The private key must live on a hardware token or an HSM, so the order also decides how the certificate is delivered.

TheSSLStore sells code signing certificates from three brands, each as a standard (OV) and an EV product:

| Brand | Products |
|-------|----------|
| DigiCert | Code Signing, EV Code Signing |
| Sectigo | Code Signing, EV Code Signing |
| Comodo | Code Signing, EV Code Signing |

Cloud code signing is not sold through the plugin.

## Certificate delivery (and token shipping)

When you import a code signing product, the plugin adds a **Certificate Delivery** configurable option to it, with the choices TheSSLStore offers for that product. The client chooses it on the order form:

| Choice | Brands | Meaning | Price |
|--------|--------|---------|-------|
| New hardware token (with a shipping option) | All | The certificate authority ships a new token with the certificate after validation. | The token and shipping fee, as a one-time charge, because TheSSLStore charges you for them. |
| I already have a compatible hardware token | DigiCert | The client already has a SafeNet eToken 5110 FIPS, 5110 CC or 5110+ FIPS. | No extra charge |
| My own HSM (I will provide a CSR) | DigiCert | The client generates the key on their own HSM and sends a CSR. | No extra charge |
| Install on my existing token or HSM (I will provide a CSR) | Sectigo, Comodo | The client generates the key on their own token or HSM and sends a CSR with the HSM model and the key attestation. | No extra charge |

You can hide choices you do not want to offer by hiding sub-options of the configurable option in WHMCS.

### Shipping options

- **DigiCert:** one shipping option (standard shipping).
- **Sectigo and Comodo:** **Standard (US)** and **Expedited (US)** for an organization in the United States, **International (non-US)** for everyone else. The country of the **organization** decides, not the shipping address. If a client outside the US ordered a US option, the set-up page refuses the order and asks them to contact your support to change it to international shipping.

### HSM orders for Sectigo and Comodo

Besides the CSR, the client chooses the **HSM model** (Thales Luna HSM, YubiKey / YubiHSM, Google Cloud HSM (Marvell) or Fortanix DSM) and pastes the **Key attestation**: the Base64-encoded attestation the HSM created for the key. It proves the private key was generated on the HSM. Sectigo and Comodo take no separate "existing token" order: on these brands an existing token is used like an own HSM, with a CSR.

> **Watch out** - A hardware token holds a code signing certificate for 1 year at most. Certificates for 2 or 3 years can be installed only on the client's own HSM. With a hardware token, choose a 1-year billing cycle. The cart refuses other combinations with a clear message.

## What the client does

1. After payment the client gets "Code Signing Configuration Required".
2. On the service page they confirm the **Certificate delivery** chosen with the order and enter what it needs: the **Token model** for an existing token, or the **CSR from your HSM** (for Sectigo and Comodo also the HSM model and the key attestation).
3. They enter the **Organization** (legal name and registered address exactly as in official records) and the **Administrator contact** (the certificate authority contacts this person by e-mail and phone).
4. For a new token: the **Token shipping address** (or "Ship the token to the administrator at the organization address").
5. **Order certificate**.

> **Tip** - Organization details that do not match official records are the most common cause of delays. Ask clients to copy them from their company register entry.

## After the order

The certificate authority validates the organization ("Validation in progress"); the client also gets "Organization Validation Required". When issued ("Code Signing Certificate Issued"):

- new token: the token is shipped with the certificate to the shipping address. The e-mail carries the shipment tracking link when the certificate authority provides one;
- existing token: the administrator gets instructions to install it on the token;
- HSM: the administrator gets instructions to download it for the HSM.

The [admin service tab](Admin-Service-Tab) shows the organization, the delivery, the shipment tracking link and, where the certificate authority provides one, the token initialization code (also shown to the client, who needs it to set up the token when it arrives).

### Token set-up (DigiCert)

For a token shipped with a DigiCert code signing certificate, the client's service page and the admin tab show a **Token set-up** link to DigiCert's eToken set-up guide once the certificate is issued, and the "Code Signing Certificate Issued" e-mail includes it. Orders taken over from the legacy TheSSLStore WHMCS module use the set-up link TheSSLStore gave for that order.

## Renewal

"Code Signing Expiration" reminds the client before expiry. A renewal reuses the token: there is no shipping fee on the renewal invoice, and a client who needs a new token contacts your support.

- **DigiCert, token orders:** the client can renew with the same details. If the first order shipped a new token, the Renew dialog asks for the token model, and the next certificate is ordered for that token.
- **HSM orders and Sectigo / Comodo:** the client fills in the order form again after paying, because an HSM needs a new key pair and a new CSR.

See [Renewals](Renewals).

## Products from the legacy module

After a [migration](Migration-from-the-Legacy-Module) from the legacy TheSSLStore WHMCS module, the code signing orders are taken over and the product's old "Certificate Delivery Method" option becomes the plugin's **Certificate Delivery** option. Services keep the choice they paid for. The new token choices get the token and shipping fees from TheSSLStore's prices (the legacy module charged nothing for them), and choices the product no longer offers are hidden.

## Related pages

- [Other Products](Other-Products)
- [Document Signing](Document-Signing)
- [Renewals](Renewals)
