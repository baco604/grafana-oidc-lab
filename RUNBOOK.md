# RUNBOOK: Onboard an application to SSO with OIDC (Grafana)

**What it does:** Federates Grafana to Authentik with OpenID Connect (authorization code flow), so people sign in with their Authentik account and land in the Grafana role their Authentik group maps to.

**When to run it:** In this lab, once, by hand. At a real company, it starts with an access or SSO request from the app's owner (for example, "Can we get single sign-on for Grafana?"). The app owner approves who gets which role, and IAM/security approves the integration itself. It goes through a ticket so the configuration and the approvals are on record.

**Before you run it:** Get these from the app team:
- **The exact redirect URI.** For Grafana it's `http://<grafana-host>:<port>/login/generic_oauth`. Build it from the URL people actually use to reach Grafana: same scheme, host, port and path. `localhost` won't match an IP.
- Whether the app can keep a secret. Grafana runs on a server, so it's a **Confidential** client.
- Which roles exist in the app (Admin / Editor / Viewer), who should get each, and what an unmapped user should get.
- A local admin (break-glass) account in the app that doesn't depend on SSO.

**Run order:**
1. **Authentik provider:** OAuth2/OpenID Provider `Grafana OIDC`, explicit-consent flow, Confidential, one strict redirect URI, grant types limited to authorization code and refresh token, scopes `openid email profile` (`profile` is the mapping that carries the `groups` claim). Record the client ID and secret.
2. **Authentik application:** `Grafana` (slug `grafana`) using that provider. No group binding on purpose, because everyone may read dashboards. What differs per person is their role.
3. **Grafana settings:** Administration > Authentication > Generic OAuth. Enter the client ID and secret, the scopes, and the Authorize, Token and Userinfo URLs copied from the provider's Overview (and matching its `.well-known/openid-configuration`). Turn on Allow sign up, then **Save and enable**.
4. **Role mapping:** Authentik groups `Grafana Admins` and `Grafana Editors`, plus this Role attribute path in Grafana:
   ```
   contains(groups[*], 'Grafana Admins') && 'Admin' || contains(groups[*], 'Grafana Editors') && 'Editor' || 'Viewer'
   ```
   Strict mode stays off, and the fallback stays `'Viewer'`.

The provider comes first because Grafana can't be configured without what it produces: the client ID, the secret and the endpoint URLs. The redirect URI also has to be registered before anyone tries to sign in.

**How you know it worked:** In Grafana, under Administration > Users and access > Users > Organization users:

| Test user | Authentik group | Grafana role |
|---|---|---|
| Admins-group member | Grafana Admins | **Admin** (Administration menu present) |
| Editors-group member | Grafana Editors | **Editor** (can build dashboards; no Users and access or Authentication) |
| Unmapped user | neither | **Viewer** (signed in, not refused, not Admin) |

The local `admin` account still signs in with its username and password.

**If it goes wrong:**
- **First check: the redirect URI.** Compare the `redirect_uri` in the address bar of the error page with the provider's Redirect URIs, character by character: scheme, host, port, path, trailing slash.
- **Redirect URI break/fix (Section 05, done on purpose):**
  - **What broke:** I added an `x` to the registered redirect URI in Authentik, so it ended `/login/generic_oauthx`.
  - **What I saw:** Clicking Sign in with Authentik stopped at Authentik before the login screen: *"Redirect URI Error: The request fails due to a missing, invalid, or mismatching redirection URI (redirect_uri)."* The address bar showed Grafana asking for `.../login/generic_oauth`, which no longer matched what was registered.
  - **Where I saw it:** The error page was the only evidence of the failure. Events > Logs showed just *Model updated: Grafana OIDC* by akadmin, which records who changed what and when. There was no entry for the failed sign-in, because Authentik refused the request before anyone logged in.
  - **What fixed it:** Restoring the redirect URI to the exact value recorded before the change (`http://<grafana-host>:<port>/login/generic_oauth`). Sign in with Authentik then landed in Grafana again.
  - **Next time:** Check Events > Logs for a recent change to the provider, then compare the `redirect_uri` in the error page's address bar with the registered value.
- **"Client ID Error":** a space at either end of the Client Id in Grafana, or a leftover `some_id`.
- **Everyone lands as Viewer:** the `groups` claim isn't arriving. Check that `profile` is selected on the provider and listed in Grafana's Scopes, and check the provider's Preview tab for `groups`.
- **Role doesn't change after a fix:** Grafana sets the role at login. Sign the user fully out (including Authentik) and back in.
- **Locked out:** sign in with Grafana's local admin, which bypasses OIDC.
