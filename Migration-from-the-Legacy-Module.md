# Migration from the legacy module

If you used the old TheSSLStore WHMCS module (module name **thesslstorefullv2**, admin addon `thesslstorefullv2_admin`), the TheSSLStore Plugin can take over its products, certificate orders, subscriptions and settings. Your clients keep their services, and renewals, reissues, validation and e-mails simply continue in the plugin. The orders stay the same orders at TheSSLStore: nothing is bought again. The migration takes backups first, either completes or undoes itself, and you can roll it back for 14 days.

![Migration page](https://raw.githubusercontent.com/wiki/thestores/whmcs/images/migration.png)
*The Migration page: the start panel on top, the five steps of a run, and the result of each run.*

## Before you start

- **Supported versions:** thesslstorefullv2 3.3 or newer (up to the 5.8 releases). Versions before 3.3 store product codes and orders differently and cannot be migrated. Update an older legacy module to its latest version first. When the legacy module did not record its version, the plugin accepts it if its tables match version 3.8 or newer.
- **Install the TheSSLStore Plugin next to the legacy module.** Do not delete or deactivate the legacy module: the migration reads its data and switches it off at the end.
- **API credentials:** if the plugin has none yet, the migration copies them from the legacy module: the live and sandbox Partner Code and Auth Token, and its Live / Sandbox mode. They are tested before they are saved, and credentials the plugin already has are never overwritten. The page tells you which case applies.
- **Choose a quiet moment.** The run is fast (thousands of services take minutes), but don't configure SSL services while it runs.
- **Cron line.** In most cases there is nothing to add, because the plugin runs its jobs from the WHMCS cron. Only when that cron cannot start them does the page ask for one line ([CRON Jobs](CRON-Jobs)).

> **Tip** Download the **Preview report (CSV)** first. It shows what would happen to every product and service without changing anything.

## What is moved

| Item | What happens |
|------|-------------|
| Products | Each legacy WHMCS product is switched to the TheSSLStore Plugin and mapped to the matching TheSSLStore product by its product code. The WHMCS product stays the same, so services, prices and order links do not change. |
| FLEX products | The legacy module sold DigiCert FLEX products at a product price of 0, with the price in its "CSR Domain" option. The plugin turns the Standard price into the product price and the Wildcard price into its own main-domain option, so your prices and your clients' recurring amounts stay the same. |
| SSL orders | Every order moves with its TheSSLStore order ID, CSR, domains, validation methods, contacts and status. Orders awaiting configuration can be configured in the plugin. |
| Subscriptions | ACME (Sectigo and PositiveSSL ACME) and Automate (RapidSSL and GeoTrust Automate) subscriptions move with their domains, state and ACME (EAB) keys. |
| AutoInstall (cPanel) | Certificates installed through the legacy AutoInstall SSL move with their tasks. The legacy module kept the private keys in cPanel only: they are fetched from cPanel during the migration, unless you start without them (then a new key is made at the next reissue). |
| S/MIME | Orders move with their state; an order still waiting for the client keeps its enrolment link. |
| Code signing | DigiCert, Sectigo and Comodo code signing orders (standard and EV) move with their delivery method. |
| CodeGuard | Licences move; the plugin corrects their state from TheSSLStore afterwards. |
| Mark certificates | DigiCert VMC and CMC orders move. |
| Settings | Renewal invoice timing, automatic renewal, expiry reminders, the fixed technical contact and your profit margin are carried over, so every client's due date stays where it was. |
| E-mail texts | Legacy e-mail texts are copied into the plugin's templates where an equivalent exists, for example "Your SSL Certificate - Enrollment steps", "Your SSL Certificate - Expiration Reminder Email", the DigiCert and Comodo reissue reminders, the subscription e-mails and the AutoInstall SSL e-mails. A text that uses merge fields the plugin cannot fill stays at the plugin's default; the log lists it. |

Other SSL modules on the same WHMCS are listed but not touched.

## What is not moved

| Item | What happens |
|------|-------------|
| cWatch, SiteLock, PCI scanning and other product types the plugin has no flow for | Listed on the Migration page as product types the plugin does not support. Their certificates and services can only be **kept as records** (see below). |
| Certificates sold as a WHMCS **product addon** | Not migrated: the plugin does not take over product addons of the legacy module. The dry-run report lists them. |
| Unpaid services (Pending) | Nothing was ordered at TheSSLStore yet. The product is switched, and the plugin buys the certificate when the invoice is paid. |
| A configured service without a TheSSLStore order ID | Skipped, with the reason in the report. |

## Products without an equivalent

Some legacy products may no longer exist at TheSSLStore, or may be of a type the plugin does not support. The Migration page lists them with their services, and you choose for each:

- **An alternative product** - existing certificates keep working and renew as the new product.
- **Keep as a record only (no renewal)** - the certificate and its details stay visible to the client and to you, but it cannot be renewed, reissued or configured, it is never invoiced for a renewal, and the product is hidden and retired.

Unsupported product types offer only the record choice. The legacy module is not kept running for any of them.

> **Watch out** Choose an alternative wherever products have certificates **awaiting configuration**: a record can never be configured. Products without active or unconfigured certificates are kept as records without asking.

## How to run the migration

Run it from the setup wizard (when you chose **Migrate**) or later from **Addons > TheSSLStore Plugin > More > Migration**.

The page starts with what the move means for your clients and the **Start migration** button. Below it, five steps show what a run does, and two short lists show what stays the same and what happens if something goes wrong. The counts and technical details are folded under **What will be moved**, older runs under **Earlier runs**.

1. If the page shows "N legacy products have no equivalent", click **Choose below** and make a choice for each of them (see above). The migration cannot start before that.
2. Click **Preview report (CSV)** and check it for services that would be skipped. It changes nothing.
3. Click **Start migration** and confirm. This is the default: backups first, AutoInstall keys fetched from cPanel, the legacy addon deactivated after the switch.
   The rare variants are under **More options**:
   - **Start without fetching cPanel keys** - when the cPanel servers cannot be reached. AutoInstall sites move without their private keys; a new key is made at the next reissue.
   - **Start and keep the legacy addon active** - the legacy module stays on after the move; turn it off later under **System Settings > Addon Modules**.
   - **Skip (keep standalone)** - nothing is moved; both modules run side by side and you can still migrate later.
4. Keep the page open. The five steps light up as the run goes:
   1. **Pause the old module** - its crons, hooks and buttons stop, so nothing changes during the move.
   2. **Back up** - its tables and every WHMCS row the move changes; kept 14 days. You do not need to make a backup yourself.
   3. **Move services** - products, orders and subscriptions, and AutoInstall keys from cPanel.
   4. **Switch and check** - orders placed meanwhile are added, then every service is checked.
   5. **Turn off the old module** - its tables stay, so you can roll back.
5. Read the result: how many services were checked, and anything not migrated, with the reason. If your server needs a cron line, the page shows it as **One thing left**. Otherwise it says **Cron jobs: nothing to add**.

### While it runs

- The legacy module pauses: its hooks and scheduled tasks are stopped, and for the services being moved client actions, configuration pages, admin saves and module commands wait (the client sees a short notice). Other services are not affected.
- An order, renewal or upgrade paid during the run is held and processed when the run ends (on the plugin after the switch, on the legacy module after a rollback).
- If the run shows no progress for more than 10 minutes, it continues while the page stays open, or you can roll it back.

### If a run fails

A run either completes or is undone. Failed services are tried once more; if any still fail, or the preparation or switch fails, the run rolls back at once and the legacy module carries on. Click **Download error report** and send it to TheSSLStore support: it has the versions, the failed services with the reason and the full log, with e-mail addresses masked.

## After the migration: what to check

1. **Cron lines.** The page says whether to add the plugin's line. The legacy cron script (`modules/addons/thesslstorefullv2_admin/tss_cron.php`) stops by itself once no service is left on the legacy module, so you can remove its line at any time after that. If some services stayed on the legacy module, keep its line.
2. **Legacy addon.** If it was not deactivated, do it under **System Settings > Addon Modules**.
3. **Operation Mode.** If the legacy module ran in Sandbox mode, the plugin starts in Sandbox mode too. Check [Settings - API](Settings-API).
4. **A few services.** Open two or three migrated services and check the [Admin Service Tab](Admin-Service-Tab): TheSSLStore order ID, status and validation.
5. **Pricing.** Check the migrated products on [Pricing](Pricing), the FLEX products in particular.
6. **Settings.** Review [SSL Renewals](Settings-SSL-Renewals) and [Automated SSL](Settings-Automated-SSL).
7. **E-mails.** Check the copied texts on [Email Templates](Email-Templates).
8. **Legacy files.** They are not deleted. Keep them as long as you may want to roll back.

## How to roll back

Open **More > Migration**, click **Roll back this migration** in the run and confirm. This works while both are true:

- the backups exist (14 days by default);
- the plugin has taken no new order or renewal since the migration. The legacy module would not know these paid certificates, so the page then shows the reason instead of the button.

> **Tip** Check a few migrated services right after the migration. Once the first new order or renewal arrives, you cannot go back.

Products, orders, settings and the copied e-mail texts are restored and the legacy addon is reactivated. If the legacy files are gone, the data is restored but the legacy module cannot run: the page warns about this.

**Backups:** kept for 14 days, then removed automatically (the dashboard shows the date). **Keep backups 14 more days** extends them (a new order or renewal still ends the rollback), **Delete backups now** removes them (no rollback afterwards), **Download migration log (CSV)** gives the full log. The log itself is kept for 30 days.

## Migrate later or not at all

- **Migrate later:** both modules stay active. New orders of products you import into the TheSSLStore Plugin use it; legacy services stay on the legacy module until you migrate.
- **Skip (keep standalone):** the legacy module keeps running untouched. You can change your mind on the Migration page.

## Command line (large installs)

From `modules/addons/TSSPlugin/cron`:

```bash
php -q cron.php MigrateLegacy detect
php -q cron.php MigrateLegacy dry-run --source=tss
php -q cron.php MigrateLegacy start --source=tss [--no-keys] [--keep-legacy-active] [--no-templates]
php -q cron.php MigrateLegacy run [--id=N]
php -q cron.php MigrateLegacy status [--id=N]
php -q cron.php MigrateLegacy rollback --id=N
```

Products without an equivalent still need a choice on the Migration page first.

## Related pages

- [Setup Wizard](Setup-Wizard)
- [Best Practices](Best-Practices)
- [About TheSSLStore](About-TheSSLStore)
