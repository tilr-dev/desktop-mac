# release-publishing Specification

## Purpose
Define verified immutable app/server publication, update compatibility, delta generation and application update consent.

## Requirements

### Requirement: Credential preflight and secret handling
**ID**: release-publishing-credential-preflight-and-secret-handling
Release tools SHALL use existing authorized CI credentials without printing secrets, storing them in Git, creating replacement certificates to bypass restrictions or changing blanket key permissions.

#### Scenario: Check release access
- **WHEN** the CI build job runs release_all.py to package a release
- **THEN** it first verifies required build tools, the configured identity/private key, notarization profile, temporary real signing and disk-image creation before packaging, without requiring the Sparkle private key
- **AND** the CI publisher uses scoped Sparkle/R2 access without Apple signing private keys, notarization login, compilation or image creation
- **AND** release configuration comes from the runner environment; no local setup command or local credentials configuration file is required
- **AND** all app architectures share the Sparkle public key, separate from Developer ID credentials; CDN access uses R2 S3 keys through the AWS CLI
- **AND** unattended runners must already possess scoped access without interactive prompts or permission bypasses

#### Scenario: Sparkle key on an unattended runner
- **WHEN** TILR_SPARKLE_KEY_FILE names a Sparkle private key file
- **THEN** Sparkle signing and verification use that file instead of the Keychain account
- **AND** its public key, derived from the file, must equal the configured public key before publication

### Requirement: Immutable publication with feed last
**ID**: release-publishing-immutable-publication-with-feed-last
Publication SHALL run only through the CI release coordinator; stable SHALL require the stable tag vX.Y.Z pushed by Dan using bin/release, with no emergency flag or environment override. App publication SHALL validate completed receipts and exact artifacts, upload immutable downloads first and change feeds only after public verification.

#### Scenario: Publish a pair
- **WHEN** ci_release.py publish runs
- **THEN** version/build/channel/key, hashes, signatures, stapling and feed metadata are checked; both appcasts are prepared/validated before either feed is changed
- **AND** the public host is https://cdn.tilr.dev; stable feeds are https://cdn.tilr.dev/mac/<arch>/appcast.xml and beta feeds https://cdn.tilr.dev/mac/beta/<arch>/appcast.xml, where <arch> is arm64 or x86_64; each app reads only its compiled architecture’s feed, selecting stable by default or beta when Receive RC versions is enabled; a leftover TILR_UPDATE_FEED cannot override application selection or coordinator routing
- **AND** only HTTP 404 means an absent previous feed; other failures stop publication, and compatible feed history is retained
- **AND** immutable DMGs and checksum files are uploaded and fetched from the canonical CDN to verify bytes before appcast.xml is published last with Cache-Control: no-cache, max-age=0, must-revalidate; existence checks use a unique query key and canonical cached-404 retries last at most 200 seconds, while checksum mismatches fail immediately
- **AND** the published feed is downloaded back and compared byte-for-byte with the prepared feed; a mismatch fails publication, published.json records successful publication, and appcast.xml is saved beside the local release for inspection
- **AND** normal releases preserve bundle ID, feed URLs and signing keys; key rotation is a separate migration, and correcting/reverting a bad public release requires a higher build
- **AND** a CDN rule overriding origin cache headers must exclude mac/**/appcast.xml before distribution; signed DMGs/bundles are never edited after appcast generation, and changed contents require rebuilding/signing/notarization
- **AND** --notes may embed release notes; a changed archive at an existing URL or an attempted downgrade/newer-feed overwrite is rejected
- **AND** failed builds publish neither architecture; serial feed writes are not atomic, require one release runner and are serialized by workflow concurrency

#### Scenario: Reject direct stable publication
- **WHEN** packaging is invoked outside the CI publication job
- **THEN** it exposes no combined publication or publication-only mode, saved upload selection or local publication wrapper
- **AND** stable publication remains gated by the shared workflow reporting a nonempty tag and is_rc=false from a stable tag push

### Requirement: Verified resume and downloads evidence
**ID**: release-publishing-verified-resume-and-downloads-evidence
Publication SHALL resume idempotently only from completed artifacts matching the requested metadata and publicly verified bytes.

#### Scenario: Partial publication
- **WHEN** the CI publisher retries a partial beta publication
- **THEN** matching completed artifacts and their hashes are reused without rebuilding/signing/notarizing; already-published builds require matching feed signatures/metadata and an exact downloaded DMG
- **AND** completion is reported only after both feeds verify and build/releases/<version>-<build>-<channel>-downloads.json contains both immutable URLs
- **AND** website code/deployment is unchanged; download buttons use verified URLs for both architectures with an About This Mac hint, never proposed URLs presented as live

### Requirement: Bounded verified app deltas
**ID**: release-publishing-bounded-verified-app-deltas
The app publisher SHALL generate at most maximum_deltas previous-source patches (default two, zero disables) without removing the full DMG fallback.

#### Scenario: Generate or omit patches
- **WHEN** retained completed DMGs match architecture, channel/feed and key and are referenced by the current feed
- **THEN** source checksums and feed EdDSA signatures are verified before Sparkle generates useful patches; absent suitable history produces full-only publication
- **AND** patches are kept in deltas, measured in delta-sizes.json, signed/verified, uploaded immutably and publicly downloaded/checksummed before feed changes, including resume verification
- **AND** a missing public patch or changed existing URL stops publication; architecture/channel histories never mix and the full DMG remains for installation/fallback

#### Scenario: Release runner without history
- **WHEN** the CI release publishes on a runner without retained completed DMGs
- **THEN** the publication is full-only

### Requirement: Independent signed server publication
**ID**: release-publishing-independent-signed-server-publication
Desktop release tools SHALL NOT publish an app-managed server feed or server update binaries. Server acquisition SHALL remain independent of Sparkle app publication.

#### Scenario: Publish a completed server
- **WHEN** the desktop release publishes application artifacts
- **THEN** only application downloads and Sparkle appcasts are published
- **AND** no server/macos feed or server binary is uploaded by desktop release tools
- **AND** a tilrd release opens no application pull request; installed applications update tilrd themselves, and desktop release tools expose no manual server release command

#### Scenario: Generate critical update items
- **WHEN** new appcast items are generated
- **THEN** generate_appcast receives --critical-update-version with an empty value, marking updates critical for every installed version
- **AND** resume leaves previously published feeds unchanged; dismissing the prompt does not mark the version skipped, and installation still requires consent

### Requirement: Application updater lifecycle and consent
**ID**: release-publishing-application-updater-lifecycle-and-consent
Release apps SHALL use Sparkle pinned to 2.10.0 in Package.swift/Package.resolved and SPUStandardUpdaterController with the native “Check for Updates…” menu, retain the AppUpdates target/delegate and start Sparkle after the main window, with hourly checks, preferences and visible update attention.

#### Scenario: Present an update
- **WHEN** a newer app update is available
- **THEN** preferences expose automatic checks/download choices, banner and Dock attention/fallback indicate the offer, and notice clears appropriately; About does not show an update notice
- **AND** hosts with their own UNUserNotificationCenter delegate forward update notification callbacks; banner clicks and Check for Updates open Sparkle, denied notification permission uses its normal UI and submission errors also open it
- **AND** the hourly scheduler uses the last check time and saved preferences; macOS controls banner appearance/Focus and reminders clear on attention/session end
- **AND** critical updates omit Skip and Remind Later while retaining consent/dismissal rather than force-installing
- **AND** development, probe and --no-updates runs do not activate Sparkle

#### Scenario: Select RC updates at runtime
- **WHEN** a release app checks for updates with Receive RC versions disabled
- **THEN** Sparkle uses https://cdn.tilr.dev/mac/<arch>/appcast.xml for its compiled arm64 or x86_64 architecture, regardless of TILR_UPDATE_FEED
- **WHEN** the user enables Receive RC versions in Update Settings
- **THEN** the next check uses https://cdn.tilr.dev/mac/beta/<arch>/appcast.xml without editing or re-signing the bundle
- **AND** the setting defaults to off, persists between launches and can be switched back to stable for the next check
- **AND** changing the setting does not interrupt a check already in progress
- **AND** Update Settings also exposes Sparkle’s saved automatic checks/download choices

#### Scenario: Switch after a deferred offer
- **WHEN** Sparkle has retained an update offer from the previous feed and the user changes Receive RC versions
- **THEN** the next check uses the newly selected feed instead of resuming the previous feed’s cached offer
- **AND** an active session completes before the updater is replaced, preserving automatic-check/download preferences and functional menu, About and settings controls

#### Scenario: Switch after an automatic installation is prepared
- **WHEN** Sparkle has already prepared an automatic RC installation and the user disables Receive RC versions
- **THEN** the prepared installation is kept and can be installed
- **AND** subsequent fresh appcast checks use the stable feed; switching the preference does not cancel the prepared installer

### Requirement: Release from CI
**ID**: release-publishing-release-from-ci
The Release workflow SHALL run automatically on pushes to release/** and stable vX.Y.Z tags (excluding v*-rc.*), use the pinned shared release workflow, and build, sign, notarize and publish both app architectures as release candidates to beta or stable releases from stable tags on GitHub-hosted macOS. Each key SHALL remain only in the job that uses it. Dan pushing the stable tag through bin/release SHALL be the release approval.

#### Scenario: Run a CI release
- **WHEN** a commit is pushed to release/X.Y and the shared workflow reports is_rc=true
- **THEN** the shared workflow provides version X.Y.Z-rc.N and a fresh tag vX.Y.Z-rc.N, where N increases for successive candidates
- **AND** the app job acquires the latest stable tilrd GitHub Release for both architectures, verifies archive SHA-256 and expected Developer ID signature, and stops on failure without compiling or signing the server
- **AND** the app job installs the gitpm release pinned in gitpm.pin as the plugin manager before compiling, without gitpm sources or a Rust toolchain, and stops on any verification failure
- **AND** the app job compiles both architectures, then signs, notarizes and packages them with Apple keys in a temporary keychain removed in every outcome
- **AND** the app job resolves one build before packaging: the highest published build across stable and beta appcasts for both architectures plus one
- **AND** that build is logged and passed explicitly to both architecture builds and publication, without local release history or reservations
- **AND** the publish job publishes those artifacts to beta through the CI publish command without rebuilding or environment approval, holding the Sparkle and R2 keys but no Apple keys
- **AND** after successful CDN publication it attaches both unchanged DMGs to the shared GitHub prerelease and names it Tilr X.Y.Z-rc.N (<build>), using its existing body as Sparkle notes
- **AND** the shared workflow uses the release GitHub App token for candidate tags and GitHub Releases; only the publish job has contents: write on GITHUB_TOKEN, while the app job has only contents: read

#### Scenario: Run from a branch other than a release branch
- **WHEN** a commit is pushed to main or any branch outside release/**, or an RC tag is pushed
- **THEN** the Release workflow does not start and there is no workflow_dispatch entry point
- **AND** the apple-signing and release environments accept release/* branches and v* tags, without required reviewers

#### Scenario: Push the release tag
- **WHEN** Dan pushes stable tag vX.Y.Z using bin/release
- **THEN** the shared workflow verifies that its commit belongs to release/X.Y before creating or reusing the regular GitHub Release
- **AND** both lightweight and annotated tags are resolved to their commit before checkout verification
- **AND** a nonempty tag and is_rc=false select stable only for a stable tag push; both app and publish jobs check out that exact tag and verify its commit rather than building a branch tip
- **AND** the app job installs the gitpm release pinned in gitpm.pin at that tag, as for candidates
- **AND** both architectures are built, signed and notarized anew with a build greater than every published stable and beta build; the publish job uses those completed artifacts for stable appcasts
- **AND** after CDN publication both manifest-selected DMGs are attached to the regular GitHub Release titled Tilr X.Y.Z (<build>), preserving the generated GitHub Release notes and tag
- **AND** no stable publication runs without a nonempty shared tag and is_rc=false from a tag push

#### Scenario: Reject an unrelated stable tag
- **WHEN** a stable tag points outside the matching release/X.Y branch or that branch does not exist
- **THEN** the shared workflow fails before publication and neither app nor publish runs

#### Scenario: Resolve a build from channel appcasts
- **WHEN** the four stable/beta architecture appcasts contain different builds or multiple historical releases
- **THEN** numbering uses the highest build across every entry in all four appcasts
- **AND** a missing appcast contributes no builds, but network, HTTP errors other than missing feeds, malformed XML or invalid build values stop the run rather than guessing a number

#### Scenario: Protect an existing version tag
- **WHEN** artifacts are attached to the candidate prerelease
- **THEN** publication verifies that the existing candidate tag points to the checked-out commit and that the release is a prerelease before any CDN publication
- **AND** it never creates, moves or deletes that tag, replaces existing assets, or attaches candidate artifacts to a stable release

#### Scenario: Keep the marketing version numeric
- **WHEN** an RC is built with version X.Y.Z and RC number N
- **THEN** CFBundleShortVersionString and both DMG names use X.Y.Z without an RC suffix
- **AND** the full version from the tag, including any RC suffix, is preserved separately in the bundle TilrReleaseTag and appcast item title; Sparkle shortVersionString remains numeric

#### Scenario: Serialize candidate runs
- **WHEN** another release push arrives while an RC or stable build is active
- **THEN** the active run is not cancelled and the latest push replaces any pending run
- **AND** multiple pushes arriving faster than a release build are not supported

### Requirement: Stable publication preflight
**ID**: release-publishing-stable-publication-preflight
Stable CI publication SHALL stop before any CDN upload, feed change or GitHub Release mutation if the stable release already has assets or the selected build is older than a published build or conflicts with the bytes already published for that build. The same build with the same verified bytes SHALL be resumable after partial publication. Both completed receipts SHALL be validated before any publication, and GitHub DMG paths SHALL come from their validated manifests.

#### Scenario: Stable release already published
- **WHEN** the stable GitHub Release already has DMGs or the selected build is older than a published appcast entry or has different bytes at an existing immutable download URL
- **THEN** the run fails without changing CDN objects, appcasts, tags or the GitHub Release

#### Scenario: Invalid completed artifact
- **WHEN** either architecture has a missing, mismatched or tampered receipt or DMG
- **THEN** validation fails before any CDN upload or GitHub Release change, including when the second architecture fails
- **AND** each DMG path is read from release.json through publish.validate_manifest, including SHA-256 verification

#### Scenario: Verified stable pair
- **WHEN** both completed stable artifacts pass preflight
- **THEN** both feeds are prepared before publication and immutable downloads are uploaded and publicly verified before appcast.xml is changed and downloaded back for comparison
- **AND** the regular GitHub Release receives both unchanged DMGs after successful CDN publication, without prerelease conversion, tag creation or replacement assets

#### Scenario: Resume partial stable publication
- **WHEN** publication fails between architectures or after CDN publication before GitHub DMG upload
- **AND** the publish job is repeated using the same completed build and identical bytes while the GitHub Release has no assets
- **THEN** publication verifies and preserves existing immutable downloads and matching appcasts, completes any missing architecture and attaches both unchanged DMGs to the GitHub Release
- **AND** a newer published build or conflicting bytes stops the repeated job before any CDN, appcast or GitHub Release mutation

### Requirement: Release identity in the update panel
**ID**: release-publishing-release-identity-in-the-update-panel
The About / Check for Updates panel SHALL show the full tagged version for installed and available releases independently of Sparkle's numeric version and build comparison.

#### Scenario: Display a release candidate
- **WHEN** a release built from vX.Y.Z-rc.N is installed or offered by the beta appcast
- **THEN** Installed or Available respectively shows X.Y.Z-rc.N (build B)
- **AND** Installed reads TilrReleaseTag from the signed bundle and Available reads the appcast title Tilr X.Y.Z-rc.N
- **AND** packaging derives this metadata from the tag rather than the selected update channel

#### Scenario: Display a stable or older release
- **WHEN** a stable vX.Y.Z release is installed or offered
- **THEN** the panel shows X.Y.Z (build B), without an RC suffix
- **WHEN** the bundle lacks TilrReleaseTag or the appcast lacks a recognized release title
- **THEN** the panel falls back to CFBundleShortVersionString or sparkle:shortVersionString respectively

#### Scenario: Compare builds independently of release display
- **WHEN** an installed X.Y.Z-rc.N at build B checks a stable X.Y.Z at a greater build
- **THEN** Sparkle offers the stable build as an update
- **WHEN** no newer build is available
- **THEN** the panel retains the up-to-date status while displaying the full available version
- **AND** CFBundleShortVersionString, CFBundleVersion, DMG naming and Sparkle comparison fields retain their existing numeric formats

#### Scenario: Carry verified tag identity through packaging and publication
- **WHEN** CI verifies a stable or RC tag
- **THEN** its full version without the leading v is passed with --release-tag through release_all.py to release.py and stored in the completed release receipt
- **AND** omitted --release-tag defaults to the numeric version; an explicit value must match that version with an optional positive -rc.N suffix
- **WHEN** a resumed build or publication requests a different release tag from its completed artifact
- **THEN** it stops before publishing that artifact
- **AND** publication verifies that the bundle release tag and generated appcast title match the receipt
