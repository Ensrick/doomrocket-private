# Repository instructions

This checkout is the accepted **public-alpha** release line. These instructions
apply to human maintainers and AI coding agents.


## Build, deploy and upload authority - user ruling, September 13, 2026

Use the working Vermintide 2 Tweaker method exactly. Read
`docs/RELEASE_CHANNELS.md` and the byte-for-byte upstream copy in
`docs/upstream/vermintide-2-tweaker/PROJECT_STANDARDS.md`, section 6.6.
This ruling supersedes older Warlock release/retry instructions below or in
historical records. Do not invent a separate uploader, use the v0.5.6 baseline
as a fallback, create an interactive launcher fork, or add a routine Steam
restart requirement. The canonical workflow is headless and verifies the actual
Workshop transaction and deployment hashes.

The copied publisher still has its original Tweaker repository/inventory
bindings. Preserve those facts; do not claim that copying it makes Warlock
publication integrated or verified. Keep the Warlock material splice and full
asset pipeline at the build-validation boundary before any deploy/upload.

## Identity and boundaries

- Canonical GitHub repository: `Ensrick/doomrocket-public`, remote `public`.
- Local branch: `public-alpha`; it publishes to remote branch `main`.
- Steam Workshop item: `3771657344`.
- Required title shape: `Warprocket Bombardier v<version>-alpha`.
- Development repository/worktree: `Ensrick/doomrocket-private` at
  `C:\Users\danjo\source\repos\doomrocket`.
- Development Workshop item: `3794172730`, visibly labeled `TEST`.

Never add experimental gameplay, aiming, sound, effects, animation, balance, or
asset work directly to this release line. Implement and validate it in the
development repository, then port it deliberately after in-game acceptance.

The `origin` remote is dalo_kraff's historical upstream and is read-only for
this maintenance line. Push public work only with:

```powershell
git push public public-alpha:main
```

## Start every session

1. Read `PROJECT_STATUS.md` and the relevant GitHub issue.
2. Run `git status --short` and confirm the branch is `public-alpha`.
3. Verify `itemV2.cfg` still targets `3771657344`, is public, and has no `TEST`,
   `Currently Unstable`, or `-dev` title text.
4. Treat GitHub Issues as the live backlog. Do not create a competing TODO list.

## Evidence and release rules

- Static tests cannot prove in-game visuals, physics, audio, or multiplayer
  behavior. Record those as pending until a matching runtime log and visual
  report pass.
- Never commit `bundleV2`, `.build`, `.mod_bundle`, downloaded logs, or
  game-derived donor payloads.
- Never use `vmblauncher all`; it has no material-splice checkpoint.
- Both Workshop items are public but share the same internal mod identity.
  Never enable them together and never point this config at the TEST item.

Fast repository check:

```powershell
py -3 tools/check_repository.py --channel public
```

Full pre-upload gate:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File tools/Test-WarlockPipeline.ps1
```

The old `tools/Invoke-DoomrocketRelease.ps1` is historical implementation,
not the current release authority. Follow the Tweaker workflow linked above.

See `docs/RELEASE_CHANNELS.md`, `CONTRIBUTING.md`, and
`docs/TESTER_CHECKLIST.md` for the human workflows.
