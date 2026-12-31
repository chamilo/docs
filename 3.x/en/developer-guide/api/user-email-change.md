# User Email Change **v3.1**

The `email` field of a user is changed with `PATCH /api/users/{id}` or `PUT /api/users/{id}`.

```http
PATCH /api/users/42
Authorization: Bearer <token>
Content-Type: application/merge-patch+json
Accept: application/json

{ "email": "jdupont@example.com" }
```

## Access

| Caller | Allowed |
|--------|---------|
| `ROLE_ADMIN` | Any user they may edit |
| Any other user | Their own address, when `profile.changeable_options` contains `email` and the platform does not ask for a password confirmation |

The platform asks for the confirmation when `profile.allow_users_to_change_email_with_no_password` is `false` (the default value) and the user has the `platform` authentication source. Only the profile edition page can ask for the password, so the API answers `403` in that case.

Sending the current address is never refused, so a client that sends back the whole user is not blocked.
