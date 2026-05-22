# GitHub Actions Workflow How-To

This guide explains the GitHub Actions automation pipelines configured for the **AuraTorrent** repository, detailing how they run, how releases are built, and how packages are managed.

## Available Workflows

### 1. Build and Release AuraTorrent (`build-release.yml`)
*   **Trigger**: Triggered automatically on pushes to the `master` branch.
*   **Tasks Performed**:
    *   Lints and validates the TypeScript codebase (`npm run lint`).
    *   Performs type checks (`npm run build`).
    *   Compiles and builds the production WebUI static assets using Vite.
    *   Packages the static distribution assets into a compressed `auratorrent.zip` archive.
    *   Enforces JavaScript action execution on **Node 24** (`FORCE_JAVASCRIPT_ACTIONS_TO_NODE24: "true"`).
    *   Builds and pushes the Docker container to the GitHub Container Registry (GHCR) as `ghcr.io/biossystem/auratorrent-lsio-mod:latest` and tags it with the short git SHA.
    *   Utilizes `release-please-action` to automatically handle semantic releases and generate draft GitHub Release PRs when version increments occur.

### 2. CodeQL Security Scanning (`codeql.yml`)
*   **Trigger**: Pushes and pull requests to `master`, as well as a weekly scheduled trigger.
*   **Tasks Performed**:
    *   Initializes GitHub CodeQL static analysis tools.
    *   Analyzes the codebase for security flaws, code quality issues, and vulnerabilities.
    *   Publishes results directly to the repository's Security tab on GitHub.

## Release & Versioning Flow
We use `release-please` to automate versioning and changelog generation.
1. When you commit changes, write clear commit messages.
2. `release-please` tracks these commits and automatically prepares a draft release Pull Request (updating `version.txt`, `package.json`, and `CHANGELOG.md`).
3. Merging the release PR triggers the workflow to create a git tag (e.g., `v1.2.0`) and publish the compiled `auratorrent.zip` asset to the GitHub Release.

## Troubleshooting Actions
If a workflow run fails:
*   **Docker Registry errors**: Verify that the destination registry path is entirely lowercase (`ghcr.io/biossystem/auratorrent-lsio-mod`), as GHCR rejects uppercase repository paths.
*   **Node.js deprecation warnings**: We enforce Node 24 runtimes using the `FORCE_JAVASCRIPT_ACTIONS_TO_NODE24` environment flag to avoid Node 20 runtime deprecation issues.
