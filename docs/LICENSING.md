# Licensing and enterprise activation

OJP AI Platform is proprietary commercial software. A licence key activates a
signed entitlement bound to a device and an OJP product audience
(`ojp_ai_platform`). An OJP IDE entitlement does not unlock OJP AI Platform.

## Plans

| Plan | Monthly | Annual | Users | Documents | AI questions / month |
| --- | ---: | ---: | ---: | ---: | ---: |
| Free | £0 | £0 | 1 | 25 | 100 |
| Professional | £19.99 | £199.99 | 1 | 1,000 | 2,000 |
| Team | £99 | £990 | 10 | 5,000 | 10,000 |
| Business | £299 | £2,990 | 30 | 25,000 | 50,000 |
| Enterprise | Custom | Custom | Configurable | Configurable | Configurable |

Plan limits and prices are configurable in the OJP licensing service.

## Activation

A licensed deployment receives a licence key and activates it against the OJP
licensing endpoint:

```bash
curl -fsS https://licensing.ojpapps.com/v1/activate \
  -H 'Content-Type: application/json' \
  -d '{"licence_key":"OJP-...","device_id":"device-...","device_name":"Office Mac"}'
```

The service returns a short-lived Ed25519-signed token. The deployment verifies
the signature and audience with the public key only; it never receives the
private signing key or Stripe secret. Tokens include the plan, features, limits,
device binding, expiry and offline grace period.

## Offline and enterprise licences

Enterprise customers may receive a longer-lived signed token for an isolated
deployment. The token includes a configurable offline grace period. Technical
enforcement in a customer-controlled deployment is necessarily limited: a
customer with administrative control of the host can modify the software. OJP
therefore combines signed entitlements with contractual terms, support policy
and audit rights for enterprise deployments.

## Subscription status

OJP Licensing processes Stripe subscription webhooks and stores licence status
(`active`, `trialing`, `past_due`, `canceled`, `revoked`). The customer
deployment verifies the signed token; the licensing service is authoritative for
activation and refresh. Card data is handled by Stripe and is never stored by
OJP or the desktop app.

## Data separation

Licensing records contain customer/organisation identifiers, plan, device
registration and Stripe identifiers. They must not contain customer documents,
AI prompts, conversations or confidential matter content.

## Limitations of the 0.9.1 beta

Self-serve checkout and automatic licence delivery are not enabled in the
desktop beta. Paid pilots require a written order. The website pricing is
indicative until live Stripe prices and tax settings are approved.
