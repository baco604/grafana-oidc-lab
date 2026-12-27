# grafana-oidc-lab: Onboarding Grafana to Authentik with OpenID Connect

Built in a personal lab. This lab federates Grafana to Authentik with **OIDC** and maps Authentik groups to Grafana's **Admin / Editor / Viewer** roles through a `groups` claim. It's the second app I've federated, after [sso-lab](https://github.com/baco604/sso-lab) (SAML into WordPress), so it repeats the onboarding pattern with a different protocol.

Earlier labs: [jml-lab](https://github.com/baco604/jml-lab) · [authentik-mfa-lab](https://github.com/baco604/authentik-mfa-lab) · [sso-lab](https://github.com/baco604/sso-lab) · [rbac-lab](https://github.com/baco604/rbac-lab)

## What I built

- **OIDC provider in Authentik:** a Confidential client with one strictly matched redirect URI (`/login/generic_oauth`). I limited the grant types to authorization code and refresh token, and kept the scopes to `openid email profile`.
- **Endpoints read from the IdP, not a guide:** the Authorize, Token and Userinfo URLs came from the provider's Overview and match its OpenID discovery document.
- **Grafana Generic OAuth:** a "Sign in with Authentik" button, with account creation on first login.
- **Group-to-role mapping (layer two of RBAC):** a JMESPath expression evaluated on the `groups` claim, with a least-privilege fallback:
  ```
  contains(groups[*], 'Grafana Admins') && 'Admin' || contains(groups[*], 'Grafana Editors') && 'Editor' || 'Viewer'
  ```
- **Break-glass account kept:** Grafana's local admin still works if Authentik or the OIDC config breaks.

## SAML (sso-lab) vs OIDC (this lab)

| | SAML (WordPress) | OIDC (Grafana) |
|---|---|---|
| Token format | Signed XML assertion | JSON Web Token |
| App registers | ACS URL + Entity ID | Redirect URI + client ID |
| Trust | IdP's public signing cert | Shared client secret + IdP's JWKS keys |
| Where the token travels | Through the browser | Server to server (the browser only carries a short-lived code) |
| Discovery | Metadata XML | `.well-known/openid-configuration` |

## Design choice: open app, mapped roles

In [rbac-lab](https://github.com/baco604/rbac-lab), I gated WordPress on a group, so non-members are refused. Here, **Grafana has no group binding on purpose**: everyone can read dashboards, and the `groups` claim decides who can edit or administer. Testing an unmapped user shows the fallback lands them as Viewer, not Admin.

## Results

| Test user | Authentik group | Grafana role |
|---|---|---|
| Admins-group member | Grafana Admins | **Admin** |
| Editors-group member | Grafana Editors | **Editor** |
| Unmapped user | neither | **Viewer** |

All three signed in through Authentik (explicit consent). I confirmed their roles in Grafana under Organization users. Grafana's org Admin is not the server-wide Grafana Admin role, and this setup never assigns that one.

## Break/fix: redirect URI mismatch

I broke the most common OIDC failure on purpose by adding an `x` to the end of the registered redirect URI. Grafana's sign-in stopped at Authentik with a **Redirect URI Error**, before anyone logged in. Authentik's Events > Logs recorded only my configuration change (*Model updated: Grafana OIDC*), not the failed sign-in, so the error page was the evidence of the failure and the log showed who changed what and when. Restoring the exact URI fixed it, and Sign in with Authentik worked again. The details are in [RUNBOOK.md](RUNBOOK.md).

![Redirect URI Error](screenshots/04-break-redirect-uri-error.png)

## Screenshots

The server address, client ID and usernames are blurred. The client secret is never shown.

**Authentik OIDC provider: Confidential, strict redirect URI, endpoints**
![Provider](screenshots/01-authentik-oidc-provider.png)

**Grafana role mapping (strict mode off, Viewer fallback)**
![Role mapping](screenshots/02-grafana-role-mapping.png)

**Grafana Organization users: Admin, Editor, Viewer from Authentik groups**
![Org users](screenshots/03-grafana-org-user-roles.png)

## How this maps to other platforms (concepts, not hands-on claims)

| What I built in Authentik | Microsoft Entra ID | Okta | AD FS (on-prem) |
|---|---|---|---|
| Confidential OIDC client + secret | App registration with a client secret | OIDC Web app integration | Application group with a server application |
| Exact redirect URI | Redirect URI (mismatch = AADSTS50011) | Sign-in redirect URIs | Redirect URI on the server app |
| `groups` claim from `profile` | Add groups claim (Token configuration) | Groups claim with a filter | Send Group Membership as a Claim rule |
| Groups mapped to Admin/Editor/Viewer | App roles assigned to groups | Groups claim mapped by the app | Transform an Incoming Claim rule |

See [RUNBOOK.md](RUNBOOK.md) for the procedure and troubleshooting.
