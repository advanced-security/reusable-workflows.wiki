# Dependency Review

## Overview

Making Dependency Review easy for your projects to use and maintain.

## Usage

**Simple:**

```yaml
uses: advanced-security/reusable-workflows/.github/workflows/dependency-review.yml@main
secrets: inherit
```

## Full Example

```yaml
name: Dependency Review

on:
  pull_request:
    branches: [ "main" ]

permissions:
  contents: read
  pull-requests: write

jobs:
  dependency-review:
    uses: advanced-security/reusable-workflows/.github/workflows/dependency-review.yml@main
    secrets: inherit
```

