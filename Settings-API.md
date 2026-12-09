# Settings: API

## What this is for

The plugin buys certificates from your TheSSLStore partner account on your clients' behalf. This screen is where you tell it which account to use. Without working credentials nothing can be imported, ordered or synchronised.

TheSSLStore gives every partner two sets of credentials: **live** ones for real orders, and **sandbox** ones for its test environment, where orders are placed and processed without issuing real certificates or charging your account. The **Operation Mode** on this screen decides which of the two the plugin uses.

![Settings: API](https://raw.githubusercontent.com/wiki/thestores/whmcs/images/settings-api.png)
*Your TheSSLStore partner account: live and sandbox credentials, and the operation mode.*

## When to change it

- You first set it up: the [Setup Wizard](Setup-Wizard) fills this screen for you.
- You want to test the plugin first: enter the sandbox credentials and choose **Sandbox**.
- You are ready to sell: switch **Operation Mode** to **Live**.
- You generated a new Auth Token in the TheSSLStore partner area (for example after a staff change).

## Recommended setup

- Enter both pairs: **Live Partner Code** / **Live Auth Token**, and **Sandbox Partner Code** / **Sandbox Auth Token**.
- Test your products and the order flow with **Operation Mode** = **Sandbox**, then switch to **Live** before your first real client.
- Use **Test Connection** before you save.

> **Watch out:** an order exists only in the environment it was placed in. Orders placed in Sandbox mode are not in your live account, and the plugin can't manage live orders while it is in Sandbox mode. Don't switch back and forth once real clients have ordered.

## How to change the Auth Token

1. Type the new token into the Auth Token field of the mode you are changing. The field shows `************` for the saved one; leave it empty to keep it.
2. Click **Test Connection**. It tests what is in the form without saving it, and says "Nothing is saved yet: click Save changes to store the settings." when the form differs from what is stored.
3. Click **Save changes**. The plugin tests again and saves only if the test passes.

## Field reference

### The SSL STORE API Settings

| Setting | What it does | Default | Recommended |
|---------|-------------|---------|-------------|
| Live Partner Code | The partner code of your TheSSLStore account. | Empty | Your account's code |
| Live Auth Token (leave empty to keep the saved one) | The auth token of your TheSSLStore account. A saved token is never shown again; type a new one to replace it. | Empty | Your account's token |
| Sandbox Partner Code | The partner code of your TheSSLStore sandbox account. Used while Operation Mode is Sandbox. | Empty | Your sandbox code |
| Sandbox Auth Token (leave empty to keep the saved one) | The auth token of your TheSSLStore sandbox account. Never shown again once saved. | Empty | Your sandbox token |
| Operation Mode | **Live**: the plugin uses the live credentials, and orders are real. **Sandbox**: the plugin uses the sandbox credentials, and every order, status check and catalogue read goes to the TheSSLStore sandbox. | Live | Sandbox while testing, then Live |

### Buttons

| Button | What it does |
|--------|-------------|
| Test Connection | Tests the credentials of the chosen Operation Mode, as they are in the form, without saving them. The result says, for example, "TheSSLStore API: connected" or "TheSSLStore API (sandbox): connected". |
| Save changes | Tests and saves. If the test fails ("connection failed, check the partner code and auth token"), nothing is saved: correct it and save again. |

Only the pair of the chosen mode is tested. If you change mode, test again.

## Common questions

**Where do I find my Partner Code and Auth Token?**
In the TheSSLStore partner area, in the API settings. The sandbox credentials are separate from the live ones. Ask TheSSLStore support (support@thesslstore.com) if you can't find them.

**The test fails although the token is right.**
Check that you entered the pair that belongs to the chosen **Operation Mode**: sandbox credentials don't work in Live mode, and the other way round. Your server must also be able to reach TheSSLStore over HTTPS (port 443). See [Troubleshooting: Setup and Cron](Troubleshooting-Setup-and-Cron).

**Where do I see my balance?**
On [Settings > Finance](Settings-Finance#reseller-balance), under **Reseller balance**, with the low-balance warning.

**Can I switch to another TheSSLStore account?**
Yes, but existing orders stay in the account they were bought in. The plugin can no longer manage them from the new account.

## Related pages

- [About TheSSLStore](About-TheSSLStore)
- [Setup Wizard](Setup-Wizard)
- [Go-Live Checklist](Go-Live-Checklist)
- [Settings](Settings)
