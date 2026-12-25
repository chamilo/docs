# BuyCourses: Payments and Recurring Services

The **BuyCourses** plugin sells access to courses and sessions and can offer paid services. Payment methods depend on which gateways have been configured for the installation.

## Payment configuration

Open **Administration > Plugins > BuyCourses** and go to its payment configuration area. Maintain the gateway credentials on the server, not in a learner-facing page. Existing methods such as Stripe and PayPal continue to operate independently of BTCPay Server.

### BTCPay Server (course and session purchases)

The plugin also supports **BTCPay Server** for purchases of courses and sessions:

1. Enable the BTCPay payment method in BuyCourses configuration.
2. Set the BTCPay **Server URL**, **Store ID**, **Greenfield API key** and **webhook secret**.
3. Use the payment configuration's **connection test** to confirm Greenfield API access.
4. Configure the webhook at the BTCPay end using the webhook URL shown by the plugin and the same secret.
5. Complete a small test purchase before offering this option to learners.

The buyer is redirected to the BTCPay-hosted checkout. Chamilo verifies webhook signatures and retrieves the invoice again to validate the **store, amount, currency and order details** before marking the order paid and enrolling the purchaser. A browser return can reconcile a missed or delayed webhook. Repeated notifications do not create duplicate fulfilment.

Only verified settled payments (including accepted overpayments and explicitly administrator-marked settled invoices) grant access. **Partial, late, expired or invalid payments must not be treated as automatically fulfilled**; exceptional payments require manual review.

**Existing installations:** Run the plugin's update procedure once to create `plugin_buycourses_btcpay_account`. An administrator can open `/plugin/BuyCourses/update.php` or save the BTCPay payment configuration, which also ensures the plugin table exists. This update is specific to BuyCourses, not a global database migration.

BTCPay is **not** documented here as a recurring-services gateway; do not assume it implements Stripe/PayPal-style automatic subscription renewals.

## Recurring service lifecycle

Learners can use **My Services** to view their active recurring services and their purchase/payment history. For services with supported automatic renewals:

* Each renewal payment has its own historical record and receipt.
* Cancelling a renewal prevents future charges but leaves the paid service accessible until its current paid period expires.
* Administrators can also cancel renewals from the **service sales report**.
* An active, pending or otherwise live recurring subscription is protected against duplicate purchases.
* An expired or fully cancelled service can be purchased again.

**Purchase history** and **payment history** are separate: a single service purchase may have several renewal payments. Do not infer that a renewed payment is a second purchase.

## Service sales payment totals

In the administrator **service sales report**, two columns help distinguish the original order amount from payments collected over time:

* **Last payment** displays the date of the most recent recorded successful payment for that service sale. If no payment date is available, the report shows a dash.
* **Total collected** shows the initial collected purchase amount plus recorded successful renewal amounts, formatted in the service currency. It is not the same as the price of a single billing period.

The calculation uses the service sale audit history, avoids counting duplicate renewal events and accounts for the initial Stripe subscription charge without counting it twice. For exceptional payment or refund cases, reconcile the report with the payment provider; the amount shown is not a gateway payout or a separate refund ledger.

## Historical Stripe subscriptions

BuyCourses can reconcile Stripe invoice history for older recurring services whose renewal transactions were not fully recorded in the plugin audit log. The **My Services** view and service sales report can refresh those records and update the locally known paid period and totals. Administrators should verify exceptional payment-history differences against Stripe rather than editing sales directly.

## Filtering sales reports

The **course and session sales report** can be filtered by order status, user, date range or email. Optional product filters let you narrow results by product type and product name. The **service sales report** supports status filtering plus user/email/name/order-reference search and a service-name search. Review the active filters before exporting or reconciling sales; the two report screens have different filter controls.

See [BuyCourses sales filters PR #9387](https://github.com/chamilo/chamilo-lms/pull/9387).

## Messaging buyers from sales reports **v3.1**

A platform administrator can contact buyers directly from the course and session sales report or the service sales report. This is useful for following up on pending orders or communicating with customers who purchased a particular product.

1. Open the relevant BuyCourses sales report and apply the desired filters, such as order status or product name.
2. Tick the checkboxes next to the sales you want to include. **Select all** selects the rows displayed on the current report page only. Select no more than 100 sales at a time.
3. Click **Send message**. Chamilo opens its existing internal message composer with the eligible buyers already selected as recipients. If several selected sales belong to the same buyer, that buyer appears only once.
4. Review the recipients, enter the subject and message, and send it from the composer when ready.

Changing the report page or sorting can reset the selection; check the displayed count before opening the composer. Only active, non-anonymous buyers are eligible. In a multi-URL installation, buyers must belong to the current portal, and sales explicitly linked to a course or session must also belong to that portal. Global and user-related service sales do not record their original portal, so these cannot be filtered by the original purchase URL.

If any selected sale is no longer eligible, the selection is rejected and you must select the sales again. Opening the composer does not send a message, change the order status, confirm a payment or enroll a buyer. Message delivery follows the existing Chamilo messaging behavior and configuration.

## Subscription-linked course lifecycle and deletion safeguards

BuyCourses can close, hide and reactivate courses associated with recurring service subscriptions as their paid status changes. In a service's **Subscription behavior JSON**, `hide_after_days` specifies the delay after closure before hiding a course (default 30 days), while `delete_after_days` specifies the delay after hiding before permanent deletion. Deletion is disabled by default (`null`); only a positive value makes a course eligible.

Administrators can review eligible, pending and blocked courses at `/admin/buycourses/course-lifecycle`. The interface supports a non-destructive simulation and targeted deletion of **one eligible course per execution**, guarded by explicit confirmation. The CLI processor `chamilo:buycourses:process-recurring-subscriptions` also supports `--dry-run`, `--delete-expired` and `--max-deletions` (1–25). Without `--delete-expired`, it does not permanently delete courses.

**Permanent deletion is destructive.** Keep backups and test with disposable courses first. Eligibility checks protect active sales, session-linked courses and inconsistent ownership; automatic deletion is blocked for multi-access-URL installations. Review concurrent renewal/deletion behavior before scheduling destructive cleanup in production. See [subscription course lifecycle PR #9442](https://github.com/chamilo/chamilo-lms/pull/9442).

## Purchase-attempt reminders **v3.1**

BuyCourses can send a follow-up mail when a learner starts buying a course, session or service but does not confirm payment. The cycle is based on the date of the purchase attempt, not on a session start date, so it works for courses and services as well as sessions.

1. In the plugin settings, turn on **Enable purchase-attempt reminders**.
2. Open **BuyCourses > Purchase reminders** and add one or more reminders. Each reminder has:
   * a number of days after the attempt — day 0 means the first scheduled run after the attempt, unless the attempt is less than one hour old
   * a multilingual subject and body (use the `translate_html` editor), including the `((purchase_link))` placeholder
   * an optional percentage or fixed discount
   * a checkbox for every individual course, session or service the reminder should apply to
3. Point the system cron at the console command, for example every hour:

```
php bin/console buycourses:send-purchase-reminders
```

`--limit` (default 100, maximum 500) caps how many reminders a run may send. `--dry-run` shows what would be sent without sending mail or writing coupons.

The plugin settings form and the reminders page warn when the feature is enabled but the command has not completed in the last 24 hours.

Only purchase attempts created after the feature is first enabled receive reminders. The cycle stops when the sale is completed or cancelled, when the product is no longer for sale, or when the session has already started. Each reminder is sent at most once per sale.

`((purchase_link))` opens the checkout for that pending sale. Only the buyer, while logged in, can use it. If the reminder includes a discount, opening the link applies a single-use coupon that is tied to that buyer and that sale: it cannot be shared or reused, it expires after the number of days set on the reminder (30 days if left empty), and it is also cancelled when the next reminder for the same sale is sent.

**Existing installations:** run the plugin's update procedure once to create the reminder tables, or turn the setting on in the plugin configuration, which also creates them. This update is specific to BuyCourses, not a global database migration.


## Operational checks

After upgrading, test a complete course purchase, a session purchase if sold, a delayed/replayed webhook, expired and partial BTCPay invoices, an automatic renewal, and cancellation with access lasting until the end of the paid period. Keep credentials and webhook secrets out of screenshots, logs, and support tickets.

## Payment hardening

### Gateway amount check (Redsys / Cecabank)

When the bank notifies the platform that a payment succeeded, BuyCourses compares the amount the bank charged (in cents, from the signed notification) with the price of the sale. If they differ, the notification is refused, the sale stays pending and a line `[BuyCourses] Redsys notification refused` or `[BuyCourses] Cecabank notification refused` is written to the PHP error log. Normal payments are unaffected.

If a sale stays pending although the buyer paid, check the log: a price changed after the order was created, or a partial payment, will show up there. Complete such a sale manually from the sales report once verified.

### Security tokens

* Coupon forms (add / configure), the public plan cards form, and the payout actions use the same BuyCourses admin token as every other plugin admin page. A form left open for a long time still works as long as the session is alive; after logging out and in again, reload the page before saving (otherwise a "Not validated" message is shown).
* The "request invoice" page (`request_invoice.php`) and the web trigger of `process_recurring_subscriptions.php` need the token in the link (`buycourses_admin_sec_token=...`). Links that were bookmarked or mailed without it show "Not validated". The command-line/cron run (`php .../process_recurring_subscriptions.php` or the console command) is unchanged and needs no token.
* Success pages (PayPal, Stripe, subscriptions, services) only show a sale to the user who bought it.
* Payout actions (PayPal mass payment, cancelling a payout) are restricted to platform administrators (session administrators are no longer accepted) and must be sent as POST with the token.

### Dates

The end date of a subscription sale is now always computed in UTC, like the sale date, whatever the server timezone is.

### Multi-URL limits

The course-creation and hosting limits applied when a service expires follow the same rule as the rest of the platform: a setting locked, or marked not changeable, on the main URL cannot be overridden by another URL.

Changes: [BTCPay #9286](https://github.com/chamilo/chamilo-lms/pull/9286), [recurring services #9288](https://github.com/chamilo/chamilo-lms/pull/9288), [Stripe reconciliation #9293](https://github.com/chamilo/chamilo-lms/pull/9293), [service sale totals #9220](https://github.com/chamilo/chamilo-lms/pull/9220), [purchase-attempt reminders #9484](https://github.com/chamilo/chamilo-lms/pull/9484) (fixes [#2627](https://github.com/chamilo/chamilo-lms/issues/2627)).

