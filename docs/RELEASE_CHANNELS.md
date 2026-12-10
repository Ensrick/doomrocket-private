# Release channels

Warprocket Bombardier has two public release channels. They intentionally use
separate repositories, worktrees, Workshop items, titles, preview images, and
published-ID guards.

| Channel | GitHub | Branch | Steam Workshop | Version/title | Purpose |
| --- | --- | --- | --- | --- | --- |
| Public alpha | `Ensrick/doomrocket-public` | `main` | `3771657344` | `Warprocket Bombardier v<version>-alpha` | Accepted baseline plus deliberate, documented promotions |
| Development TEST | `Ensrick/doomrocket-private` | `private-copy` | `3794172730` | `Warprocket Bombardier TEST v<version>-dev` | Experimental combat, movement, ballistic aiming, and custom audio |

Both GitHub repositories and both Workshop items are public. The TEST listing
must begin with a prominent development/instability warning and use the black
thumbnail with white `TEST` text. The public-alpha title must never contain
`TEST`, `Currently Unstable`, or `-dev`.

See [project status](../PROJECT_STATUS.md) for live versus candidate versions;
a source commit or release candidate is not proof that Steam distributed it.

## Deliberate promotion

Do not merge the development branch into public wholesale. List the selected
files, source provenance, runtime evidence and remaining limitations in a
release record, then port only that scope. Keep public metadata, Workshop ID,
preview, existing assets and unmodified gameplay intact.

The [v0.1.56-alpha record](releases/v0.1.56-alpha.md) selects the requested
portrait and narrow target guards. It excludes TEST repositioning (confirmed
crash #14), shove/reload changes, durability, aiming, audio, and explosions.

## Compatibility rule

Both packages retain the same internal mod identity for save and dependency
compatibility. Never enable both Workshop items simultaneously. Every player in
a lobby must use the same channel and exact version.

## Build, deploy and upload method

User ruling, September 13, 2026: use Vermintide 2 Tweaker's working method
without deviation. Its [exact documentation and implementation copy](upstream/vermintide-2-tweaker/README.md)
is the authority. The source commit and every copied SHA-256 are in
`upstream/vermintide-2-tweaker/COPY_MANIFEST.json`.

The owning procedure is [PROJECT_STANDARDS.md section 6.6](upstream/vermintide-2-tweaker/PROJECT_STANDARDS.md#66-ship-doctrine-keyed-off-the-mod_version-suffix-canonical-2026-07-01):

1. Acquire the machine-global mod/version claim; use the broker's version.
2. Update source, version and changelog together. Canonical `ship.ps1 -BuildOnly`
   builds and validates the artifact and its source/output proof.
3. Commit source and its selected artifact authority together, push the feature
   branch, pass hosted QA and merge through the protected default branch.
4. Run canonical `ship.ps1 -Mod <registered-mod>` from clean live default HEAD.
   It owns the machine transaction, exact-source validation, build parity,
   configured deployment, authorization-backed GitHub release, Workshop upload
   and verification. Public visibility uses its mechanical `-AllowPublic` flag.
5. Verify the fresh item-specific Workshop start/outcome/finish-OK transaction
   with the copied observer, and verify deployed file hashes. Uploader exit zero,
   printed success, metadata and byte count alone do not prove transfer.

Keep the source method's distinctions between tracked and receipt authority,
local/remote deployment and publication-only mode. Keep one private launcher
configuration bound to the invoking source tree and one approved launcher for
the transaction. Never hand-copy files into a real Workshop content directory.
Preserve the selected channel's existing item ID, title, thumbnail and visibility.

For Warlock's assets, clean compilation must still be followed by the verified
native-material splice and `tools/Test-WarlockPipeline.ps1` before recording the
final artifact proof or deploying/uploading. An unspliced build is not the
Warlock release artifact. Source/compiled checks do not establish game acceptance.

## Headless operation and test refresh

Follow the source workflow's noninteractive launcher path. The old v0.5.6
launcher wrapper and `.build/interactive-launcher` experiment are superseded;
do not revive them or replace the working method with another retry script.

The author tests the hash-verified local deploy without restarting Steam.
Volunteer testers refresh the Workshop subscription; restart Vermintide 2 and
confirm `[doomrocket:LOAD]` with the exact version in the newest console log.
A publication-only run has no local deployment to claim.

Steam restart is exceptional recovery, not a normal build/upload/test step.
Follow [Tweaker's recovery evidence](upstream/vermintide-2-tweaker/docs/PORTABLE_SETUP.md#sdk-prerequisites-and-exceptional-steam-recovery):
check recent successful uploads and actual process contexts before treating an
old failure as a current blocker. Do not infer a diagnosed cause from a stale
registry value or impose a new interactive workflow.

## Copy versus repository integration

The exact working code and documentation have been copied. The original ship
implementation is bound to Tweaker's mod inventory, repository layout, hosted
QA and release receipts. Warlock currently has separate repositories and an
asset-splice step. This copy alone does not register those repositories with
the publisher. Do not execute the reference copy against a Tweaker item or claim
Warlock has shipped through it. Resolve the repository binding explicitly while
preserving the copied method; do not work around it with the superseded wrapper.
