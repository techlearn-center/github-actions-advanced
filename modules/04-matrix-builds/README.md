# Module 04: Matrix Builds and Dynamic Strategies

| | |
|---|---|
| **Time** | 3 hours |
| **Difficulty** | Intermediate |

---

## Hands-On Lab

### Exercise 1: Static Matrix

```yaml
jobs:
  test:
    strategy:
      matrix:
        os: [ubuntu-latest, macos-latest, windows-latest]
        node: [18, 20, 22]
        exclude:
          - os: windows-latest
            node: 18
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node }}
      - run: node --version
      - run: echo "Testing on ${{ matrix.os }} with Node ${{ matrix.node }}"
```

### Exercise 2: Dynamic Matrix

```yaml
jobs:
  generate:
    runs-on: ubuntu-latest
    outputs:
      matrix: ${{ steps.set-matrix.outputs.matrix }}
    steps:
      - id: set-matrix
        run: |
          echo 'matrix={"service":["api","web","worker"],"env":["dev","staging"]}' >> $GITHUB_OUTPUT

  deploy:
    needs: generate
    strategy:
      matrix: ${{ fromJson(needs.generate.outputs.matrix) }}
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploying ${{ matrix.service }} to ${{ matrix.env }}"
```

**Next: [Module 05 →](../05-self-hosted-runners/)**
