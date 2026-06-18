# SSH CA Cert Principal Authentication

## Summary

rio-gateway supports SSH user certificates signed by a trusted SSH CA. The CA
line in `authorized_keys` is a trust anchor, not a tenant label. Tenant routing
comes from the certificate principal on the matched user certificate, and the
first valid principal auto-creates the tenant row in the scheduler database.

This feature lets one CA issue certs for multiple tenants without baking a
tenant name into the CA entry itself or depending on the builder for cert
distribution.

## Goals

- Accept OpenSSH `cert-authority` entries in the gateway auth file.
- Authenticate SSH user certificates signed by those CAs.
- Derive the tenant name from the cert principal.
- Auto-provision a tenant row the first time a valid cert principal appears.
- Keep `principals=` on the CA line as an allowlist only.
- Preserve raw SSH public key support for non-CA deployments.

## Non-Goals

- The CA comment is not used for routing.
- Multiple certificate principals are not accepted as an identity source.
- Host certificates are not supported by this gateway path.

## File Format

The gateway still loads an OpenSSH `authorized_keys`-format file.

Supported entry types:

- Raw SSH public key entries
- `cert-authority` entries with an SSH CA public key

Supported CA options:

- `cert-authority`
- `principals="a,b,c"` as a principal allowlist

Unsupported options cause the entry to be skipped.

## Authentication Flow

1. The client offers an SSH public key.
2. The gateway checks whether the key matches a loaded raw key or a trusted CA
   entry.
3. If the key is a certificate, the gateway validates the cert signature
   against the CA fingerprint.
4. The gateway requires the cert to be a user certificate.
5. If the CA line has `principals=`, the cert must contain at least one allowed
   principal.
6. The gateway derives the tenant name from the cert principal.
7. If the tenant row does not exist yet, the gateway asks the scheduler to
   create it.
8. The derived tenant name is passed to the scheduler as
   `SubmitBuildRequest.tenant_name`.

## Tenant Identity Rules

- Raw SSH keys:
  - tenant name comes from the server-side `authorized_keys` comment
  - tenant row is not auto-created; bootstrap it explicitly via admin/CLI
- SSH CA certs:
  - tenant name comes from the cert principal
  - first valid use auto-creates the tenant row
  - the CA comment is ignored for tenant routing
- If a cert has zero or multiple principals, it is rejected
- If the principal is not a valid tenant label, the gateway degrades to
  single-tenant mode

## Example

Trusted CA entry:

```text
cert-authority principals="team-infra,team-platform" ssh-ed25519 AAAA... comment
```

Signed user cert:

```text
ssh-keygen -s ca_key -I alice-20260617 -n team-infra -V +7d id_ed25519.pub
```

In this example:

- the CA public key is trusted
- only `team-infra` and `team-platform` principals are allowed
- the cert principal `team-infra` becomes the tenant name

## Failure Modes

- Unknown CA key: reject at offer time.
- Non-user cert: reject.
- Invalid cert signature: reject.
- Principal not on the CA allowlist: reject.
- Zero or multiple principals on the cert: reject.
- Empty auth file or no valid entries: fail startup / reload.

## Implementation Notes

- `rio-gateway/src/server/keys.rs` parses `authorized_keys` entries into raw
  keys and CA trust anchors.
- `rio-gateway/src/server/connection.rs` validates certs and derives the
  tenant from the cert principal, provisioning the tenant row on first use.
- `principals=` is only a CA allowlist. It does not set the tenant name.
- CA comments are ignored for tenant routing.
