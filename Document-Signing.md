# Document signing

Document signing certificates let your clients sign PDF and Microsoft Office documents with their verified name or company name, so readers can see who signed a document and that it has not been changed since. TheSSLStore sells DigiCert document signing certificates, and the plugin sells them from your TheSSLStore partner account.

The private key always lives on a hardware token. There is no CSR and no HSM option: the client either gets a new token shipped by the certificate authority or uses a compatible token they already own.

## The products

| Product | Issued to | Signatures |
|---------|-----------|-----------|
| Individual 500 | A person | 500 |
| Individual 2000 | A person | 2000 |
| Organization 2000 | An organization | 2000 |
| Organization 5000 | An organization | 5000 |

All four are DigiCert products. Import the ones you want on the [Products](Products) page; they appear there under the names TheSSLStore gives them.

## Who it is for

- People and companies who sign contracts, invoices, reports or forms as PDF or Office files.
- Not for signing software: that is [code signing](Code-Signing).

## Delivery: new token or existing token

The client chooses the delivery on the set-up page of the service, not on the order form. Neither the token nor its shipping is charged, so there is no configurable option to price.

| Choice | Meaning |
|--------|---------|
| New hardware token shipped to me | The certificate authority ships a new token with the certificate after the validation is complete (standard shipping). |
| I already have a compatible hardware token | The client names the token model; the certificate authority sends instructions to install the certificate on it. |

Token models accepted for an existing token: SafeNet eToken 5110 FIPS, 5110, 5100, 5105, 5200, 5205, eToken PRO 72K, eToken PRO Anywhere, SafeNet iKey 4000, ePass 3003, or another FIPS 140-2 Level 2 token.

> **Watch out** - This list is not the same as for code signing. A SafeNet eToken 5110 CC, accepted for code signing, is not accepted for document signing.

## What the client does

1. After payment the client gets "Document Signing Configuration Required" and opens the service.
2. Under **Certificate delivery** they choose **How do you want to receive the certificate?** and, for an existing token, the **Token model**.
3. They enter the **Organization**: legal name, phone and registered address (address, city, state / region, postal code, country), exactly as in official records.
4. They enter the **Administrator contact**: first and last name, e-mail and phone (job title optional). The certificate authority contacts this person by e-mail and phone to verify the order.
5. For a new token: the **Token shipping address**, or **Ship the token to the administrator at the organization address**.
6. **Order certificate**.

> **Tip** - Organization details that do not match official records are the most common cause of delays. Ask clients to copy them from their company register entry.

## After the order

- The service page shows **Validation in progress** while the certificate authority validates the organization. The status updates by itself; **Refresh status** reads it at once.
- If the certificate authority asks the client to finish the order on its own enrolment page, the page says so and shows **Complete enrolment**.
- When the certificate is issued, the client gets "Document Signing Certificate Issued":
  - new token: the token is shipped with the certificate to the shipping address of the order. The e-mail carries the shipment tracking link when the certificate authority provides one;
  - existing token: the certificate authority e-mails the administrator instructions to install the certificate on the token.
- When TheSSLStore provides a token set-up page, the service page shows **Set up token**, and the admin tab shows the link.

## Admin service tab

The [module tab](Admin-Service-Tab) shows:

| Field | Meaning |
|-------|---------|
| Configuration Status | Whether the client has submitted the order. |
| TheSSLStore Order | The order at TheSSLStore. |
| Vendor Status | The status of the order, with when it was ordered and last read. |
| Organization | The organization of the certificate. |
| Delivery | New token (with the shipping) or existing token (with its model). |
| Validity | Start and end of the certificate. |
| Token Shipment | **Track the shipment**, when there is a tracking link. |
| Token set-up | **Token set-up page**, when TheSSLStore provides one. |

Earlier orders of the same service (before a renewal) are listed below.

## Renewal

Once the certificate is near its due date, the client page shows **Renew**. In the Renew dialog the client chooses to renew with the same details or to enter new ones; without a choice, **Renew With The Same Order Details** decides. After the renewal invoice is paid:

- **same details:** the next certificate is ordered at once with the previous organization, administrator and delivery details;
- **new details:** the service waits for the client to fill in the set-up page again.

A renewal is issued for the token the client already has. A client who needs a new token contacts your support. See [Renewals](Renewals).

## Cancellation

Cancelling the order (**Cancel Order**, or a termination with **Cancel Vendor Order On Terminate** on) sends the cancellation to TheSSLStore. See [Cancellation, Expiry, Revocation](Cancellation-Expiry-Revocation).

## E-mails

| E-mail | When |
|--------|------|
| Document Signing Configuration Required | The service was paid (or a renewal waits for new details) and the client must enter the order details. |
| Document Signing Certificate Issued | The certificate was issued. Explains how it reaches the token. |

See [Email Templates](Email-Templates).

## Common questions

**Does the token cost extra?** No. TheSSLStore does not charge for the token or its shipping on these products, so the plugin adds no fee.

**Can the client use their own HSM?** No. Document signing certificates are delivered on a hardware token only.

**Can the client order a 2- or 3-year term?** Only the terms TheSSLStore lists for the product can be ordered; the plugin takes the term from the billing cycle of the service.

## Related pages

- [Other Products](Other-Products)
- [Code Signing](Code-Signing)
- [Renewals](Renewals)
- [Email Templates](Email-Templates)
