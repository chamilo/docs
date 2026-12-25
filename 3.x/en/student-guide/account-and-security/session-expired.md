# When Your Session Expires **v3.1**

For your security, Chamilo ends a session that has been inactive for a while, or whose connection was lost (a computer that went to sleep, a browser tab left in the background for a long time). If this happens while you are working, you do not lose your place.

## What You'll See

A **Sign in** window opens on top of the page you were on, with the message *"Your session details have been lost, please login again."* The page behind it stays as it was, including anything you had typed in a form.

## Signing Back In

1. Enter your username and password in the window. If your platform asks for a CAPTCHA or a two-factor authentication code, you will be asked for it here too, exactly as on the normal login page.
2. Select **Sign in**.
3. The window closes and you carry on where you were.

{% hint style="info" %}
Anything you had **sent** to the server at the very moment your session ended (for example, pressing **Save**) may not have been saved. Check that your change is there, and save again if it is not.
{% endhint %}

## Signing In as Someone Else

If another person signs in from this window, Chamilo reloads the whole platform and opens the home page instead of keeping the previous person's page on screen. This protects the previous user's data on shared computers.

## Closing the Window

You can close the window without signing in. The page stays visible, but the platform no longer recognises you: the next time you open a page that requires an account, you are taken to the login page.

## Other Sign-In Methods

If your platform signs users in through an external service (for example CAS, OAuth2 or another single sign-on), the form cannot be shown in a window. In that case you are taken to the login page of that service instead, and brought back to the page you were on once you have signed in.

## Pages That Are Not Covered

A few older pages (those whose address starts with `/main/`) do not show this window. When your session ends there, you are sent to the login page as before.

## For Administrators

The window uses the same sign-in as the normal login page, so the CAPTCHA, lockout and two-factor settings apply unchanged. No setting is needed to turn it on. To also warn users before their session ends, see the *Session expiration warning* setting in the **Security** settings.
