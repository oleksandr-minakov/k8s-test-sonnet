# LTS Branching Model

## Branch naming

- `release-X.Y` — LTS maintenance branch. All CVE backports and LTS patches land here.
- Upstream mirror: `kubernetes/kubernetes@release-X.Y`

Do **not** push to `master` or other non-`release-*` branches for LTS work.

## Commit conventions

Every commit to a `release-*` branch must carry at least one trailer:

**For CVE fixes:**
```
Fixes: CVE-YYYY-NNNNN
Upstream-PR: https://github.com/kubernetes/kubernetes/pull/<N>
```

**For non-CVE patches:**
```
Reason: <brief description of why this patch is needed for LTS>
Upstream-PR: https://github.com/kubernetes/kubernetes/pull/<N>  # if applicable
```

**For release-please metadata commits** (auto-generated, no trailer required):
```
chore: release X.Y.Z-lts.N
```

## Cherry-pick strategy

1. Identify the upstream fix commit(s) in `kubernetes/kubernetes`.
2. Check out the `release-X.Y` branch locally.
3. `git cherry-pick -x <sha>` (the `-x` appends the source SHA to the commit message).
4. Resolve conflicts minimally. Document the resolution in the commit body.
5. Open a PR using the [backport PR template](.github/PULL_REQUEST_TEMPLATE/backport.md).

### Partial backports

If only part of an upstream fix applies to the LTS line:

1. Create a new commit that reimplements only the applicable part.
2. Add to commit body: `Upstream-PR: <url>  # partial — only affects <component>`
3. Mark the PR template checkbox "Partial backport" and explain what was omitted.

## Multiple LTS lines in parallel

When a new LTS line opens (e.g., `release-1.33` alongside `release-1.32`):

1. Create `release-1.33` in this repo from the appropriate upstream tag.
2. Seed `version.txt` with `1.33.0-lts.0`.
3. Create bootstrap tag `v1.33.0-lts.0` and a matching GitHub Release.
4. Create `release-1.33` in the build repo.
5. No workflow file changes needed — `release-*` triggers pick up the new branch automatically.

The two lines release independently.

## Branch protection (recommended settings)

- Require at least 1 approving review.
- Require all status checks to pass: `unit (kube-apiserver)`, `unit (kube-controller-manager)`, etc., and `build`.
- Do not allow force pushes.
- Do not allow deletions.
