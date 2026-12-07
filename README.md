# Shared GitHub workflows

Reusable GitHub Actions workflows for Bjørnar's Homey apps and npm packages.
Each repository keeps a short workflow that calls one of these, so a fix here
reaches every repository at once. Callers use `@main`.

## Homey apps: `homey-app.yml`

Installs with `npm ci`, audits production dependencies, checks JavaScript
syntax (apps without `tsconfig.json`), builds when there is a `build` script,
runs the optional lint command, runs `npm test` when there is a real test
script, and validates the app with the Homey CLI.

`.github/workflows/validate.yml` in the app:

```yaml
name: Validate Homey app

on:
  workflow_dispatch:
  push:
    branches:
      - main
  pull_request:

permissions:
  contents: read

concurrency:
  group: validate-${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  validate:
    uses: balmli/.github/.github/workflows/homey-app.yml@main
    # with:
    #   lint-command: npm run lint && npm run test:typecheck
```

| Input | Default | Meaning |
| --- | --- | --- |
| `node-version-file` | `.nvmrc` | File with the Node.js version |
| `lint-command` | empty | Formatting, lint and type checks; empty skips them |
| `audit-level` | `high` | `npm audit --omit=dev` fails at this severity; empty skips it |
| `validate-level` | `publish` | Homey validation level |

## npm packages: `npm-package-ci.yml` and `npm-package-publish.yml`

`.github/workflows/ci.yml` in the package (install, audit, build, test):

```yaml
name: CI

on:
  workflow_dispatch:
  push:
    branches:
      - main
  pull_request:

permissions:
  contents: read

concurrency:
  group: ci-${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  ci:
    uses: balmli/.github/.github/workflows/npm-package-ci.yml@main
```

`.github/workflows/publish.yml` in the package (publish to npmjs when a GitHub
release is published):

```yaml
name: Publish to npm

on:
  release:
    types: [published]
  workflow_dispatch:

permissions:
  contents: read
  id-token: write

jobs:
  publish:
    uses: balmli/.github/.github/workflows/npm-package-publish.yml@main
```

npm trusted publishing checks the filename of the calling workflow, so the
trusted publisher on npmjs.com stays set to the package repository and
`publish.yml`.
