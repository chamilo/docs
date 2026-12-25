# Short URLs **v3.1**

Chamilo can issue short links for long URLs within the current portal, for example when an administrator needs to share an existing invitation link. This is an API feature; it does not replace the normal course invitation workflow or change the URLs automatically sent by existing email templates.

## Create a short URL

Authenticate as an active platform administrator registered on the current access URL, using the [normal API authentication mechanism](authentication.md). Send a `POST` request to `/api/short_urls` with `Content-Type: application/ld+json` and `Accept: application/json`.

```json
{
  "url": "/course/13/home?sid=4&gid=0",
  "expiresInSeconds": 3600
}
```

The `url` can be a path relative to the root of the Chamilo installation (starting with `/`) or an absolute URL beginning with the current portal's base URL. Query parameters and fragments are preserved. Paths must be unambiguous and already URL-safe: encoded path segments, dot segments, repeated slashes, direct external destinations and other short links are refused. The maximum input length is 8,192 characters. URL-encode query values as usual.

`expiresInSeconds` is optional. Set it to an integer from 1 to 31,536,000 seconds for an expiring link, or omit it (or use `null`) for a link without its own expiration. For an invitation or other token-based destination, use an expiration no later than the underlying invitation's validity.

A successful response has HTTP status `201`. The `shortUrl` field contains the link to share, for example `https://portal.example/s/0123456789abcdef0123456789abcdef`. The response also contains the generated `code`, `createdAt` and `expiresAt` (null for a link without expiration). There is no public API collection or item operation exposing the stored destination.

## Follow a short URL

A visitor can open the link without signing in to the short-link endpoint. A valid link returns a temporary HTTP `302` redirect to the stored path. Missing, expired or other-portal codes return HTTP `404` on a valid portal. The destination retains its usual authentication, permissions, expiration and invitation-token validation: shortening a link does not grant access, enroll a user or extend an invitation.

The link's most recent successful `GET` is recorded in `accessed_at`. `HEAD` does not record an access. Automated email security scanners and prefetchers may also issue GET requests, so this timestamp does not prove that a person read a message. Redirect responses are not cached and do not send the short URL as a referrer.

## Multi-portal and privacy considerations

A short link belongs to its issuing access URL. Create links from the portal's configured base URL; a link copied to another portal's hostname does not resolve there. Access URLs configured as login-only cannot issue or resolve short links. An installation still using the single default localhost placeholder can use its current request URL; configure the canonical access URL before operating a production portal.

Treat short links containing invitation tokens as sensitive, just like the original links. The destination path and its parameters are stored in the database. Do not shorten arbitrary third-party URLs or URLs containing passwords; do not expose real invitation tokens or short codes in logs, screenshots or support requests. The original destination continues to enforce its own access rules.

This feature does not add a graphical URL management screen, external URL shortening, link editing, automated cleanup, or automatic email rewriting.
