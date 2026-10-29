# S16 — Local vehicle configurations: implementation and verification

Date: 2026-10-29

This report covers the local, demo-only configuration flow. It does not claim release readiness, real vehicle data, route safety, or a connected navigation service.

## A — Independently completed in this cycle

### Implementation

- Added per-`vehicleId` local configurations, including explicitly synthetic examples and an incomplete, non-applicable example.
- Added Garage → vehicle profile → configurations navigation. Viewing, filtering, draft selection, Cancel, and Back do not apply a configuration or switch vehicles.
- Restricted Apply to the active vehicle and available configurations; an inactive vehicle can be viewed but must first be explicitly selected in Garage.
- Applying changed parameters updates Map’s vehicle summary and invalidates the prior Preview while preserving confirmed addresses. Reapplying unchanged parameters preserves Preview.
- Kept unspecified dimensions and mass as “Не задано”; synthetic values are labelled as demo data. No vehicle editing, server sync, corporate administration, or routing was added.
- Corrected the S16 runtime test’s touch helper to tap the matched visible accessibility-node bounds instead of a potentially stale clickable ancestor. The former could direct a Garage action to another bottom-navigation tab. The helper now ignores empty/off-window nodes. Tests assert disabled Apply at its disabled ancestor and scroll to off-screen controls before checking them.

### Verification

| Check | Result |
|---|---|
| `:shared:testAndroidHostTest --rerun-tasks` | Passed: 64 tests, 0 failures/errors/skips |
| `:androidApp:assembleDebug` | Passed |
| Full `ProfileSettingsRuntimeTest`, initial Portrait | Passed: 4/4 |
| Full `ProfileSettingsRuntimeTest`, initial Landscape | Passed: 4/4 |
| Focused S16 runtime test, Portrait and Landscape | Passed: 1/1 in each orientation |
| `git diff --check` | Passed |

The full UI class changes theme and orientation within `themesRotationDialogsAndLocalPersistence`; the runs started in the stated initial orientation but did not remain exclusively in that orientation for the entire class.

Physical runtime device: Samsung SM-X135F, Android 16/API 36, 800×1340 physical display at 213 dpi; font scale 1.0. Light and Dark themes were exercised. `enabled_accessibility_services` was `null` before and after the tests; `accessibility_enabled` was 0 before/after and temporarily reported 1 while UI Automation was running. No screen-reader setting was changed; these were ordinary UI tests, not VoiceOver/TalkBack checks.

The device initially had `ignoreOrientationRequest=true`, `accelerometer_rotation=1`, and `user_rotation=0`. The WindowManager override was temporarily set to `false` so requested test orientations could run, then restored to `true`; auto-rotation and user rotation remained unchanged. After verification, XRNavi was returned to the foreground.

### Build identity and evidence

- Repository revision at the start of this report: `bf2da2f673021ece86f25ba116794e2b8814bf67`
- Debug APK SHA-256: `420453b5912a6423645c98e2958670c54e920653e9bf9772b8d429ec5ed669a4`
- Instrumentation APK SHA-256: `742c26983f2dbbdd619a9ff9d1e6003cd6b2d8fcf77267fd580663648143d695`
- The installed app APK was pulled from the device and matched the Debug APK SHA-256 exactly.
- Captures, accessibility snapshots, test outputs, the installed APK, and their SHA-256 index are stored locally at `~/.copilot/session-state/d741b6ef-fcb2-4da3-9c7f-f01c910ab68e/files/s16-android-runtime-2026-10-29/`. This is a local session path, not a public evidence link.

## B — User-provided inputs

The four demo vehicles and the non-production constraints were supplied as task requirements. They are not represented here as verified fleet records or externally confirmed vehicle specifications. No user-performed test result was reported for this S16 cycle.

## C — Historical results

Earlier Garage/S10/S11 and fleet-regression results were not reused as S16 evidence. The checks above were run on the S16 build identified by the hashes in this report.

## D — Deferred or not verified

- No exact S16 Figma frame/node was supplied for this cycle. Runtime captures are not a pixel-level Figma comparison; no Figma backlog change or design approval is claimed.
- Supporting screenshots and logs are local only; this report page is published to Wiki, but no evidence media was uploaded.
- No iOS Simulator/device run, physical X9 check, VoiceOver/TalkBack pass, or maximum Dynamic Type run was performed.
- Resource licensing/provenance, QoS warning/root cause, real routing or route safety, and release readiness remain unverified and outside this package.

The application worktree remains uncommitted and contains local changes. No application-code commit or push was made. This report was published to the XRNavi Wiki at https://github.com/vsvictor/XRNavi/wiki/S16-Local-Vehicle-Configurations-2026-10-29; supporting captures and test artifacts remain local and were not uploaded.
