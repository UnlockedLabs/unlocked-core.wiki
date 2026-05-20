# Changing the Go Version in UnlockEdv2

This page provides a step-by-step guide for **bumping the Go (Golang) version** across the UnlockEdv2 codebase. Follow this process whenever a new Go release needs to be adopted (for example, for security patches, language features, or toolchain updates).

---

## Table of Contents
- [Purpose](#purpose)
- [Steps Overview](#steps-overview)
- [Step 1: Update Go Module Files](#step-1-update-go-module-files)
- [Step 2: Update Dockerfiles](#step-2-update-dockerfiles)
- [Step 3: Update CI Workflows](#step-3-update-ci-workflows)
- [Step 4: Rebuild the `golang-jasper` Image](#step-4-rebuild-the-golang-jasper-image)
- [Step 5: Validation](#step-5-validation)
- [Step 6: Commit and Open a PR](#step-6-commit-and-open-a-pr)

---

## Purpose
- **Stay Current:** Pick up security fixes, performance improvements, and new language features from upstream Go.
- **Keep Environments Consistent:** Ensure the version used locally, in CI, and in production containers all match.
- **Avoid Toolchain Drift:** Prevent subtle bugs caused by mismatched Go versions across services.

---

## Steps Overview
1. Update all Go module files (`go.work` + each `go.mod`).
2. Update Dockerfile `ARG GOLANG_VERSION=` values.
3. Update `go-version:` in CI workflows.
4. Rebuild the `golang-jasper` base image in its own repo so production picks up the new Go.
5. Validate locally and in CI.
6. Commit, push, and open a PR.

---

## Step 1: Update Go Module Files
Update the `go` directive (and `toolchain` directive, if present) in each of the following files:

| File | Notes |
|------|-------|
| `go.work` | Workspace file at the repo root |
| `backend/go.mod` | Backend / API module |
| `backend/migrations/go.mod` | Migrations module |
| `backend/seeder/go.mod` | Seeder module |
| `provider-middleware/go.mod` | Provider middleware module |

Example change:
```go
go 1.XX

toolchain go1.XX.Y
```

After editing, run `go mod tidy` from each module root.

> All five files must agree on the version. Mismatches between `go.work` and any `go.mod` will cause build failures.

---

## Step 2: Update Dockerfiles
Bump the `ARG GOLANG_VERSION=` value in each Dockerfile:

| File | Directive |
|------|-----------|
| `provider-middleware/Dockerfile` | `ARG GOLANG_VERSION=` |
| `provider-middleware/dev.Dockerfile` | `ARG GOLANG_VERSION=` |

Example change:
```dockerfile
ARG GOLANG_VERSION=1.XX.Y
```

> The backend Dockerfiles (`backend/Dockerfile` and `backend/dev.Dockerfile`) do **not** need to be edited here — they pull from the `golang-jasper` image, which is handled in [Step 4](#step-4-rebuild-the-golang-jasper-image).

---

## Step 3: Update CI Workflows
Update the `go-version:` field in each GitHub Actions workflow under `.github/workflows/`:

| File | Field |
|------|-------|
| `.github/workflows/security-go.yml` | `go-version:` |
| `.github/workflows/go_test.yml` | `go-version:` |

Example change:
```yaml
- uses: actions/setup-go@v5
  with:
    go-version: '1.XX'
```

> Keep the version format consistent with what's already in the workflow (e.g., quoted, with or without the patch component).

---

## Step 4: Rebuild the `golang-jasper` Image
The backend uses a custom base image (`ghcr.io/unlockedlabs/golang-jasper:latest`) that is referenced by both `backend/Dockerfile` and `backend/dev.Dockerfile`.

This image lives in a **separate repository** and must be rebuilt independently so that production picks up the new Go version.

1. Open the `golang-jasper` repo.
2. Bump the Go version in its Dockerfile.
3. Build and push a new `latest` tag to `ghcr.io/unlockedlabs/golang-jasper`.
4. Confirm the new image is available before merging the UnlockEdv2 PR.

> Skipping this step means the backend will continue running the **old** Go version in production even after the rest of the bump is merged.

---

## Step 5: Validation
After making the changes, validate locally and in CI:

1. Build images and run server (`make dev` or `make init`)
2. Browse application to see if everything is working as expected
3. Push the branch and confirm the `security-go` and `go_test` workflows pass in CI.

---

## Step 6: Commit and Open a PR
Commit the changes and open a PR. Be sure to:
- Reference the target Go version in the PR title (e.g., `chore: bump Go to 1.XX.Y`).
- Note in the description whether the `golang-jasper` image has been rebuilt and pushed.
- Wait for all CI checks to pass before merging.

**Success:** All modules, containers, and CI pipelines are now running on the new Go version.