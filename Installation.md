# Installation

Installing takes about ten minutes: upload two folders, activate the addon, give your admin roles access, and the [Setup Wizard](Setup-Wizard) does the rest. Check the [Requirements](Requirements) first.

## What you install

The ZIP holds two folders that work as one product:

- `modules/addons/TSSPlugin` - the **addon**: admin pages, settings, scheduled jobs.
- `modules/servers/TSSPlugin` - the **server module**: the provisioning module your WHMCS products use to buy and manage certificates.

> **Watch out** Both folders are needed. The addon alone shows the admin pages, but your products cannot provision certificates. The server module alone has no settings and no scheduled jobs.

## How to download the plugin

1. Open the [releases on GitHub](https://github.com/thestores/whmcs/releases) and download the ZIP of the latest release (for version 2.15.1: `TheSSLStore_Plugin_2.15.1.zip`).
2. Unpack it on your computer. You get a `modules` folder with `modules/addons/TSSPlugin` and `modules/servers/TSSPlugin`.

## How to upload the files

1. Connect to your WHMCS server (SFTP, SSH or the file manager of your hosting panel).
2. Upload `modules/addons/TSSPlugin` into the `modules/addons/` folder of your WHMCS.
3. Upload `modules/servers/TSSPlugin` into the `modules/servers/` folder of your WHMCS.
4. Make sure the files belong to the user PHP runs as, and that PHP can write to `modules/addons/TSSPlugin/storage`. If the compatibility check later reports "Storage folders", it shows the exact command to fix the permissions. The usual permissions are 755 for folders and 644 for files; nothing in the two folders should be writable for every user of the server.

> **Watch out** - Did you unpack a ZIP of version 2.15.0 or older directly on the server? Its files could be writable for every user there. Set 755 for folders and 644 for files in `modules/addons/TSSPlugin` and `modules/servers/TSSPlugin`. Since 2.15.1 the ZIP sets these permissions itself. If you unpack it as another user (for example root), change the owner of both folders to the user PHP runs as: one-click updates need it.

## How to activate the addon

1. In WHMCS go to **System Settings > Addon Modules**.
2. Find **TheSSLStore Plugin** and click **Activate**.
3. Click **Configure** next to it.
4. Under **Access Control**, tick every administrator role that should use the plugin (at least your own).
5. Click **Save Changes**.

The plugin creates its database tables on activation. Deactivating the addon later does **not** delete your data.

## How to open the plugin

Go to **Addons > TheSSLStore Plugin**. The first time, it opens the [Setup Wizard](Setup-Wizard). Afterwards the same menu entry opens the [Dashboard](Dashboard).

The admin pages have their own menu: Dashboard, Products, Pricing, Certificate Log, Emails, Settings, and under **More**: Import, Statistics, Reports, Markups, Automation Queue, Migration and Logs.

## Permissions inside the plugin

| What | Who can do it |
|------|---------------|
| Open the plugin | Administrator roles ticked under Access Control. |
| Open the Emails page | Roles with the WHMCS permission "View Email Templates". Editing needs "Create/Edit Email Templates", managing languages needs "Manage Email Template Languages". |
| Install or roll back a plugin update | Only the WHMCS role "Full Administrator". |
| Turn on the WHMCS Module Log from the plugin | Roles that may change that setting in WHMCS. |

## The server module

You never activate the server module by hand. When you import products on the [Products](Products) page, the plugin creates WHMCS products with **TheSSLStore Plugin** as their module.

> **Tip** Edit imported products on the plugin's **Products** page, not in the WHMCS product's Module Settings tab. The plugin's page knows which fields belong together.

## Schedule the cron job

Add the plugin's cron line (every 5 minutes) as described in [CRON Jobs](CRON-Jobs). Setup works without it, but order status updates, renewals and price updates depend on it.

## Next step

Continue with the [Setup Wizard](Setup-Wizard). If the old TheSSLStore WHMCS module (thesslstorefullv2) is installed, read [Migration from the Legacy Module](Migration-from-the-Legacy-Module) first. Do not remove the old module before that: the migration reads its data.
