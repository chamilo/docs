# Registration Settings

Self-registration policy and post-registration redirects — what new users are asked for and where they land.

Access these settings under **Administration > Configuration settings > Registration**. This category contains **21 settings**, listed below with the title and comment shipped in the platform's settings fixtures (`SettingsCurrentFixtures.php`).

> The variable name in code is shown in monospace. Use it when scripting via the API or when you need to change those settings at a global level by editing [`config/settings_override.yaml`](https://github.com/chamilo/chamilo-lms/wiki/Configurations#configsettings_overridesyaml).

## Settings

### `allow_double_validation_in_registration`

**Double validation for registration process**

Simply display a confirmation request on the registration page before going forward with the user creation.

*Default: `false`*


### `allow_fields_inscription`

**Restrict fields shown during registration**

If you only want to show some of the available profile field, your can complete the array here with sub-elements 'fields' and 'extra_fields' containing arrays with a list of the fields to show.

### `allow_invitation_registration` **v3**

**Allow registration via course invitation links**

When enabled, a teacher/admin can send a one-time invitation link from a course's Users tool that lets an unregistered person reach the registration form and register even while general self-registration (`allow_registration`) is disabled.

*Default: `false`*

See [Subscribing Users](../../teacher-guide/assessing-learners/subscribing-users.md#inviting-users-by-email) for the teacher-facing side of this feature.

### `allow_lostpassword`

**Lost password**

Are users allowed to request their lost password?

*Default: `true`*

### `allow_registration`

**Registration**

Is registration as a new user allowed? Can users create new accounts?

*Default: `false`*

### `allow_registration_as_teacher`

**Registration as teacher**

Can one register as a teacher (with the ability to create courses)?

*Default: `false`*

### `allow_terms_conditions`

**Enable terms and conditions**

This option will display the Terms and Conditions in the register form for new users. Need to be configured first in the portal administration page.

*Default: `false`*

When enabled, a platform administrator, or a learner's superior, can manage a learner's agreement from three places: the user information page (**Administration > Users**, then the user), the learner's tracking page in **Reporting** and the learner's page of the global reporting (`/reporting/learners/<id>`). The button is the same everywhere:

* **Send legal agreement** sends the learner a message, signed with the sender's name, asking them to sign the terms and conditions, with a link to the address set in [`course_validation_terms_and_conditions_url`](course-settings.md#course_validation_terms_and_conditions_url).
* **Delete legal agreement** appears once the learner has accepted, and removes that acceptance, so the learner is asked to accept the terms and conditions again.


### `hrm_autosubscribe`

**Human resources manager autosubscribe**

Course codes separated by `|` (for example `COURSE001|COURSE002`). When an HRM logs in, Chamilo automatically subscribes the user to the listed courses without changing the user role. The legacy setting name `registration.drh_autosubscribe` remains recognized for compatibility.

### `extendedprofile_registration`

**Portfolio fields at registration**

Which of the following fields of the portfolio have to be available in the user registration process? This requires that the portfolio option be enabled (see above).

### `extendedprofile_registrationrequired`

**Required portfolio fields in registration**

Which of the following fields of the portfolio are *required* in the user registration process? This requires that the portfolio option be enabled and that the field be also available in the registration form (see above).

### `extldap_config`

**LDAP connection configuration**

Array defining host and port for the LDAP server.

### `hide_legal_accept_checkbox`

**Hide legal accept checkbox in Terms and Conditions page**

If set to true, removes the "I have read and accept" checkbox in the Terms and Conditions page flow.

*Default: `false`*


### `platform_unsubscribe_allowed`

**Allow unsubscription from platform**

By enabling this option, you allow any user to definitively remove his own account and all data related to it from the platform. This is quite a radical action, but it is necessary for portals opened to the public where users can auto-register. An additional entry will appear in the user profile to unsubscribe after confirmation.

*Default: `false`*


### `redirect_after_login`

**Redirect after login (per profile)**

Define redirection per profile after login using a JSON object like {"STUDENT":"", "ADMIN":"admin-dashboard"}

*Default:*
```json
{
  "COURSEMANAGER": "courses",
  "STUDENT": "courses",
  "HRM": "",
  "SESSIONADMIN": "admin-dashboard",
  "STUDENT_BOSS": "main/my_space/student.php",
  "INVITEE": "courses",
  "ADMIN": "admin"
}
```

Use the `HRM` role key in new redirect configurations. Existing maps containing `DRH` are still read for compatibility; if both keys are present, `HRM` takes precedence.

### `required_extra_fields_in_inscription`

**Required extra fields during registration**

Array of extra field identifiers that must be completed during user registration.

### `required_profile_fields`

**Required fields during registration**

Array of profile field names (email, phone, language, official_code) that must be provided during registration.

### `send_inscription_msg_to_inbox`

**Send the welcome message to e-mail and inbox**

By default, the welcome message (with credentials) is sent only by e-mail. Enable this option to send it to the user's Chamilo inbox as well.

*Default: `false`*


### `sessionadmin_autosubscribe`

**Session admin autosubscribe**

Session administrator autosubscribe - not available yet

### `student_autosubscribe`

**Learner autosubscribe**

Learner autosubscribe - not yet available

### `teacher_autosubscribe`

**Teacher autosubscribe**

Teacher autosubscribe - not yet available

### `user_hide_never_expire_option`

**Hide 'never expires' option for users**

Remove the option 'never expires' when creating/editing a user account.

*Default: `false`*



### `user_temp_password` **v3.1**

**Temporary passwords**

When enabled, the **Register student** page of the session admin dashboard shows a **Temporary password** column with a **Generate** button that creates a temporary password for a learner: an 8-character code that the learner uses once, with their username, instead of their usual password. Logins made with a code are listed in **Security > Login attempts**.

*Default: `false`*

See [Session Admin Dashboard](../sessions/session-admin-dashboard.md#giving-a-learner-a-temporary-password) for how it works.

### `user_temp_password_limit` **v3.1**

**Temporary password lifetime (seconds)**

The number of seconds a temporary password (`user_temp_password`) can be used after it is generated. Empty or 0 means 1800 seconds (30 minutes).

*Default: `1800`*
