---
title: "Why a JWT Can Still Work After Logout"
description: >-
  Logging out can stop an app from getting a new token while the old one still
  works. When is it enough to wait for a token to expire, and when should an API
  block it?
tags: [backend, security]
relatedPosts: [hashing-vs-encryption-vs-encoding]
draft: false
author: mxpadidar
publishedAt: 2026-12-11
heroImage: ../assets/hero-images/jwt-after-logout.png
---

A signed JWT tells the API what the login service knew when it issued the token. The user’s role can change later, or their session can end. Neither change updates the token. When the API receives it, it has to decide which details it can still trust and which ones it needs to check again.

## A valid signature doesn’t mean the token is for your API

A signed JSON Web Token (JWT) contains facts called *claims*, such as a user ID. The signature lets the API check that a trusted service signed those claims and that no one has changed them. The API still needs to check what the claims say.

Set the [validation rules][jwt-bcp] in your JWT library. Tell it which login service to trust (`iss`), which keys to use, and which signing algorithm to allow. Check that the token names your API as an intended recipient (`aud`). Require an expiration time (`exp`) and reject expired tokens. Test a token with no `exp`, too: checking a date when it exists is different from requiring one.

Suppose the same service signs tokens for billing and orders. A billing token reaches the orders API. Its signature is valid, but its audience is `billing`, so the API must reject it. Even if the audience is `orders`, the API still needs to check whether this user can read the order they asked for.

## A role can change before a token expires

Expiration limits how long the API accepts a token. It doesn’t tell the API whether the user still has the permissions listed in it. Choose a token lifetime based on how long you can accept an old permission. If a change must take effect right away, use the token to identify the user, then check their current permission before allowing the action.

At 10:00, a support engineer gets a five-minute token that says `role: admin`. At 10:01, their manager removes that role. If the API reads the role only from the token, the engineer can still delete an account until 10:05. If the API checks the current role before each deletion, it can refuse the very next request.

## Refresh token rotation helps detect reuse

An app uses an access token to call an API. It uses a refresh token to ask the login service for a new access token. If someone copies a reusable refresh token, they can keep getting new access tokens too. A short access token lifetime won’t stop them.

With [refresh token rotation][oauth-bcp], each refresh token works once. The service marks the old token as used and creates its replacement in a single step. That way, two requests can’t both use the same token successfully. The service also remembers which tokens belong to the same login.

Suppose the app uses refresh token `R1` and gets `R2` in its place. Later, the service sees `R1` again. Someone might have copied it, or the app might have missed the response and tried again. The service can’t tell who has `R2`. To be safe, it can stop accepting `R2` and require a new login. That stops the next refresh. It doesn’t cancel the access token the API already accepts.

## A blocklist can stop an access token before it expires

A blocklist is a list of tokens the API must reject even if they pass its other checks. Give each access token a unique ID (`jti`). After checking the token, the API looks for its issuer and ID on the list. Once the API would reject the token as expired, you can remove the entry.

The trade-off is an extra check on each request. Every API that accepts the token needs an up-to-date list. Blocking one token doesn’t block other tokens from the same session. If logout must stop *all* requests from that session right away, it may be simpler to check whether the session is still active.

Suppose an app writes an access token to a log by mistake. The token has twenty minutes left. Deleting the log entry won’t stop someone from using a copy, and replacing the refresh token won’t help either. Put the exposed token on the blocklist, and the API can reject the copy on the next request. The user’s other sessions can stay open.

[jwt-bcp]: https://www.rfc-editor.org/rfc/rfc8725.html#section-3
[oauth-bcp]: https://www.rfc-editor.org/rfc/rfc9700.html#section-4.14.2
