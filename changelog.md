## 0.10.0

Verify access and session tokens with the shared `TokenVerifier` (micronaut-utility-beans 2.3.0 and micronaut-ui-auth
1.3.0): RS256 tokens signed by a key in auth's published key set are accepted alongside legacy HS512 tokens, which
still need `signingKey`.

## 0.9.0

Update dependencies to latest micronaut 5.x, java 25.

## 0.8.0

Serve the shared auth routes so the header bar can sign people in and out here.

## 0.7.0

Update to latest micronaut 5.x, java 25.