# Ansible Role: `adnoctem.encryption.certbot`

Requests and renews TLS certificates from Let's Encrypt or another ACME CA with certbot on Debian 13 and Ubuntu 24.04 and 26.04. It installs
certbot from the distribution, uses the webroot, standalone or Cloudflare DNS challenge, and reloads the services that use the certificates.

```yaml
- name: Request a certificate
  hosts: web
  become: true
  roles:
    - role: adnoctem.encryption.certbot
      vars:
        certbot_agree_tos: true
        certbot_certificates:
          - name: www
            domains: [example.com, www.example.com]
            webroot: /var/www/acme
```

The [usage guide][usage] describes each challenge and the messages the role stops with. Every variable is described in the role's argument
specification, which `ansible-doc` prints:

```shell
ansible-doc --type role adnoctem.encryption.certbot
```

<!-- File references -->

[usage]: ../../docs/USAGE.md#get-started
