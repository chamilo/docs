# Session Coaches API

Integrations can make a teacher a coach of a session, or of one course in a session, and take them off again. These are the generic resources of the `session_rel_user` and `session_rel_course_rel_user` tables, used here by an administrator.

## Authentication and access

Every operation below requires authentication with the `ROLE_ADMIN` platform role. Use the authentication method described in [Authentication](authentication.md).

## What a coach is made of

| Coach | `session_rel_user` | `session_rel_course_rel_user` |
|-------|--------------------|-------------------------------|
| General coach of the session | `relationType: 3` | none |
| Course coach in the session | `relationType: 2` | `status: 2`, one row per coached course |

This is what the session administration screens create. A course coach therefore takes two calls, in this order.

Before assigning a course coach, check that:

* the user is a teacher (`status: 1` when the user is created, see [User Creation](user-creation.md));
* the course is already part of the session. The API does not check it: otherwise the assignment is saved but is not used anywhere.

## Routes

| Method | Endpoint | Purpose |
|--------|----------|---------|
| `POST` | `/api/session_rel_users` | Make a user a coach of a session (general or course coach) |
| `POST` | `/api/session_rel_course_rel_users` | Make a course coach coach one course of the session |
| `GET` | `/api/session_rel_users?session={id}&user={id}&relationType=2` | Find the session relation of a coach |
| `GET` | `/api/session_rel_course_rel_users?session={id}&course={id}&user={id}` | Find the course assignment of a coach |
| `DELETE` | `/api/session_rel_course_rel_users/{id}` | Stop coaching one course of the session |
| `DELETE` | `/api/session_rel_users/{id}` | Remove a coach from the session (from v3.1) |

## Assigning a course coach

```http
POST /api/session_rel_users
Authorization: Bearer <admin-token>
Content-Type: application/json

{
  "session": "/api/sessions/178",
  "user": "/api/users/1664",
  "relationType": 2
}
```

```http
POST /api/session_rel_course_rel_users
Authorization: Bearer <admin-token>
Content-Type: application/json

{
  "session": "/api/sessions/178",
  "course": "/api/courses/641",
  "user": "/api/users/1664",
  "status": 2
}
```

Both answer `201 Created` with the new relation and its `@id`. Repeat the second call for each course the coach should coach in the session. For a general coach, send only the first call with `"relationType": 3`.

## Removing a coach

To stop coaching one course but stay coach of the session's other courses, delete that course assignment:

```http
DELETE /api/session_rel_course_rel_users/128
Authorization: Bearer <admin-token>
```

To remove the coach from the session, delete their session relation (from v3.1):

```http
DELETE /api/session_rel_users/416
Authorization: Bearer <admin-token>
```

Both answer `204 No Content`. Removing a course coach from the session also removes every course they coach in that session, so that no course assignment is left without its session relation. Their coaching in other sessions is not affected. (from v3.1)

| Status | When |
|--------|------|
| `403` | The caller is not a platform administrator |
| `404` | The relation does not exist or, in a multi-URL installation, its session does not belong to the current access URL |
| `422` | The relation is not a coach one. Remove learners with the [Session Student Enrollment API](session-students.md); HR managers and session administrators are managed from the session administration (from v3.1) |

## Implementation

* Resources: `src/CoreBundle/Entity/SessionRelUser.php` and `src/CoreBundle/Entity/SessionRelCourseRelUser.php`
* Coach removal: `src/CoreBundle/State/SessionRelUserDeleteProcessor.php` (from v3.1)
* Tests: `tests/CoreBundle/Api/SessionRelUserDeleteApiTest.php` (from v3.1)
