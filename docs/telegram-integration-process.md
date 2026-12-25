# Telegram integration process

Scoped reference for existing Telegram-derived components and explicitly authorized, license-cleared source reuse. ENGINEERING_STANDARD.md is the sole workflow authority. This procedure does not constrain unrelated EVE design or development.

## 1. Source
Use the official Telegram Android source pinned in `ENGINEERING_STANDARD.md`. Canonical URL: `https://github.com/TelegramMessenger/Telegram-Android`; `https://github.com/DrKLO/Telegram` is the legacy official alias and must resolve to the same commit/tree. Reuse the pin unless the owner authorizes repinning. A previous archive does not establish identity by itself. Record origin, revision, archive SHA-256, identity and manifest result. Missing dependencies are NOT FOUND or BLOCKED, never invented.

## 2. Import boundary
Before choosing a boundary, trace the actual upstream screen entry point and complete dependency closure: parent/base classes, custom Views, layouts, drawables, fonts, styles, dimensions, strings, themes, selectors, animations, resource qualifiers, state, lifecycle, input dispatch and runtime dependencies. When a specific existing source-exact acceptance target is in scope, verify its recorded renderer and acceptance contract; do not claim an adapted EVE screen is source-exact. New EVE design is not required to reproduce a third-party screen. Give each dependency edge a disposition: included, EVE adapter, excluded with reason, or unresolved. Account, network, credential and unrelated messaging dependencies never enter EVE. Inspect active navigation and runtime paths; a dependency list alone is not proof of completeness.

## 3. Import rules
Keep verbatim imports unchanged where possible, with upstream path, revision, digest, copyright and applicable license. Isolate EVE-specific host and business wiring. Assess combined distribution obligations using `telegram-release-compliance-gate.md`; a checksum is not legal clearance.

## 4. Evidence per item
upstream file:line and revision → dependency edges → EVE file:line → tests and runtime comparison → EXACT, ADAPTED, NOT FOUND or BLOCKED, with limitations. EXACT requires the actual unchanged upstream implementation (hash or diff verified) in the stated scope; modified code is ADAPTED even if believed equivalent. Compare real behavior, cancellation, gestures, measurement, lifecycle, Day/Night, RTL, insets and accessibility where relevant. Green compilation and static screenshots are insufficient on their own.

## 5. Phases inside one execution
Follow the canonical execution and approval workflow in ENGINEERING_STANDARD.md. A missing source file or failing build blocks the affected claim, not unrelated authorized work.
- **A. Analysis:** pin the revision, open the real entry points, callers, resources and motion; note which files and line ranges were actually opened; mark unknown evidence UNKNOWN.
- **B. Mapping:** trace each source element into its EVE path, dependencies, themes and resources; classify EXACT / ADAPTED / NOT FOUND / BLOCKED; keep EVE auth, admin permissions, scoring and server APIs isolated.
- **C. Implementation:** for specifically authorized source reuse, preserve provenance and integrate only required, license-cleared components; connect EVE behavior through adapters. Do not claim Kotlin/XML recreations, lookalikes, invented animation parameters or cosmetic ports are source-exact. Keep distinct EVE design and branding.
- **D. Verification:** source/hash checks, exact-SHA CI, and actual device comparison for pixels, physics, cancellation, lifecycle, Day/Night, RTL, font scale, insets, accessibility and persisted EVE state. If tooling is unavailable, mark the affected acceptance item BLOCKED. Python tests or a compiling APK do not prove screen parity.

Final report: follow ENGINEERING_STANDARD.md section 7; for provenance include the applicable upstream file:line@SHA, EVE file:line, classification and evidence.

## Byte verification for recorded assets

`python3 .github/scripts/verify_telegram_imports.py --upstream /path/to/authenticated/telegram` compares the recorded upstream Git objects and EVE files with their recorded SHA-256 values. It requires the checkout HEAD to match the full revision. `docs/telegram-verbatim-imports.json` currently covers sixteen byte-identical assets (popup dividers plus the profile photo-menu camera/gallery/delete payloads); it is not a complete inventory. The verifier does not authenticate the checkout, discover dependencies, assess license or prove runtime behavior. Its regression tests execute real Git fixtures in the normal CI host-test suite.

## Fail-closed acceptance claims for Profile and QR

The tracked scope contract is `docs/telegram-profile-fidelity.json`; the manually triggered FULL CI runs
`python3 .github/scripts/verify_telegram_acceptance.py`; ordinary pushes compile only.
The targets `profile-shell`, `profile-overflow` and `personal-qr` are
currently OPEN: compile success or passing emulator tests cannot change this.
During source-exact work, update the dependency/source map and list unresolved
subsystems instead of renaming adapted pieces EXACT. Run
`python3 .github/scripts/verify_telegram_acceptance.py --require-accepted personal-qr`
(or the relevant target) before reporting that target source-exact complete.
This *must fail* until a complete native reference screenshot, matched EVE
capture, motion trace, native test report, comparison report with actual human
review and licensing disposition exist and are SHA-256-pinned. Evidence must be
permission-cleared and anonymized before committing; never commit real phone
numbers, usernames, photos, auth data or private screenshots.

This validator checks evidence existence/checksums, source-map linkage and
claim consistency. It **does not** inspect the original Telegram executable,
automatically compare pixels/frames or certify animation, accessibility, source
completeness or GPL compatibility. An ACCEPTED claim still requires actually
reviewed frames and real-device behavior on matched device/build/viewport,
including Day/Night, RTL, font scale, inset/cutout and interruptions. The
`OPEN` contract passing CI is deliberately NOT an accepted Telegram UI.
