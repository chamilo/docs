# Creating an Account

Whether you can create your own account depends on how your platform is configured. This page covers what to expect from the self-registration form, and what happens if it isn't available to you.

## If Self-Registration Isn't Available

Not every Chamilo platform allows visitors to sign themselves up — a school or company will often prefer to create accounts for its members directly, or restrict registration to people who received a specific invitation. If you don't see a **Sign up** (or **Register**) link on the login page, this is why. In that case:

* Ask your institution or platform administrator to create an account for you, or
* Ask your teacher for a **course invitation** — a one-time link sent to your e-mail address that lets you register directly, even on a platform where general registration is closed, and immediately subscribes you to that teacher's course once you finish. See [What the Invited Person Sees](../../teacher-guide/assessing-learners/subscribing-users.md#what-the-invited-person-sees) for how this looks from your side.

## Where the Form Lives **v3.1**

The registration form is served at **`/register`** on your platform (for example `https://your-platform.example/register`). The **Sign up** button on the login page leads there. Older links keep working: `/registration` and `main/auth/registration.php` (including links in invitation e-mails and direct course links) both redirect to `/register` and keep their parameters, so a course invitation link still pre-fills and locks the invited e-mail address.

A visitor who is already signed in and follows a registration link for a course is sent straight to that course instead of seeing the form.

## Filling In the Registration Form

If self-registration is enabled, click **Sign up** on the login page. The form asks for some combination of the following, depending on what your administrator has configured:

* E-mail address and/or username
* First and last name
* Password (with a strength indicator as you type)
* Phone number, language, official code, date of birth, or address
* For some platforms, rich-text profile sections (competences, diplomas, what you can teach, personal open area)
* Additional profile fields specific to your platform

You don't need to worry if your form looks different from this list — administrators can show, hide, or require individual fields.

## This Form Only Creates Learner Accounts

By default, the public registration form has no option to register as a teacher at all — every account created through it is a learner account. There is no dropdown, checkbox, or disabled option hinting at a teacher role; the choice simply isn't part of the form.

Some platforms do enable a **"What do you want to do?"** step with two cards — **Follow courses** and **Teach courses** — but this only appears if your administrator has specifically turned on registration as a teacher. Even then, choosing to teach may require your account to be approved before you get teacher rights.

![The registration form on a platform with teacher self-registration enabled, showing the "Follow courses" / "Teach courses" role picker](../../.gitbook/assets/student-registration-form.png)

If you need a teacher account and don't see this option, ask your platform administrator to create one for you or upgrade your existing account.

## Terms and Conditions and CAPTCHA

Depending on your platform's configuration, the form may also include:

* A **Terms and Conditions** checkbox near the bottom of the form ("I have read and agree to the Terms and Conditions"), with the full text shown in a scrollable box above it.
* A **CAPTCHA** challenge at the end of the form, asking you to type the letters shown in an image. See [CAPTCHA](../account-and-security/captcha.md) for why this is there.

On some platforms, submitting the form shows you a confirmation step ("You confirm that you really want to subscribe to this platform.") before your account is actually created — this is a safeguard against accidental submissions, not an extra approval step.

## What Happens After You Submit

Depending on how your administrator configured registration, one of three things happens:

* **You're signed in immediately** — the most common setup, especially for open platforms.
* **Your account needs approval** — your account is created but disabled until an administrator manually approves it. You'll be notified once that happens.
* **You need to confirm your e-mail address** — you'll receive a confirmation link by e-mail; your account is disabled until you click it.

If you're not sure which applies to you and nothing seems to happen after registering, check your inbox (including spam) for a message from the platform, or contact your administrator.

## Tips

* **Use an e-mail address you check regularly** — it's how you'll receive password resets, course invitations, and account confirmations.
* **Choose a strong password** — the strength indicator on the form gives you real-time feedback as you type.
* **Can't register at all?** Reach out to whoever manages your platform — self-registration being closed is a deliberate choice on many institutional and corporate platforms.
