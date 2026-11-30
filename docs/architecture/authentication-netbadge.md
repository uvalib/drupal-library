# Authentication (NetBadge)

Authenticated access uses UVA **NetBadge** (SAML) via SimpleSAMLphp and the
`drupal/simplesamlphp_auth` module.

## Request flow

- HTTPS is terminated at the **upstream load balancer**; the container itself serves
  plain HTTP on port 80.
- Apache (`package/data/etc/apache2/sites-enabled/000-default.conf`) proxies
  `/simplesaml/` → `http://sp:80/simplesaml/`, where `sp` is the `drupal-netbadge`
  SimpleSAMLphp service provider container.
- `SIMPLESAMLPHP_CONFIG_DIR=/var/simplesamlphp/config` is set as an Apache `SetEnv`.

## HTTPS awareness behind the load balancer

Because the container serves HTTP but sits behind an HTTPS-terminating load balancer,
the vhost sets:

```apache
SetEnvIf X-Forwarded-Proto "https" HTTPS=on
```

This makes Drupal/SimpleSAMLphp treat the request as secure so that
`session.cookie.secure` doesn't fail on the HTTP-serving container.

!!! note "Rationale"
    Terminating TLS at the load balancer and serving HTTP in the container is the
    standard pattern for this infrastructure. The `X-Forwarded-Proto` mapping is the
    glue that keeps secure-cookie logic working. See
    [ADR 002](../adr/002-https-at-load-balancer.md). A related failure mode and its fix
    are documented in
    [Troubleshooting → SimpleSAMLphp secure cookie](../troubleshooting/simplesamlphp-secure-cookie.md).

## Session cookie scope (shared with other sites)

Library production sets the SimpleSAMLphp session cookie `SimpleSAMLSessionID` (and the auth-token
cookie `SimpleSAMLAuthToken`) with `SIMPLESAML_COOKIE_DOMAIN=library.virginia.edu` (`terraform-infrastructure`,
`library.virginia.edu/production/ansible/container_0.env.managed`). Browsers store that as
`.library.virginia.edu`, so the cookies are sent to **every** `*.library.virginia.edu` host,
not just this site.

**Effect on other apps:** another SimpleSAMLphp app on a subdomain that also uses the default
cookie name receives this cookie first or alongside its own. PHP uses the first cookie of a
given name, so anyone logged in to both sites gets the wrong session and loops between the
app and NetBadge. This broke NetBadge on DSF production on 2026-11-23, after its Drupal 11
cutover. It was fixed by giving DSF its own cookie names (`DSFSimpleSAMLSessionID` and
`DSFSimpleSAMLAuthToken`) in `terraform-infrastructure`. Both are needed: SimpleSAMLphp compares the
auth-token cookie with the session and rejects the session (`Invalid AuthToken cookie`) when a
same-named cookie from another app is sent first. A private window worked; a normal profile that had logged in to
the Library site did not. DSF's own cookie is host-only, so DSF does not disturb Library.

**Rules for now:**

- Do not change Library's cookie name or domain without a review: it signs every user out
  and other apps may rely on the shared scope (for example between `www.` and the apex).
- Any new SimpleSAMLphp app under `*.library.virginia.edu` needs its own
  `session.cookie.name` and its own `session.authtoken.cookiename`.

**Follow-up:** during the Library Drupal 11 work, decide whether to narrow this cookie to the
Library host or give it a unique name, and test it on staging. Tracked in the Drupal 11 plan
(`drupal-config-scan`, `docs/drupal-11/README.md`).

> The static copy served by `devops_docs` (`package/data/opt/drupal/web/modules/custom/devops_docs/static/`)
> is built from these files; rebuild it with `scripts/build-docs.sh` before it ships.

## Related components

- The SimpleSAMLphp SP container lives in the `uvalib/drupal-netbadge` repo.
- The `uvalib/drupal-uvaldap-module` (cloned to `web/modules/uvaldap`) provides LDAP
  integration.
