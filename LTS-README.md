# Kubernetes LTS Release Cascade

This repository is a Mirantis LTS fork of `kubernetes/kubernetes`, maintained on
long-term-support branches (`release-1.32`, etc.).

## Two-repo architecture

| Repo | Purpose |
|---|---|
| `oleksandr-minakov/k8s-test-sonnet` (this repo) | Source fork: Kubernetes code + Mirantis patches + release workflow |
| `oleksandr-minakov/control-repo-test-sonnet` | Build orchestration: builds 6 components, pushes OCI images to GHCR |

## Components

| Component | Kind | Registry / Artifact |
|---|---|---|
| kube-apiserver | OCI image | `ghcr.io/oleksandr-minakov/lts-k8s/kube-apiserver:<tag>` |
| kube-controller-manager | OCI image | `ghcr.io/oleksandr-minakov/lts-k8s/kube-controller-manager:<tag>` |
| kube-scheduler | OCI image | `ghcr.io/oleksandr-minakov/lts-k8s/kube-scheduler:<tag>` |
| kube-proxy | OCI image | `ghcr.io/oleksandr-minakov/lts-k8s/kube-proxy:<tag>` |
| kubelet | Debian package | `deb-kubelet` workflow artifact in build repo |
| kubectl | Debian package | `deb-kubectl` workflow artifact in build repo |

## Release flow (two human clicks)

```
1. Merge CVE/backport PR in this repo (lts-tests.yml must be green)
2. Dispatch "Release Please" workflow manually
   → release-please opens "chore: release X.Y.Z-lts.N" PR
3. Merge the Release PR
   → release-please cuts git tag vX.Y.Z-lts.N + GitHub Release
   → bump-build-repo opens "chore: bump VERSION" PR in build repo
4. Merge the build-repo PR
   → build.yaml fires → 6 components built, images pushed, debs uploaded
```

Total wall-clock: ~20 minutes. Human touch points: 2 merges.

## Tagging conventions

| Artifact | Format | Example |
|---|---|---|
| Git tag | `v<X.Y.Z>-lts.N` | `v1.32.13-lts.0` |
| GitHub Release | same | `v1.32.13-lts.0` |
| `VERSION` in build repo | same | `v1.32.13-lts.0` |
| Image tag | same | `v1.32.13-lts.0` |
| `version.txt` in source | no `v` prefix | `1.32.13-lts.0` |

## Secrets required

In this repo:
- `BUILD_REPO_TOKEN` — PAT or App token with write access to the build repo

In the build repo:
- `GITHUB_TOKEN` — built-in, used for GHCR push + cosign keyless signing
