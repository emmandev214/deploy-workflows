# deploy-workflows

Reusable GitHub Actions workflow that deploys a repo to the cPanel server over SSH.

Each project calls it from its own `.github/workflows/deploy.yml`:

```yaml
name: Deploy
on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  deploy:
    uses: emmandev214/deploy-workflows/.github/workflows/cpanel-deploy.yml@main
    with:
      app_path: ~/public_html/your-folder
    secrets: inherit
```

Each calling repo needs the secret `SSH_PRIVATE_KEY` and the variables `SSH_HOST`, `SSH_PORT`, `SSH_USER`.
This file contains no credentials; it only references them.
