---
title: "Apprise Server"
description: "Contribute to Apprise Server: clone the repository, run it locally with tox or Docker Compose, run tests and linting, and check your work before opening a PR."
sidebar:
  order: 3
head:
  - tag: title
    content: "Contributing: Apprise Server | Apprise Documentation"
---

## Contributing to Apprise Server

Thank you for your interest in contributing to Apprise Server.

This repository is the web application and API layer that wraps the Apprise core library. Contributions are welcome across code, bug fixes, UI improvements, documentation, and deployment tooling.

## Retrieve from GitHub

```bash
git clone git@github.com:caronc/apprise-api.git
cd apprise-api
```

## Development Environment

Apprise Server supports both a local (bare metal) workflow and a Docker Compose workflow.

### Bare Metal

Start the development server in debug mode:

```bash
tox -e runserver
# visit: http://localhost:8000/
```

To test the web interface with saved configurations and administrator sign-in, run this from the Apprise Server checkout:

```bash
APPRISE_STATEFUL_MODE=simple \
  APPRISE_AUTH_REQUIRED=yes \
  APPRISE_USER=admin \
  APPRISE_PASSWORD=changeme \
  APPRISE_WORKER_COUNT=1 \
  tox -e runserver -- 127.0.0.1:8000
```

Open [http://127.0.0.1:8000/cfg](http://127.0.0.1:8000/cfg), sign in as `admin` with password `changeme`, and create a test configuration. Use these credentials only for local development. The `runserver` environment starts Django and the reminder scheduler. `APPRISE_WORKER_COUNT=1` sets the worker count for Gunicorn deployments. Django's development server manages its own request handling.

You can also bind to a different address or port:

```bash
tox -e runserver -- "localhost:8080"
tox -e runserver -- "0.0.0.0:8080"
```

To run Apprise Server against a specific Apprise core branch:

```bash
tox -e runserver -- --branch=1341-retries-and-priorities
```

When `--branch` is provided, the runserver environment force-reinstalls Apprise from that GitHub branch with pip caching disabled, so rerunning the command refreshes branch changes. Running `tox -e runserver` without `--branch` restores the PyPI Apprise package if the environment was previously switched to a branch.

### Docker Compose for Development

A fresh checkout can be run with Docker Compose, and the development flow mounts your local source tree into the container so changes are reflected without rebuilding:

```bash
# Pre-create the paths you will mount to
mkdir -p attach config plugin

# Run the stack
PUID=$(id -u) PGID=$(id -g) docker compose up
```

## Quality Assurance and Testing

This repository uses `tox` to keep linting, tests, and formatting consistent across contributor environments:

```bash
# Run unit tests
tox -e test

# Lint (calls ruff under the hood)
tox -e lint

# Auto-format
tox -e format
```

You can combine environments as well:

```bash
tox -e test,lint
```

If you prefer running tools directly (once dev dependencies are installed), the repository documents `pytest` and `ruff` as optional manual equivalents.

A few tests drive the web interface in a real browser. They use an installed Google Chrome, or the Chromium that Playwright downloads, and are skipped when neither is available:

```bash
.tox/test/bin/python -m playwright install chromium
```

## Interface Translations

The supported interface languages are defined in `apprise_api/core/settings/__init__.py`. Updating and compiling catalogs needs the GNU gettext tools (`xgettext`, `msgmerge`, and `msgfmt`) on your PATH; the Python development dependencies alone are not enough. When adding human-readable Python text, wrap it with Django's `gettext` helpers. In templates, use `{% trans %}` for a short string or `{% blocktrans %}` for a longer passage. Do not translate JSON keys, enum values, status tokens, or other values that client software must interpret consistently. A value the API parses, such as `success` or `text`, stays English even where the words around it do not. Write apostrophes in translations as `’`, never `'`: many translations sit inside JavaScript strings, where a straight quote breaks the page, and the translation report flags it.

After changing source text, update every catalog:

```bash
tox -e translations -- --update
```

The command reports each supported language and prints a bullet for every missing or fuzzy translation. Edit the matching file under `apprise_api/locale/<language>/LC_MESSAGES/django.po`, then run the read-only report until it is clean:

```bash
tox -e translations
```

Fuzzy entries are not accepted. Once the report is clean, compile the catalogs to check them and to try them locally:

```bash
tox -e translations -- --compile
```

Only commit the `.po` files. The compiled `.mo` files are ignored by git and are rebuilt automatically by `tox -e runserver`, the test suite, and every Docker image build, so each published image includes every language. With `docker compose up` for development, your local `apprise_api/` folder is mounted over the image, so run the compile command above once first or every page shows in English.

When changing the shared layout, test a left-to-right language and Arabic on both desktop and a narrow phone. Text direction may change, but branding and related header controls should remain together.

## Quick Checklist Before You Submit

- Your change includes tests when practical.
- `tox -e test` passes locally.
- `tox -e lint` passes locally.
- You ran `tox -e format` when formatting changes are needed.
- The translation report is clean when human-readable text changed.
- Your pull request description clearly explains what changed and why.

## Notes on Docker Compose Files

- For development, `docker compose up` will apply the override file automatically in a fresh checkout, and it is designed for live iteration.
- For production-style deployments, prefer the base Compose file only, so you are running the immutable image and bundled static assets.

## Licensing and Attribution

Apprise Server is released under the MIT License.

All contributions must be compatible with this licence, and new files should include appropriate headers where required.
