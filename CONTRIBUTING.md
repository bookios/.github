# Contributing to Bookios

* **Branches:** short-lived, from `main`: `feat/…`, `fix/…`, `chore/…`, `docs/…`.
* **Commits:** signed (SSH signing), imperative subject under 72 characters, e.g. `Add book search endpoint`.
* **Pull requests:** one change per PR, at least one approval, green CI. `main` is protected: no force pushes, no direct commits.
* **Secrets:** never in Git, issues, PRs or chat. They live in Bitwarden or AWS Secrets Manager.
* **Infrastructure:** every OpenTofu change is planned first; a plan with a destroy or replace needs a second pair of eyes before apply.
* **Deploys:** merging to `main` builds images; shipping means bumping the tag in `gubernator`.
