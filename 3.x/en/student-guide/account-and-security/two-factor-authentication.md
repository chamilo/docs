# Two-Factor Authentication

Two-factor authentication (2FA) adds a second step to signing in — a 6-digit code from an app on your phone, in addition to your password — so that knowing your password alone isn't enough to access your account.

This feature only appears if your administrator has enabled it platform-wide. If you don't see it on your account page, it hasn't been turned on for your platform.

## Enabling 2FA

1. Open your **avatar menu** and click **My profile**.
2. Click **Change password**.
3. Enter your **current password**, check the box **Enable two-factor authentication (2FA)**, and click **Update settings**.
4. The page reloads with a QR code and the message "Scan the QR code to enable 2FA." Scan it with an authenticator app on your phone (any TOTP-compatible app works, such as Google Authenticator, Microsoft Authenticator, or Authy).

![The Change Password form after submitting, showing the QR code to scan and the 2FA code field](../../.gitbook/assets/student-2fa-qr-code.png)

5. Enter your current password again, along with the 6-digit code your app now shows, in the **2FA code** field, and click **Update settings** once more. You'll see a confirmation that 2FA has been activated.

Checking the box alone doesn't reveal the QR code — you only see it after that first submission, and your password fields are cleared each time the page reloads, so you'll need to re-enter your current password on this second submission too.

## Required 2FA (Chamilo 3.1)

Your administrator may require 2FA for your platform role. If you have not enrolled yet, Chamilo directs you to a setup page when you sign in.

1. Scan the QR code with your authenticator app or enter the **Manual setup key** in the app.
2. Enter the current six-digit authentication code and click **Verify**.
3. Save the ten recovery codes shown after successful setup in a secure place, separate from your authenticator device. Click **Continue** when finished.

If your administrator allows a grace period, the page displays a deadline and a **Remind me later** option. You must complete enrolment before that deadline. If no grace period applies, you cannot use normal platform features until setup is complete. If you must replace a temporary password, complete that change first.

## Signing In With 2FA Enabled

After entering your username and password as usual, the login form shows **Authentication code or recovery code**. Enter the current 6-digit code from your authenticator app, or an unused recovery code, and submit. If a code has already been used, wait for a fresh code from your app. (from v3.1)

## If You Lose Access to Your Authenticator App

In Chamilo 3.1, recovery codes let you sign in if you cannot access your authenticator app. Each code can be used only once. Enter an unused code in the login challenge instead of the six-digit authentication code. When the last recovery code is consumed, the previous authenticator is removed and Chamilo requires a new enrolment.

If you have no recovery codes or cannot complete the required setup, contact your platform administrator for an identity-verified reset. Do not send your password, authenticator setup key or recovery codes to support.

### Managing recovery codes **v3.1**

Mandatory enrolment displays a set of recovery codes automatically. If you enabled 2FA voluntarily or already had it enabled before upgrading, open **My profile > Change password** and select **Regenerate recovery codes** to create a set while you still have your authenticator. Enter a current authentication code and click **Verify**. Save the new codes when displayed; generating a new set invalidates every previous recovery code.

## Disabling 2FA

If 2FA is optional for your account, go back to **Change password**, uncheck **Enable two-factor authentication (2FA)**, enter your current password and a valid authenticator code, and submit. If your role requires 2FA, you cannot disable it yourself. (from v3.1)

## Tips

* **Set it up before you need it** — enabling 2FA takes a minute and meaningfully protects your account.
* **Keep your authenticator app accessible and save recovery codes securely** — do not store them only on the device you use for authentication. (from v3.1)
* **Don't share your 2FA codes** — anyone with your password and a valid code can sign in as you.
