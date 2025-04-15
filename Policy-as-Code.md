# Policy as Code

## Overview

Example of using Policy as Code

## Usage

**Simple:**

```yaml
uses: advanced-security/reusable-workflows/.github/workflows/policy-as-code.yml@main
secrets: inherit
```

## Full Example

```yaml
name: Deploy

on:
  push:
    branches: [ "main" ]

jobs:
  policy-gate:
    uses: advanced-security/reusable-workflows/.github/workflows/policy-as-code.yml@main
    secrets: inherit
    permissions:
      contents: read
      pull-requests: write

  deploy:
    needs: [ policy-gate ]
    # ...
```

