# Using your own Microsoft app ID (optional)

**Most people don't need this.** Mailbox automater comes with its own Microsoft app ID — just
install it and choose **Sign in with Microsoft**.

Use your own ID only if you want sign-in to go through an app registration you control
(for example, an IT admin who prefers that). It takes about 10 minutes.

## 1. Register the app

1. Go to <https://entra.microsoft.com> and sign in.
   If it says you have no directory or no access, first create a free Azure account at
   <https://azure.microsoft.com/free> — app registration itself costs nothing.
2. Open **Applications → App registrations → New registration** and fill it in like this:

   ![Register an application: Name "Mailbox automater", Supported account types "Personal accounts only", Redirect URI "Public client/native (mobile & desktop)" with http://localhost](images/register-an-application.png)

   | Field | Value |
   |---|---|
   | Name | `Mailbox automater` (any name works) |
   | Supported account types | **Personal accounts only** |
   | Redirect URI – platform | **Public client/native (mobile & desktop)** |
   | Redirect URI – value | `http://localhost` |

3. Click **Register**.
4. On the **Overview** page, copy the **Application (client) ID**
   (it looks like `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`).

## 2. Permissions (recommended)

1. **API permissions → Add a permission → Microsoft Graph → Delegated permissions**.
2. Tick `User.Read`, `Mail.ReadWrite`, `MailboxSettings.ReadWrite` and `offline_access`, then
   **Add permissions**.
3. **Authentication** → set **Allow public client flows** to **Yes** → **Save**.

The app asks for these when you sign in anyway; listing them here just makes the
consent screen match what you expect.

## 3. Use it in Mailbox automater

1. Open **Settings → Advanced → Use my own Microsoft app ID**.
2. Paste the Application (client) ID and choose **Save**. You'll be signed out.
3. Choose **Sign in with Microsoft** and sign in again.

To go back, choose **Use built-in ID** in the same place.

## Is the app ID a secret?

No. Desktop apps can't keep secrets, so Microsoft identifies them by this ID plus the allowed
redirect address. Your password is never seen by the app — you type it only on Microsoft's own page.
See the [privacy statement](https://witherford.github.io/mailbox-automater-releases/privacy.html).
