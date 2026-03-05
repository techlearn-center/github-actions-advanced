# Module 02: Building Custom Actions

| | |
|---|---|
| **Time** | 4 hours |
| **Difficulty** | Intermediate |
| **Prerequisites** | Module 01 completed |

---

## Learning Objectives

- Create JavaScript, Docker, and Composite actions
- Define inputs and outputs in action.yml
- Publish actions to GitHub Marketplace

---

## Hands-On Lab

### Exercise 1: Composite Action

Create `examples/composite-action/action.yml`:

```yaml
name: 'Setup and Test'
description: 'Install dependencies and run tests'
inputs:
  node-version:
    description: 'Node.js version'
    required: false
    default: '20'
  test-command:
    description: 'Test command to run'
    required: false
    default: 'npm test'
outputs:
  test-result:
    description: 'Test result'
    value: ${{ steps.test.outputs.result }}

runs:
  using: 'composite'
  steps:
    - name: Setup Node.js
      uses: actions/setup-node@v4
      with:
        node-version: ${{ inputs.node-version }}

    - name: Install dependencies
      shell: bash
      run: npm ci

    - name: Run tests
      id: test
      shell: bash
      run: |
        ${{ inputs.test-command }}
        echo "result=passed" >> $GITHUB_OUTPUT
```

Use it in a workflow:
```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: ./examples/composite-action
        with:
          node-version: '20'
```

### Exercise 2: Docker Action

Create `examples/custom-action/Dockerfile`:
```dockerfile
FROM python:3.11-slim
COPY entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh
ENTRYPOINT ["/entrypoint.sh"]
```

Create `examples/custom-action/entrypoint.sh`:
```bash
#!/bin/bash
echo "::notice::Running custom Docker action"
echo "Input name: $INPUT_NAME"
echo "greeting=Hello, $INPUT_NAME!" >> $GITHUB_OUTPUT
```

Create `examples/custom-action/action.yml`:
```yaml
name: 'Greeting Action'
description: 'Greets someone'
inputs:
  name:
    description: 'Who to greet'
    required: true
outputs:
  greeting:
    description: 'The greeting'
runs:
  using: 'docker'
  image: 'Dockerfile'
```

**Next: [Module 03 →](../03-reusable-workflows/)**
