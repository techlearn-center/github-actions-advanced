# Module 01: Workflow Fundamentals and Syntax

| | |
|---|---|
| **Time** | 3 hours |
| **Difficulty** | Beginner |
| **Prerequisites** | GitHub account, basic Git knowledge |

---

## Learning Objectives

- Understand GitHub Actions workflow structure (events, jobs, steps)
- Write workflows triggered by push, PR, schedule, and manual dispatch
- Use built-in actions (checkout, setup-node, cache)
- Understand runners (ubuntu-latest, windows-latest, macos-latest)

---

## Hands-On Lab

### Exercise 1: Your First Workflow

Create `.github/workflows/hello.yml`:

```yaml
name: Hello World

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  workflow_dispatch:  # Manual trigger button in GitHub UI

jobs:
  greet:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Print greeting
        run: |
          echo "Hello from GitHub Actions!"
          echo "Repository: ${{ github.repository }}"
          echo "Branch: ${{ github.ref_name }}"
          echo "Triggered by: ${{ github.event_name }}"
          echo "Actor: ${{ github.actor }}"
          echo "Runner OS: ${{ runner.os }}"

      - name: List files
        run: ls -la
```

### Exercise 2: Multi-Job Workflow

```yaml
name: Build and Test

on: [push]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: echo "Building..." && mkdir -p dist && echo "artifact" > dist/app.js

      - name: Upload build artifact
        uses: actions/upload-artifact@v4
        with:
          name: build-output
          path: dist/

  test:
    needs: build  # Runs AFTER build job completes
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Download build artifact
        uses: actions/download-artifact@v4
        with:
          name: build-output
          path: dist/

      - run: cat dist/app.js && echo "Tests passed!"

  deploy:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - run: echo "Deploying to production..."
```

### Exercise 3: Scheduled Workflow

```yaml
name: Nightly Health Check

on:
  schedule:
    - cron: '0 2 * * *'  # 2 AM UTC daily
  workflow_dispatch:

jobs:
  health-check:
    runs-on: ubuntu-latest
    steps:
      - run: |
          echo "Running nightly health checks..."
          echo "Checking API endpoints..."
          echo "Checking database connections..."
          echo "All systems healthy!"
```

---

## Key Concepts

| Concept | Description |
|---|---|
| **Workflow** | YAML file in `.github/workflows/` defining automation |
| **Event** | Trigger (push, PR, schedule, manual, webhook) |
| **Job** | Set of steps running on a single runner |
| **Step** | Individual task (run command or use action) |
| **Runner** | Machine that executes the job |
| **Action** | Reusable unit of code (e.g., actions/checkout) |
| **Artifact** | File passed between jobs |

---

## Self-Check Questions

1. What directory must workflow files be in?
2. How do you pass data between jobs?
3. What does `needs:` do in a job definition?
4. How do you make a workflow run only on the main branch?

**Next: [Module 02 →](../02-custom-actions/)**
