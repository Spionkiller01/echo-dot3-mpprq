# Automatic crumpet builds (this fork)

This fork adds one workflow to Crux4000's repository: `.github/workflows/hassmic-crumpet-auto.yml`
(Crux's own `hassmic-crumpet.yml` is unchanged).

- **When:** Mon, Wed, Fri 03:17 UTC, or by hand (Actions → "hassmic for crumpet (automatic)" → Run workflow;
  optional upstream tag).
- **What:** the newest [echo-dot-assist](https://github.com/Gamer92000/echo-dot-assist) release (betas included) that
  is at least 2 days old, built for crumpet exactly as Crux's workflow does (upstream at that release's commit +
  `hassmic/devices/crumpet`, `STUBS=1`, NDK r21e), plus upstream's `make unit` (a test that fails beside the others is
  run again alone, as upstream's `tests/run.py` does).
- **Result:** a release `crumpet-<upstream version>` with `hassmic-crumpet-<version>.tar.gz` and its `.sha256`;
  `BUILD-INFO` names the upstream tag and commit and this fork's commit. A failed run opens an issue here (or
  comments on the open one for the same tag); the next release closes it.
- **Pull requests** are built and tested, nothing is published. A merge to `main` that changes `hassmic/` or the
  workflow builds again at once.
- **Installing** is a separate, manual step on the owner's side (data-only into `/data/local/hassmic/sys`, with checks
  and automatic rollback). Nothing here touches an Echo, and hassmic's own online/push updates are not used.

**Switch it off:** Actions → "hassmic for crumpet (automatic)" → ⋯ → Disable workflow.

Unofficial: echo-dot-assist does not support crumpet. Credits and licence as in [README.md](README.md) and
[LICENSE](LICENSE) (Crux4000; Gamer92000/echo-dot-assist; R0rt1z2).
