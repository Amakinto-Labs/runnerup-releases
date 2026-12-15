# Workflow Routing

GitHub Actions matches queued workflow jobs to RunnerUp slots using exact `runs-on` runner labels.

## Label Format

Each assigned repository uses:

- **macOS:**
  ```yaml
  runs-on: [self-hosted, runnerdeck, project-<repo>, macOS]
  ```
- **Linux (OrbStack):**
  ```yaml
  runs-on: [self-hosted, runnerdeck, project-<repo>, Linux]
  ```

Where `<repo>` is the **lowercase repository name without the owner prefix**. For example, if your repository is `studio/Atlas`:

```yaml
jobs:
  build-mac:
    runs-on: [self-hosted, runnerdeck, project-atlas, macOS]

  test-linux:
    runs-on: [self-hosted, runnerdeck, project-atlas, Linux]
```

## One-PR Routing in RunnerUp

From either the **Assigned Projects** list or a project's detail view, click **Connect workflow jobs…** (or **Route workflows**):

1. RunnerUp scans workflows on the repository's default branch for hosted runner labels (`macos-*`, `ubuntu-*`, etc.).
2. Uncheck any jobs you want to leave on GitHub-hosted runners.
3. Click **Create pull request**. RunnerUp opens one PR updating only the selected `runs-on` lines while preserving surrounding comments, indentation, and formatting.
4. Merge the PR on GitHub to route future runs to your local pool.

## Matrix & Reusable Workflows

If a workflow computes `runs-on` dynamically (such as a matrix or reusable workflow input), use the **Copy runs-on** button on the project detail screen and reference the copied array directly:

```yaml
strategy:
  matrix:
    os:
      - [self-hosted, runnerdeck, project-atlas, macOS]
      - [self-hosted, runnerdeck, project-atlas, Linux]
runs-on: ${{ matrix.os }}
```

## Multi-Mac Routing (Pro)

On the **Pro** plan, every Mac signed into the same RunnerUp account uses the same `[self-hosted, runnerdeck, project-<repo>, macOS|Linux]` labels with distinct per-Mac runner names. GitHub automatically assigns queued jobs to whichever Mac has an available matching slot—no YAML changes required.
