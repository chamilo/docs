# CampusConnect **v3.1**

CampusConnect is an experimental Chamilo plugin for sharing course references between institutions through an ECS8 (E-Learning Community Server) installation. It provides a first academic workflow for discovering external courses, assigning them to learners and sending remote enrolment requests.

{% hint style="warning" %}
This is a pilot integration, not a complete cross-institution enrolment or single sign-on solution. Publishing course metadata or submitting an ECS membership request does not grant access to a remote course. The receiving institution must provision and verify the actual enrolment independently.
{% endhint %}

## Requirements and configuration

1. Arrange an ECS8 server, credentials for the institution's participant, and the appropriate community memberships and course exchange permissions with the ECS operator.
2. Install and enable **CampusConnect** on the relevant portal using [Managing Plugins](managing-plugins.md). Plugin installation creates the local assignment and remote request tables.
3. Have the server operator configure the connection for the portal's access URL ID in the PHP process environment. Replace `<id>` in the following names with that numeric ID. These are deployment settings, not fields in the plugin's web configuration.

| Environment variable | Purpose |
| --- | --- |
| `CHAMILO_CAMPUSCONNECT_<id>_URL` | HTTPS ECS server base URL |
| `CHAMILO_CAMPUSCONNECT_<id>_USERNAME` | ECS participant account |
| `CHAMILO_CAMPUSCONNECT_<id>_PASSWORD` | ECS credential; alternatively supply a password file |
| `CHAMILO_CAMPUSCONNECT_<id>_PASSWORD_FILE` | Readable, protected credential file, used when the password environment variable is absent |
| `CHAMILO_CAMPUSCONNECT_<id>_PORTAL_URL` | Canonical HTTPS Chamilo portal URL when Chamilo uses the default access URL placeholder |
| `CHAMILO_CAMPUSCONNECT_<id>_ENROLMENT_MAP_FILE` | Protected JSON mapping file for approved remote enrolment routes (required for remote requests) |

Keep credentials outside the web root and source control. Restrict file access to the operator and the PHP service account as appropriate. Use trusted HTTPS certificates and the correct canonical portal URL; do not relax TLS verification to make a connection work. Connections and local records are scoped to the current portal.

## Checking the ECS connection

Open **CampusConnect** from the administration dashboard (the plugin administration page is `/plugin/CampusConnect/admin.php`). Click **Check ECS connection** to discover communities, participants and received course references. Check the current participant and recipient memberships before proceeding. Diagnostics are read-only: they do not publish courses, enrol learners or grant access.

The **CampusConnect course exchange** page (`/plugin/CampusConnect/courses.php`) is an administrator pilot for listing institutions and references, inspecting a resource by ID, and publishing, updating or withdrawing a course. The academic workspace offers selection forms for everyday pilot operations.

## Academic workspace

Open **CampusConnect academic workspace** from the plugin administration page, or use `/plugin/CampusConnect/academic.php` on the Chamilo portal. Provide the workspace link to eligible users during the pilot; a dedicated Vue navigation interface is not yet available. Users must be active, non-guest members of the current portal. The sections shown depend on their permissions:

| Role | Available operations |
| --- | --- |
| Platform administrator | Publish eligible portal courses, browse received courses, manage assignments and remote requests for eligible portal learners |
| Course teacher | Publish, update and withdraw references for eligible base courses they teach |
| Human resources manager (HRM) | Browse received courses and manage assignments and remote requests for active learners they follow |
| Learner | View their own assignments and remote request states; use the optional lab launch when eligible |

### Sharing local courses

1. In **My publications**, select **Publish local course**, a course and a recipient institution/membership.
2. Confirm the action and submit it. Only registered-user (enrolled users only), platform-open or public courses eligible for publication are offered; hidden or closed courses are excluded.
3. Refresh the publications list to review the accepted reference. To edit an existing publication, select **Update published course and recipient**, the course, the publication and the intended recipient. Updating replaces the recipient.
4. Select **Withdraw published course** and confirm to remove an existing publication from ECS.

A publication exposes course metadata (title, reference, language and URL), not the course content or enrolment rights. Withdrawing a reference is not equivalent to unenrolling learners. Refresh the list before retrying a failed or uncertain write, and do not assume a timeout means that ECS rejected it.

### Discovering and assigning external courses

1. As an administrator or HRM, open **External courses**.
2. Select an available external course and an eligible learner, confirm and click **Assign student**.
3. Open **Student assignments** to review the saved assignment and its status. The learner can see the assignment in their own workspace.

A local assignment is a record of the academic decision, not a remote enrolment. The pilot views are intentionally bounded; a partial-results message may appear when a limit, timeout or invalid remote resource prevents showing all records.

### Remote enrolment requests

Remote requests require an approved CMS course mapping provided by the server operator in `ENROLMENT_MAP_FILE`. This is a JSON list of mappings, not a list of arbitrary course URLs. Each mapping must uniquely match the ECS scope and catalogue reference and include the following keys:

* `ecs_scope`, `catalogue_id`, `course_key`, `course_url`, `cms_id` and `lecture_id`: the verified catalogue and remote CMS course identity. Use strings for these values, including the numeric resource IDs; the scope is derived by Chamilo from the configured ECS endpoint, account and participant identity.
* `owner_pid`, `sender_mid`, `receiver_mid` and `community_id`: positive integer participant and membership identifiers obtained from the ECS operator and the approved route.

The catalogue and CMS resources must agree with the mapping; a course URL alone is not sufficient to determine a remote enrolment route. The membership request uses an isolated generated person identifier rather than the learner's local username.

In **Student assignments**, select the assignment, then choose and confirm one of these actions:

* **Submit remote enrolment request** — Send a membership request through ECS. The request is tracked locally.
* **Reconcile remote request** — Check the current ECS request state, especially after an uncertain submission or withdrawal. Do this before retrying an uncertain write.
* **Withdraw remote enrolment request** — Withdraw the ECS request. Arrange and independently verify the revocation of remote access with the receiving institution.

The following statuses describe the request, not the actual receiving LMS enrolment:

| Status | Meaning |
| --- | --- |
| Local assignment — remote access not granted | No remote request has been recorded |
| Submission uncertain | Reconcile before retrying |
| Request sent to ECS | ECS request recorded; remote enrolment not confirmed |
| Withdrawal pending reconciliation | Check the ECS request state |
| Request withdrawn from ECS | Remote revocation not confirmed |
| ECS request missing | Remote status unknown |

**Remove local assignment** is available only if no remote request record exists. Retain the assignment and its history if a remote request has already been recorded. Do not delete records directly to bypass reconciliation.

## Optional federated access pilot

Federated launch is disabled by default. It requires an explicitly configured `CHAMILO_CAMPUSCONNECT_<id>_LAB_LAUNCH_URL`, an approved HTTPS receiving endpoint, an approved course mapping, compatible receiver-side integration, and an existing native enrolment on the receiving LMS. The optional `launch_url` in the approved mapping can select the approved destination for that course; its origin must agree with the mapped course URL.

In the pilot, a fully authenticated learner with an eligible submitted assignment can select their external course in **Student assignments** and click **Access external course (lab)**. Follow the continuation prompt promptly. An existing remote Moodle session should be logged out before a new pilot launch. Chamilo verifies the route and obtains an ECS launch ticket; the receiving LMS must independently verify the learner's active native enrolment before establishing access. Merely enabling the Chamilo plugin does not install a receiver or enable federation on a remote LMS.

An end-to-end lab test with an independently configured Moodle receiver verified course exchange, native enrolment and an authenticated learner session. This validation does not establish production interoperability for arbitrary LMS installations. Keep federated access disabled outside an explicitly coordinated test environment until receiver automation, remote enrolment confirmation and active-session revocation have been validated.

## Current limitations

* Course exchange shares references and metadata; it does not copy learning materials, synchronize grades or automatically grant access.
* Receiver-side provisioning and automation, confirmation of actual remote enrolment or revocation, and the final Vue interface remain follow-up work.
* Use a test community and test learners first. Coordinate identity handling, enrolment, withdrawal and data retention with each participating institution before production use.
