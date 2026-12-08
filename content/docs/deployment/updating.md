---
title: "Updating"
date: 2025-11-13T11:58:19+02:00
---

## Generic instructions

<div class="pc-callout">
{{< callout >}}
Backward compatibility is kept on the level of public APIs of Private Captcha, not service configuration itself. It is your responsibility to check for any and all changes before applying updates.
{{< /callout >}}
</div>

<div class="pc-callout">
{{< callout type="info" >}}
It is **not** recommended to use something like a ~~now-dead~~ [Watchtower](https://github.com/containrrr/watchtower) or any other solution that automatically bumps tag versions.
{{< /callout >}}
</div>

<div class="pc-callout">
{{< callout type="warning" >}}
  Before **each** update make sure to backup your data in case you're using any backup solutions.
{{< /callout >}}
</div>

For this guide it is assumed you are using the [self-hosting repository](https://github.com/PrivateCaptcha/self-hosting) setup.

0. (optional) Make backups if you're using any backup solution.
1. Navigate to the repo
    ```bash
    cd /path/to/the/self-hosting/repo/checkout
    ```
2. Pull latest changes
    ```bash
    git pull
    ```
3. Pull new images
    ```bash
    docker compose pull
    ```
4. Check which version is currently running
    ```bash
    docker compose ps
    ```
5. Perform all instructions below for each version between running version and the one you're about to upgrade to.
    <div class="pc-callout">
    {{< callout >}}Changes in files to look out for: `compose.yml`, `.env.prod.example` {{< /callout >}}
    </div>
6. Recreate containers with new images
    ```bash
    docker compose up -d
    ```

## Notable deployment changes

<div class="pc-callout">
{{< callout type="info" >}}
These are only deployment-specific changes. For general feature changelog, click [here]({{< relref "/docs/changelog.md" >}}).
{{< /callout >}}
</div>

### v1.48.0

- widget has been updated, purge the CDN cache

### v1.47.0

- widget has been updated, purge the CDN cache

### v1.46.0

- widget was updated, purge the CDN cache
- to enable [Edge protection]({{< relref "docs/reference/edge-protection.md" >}}) you need to setup `PC_EDGE_TOKEN_SIGNING_PRIVATE_KEY` and `PC_EDGE_TOKEN_SIGNING_PUBLIC_KEY`

### v1.45.0

- widget was updated, purge your CDN cache

### v1.44.0

- big change to the widget's solver, purge your CDN cache and test the difficulty

### v1.38.0

- both widget and portal were updated, purge your CDN cache

### v1.37.0

> includes v1.36.0

- widget has been updated, purge your CDN cache

### v1.34.0

- new recommended environment variable `CACHE_DIRECTORY` (systemd-style naming, no `PC_` prefix), if set, enabled cache persistence during restarts, which has great security benefits.
- widget has been updated, purge your CDN cache

### v1.32.0

- new important (yet optional) environment variable has been added: `PC_FINGERPRINT_HEADER` which, if set, will be used for puzzle requester identification instead of IP address. For example, if you use Bunny CDN, you can set it to `CDN-JA4` to use JA4 TLS fingerprint.
- new environment variable `PC_WIDGET_NOTICE` allows to show a system notice on widgets, if respective properties have `show_notice` enabled in Postgres (admin-level action)
- widget has been updated, purge your CDN cache

### v1.30.0

- widget has been updated, purge your CDN cache

### v1.28.1

> NOTE: Versioning now follows semver logic so this release v1.28.x follows v0.0.27 practically speaking

- Postgres major version increase to 18 and ClickHouse to 25 in docker compose stack. Make sure to backup your data before updating!
- widget has been updated, purge your CDN cache
- if you're monitoring Private Captcha with Prometheus-compatible agent: 
    - a new metric has been added: `server_platform_drop_total` with dimension `type` (specifies amount of internal events dropped due to concurrency pressure)
    - ClickHouse health metric name was changed to `server_platform_health_clickhouse` for consistency with Postgres version (previous prefix was `portal_platform_`)
    - for all HTTP metrics dimension `label` was changed to `method` (typo fixed)

### v0.0.26

- widget has been updated, purge your CDN cache
- if you're monitoring Private Captcha with Prometheus-compatible agent, a new metric has been added: `fine_api_error_total` with dimensions `code`, `method`, `service`, `handler`. This is the metric for [platform API]({{< relref "docs/reference/platform-api.md" >}}) errors.

### v0.0.24

- widget has been updated, purge your CDN cache
- a new [environment variable]({{< relref "docs/deployment/configuration.md" >}}) is available for Enterprise edition: `EE_AUDIT_LOGS_DAYS` (retention period in days for audit logs)

### v0.0.23

- a new [environment variable]({{< relref "docs/deployment/configuration.md" >}}) _can_ be added: `PC_COUNTRY_CODE_HEADER` (a header from CDN provider with 2-letter country code). Usual suspects are: Bunny CDN (`CDN-RequestCountryCode`), CloudFlare (`CF-IPCountry`), AWS CloudFront (`CloudFront-Viewer-Country`)

### v0.0.22

- a new *highly recommended* (albeit non-mandatory) [environment variable]({{< relref "docs/deployment/configuration.md" >}}) _has_ to be added: `PC_ID_HASH_SALT` (used to obscure internal IDs in URLs)
- in case you're monitoring Private Captcha with Prometheus-compatible agent, a new metric has been added: `fine_http_error_total` with dimensions `code`, `method`, `service`, `handler`. This is the metric for "soft" internal errors happening in Portal.

### v0.0.21

- widget has been updated, purge your CDN cache


### v0.0.16

- a new mandatory [environment variable]({{< relref "docs/deployment/configuration.md" >}}) has to be added: `PC_XSRF_KEY` (which does what it says on the box)