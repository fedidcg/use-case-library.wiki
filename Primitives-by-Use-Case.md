| Usage           | Protocol      | Flow                                          | 3P Cookies | Link Decoration | Redirect |
| --------------- | ------------- | --------------------------------------------- | ---------- | --------------- | -------- |
| Sign-in         | OIDC          | Implicit + form POST                          | No         | Yes             | Yes      |
| Sign-in         | OIDC          | Code flow                                     | No         | Yes             | Yes      |
| Sign-in         | OIDC          | SPA: Code + PKCE                              | No         | Yes             | Yes      |
| Sign-in         | OIDC          | SPA: Implicit, fragment                       | No         | Yes             | Yes      |
| Sign-in         | SAML 2.0      | Redirect + POST                               | No         | Yes             | Yes      |
| Sign-in         | SAML 2.0      | Artifact binding                              | No         | Yes             | Yes      |
| Sign-in         | WS-Federation | Redirect + POST                               | No         | Yes             | Yes      |
| Sign-out        | OIDC          | RP-Initiated Logout                           | No         | Yes             | Yes      |
| Sign-out        | OIDC          | Front-Channel Logout                          | Yes        | Yes             | No       |
| Sign-out        | OIDC          | Backchannel Logout                            | No         | No              | No       |
| Sign-out        | OIDC          | Session Management                            | Yes        | No              | No       |
| Sign-out        | SAML 2.0      | Single Log Out (SLO)                          | Maybe      | Yes             | Yes      |
| Token Retrieval | OAuth 2.0     | Code flow                                     | No         | Yes             | Yes      |
| Token Retrieval | OAuth 2.0     | SPA: Code + PKCE                              | No         | Yes             | Yes      |
| Token Renewal   | OAuth 2.0     | SPA: background token renewal (iframe)        | Yes        | Yes             | Yes      |
| Token Renewal   | OAuth 2.0     | SPA: background token renewal (refresh token) | No         | No              | No       |
| Token Usage     | OAuth 2.0     | JS bearer token                               | No         | No              | No       |
