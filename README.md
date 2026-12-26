# Ansible collection: Encryption

Ansible collection for TLS certificates, published as `adnoctem.encryption`.

> [!WARNING]
> The roles date from 2023 and have not been tested since. Do not use them on a server yet.

## Roles

| Role      | What it does                                    |
| --------- | ----------------------------------------------- |
| `certbot` | Issues and renews TLS certificates with Certbot |

The repository still contains older roles that will be removed: `acme_sh`, `lego`.

## Installation

The collection is not on Ansible Galaxy yet. Install it from this repository:

```shell
ansible-galaxy collection install git+ssh://git@github.com/adnoctem/ansible-collection-encryption.git,main
```

## Usage

```yaml
- hosts: all
  become: true
  roles:
    - role: adnoctem.encryption.certbot
```

The variables of a role and their default values are in its `defaults/main.yml`.

## Contributing

See [CONTRIBUTING.md](docs/CONTRIBUTING.md) for the commit message format.

## License

[MIT](LICENSE)
