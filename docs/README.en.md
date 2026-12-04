# .github

> Shared DNA for every Bookios repo: issue and PR templates, contribution guide and reusable CI workflows.

[English](README.en.md) · [Türkçe](README.tr.md) · [Русский](README.ru.md)

## What it is

GitHub's special organization repo. Files here apply to every repo in `bookios` that doesn't have its own. **This repo is public**: nothing internal or secret goes here.

## What's inside

```
.github/workflows/build-image.yml   reusable: build ARM64 image, push to ECR through OIDC, then scan it
                                    (Trivy pinned by commit; secret or fixable critical CVE fails)
.github/workflows/tofu-check.yml    reusable: tofu fmt + validate on pull requests
.github/workflows/security-scan.yml reusable: Trivy scan for secrets, vulnerable dependencies
                                    (fails) and misconfigurations (report); every repo calls it
                                    from its own security.yml on PRs, main and every Monday
.github/dependabot.yml              weekly updates for the actions used here
.github/pull_request_template.md
CONTRIBUTING.md                     branches, commits, reviews
profile/README.md                   the public face of github.com/bookios
```

## Rules for this repo

- Workflows log in to AWS with OIDC roles, never with stored keys.
- Changes here affect every repo: keep them small and announce them.

## How we work

- `main` is protected: every change goes through a pull request with 1 approval, signed commits, squash merge.
- Branch names: `feat/…`, `fix/…`, `docs/…`, `chore/…`.
- Commit messages: short, imperative, in English (`Add dev VPC`, `Fix NAT route`).
- **No secrets in Git, ever.** People's secrets live in Bitwarden, workload secrets in AWS Secrets Manager.
- Internal tools are reachable only through the VPN (`gate.bookios.com`).

## Related repos

- [`fundamentum`](https://github.com/bookios/fundamentum): infrastructure (OpenTofu)
- [`fabrica`](https://github.com/bookios/fabrica): server configuration (Ansible)
- [`gubernator`](https://github.com/bookios/gubernator): deployments (Argo CD)
- [`formae`](https://github.com/bookios/formae): Helm charts
- [`cor`](https://github.com/bookios/cor): backend: spine API and workers
- [`fenestra`](https://github.com/bookios/fenestra): website
- [`tabularium`](https://github.com/bookios/tabularium): backoffice
- [`auris`](https://github.com/bookios/auris): mobile app
- [`codex`](https://github.com/bookios/codex): runbooks and decisions

## Status

Workflows, PR template, contribution guide, profile and Dependabot in place.
