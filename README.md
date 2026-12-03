# Jellyfin in a homelab

This repo is my personal configuration for using jellyfin
on my homelab.
Jellyfin is a free software media system.
The
[Jellyfin docs](https://jellyfin.org/docs/)
are pretty good and can explain a bit more about what that
means.

## PCI Passthrough

I've configured the VM that is running jellyfin to use
PCI passthrough for the GPU to help with transcoding.
See the [Proxmox docs](https://pve.proxmox.com/wiki/PCI_Passthrough)
and the [Jellyfin docs](https://jellyfin.org/docs/general/post-install/transcoding/hardware-acceleration/intel)
for how to set that up.

## Media Storage

I'm storing the assets on a mounted
NAS drive rather than on the VM.
The drives are mounted in the docker-compose as docker volumes.

## UI Configuration

### LDAP authentication with Authentik

Install Jellyfin's **LDAP Authentication** plugin, then configure it under
**Dashboard > Plugins** to connect to the Authentik LDAP outpost. Use the
following settings (replace `example.com` with the host configured as
`LDAP_CERT_DOMAIN` / `tls_server_name` for the outpost):

| Jellyfin setting | Value |
| --- | --- |
| LDAP Server | `ldap.example.com` (the LDAP outpost certificate host) |
| LDAP Port | `636` |
| Secure LDAP | Enabled |
| LDAP Bind User | `cn=jellyfin-ldap-ldapservice,ou=users,dc=ldap,dc=example,dc=com` |
| LDAP Bind User Password | Generated service-account password from Terraform output `ldap_service_accounts.jellyfin.password` |
| LDAP Base DN for searches | `dc=ldap,dc=example,dc=com` |
| LDAP Search Filter | `(memberOf=cn=Jellyfin LDAP Users,ou=groups,dc=ldap,dc=example,dc=com)` |
| LDAP Search Attributes | `uid, cn, mail, displayName` |
| LDAP Uid Attribute | `uid` |
| LDAP Username Attribute | `cn` |
| Enable User Creation | Enabled |
| LDAP Admin Filter | `(memberOf=cn=Jellyfin LDAP Admins,ou=groups,dc=ldap,dc=example,dc=com)` |

Retrieve the generated bind password from the Terraform state. Authentik
MFA is supported: users with MFA enabled enter their normal Authentik
password followed by a semicolon and their current TOTP token
(`password;123456`). See the [Authentik setup notes](../authentik/README.md#jellyfin-ldap-integration)
and [Authentik's Jellyfin integration docs](https://integrations.goauthentik.io/media/jellyfin/).

### Remote IP address filter

In Jellyfin, open **Dashboard > Networking**, enable **Allow remote
connections to this server**, and set **Remote IP address filter** to the
same Cloudflare IP ranges/netmasks configured in
`traefik-public/docker.env` as `CLOUDFLARE_IP_LIST`. This lets Jellyfin
accept the forwarded client IPs from the Cloudflare proxies. See the
[Traefik public setup notes](../traefik-public/README.md#crowdsec).
