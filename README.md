<p align="center">
    <!-- ansible-collection-encryption -->
    <img src="https://raw.githubusercontent.com/ansible/logos/eabcf6c60b7fac6d3fbe1b3db7307fbd39142e6b/community-marks/Ansible-Community-Mark-Pool.svg" alt="Ansible Community Mark" width="256">
    <h1 align="center">ansible-collection-encryption</h1>
</p>

[![License](https://img.shields.io/github/license/adnoctem/ansible-collection-encryption?label=License)][license]
[![Testing](https://github.com/adnoctem/ansible-collection-encryption/actions/workflows/testing.yaml/badge.svg)][ci_testing_workflow]
[![GitHub Release](https://img.shields.io/github/v/release/adnoctem/ansible-collection-encryption?label=Release)][github_releases]
[![GitHub Activity](https://img.shields.io/github/commit-activity/m/adnoctem/ansible-collection-encryption?label=Commits)][github_commits]
[![Renovate](https://img.shields.io/badge/Renovate-enabled-brightgreen?logo=renovate&logoColor=1A1F6C)][renovate]
[![PreCommit](https://img.shields.io/badge/PreCommit-enabled-brightgreen?logo=precommit&logoColor=FAB040)][precommit]

`ansible-collection-encryption` is an open-source [MIT][license]-licensed Ansible collection, `adnoctem.encryption`, with roles that request and renew TLS certificates on Debian and Ubuntu servers with certbot.

## 📖 Overview

The collection gets TLS certificates for servers. Its `certbot` role installs certbot from the distribution, requests certificates from Let's
Encrypt or another ACME CA, and leaves the renewal to the timer the distribution ships. Web server configuration stays with the web server's
role, which points to the certificate files. The roles run from an operator's workstation or from AWX, and stop with a message on a system they do
not support, or on incomplete input, before they change anything.

Every role is tested with [Molecule][molecule] in Docker containers that boot systemd, on Debian 13, Ubuntu 24.04 and Ubuntu 26.04, with
ansible-core 2.21 and 2.22. A test applies the role, applies it a second time and fails if anything changed, and then checks the result on the
system: services running, files as configured, the software working. The same tests run locally with `make test` and on every pull request.

## ✨ TL;DR

```shell
ansible-galaxy collection install git+ssh://git@github.com/adnoctem/ansible-collection-encryption.git,main
```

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
        certbot_reload_services: [nginx.service]
```

Read the [user guide][usage] for setup, configuration, everyday tasks and troubleshooting, and the [upgrade guide][upgrading] before moving to
a newer version.

## 🛠️ Roles

| Role                      | Does                                                                                                          | Tested on                             |
| ------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------- |
| [`certbot`][certbot_role] | Requests and renews TLS certificates from an ACME CA with the webroot, standalone or Cloudflare DNS challenge | Debian 13, Ubuntu 24.04, Ubuntu 26.04 |

### 🔃 Contributing

Refer to the [Contributing Guidelines][contributing] and the [Code of Conduct][conduct]; report vulnerabilities privately as described in the
[Security Policy][security].

### 📥 Maintainers

This project is owned and maintained by [Ad Noctem Collective][org]; refer to the [`AUTHORS`][authors] or [`CODEOWNERS`][owners] for more information. You may
also use the linked contact details to reach out directly.

### ©️ Copyright

- _Sources provided by:_ **[Ad Noctem Collective][org]** under the **[MIT License][license]**

Ansible is a trademark of Red Hat, Inc. This project is not affiliated with or endorsed by Red Hat. The logo comes from
[ansible/logos][ansible_logos], licensed under CC BY-SA 4.0.

<!-- INTERNAL REFERENCES -->

<!-- File references -->

[license]: LICENSE
[usage]: docs/USAGE.md
[upgrading]: docs/UPGRADING.md
[contributing]: docs/CONTRIBUTING.md
[conduct]: docs/CODE_OF_CONDUCT.md
[security]: docs/SECURITY.md
[authors]: .github/AUTHORS
[owners]: .github/CODEOWNERS
[certbot_role]: roles/certbot/README.md
[ci_testing_workflow]: https://github.com/adnoctem/ansible-collection-encryption/actions/workflows/testing.yaml

<!-- General links -->

[org]: https://github.com/adnoctem
[github_releases]: https://github.com/adnoctem/ansible-collection-encryption/releases
[github_commits]: https://github.com/adnoctem/ansible-collection-encryption/commits/main/

<!-- Third-party -->

[renovate]: https://renovatebot.com/
[precommit]: https://pre-commit.com/
[molecule]: https://docs.ansible.com/projects/molecule/
[ansible_logos]: https://github.com/ansible/logos
