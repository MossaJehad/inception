---
name: Bug report
about: Report a reproducible defect in the Docker stack, scripts, portfolio, or documentation
title: "[Bug]: "
labels:
  - bug
assignees:
  - MossaJehad
---

> For security vulnerabilities or exposed credentials, follow [SECURITY.md](https://github.com/MossaJehad/inception/blob/main/SECURITY.md) instead of opening a public issue. Never post passwords, tokens, certificates, or unsanitized logs.

## Summary

A clear and concise description of the bug and the affected service, script, or document (e.g., `nginx`, `wordpress`, `mariadb`, `static_site`, `Makefile`, `docs/`).

## Steps to reproduce

1. Run or open `...`
2. Perform `...`
3. Observe `...`

## Expected vs. actual behavior

- **Expected:** What should have happened.
- **Actual:** What happened instead.

## Environment

- **Git commit / branch:**
- **Host / VM OS:** (e.g., Debian 12 VM, Ubuntu 24.04)
- **Docker Engine & Compose version:** (`docker --version && docker compose version`)
- **Rootless or rootful Docker / `HTTPS_PORT`:** (e.g., rootful / `443`, or rootless / `8443`)

## Sanitized logs or evidence

Paste minimal, sanitized output from `make ps`, `make logs`, or `make test` (remove any secrets or private host paths).
