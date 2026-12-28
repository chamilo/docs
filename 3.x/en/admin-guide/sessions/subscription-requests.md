# Session Subscription Requests

Some sessions need an approval before a learner joins them. With subscription requests, the learner asks for the session in the sessions catalogue, and their student boss, an administrator, or both decide (from v3.1).

The feature applies to sessions only, not to courses taken outside a session. It is disabled by default.

## Enabling the feature

1. Go to **Administration > Configuration settings > Workflows**.
2. Set **Enable session subscription requests** to **Yes** and save.

The other settings of the feature are next to it. They are all described in [Workflows Settings](../platform-settings/workflows-settings.md#session_subscription_requests_enabled).

## Setting up a session

While the feature is enabled, the session creation and edit forms have a **Subscription requests** section, under the advanced settings:

* **Approval mode** — whether learners subscribe themselves as before, need the approval of an administrator, or need the approval of their student boss and then of an administrator.
* **Seats** — the number of learners the session accepts. When the session is full, new requests are still accepted and wait. They can be approved when a seat becomes free. Leave empty for no limit.
* **Teaching hours** and **Cost** — used by the yearly limits.
* **Induction session** — the session a learner must pass before requesting this one. You can pick a session that is open or has not started yet. The field only appears when **Require the induction session** is enabled.
* **Terms to accept** — a text the learner accepts when requesting. If you leave it empty, the default terms of the platform apply. If both are empty, nothing is asked.

Copying a session copies these fields.

The feature uses the student bosses already assigned to learners on the platform. When a learner has none, **Requests of learners without a student boss** decides whether the request goes to the administrators or is refused.

## Limits

The yearly limits (sessions, teaching hours, cost) and the induction session are all optional. When several are set, a request must satisfy all of them. A learner can reach a limit but not exceed it.

* Pending requests count towards the limits, as do the sessions the learner is already subscribed to.
* A session belongs to the year in which its access starts. The **First day of the year for yearly limits** setting moves the start of the year.
* A learner has passed an induction session when they are subscribed to it and have passed the gradebook of every course in it.

The limits are checked when the learner requests the session, and again when an administrator approves it.

On the session overview page, the folded **Subscription requests** box, below the general properties, shows these values for the session, along with the yearly limits set for the platform.

## Deciding on requests

The **Session requests** menu entry opens the page that concerns you:

* **Requests to approve**, for student bosses.
* **Session subscription requests**, for platform and session administrators. Approving a request subscribes the learner. An administrator who is also a student boss gets there to their **Requests to approve** with the button of the same name.

In the student boss's list, the title of a session opens its presentation page, and the **Seats occupation** column shows the occupied seats out of the total, for example `3 / 10`. The administrators' list has the same column.

In the administrators' list, the title of a session opens its overview, and the number in the **Seats** column shows the requests of that session only.

A session administrator sees the requests of the sessions they administer. When **Allow session admins to manage all sessions** is enabled, they see and decide on the requests of all sessions of the portal.

A rejection can carry a reason, which is sent to the learner. A learner can request a session again after a rejection.

## Messages

Each step sends an e-mail and a message in the platform inbox, in the recipient's language:

* The learner is told that the request was received, then whether it was approved or rejected.
* Each student boss of the learner is asked to decide. The first decision counts.
* When the request reaches the administrator step, the administrators of the session are asked to confirm it. If the session has none, the platform administrators are asked.

The message to a student boss contains a link that lets them decide without logging in. Anyone who has the link can use it, so it should not be forwarded. It stops working once the request is decided or cancelled, or after the number of days set in **Validity of the approval link sent by email, in days** (14 by default).

## Reminders

A console command reminds student bosses and administrators of the requests waiting for them. Each person receives one message listing their pending requests.

```bash
php bin/console chamilo:subscription-request:remind          # lists who would be reminded
php bin/console chamilo:subscription-request:remind --send   # sends the reminders
```

Chamilo does not run it by itself. Add it to the server's scheduled tasks, for example once a week.
