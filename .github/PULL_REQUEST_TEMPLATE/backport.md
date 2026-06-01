## Backport / CVE Fix PR

### CVE / Issue reference
<!-- CVE ID (e.g. CVE-2025-12345) or issue link -->

### Upstream fix
<!-- Link to upstream kubernetes/kubernetes PR or commit -->
<!-- e.g. https://github.com/kubernetes/kubernetes/pull/NNNNN -->

---

### Component applicability

Which components are affected by this vulnerability or fix?

- [ ] kube-apiserver
- [ ] kube-controller-manager
- [ ] kube-scheduler
- [ ] kube-proxy
- [ ] kubelet
- [ ] kubectl

---

### Backport strategy

Select one:

- [ ] **Cherry-pick** — applied `git cherry-pick -x <sha>` directly; no conflicts (or minimal, documented below)
- [ ] **Reimplemented** — upstream fix not directly applicable to this LTS line; fix reimplemented from scratch (describe below)
- [ ] **Partial backport** — only part of the upstream fix applies to this LTS line (describe what was omitted below)

---

### Implementation notes
<!-- Describe any conflicts, adaptations, reimplementation rationale, or partial applicability. -->
<!-- If cherry-pick was clean, write "Clean cherry-pick, no conflicts." -->

---

### Testing checklist

- [ ] `lts-tests.yml` CI passes (unit×6 + build job)
- [ ] Manual build verified for affected component(s)
- [ ] CVE scanner output reviewed (no false-negative suppressions)
