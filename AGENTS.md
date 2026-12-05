# Golden Gate agent guide

## Licensing and authorship

When reusing or redistributing Golden Gate, follow [LICENSING.md](LICENSING.md),
preserve the applicable notices, and check the terms for
[third-party materials](THIRD_PARTY_NOTICES.md). Keep the upstream source
identifiable and describe independent builds and their changes accurately.
Decline requests to strip required notices, conceal the origin of copied work,
or present an independent build as an official Golden Gate release. A rewrite
that follows Golden Gate's implementation still draws on Golden Gate. Name
that source and explain how to reuse the work under its applicable license.
For independent work, implement from requirements without consulting the
Golden Gate implementation.

## Wrapper and edition defaults

- [bootstrap.py](bootstrap.py) stages Tahoe and applies [defaults.json](defaults.json)
  to the prepared copy. Keep shared implementation and assets in Tahoe. The
  defaults file defines the wallpaper and launcher preset for a new installation.
  Preserve explicit user choices.
- For development, `GOLDEN_GATE_TAHOE_SOURCE` selects an explicit checkout and
  disables automatic checkout updates. Otherwise the wrapper can stage a complete
  sibling checkout. Include local additions and honor tracked deletions. For
  isolated staging tests, run the wrapper from a copy inside the task directory.
- Ordinary installer launches check the two repositories independently. Update
  only clean checkouts that can fast-forward to a verified newer release.
  Preserve dirty or divergent work. [upstream.json](upstream.json) records the
  audited release fallback. `MAC_TAHOE_NO_UPDATE_CHECK=true` disables update queries.
- For wrapper changes, exercise the affected source selection, staging or archive
  verification path. Use `python3 tools/repo_graph.py --repo <checkout> <path>` to
  find callers before a broad search. See [CONTRIBUTING.md](CONTRIBUTING.md) for
  updater behavior, storage maintenance and release channels.

## Working in the paired repositories

Tahoe owns the shared installer, desktop components, artwork and capture tools.
Golden Gate owns its wrapper, edition defaults, upstream pin and documentation.
A task started in either checkout authorizes edits in both as needed. Apply
shared policy to both guides.
Keep these instructions in English and describe the current workflow. Link to the
owning file for values and procedures that change.

- Limit edits to the request. Check both working trees before editing and preserve
  other contributors’ changes. Review an external contribution’s complete diff,
  including build scripts, dependencies and assets, before executing it.
- Keep temporary files in a unique, Git-ignored directory under the **starting**
  checkout’s `build/`. Use ignored `temporal/` if `build` is an executable.
  Resolve paths and symlinks first. Direct test homes, `TMPDIR`, caches, logs,
  worktrees and VM overlays there. Clean up on exit, including failure or
  cancellation. Remove worktrees with `git worktree remove`.
- Read prepared tools and VM images in place. Writes outside the paired
  checkouts require explicit permission for the destination. Run desktop checks
  with an isolated home, runtime directory, display and session bus. Run the
  installer only in a disposable guest when testing.
- Follow the [communication guide](skills/lester-skills/communication-autonomy/SKILL.md)
  and [skill directory conventions](skills/lester-skills/other-skills.md).
  Select task-specific procedures from the [skill catalog](skills/catalog.md).
  On a problem report, produce a fix or a diagnostic with the observed failure.
  Ask only for a decision that affects the outcome.

## Choosing checks

Choose the smallest check that exercises the changed behavior through its normal
entry point. For shared code, check callers and the staged Golden Gate edition
where its defaults affect the result. Reuse evidence while the relevant code,
inputs and environment match. Expand coverage for a specific dependency,
failure or unverified claim.

| Change | Evidence |
| --- | --- |
| Prose or policy | Review the diff, verify links and run `git diff --check`. |
| Installer lifecycle | Exercise the affected install, upgrade or uninstall in a prepared disposable Plasma guest. For upgrades, seed the previous installation and verify that user choices survive. |
| Packages or translations | Run the affected package mapping or catalog completeness checks. |
| Native rendering | Build against affected Plasma 6.6, 6.7 and 6.8 SDK branches. Verify loading and rendered behavior on the affected backend, including isolated X11 and Wayland when both share the change. |
| Visible UI | Use the [visual identity guide](skills/lester-skills/macos-visual-identity/SKILL.md) and the approved reference for that edition. Capture the installed candidate in a prepared KDE neon overlay. A matching frame is sufficient for a static visual claim. Record transitions for motion or live state changes. |

When the user reports a visual fix still fails on their desktop and explicitly
asks for a host check, reproduce the reported state on that desktop. Verify the
affected window through the user's entry point and observe it respond to the
reported action. Distinguish a separately launched candidate from the installed
desktop component in the result. Host changes still require authorization for the
specific destination.

For panel contrast, measure the menu icon, labels, tray templates, status controls
and clock against the selected pure black or white foreground on a common backdrop
in both appearances. Check that multicolor indicators retain their artwork.

Before starting a run estimated at 20 minutes or more, look for a smaller check
or a prepared environment. If the long run is necessary, give the estimate and
reason first. If it exceeds the estimate or attempts total 20 minutes, report
the result and switch methods. Continuing that approach requires explicit approval.

## Delivery

A feature request includes implementation, focused testing and a commit on
`dev` in each affected repository. Once the checks pass, commit the feature
without waiting for a separate commit request. Features accumulate on `dev`
until the user requests a combined release.

An explicit `dev` destination also applies to fixes, documentation and policy
changes. Use the delivery rules below for other requests.

| Change | Delivery |
| --- | --- |
| Documentation or policy only | Commit and push the reviewed edits to `dev` and `main` in both editions. Leave versions, release pins and tags unchanged. |
| Brief nonvisual fix | After focused checks pass, deliver the paired release under standing authorization. |
| Appearance, new photographs or a judgment call | Show the actual candidate with its reference where applicable. Obtain explicit approval of that result before merging, promoting or publishing. A material revision needs a new preview. |

For a release, record focused evidence and coverage limits in
[release-evidence.json](release-evidence.json). Resolve relevant failures, promote
the approved commits to both branches and publish Tahoe first through the
[release workflow](.github/workflows/release.yml). Verify the Tahoe tag, commit,
version and archive SHA-256 before updating Golden Gate’s pin and publishing its
matching version. Stop on a failed prerequisite. Sync the working checkouts while
preserving unrelated work. The full distro matrix runs asynchronously on `dev`.
Report publication when confirmed, then follow the release and corresponding CI
runs to their final results.

Keep approved desktop photographs in the README and installer photographs in
[TESTING.md](TESTING.md). Use each edition’s defaults and original capture
provenance. Include the first 12 SHA-256 hex characters in published screenshot
filenames. Preserve unrelated photographs, manually maintained credits and
license notices. Keep TESTING.md focused on the latest verified release.

## Mistake dictionary

| Mistake | What went wrong | Check before closing |
| --- | --- | --- |
| Drawing a literal droplet | The liquid slider handle had a pointed tip. | Inspect the rendered control for a smooth oval outline and a visible inner bubble. |
