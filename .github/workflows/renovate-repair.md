---
name: renovate-repair
description: Repair red Renovate pull requests
on:
  bots: ["renovate[bot]", "renovate-repair[bot]"]
  workflow_run:
    workflows: ["ci"]
    types: [completed]
    branches: ["renovate/**"]
if: ${{ github.event.workflow_run.conclusion == 'failure' }}
concurrency:
  group: "gh-aw-${{ github.workflow }}-${{ github.event.workflow_run.head_branch || github.run_id }}-${{ github.event.workflow_run.conclusion }}"
  cancel-in-progress: true
permissions:
  contents: read
  issues: read
  pull-requests: read
  actions: read
timeout-minutes: 30
max-ai-credits: 600
engine:
  id: claude
  model-catalog: false
  env:
    ANTHROPIC_BASE_URL: https://router.eu.requesty.ai
network:
  allowed:
    - node
tools:
  bash:
    - "npm:*"
    - "node:*"
skills:
  - jonashackt/renovate-repair/skills/dependency-upgrade-repair@v0.1
imports:
  - uses: jonashackt/renovate-repair/shared/renovate-repair.md@v0.1
    with:
      stack: npm
      migrations: majors
      build_cmd: npm install && npm run test && npm run build
      app_description: a Nuxt application
      protected_excludes: ["/package.json", "/package-lock.json"]
---

# Renovate repair

Repair the failing Renovate pull request as described in the imported instructions.
