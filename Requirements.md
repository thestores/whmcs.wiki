# Requirements

Check these points before you upload anything: it takes two minutes and saves you a failed installation. The setup wizard checks most of them again for you (see [Setup Wizard](Setup-Wizard), step 2).

> **Do I need to change anything?** On most modern hosting: no. The two things that catch resellers out are a cron that runs an **old PHP binary**, and a **firewall that blocks outgoing HTTPS**.

## Server and WHMCS

| Requirement | Minimum | Why it matters |
|-------------|---------|----------------|
| WHMCS | 8.6 | Older versions are refused by the compatibility check. WHMCS 9.x is supported. |
| PHP | 8.1 | For the web server **and** for the PHP binary that runs your cron. A common mistake: the website runs PHP 8.2 while the cron line calls an old `php`. |
| PHP extension cURL | required | Every request to TheSSLStore. |
| PHP extension OpenSSL | required | CSR and private key generation, certificate checks. |
| PHP extension JSON | required | API requests. |
| PHP extension mbstring | required | Text handling. |
| PHP extension PDO MySQL | required | Database access. |
| Outgoing HTTPS (port 443) | required | Your server must reach the TheSSLStore API. A blocked outgoing connection is the most common reason for a failed connection test. When the check fails, it shows the address to allow. |
| Writable storage folder | required | PHP must be able to write to `modules/addons/TSSPlugin/storage` and `storage/app`. |
| Cron | strongly recommended | One cron line every 5 minutes (see [CRON Jobs](CRON-Jobs)). Without it the plugin tries to start its jobs from the WHMCS cron. |

## TheSSLStore partner account

- An active TheSSLStore partner (reseller) account with API access. See [About TheSSLStore](About-TheSSLStore).
- The **Partner Code** and **Auth Token** of that account, from the API settings of the TheSSLStore partner area. You enter them in the setup wizard or in [Settings > API Settings](Settings-API).
- Optional: the **sandbox** Partner Code and Auth Token, if you want to test without real orders.
- Enough funds on the account. The plugin buys the certificate as soon as WHMCS creates the service; if the funds are too low, TheSSLStore refuses the order. Set up the low-balance warning in [Settings > Finance Settings](Settings-Finance#reseller-balance).

## Optional, for specific features

| Feature | What it needs |
|---------|---------------|
| [AutoInstall SSL](AutoInstall-SSL) on cPanel | Your clients' hosting on cPanel/WHM servers that are set up in WHMCS (with an API token or password). By default the WHM server needs a valid certificate for its host name. |
| One-click [update](Updating-the-Module) | Writable module folders, a Linux server (not Windows), the site able to reach itself over HTTP(S), and OPcache that rechecks files. The Module update page tells you what is missing. |
| Sandbox testing | Sandbox credentials from TheSSLStore, entered in [Settings > API Settings](Settings-API). |

## Web server note (nginx)

The plugin refuses direct web requests to its PHP files. On Apache, its `.htaccess` files do that. nginx ignores `.htaccess`, so add a rule like this to your WHMCS site configuration:

```nginx
location ~ ^/modules/(addons|servers)/TSSPlugin/(?!.*resources/build/(css|js|components)\.php$).*\.php$ { deny all; }
```

The exception for `resources/build/css.php`, `js.php` and `components.php` is needed: these files build the plugin's stylesheets and scripts.

## Related pages

- [Installation](Installation)
- [Quick Start](Quick-Start)
- [About TheSSLStore](About-TheSSLStore)
