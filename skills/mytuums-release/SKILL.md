---
name: mytuums-release
description: Run or resume a MyTuums release, including a stacked PR queue or production smoke checks.
---

# MyTuums release

1. **Orient.** Read the repo's `TRD.md` and workflow gates. When resuming, check live PR heads, runner, CI and deploy state. If the runner is busy but the run says queued, check individual jobs: the run label can lag. Keep merge and production actions within the user's authorization for this session.
2. **Integrate.** Batch work on a release branch. For dependent PRs, put each branch on its predecessor and merge in order. Push each branch once per resolved state; cancel only superseded runs that gate neither a merge nor a deploy. Confirm each PR head matches what passed CI. After resolving conflicts, run the combined-tree checks (`pnpm verify:full` when available).
3. **Release.** Before opening the release PR, set both `package.json` versions (root and `apps/web`) to the release number and write `apps/web/changelog/<version>.en.md` and `.fr.md`: the `Verify` job fails a `release/*` PR into `main` without them. Land docs and TRD updates before the final release-PR run. If the OpenAPI spec or native generation inputs changed, run `bash scripts/generate-native-clients.sh` (Docker) on the release tree first. Require Swift, Kotlin and Rust to compile and pass their smokes, not just generate source; CI doesn't exercise the native generators. Check preview when access allows. Keep the final PR run; require green checks on the exact head, and re-check if the SHA changes. After an authorized merge, follow the separate `main` run to the production deploy, then check `/health` and the affected API or UI path. Report merge and deploy as distinct states.
4. **Old-tab check, when relevant.** Open production before deploy and keep the tab on the old bundle. After deploy, navigate inside the app to a previously unvisited route without reloading. Verify both the lazy asset and a legacy API read. On the user's signed-in account, stick to reads and navigation. If access is missing, verify what you can signed out and name what remains untested.
