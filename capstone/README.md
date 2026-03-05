# Capstone: Enterprise GitHub Actions Platform

## Challenge

Build a complete CI/CD platform for a microservices organization:

### Requirements
- [ ] **3 reusable workflows**: build, test, deploy
- [ ] **2 custom actions**: one composite, one Docker
- [ ] **Matrix testing** across Node 18/20/22 and 3 OS
- [ ] **OIDC authentication** to a cloud provider
- [ ] **Environment protection** rules for staging and production
- [ ] **Dependency caching** for npm/pip
- [ ] **Secret management** at org and environment level
- [ ] **Security scanning** in the CI pipeline

### Architecture
```
org-workflows/
  .github/workflows/
    reusable-build.yml
    reusable-test.yml
    reusable-deploy.yml

custom-actions/
  setup-and-test/action.yml
  deploy-notify/action.yml

service-a/  (Node.js)
  .github/workflows/ci.yml  # Uses reusable workflows

service-b/  (Python)
  .github/workflows/ci.yml  # Uses reusable workflows
```
