# Module 03: Reusable Workflows and Composite Actions

| | |
|---|---|
| **Time** | 4 hours |
| **Difficulty** | Intermediate |
| **Prerequisites** | Module 02 completed |

---

## Hands-On Lab

### Exercise 1: Create a Reusable Workflow

Create `examples/reusable-workflow/.github/workflows/deploy.yml`:

```yaml
name: Reusable Deploy

on:
  workflow_call:
    inputs:
      environment:
        required: true
        type: string
      app-version:
        required: true
        type: string
    secrets:
      deploy-token:
        required: true
    outputs:
      deploy-url:
        description: "Deployment URL"
        value: ${{ jobs.deploy.outputs.url }}

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: ${{ inputs.environment }}
    outputs:
      url: ${{ steps.deploy.outputs.url }}
    steps:
      - name: Deploy
        id: deploy
        run: |
          echo "Deploying v${{ inputs.app-version }} to ${{ inputs.environment }}"
          echo "url=https://${{ inputs.environment }}.example.com" >> $GITHUB_OUTPUT

      - name: Verify
        run: echo "Deployment verified at ${{ steps.deploy.outputs.url }}"
```

### Exercise 2: Call the Reusable Workflow

```yaml
name: Production Release

on:
  push:
    tags: ['v*']

jobs:
  deploy-staging:
    uses: ./.github/workflows/deploy.yml
    with:
      environment: staging
      app-version: ${{ github.ref_name }}
    secrets:
      deploy-token: ${{ secrets.DEPLOY_TOKEN }}

  deploy-production:
    needs: deploy-staging
    uses: ./.github/workflows/deploy.yml
    with:
      environment: production
      app-version: ${{ github.ref_name }}
    secrets:
      deploy-token: ${{ secrets.DEPLOY_TOKEN }}
```

**Next: [Module 04 →](../04-matrix-builds/)**
