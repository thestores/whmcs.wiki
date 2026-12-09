# S/MIME certificates

S/MIME certificates let your clients sign and encrypt their e-mail, so recipients can see the message really comes from them and has not been changed. The plugin sells them from your TheSSLStore partner account like an SSL certificate, but the client enters an e-mail address instead of a CSR and a domain.

TheSSLStore offers S/MIME from Sectigo / Comodo (Personal Authentication Basic, Pro and Enterprise) and DigiCert (Class 1 S/MIME and Client Premium). Import the ones you want on the [Products](Products) page.

## What the client does

1. After payment the client gets "S/MIME Configuration Required" and opens the service ("Waiting for your order details").
2. They enter the **Email address to secure** and, where the product allows more, **Additional email addresses** (one per line).
3. For OV products they also enter the **Organization** (name, division, DUNS number, LEI code, phone, address) and the **Administrator contact**; the certificate authority validates the organization and contacts that person. TheSSLStore also needs the organization's state or region.
4. Optional: a **CSR**, only if they created the private key themselves. Left empty, the certificate authority e-mails them how to collect the certificate and its key.
5. **Order certificate**.

## After the order

- The certificate authority e-mails each address to confirm the mailbox. The page shows each address as **Confirmed** or **Awaiting confirmation**.
- While a mailbox is not confirmed, the client gets "S/MIME Mailbox Not Confirmed" after 2 and 7 days.
- Once issued, the client gets "S/MIME Certificate Issued", and the certificate authority e-mails the certificate (or a link to collect it) to the address of the certificate.

> **Tip** - Most delays come from the confirmation e-mail landing in spam. Tell clients to look for it.

S/MIME orders taken over from the legacy TheSSLStore WHMCS module that the client never completed show **Complete enrolment**, a link to the enrolment page of that order. See [Migration from the Legacy Module](Migration-from-the-Legacy-Module).

## Renewal

After a paid renewal, with **Renew With The Same Order Details** on, the next certificate is ordered with the previous details; otherwise the client enters the address again. "S/MIME Expiration" reminds the client before expiry. S/MIME services get no reissue reminder: a renewal is a new order. See [Renewals](Renewals).

## Related pages

- [Other Products](Other-Products)
- [Email Templates](Email-Templates)
