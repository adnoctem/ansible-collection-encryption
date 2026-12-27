# ✅ TODOs - `ansible-collection-encryption`

## ➕ Additions

## ✏️ Planned Changes

- [ ] In a later update or review after first publication, retire the Release workflow's `bootstrap` input and narrow the Checkov `CKV_GHA_7`
      suppression in `.github/linters/.checkov.yaml` to the remaining `sha` input.
- [ ] Confirm on the first GitHub Actions run that the test systems boot on GitHub's runners as they do on Docker Desktop with WSL 2, and record the
      duration of a Molecule job.
- [ ] Apply the collection from AWX once it runs, with the collection listed in the project's `collections/requirements.yml`.
- [ ] Remove the `meta-runtime[unsupported-version]` skip in `.github/linters/.ansible-lint.yml` once ansible-lint knows ansible-core 2.21.
- [ ] Support the Red Hat family once it is needed and tested: its codenames, a repository task file for dnf and a test system.
- [ ] Prove a `dns-cloudflare` request end to end against a test zone with its own scoped token, which needs a Cloudflare account and cannot run
      in the public CI.
- [ ] Test on a virtual machine that `certbot.timer` renews a certificate that is due and the deploy hook reloads the service.

## 💡 Ideas

- [ ] Further DNS providers when a host needs one.
- [ ] ACME profiles and the short-lived certificates Let's Encrypt offers, once certbot in the supported distributions can request them.

## 🔗 Links
