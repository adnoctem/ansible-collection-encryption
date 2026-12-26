# `ansible-collection-encryption` Usage

The collection `adnoctem.encryption` gets TLS certificates for servers. Its `certbot` role requests certificates from Let's Encrypt or another
ACME CA and keeps them renewed. This guide covers installing the collection, requesting certificates with each challenge, and what to do when a
request fails.

See the [README][readme] for an overview. Review the [security policy][security] before sharing diagnostics.

- [Get started][get_started]
- [Configure the roles][configure_the_roles]
- [Common tasks][common_tasks]
- [Advanced use][advanced_use]
- [Troubleshooting and recovery][troubleshooting_and_recovery]

## Get started

**On the machine that runs Ansible** you need ansible-core 2.21 or 2.22, the releases the roles are tested on, and SSH access to the hosts.

**On each host** you need one of the supported systems with systemd, Python 3 and a user that may become root:

| System       | Codename   |
| ------------ | ---------- |
| Debian 13    | `trixie`   |
| Ubuntu 24.04 | `noble`    |
| Ubuntu 26.04 | `resolute` |

Install the collection from its repository. It is not published on Ansible Galaxy:

```shell
ansible-galaxy collection install git+ssh://git@github.com/adnoctem/ansible-collection-encryption.git,main
```

In a project, list it in `collections/requirements.yml` instead, pinned to a release tag once one exists:

```yaml
collections:
  - name: git@github.com:adnoctem/ansible-collection-encryption.git
    type: git
    version: main
```

A playbook that requests a certificate for two names through a web server that serves `/var/www/acme` on port 80, and reloads nginx after each
new certificate:

```yaml
- name: Request a certificate
  hosts: web
  become: true
  roles:
    - role: adnoctem.encryption.certbot
      vars:
        certbot_agree_tos: true
        certbot_email: hostmaster@example.com
        certbot_certificates:
          - name: www
            domains: [example.com, www.example.com]
            webroot: /var/www/acme
        certbot_reload_services: [nginx.service]
```

Set `certbot_agree_tos` only after reading the CA's terms of service; the role stops while it is false.

```shell
ansible-playbook --inventory inventory.yml certbot.yml
```

The certificate and its key are in `/etc/letsencrypt/live/www/`: `fullchain.pem` and `privkey.pem` are the files a web server needs. On the host:

```shell
sudo certbot certificates
```

lists the certificate with its names and expiry date. Running the playbook a second time reports no changes.

## Configure the roles

Each role checks its variables against its argument specification before it changes anything, and stops with the name of a variable that has the
wrong type or value. The specification is the reference for every variable, its default and what it does:

```shell
ansible-doc --type role adnoctem.encryption.certbot
```

Set the variables where Ansible's precedence puts them for your inventory, usually in `group_vars/` or in the play. Keep the Cloudflare API token
in Ansible Vault or in AWX credentials, never in plain text.

## Common tasks

### Try a configuration against Let's Encrypt's staging service

Staging issues certificates nothing trusts, with far higher rate limits. Use it until a request works:

```yaml
certbot_server: https://acme-staging-v02.api.letsencrypt.org/directory
```

A certificate keeps the CA it was issued by. Before switching to production, delete it as described below, or give the production certificate
another name.

### Request a certificate for a host behind Cloudflare Tunnel

A host with no open port cannot answer the HTTP challenge. The `dns-cloudflare` challenge proves control of the domain through a TXT record
instead, and is the only one that issues wildcard certificates:

```yaml
certbot_certificates:
  - name: example
    domains: [example.com, "*.example.com"]
    challenge: dns-cloudflare
certbot_dns_cloudflare_api_token: "{{ vault_cloudflare_dns_token }}"
```

Create the token in the Cloudflare dashboard with the Zone DNS Edit permission for the zones of the certificate only.

### Request a certificate without a web server

`challenge: standalone` makes certbot answer on port 80 itself. Nothing else may listen on port 80 while it requests or renews the certificate.

### Delete a certificate

```yaml
certbot_certificates:
  - name: www
    state: absent
```

This deletes the certificate, its key and its renewal configuration. A web server that still points to the files fails at its next reload.

## Advanced use

### Use another ACME CA

Set `certbot_server` to the CA's directory URL. It must use HTTPS, and the host must trust the CA's TLS certificate. CAs that require external
account binding are not supported.

### Renew by hand

```shell
sudo certbot renew
```

renews every certificate that is due, with the challenge it was requested with, and runs the deploy hook after each renewal.

## Troubleshooting and recovery

### The role stops on the first task

`Stop unless the host runs a supported release with systemd` names the system it found. The roles support only the systems in
[Get started][get_started]; on any other they stop before changing anything.

### The role stops before a request

The messages name the variable to fix: `certbot_agree_tos` not set, a certificate without domains, a wildcard without `dns-cloudflare`, a missing
`webroot`, or a missing `certbot_dns_cloudflare_api_token`. Nothing was changed.

### A request fails

The task output carries certbot's message, and the full log is `/var/log/letsencrypt/letsencrypt.log` on the host. For `webroot`, check that
`http://<domain>/.well-known/acme-challenge/` reaches the webroot from the internet. For `dns-cloudflare`, check the token's permissions. Repeated
failures count against the CA's rate limits; try again against the staging service first.

### certbot fails with `AttributeError` in `OpenSSL`

A Python package installed with pip into `/usr/local` shadows the distribution's `python3-cryptography`, which certbot is built against. Find it with
`python3 -c 'import cryptography; print(cryptography.__file__)'` and remove the pip copy, or move the software that needs it into a virtual
environment.

<!-- INTERNAL REFERENCES -->

<!-- File references -->

[get_started]: #get-started
[configure_the_roles]: #configure-the-roles
[common_tasks]: #common-tasks
[advanced_use]: #advanced-use
[troubleshooting_and_recovery]: #troubleshooting-and-recovery
[readme]: ../README.md
[security]: SECURITY.md
