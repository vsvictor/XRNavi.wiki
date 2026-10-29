# S37 — Local Saved Places: implementation and verification

Date: 2026-10-29

This report covers local saved places in the existing search and profile flows. It does not claim cloud sync, geocoding, live location, corporate access, real routing, or release readiness.

## A — Independently completed in this cycle

### Implementation

- Added a shared saved-place model with duplicate detection, label rename, deletion, and serialization.
- Added local persistence using Android `SharedPreferences` and iOS `NSUserDefaults`.
- Added entry points from address search and Profile without adding a permanent main-navigation section.
- Saved places are created from confirmed demo-search results or already confirmed route addresses. Arbitrary query text is not treated as a geocoded address; “Home” and “Work” are not pre-populated.
- Selecting a saved address changes only the currently active Origin or Destination. Cancel/Back does not change route addresses. Profile review alone does not affect the route; the explicit “Use as destination” action returns to Map.
- Re-adding a duplicate opens the existing record for review rather than creating another. Rename, add, and delete do not invalidate the route Preview; an actual confirmed address change does.
- The Organization section remains an explicit not-connected demo state. No server request, GPS, or navigation launch was added.

### Verification

| Check | Result |
|---|---|
| `:shared:testAndroidHostTest --rerun-tasks` | Passed: 75 tests, 0 failures, 0 errors, 0 skipped |
| `:androidApp:assembleDebug` | Passed |
| `:androidApp:assembleDebugAndroidTest` | Passed |
| Full `ProfileSettingsRuntimeTest` | Passed: 6/6, 0 failures, 0 skipped |
| S37 runtime test `savedPlacesSearchProfileAndLocalRestoreAcrossThemesAndOrientations` | Passed: 1/1 as part of the full class |

The full runtime class ran on a connected Samsung SM-X135F tablet with Android 16 / API 36. The class was launched in Portrait; the full-class result must not be read as proof that every test ran in both orientations. At the final device-state check, font scale was 1.0, system Night mode was off, and `enabled_accessibility_services` was `null`. These were ordinary UI automation checks, not a VoiceOver or TalkBack pass. Temporary orientation settings were restored (`accelerometer_rotation=1`, `user_rotation=0`).

Earlier isolated S37 UI runs in Portrait and Landscape are historical results from the preceding cycle, not new runs in this verification. They were also on the SM-X135F tablet, not a physical phone.

### Build identity and evidence

- Source revision at verification: `bf2da2f673021ece86f25ba116794e2b8814bf67`; the application worktree was dirty and included local changes.
- App Debug APK SHA-256: `9b6071fa45cde18250b34eee3f34aa03eccb40d45e0c5cc0849deb4058684b14`
- Instrumentation APK SHA-256: `5b004355c3d062ec60b90506fab3dfe143bcbe17553aabe486729f491793fc6a`
- App identity from the project configuration: `com.mobilespace.xrnavi`, version `1.0` (`versionCode` 1).
- The connected test result is recorded in the local Gradle report for `SM-X135F - 16`; no S37-specific capture package was exported for publication.

The checksums identify the built APK artifacts, not a clean source snapshot. No signing material or secrets are included in this report.

## B — User-provided inputs

The S37 requirements and eight Figma node IDs were supplied in the task. They are design references, not proof of design approval or of production data.

## C — Historical results

- The focused S37 UI test was previously reported passing separately in Portrait and Landscape on the SM-X135F tablet.
- Prior S04/S16 verification results are not re-counted as S37 evidence.

## D — Design retrieval, comparison, and deferred checks

### Figma MCP retrieval in this session

Unlike the earlier check, Figma MCP returned structural metadata for all eight specified S37 frames in this session. A Figma screenshot was also returned for Dark phone Portrait (`111:1664`). This confirms current access to those node records, but does not establish why the earlier request returned no nodes.

| Theme | Format | Node | Metadata this session | Screenshot this session | Visual comparison |
|---|---|---:|---|---|---|
| Dark | Phone Portrait | `111:1664` | Received | Received | Not performed |
| Dark | Phone Landscape | `111:1390` | Received | Not retrieved | Not performed |
| Dark | Tablet Portrait | `111:1973` | Received | Not retrieved | Not performed |
| Dark | Tablet Landscape | `111:2311` | Received | Not retrieved | Not performed |
| Light | Phone Portrait | `179:3373` | Received | Not retrieved | Not performed |
| Light | Phone Landscape | `179:5357` | Received | Not retrieved | Not performed |
| Light | Tablet Portrait | `179:8849` | Received | Not retrieved | Not performed |
| Light | Tablet Landscape | `179:12353` | Received | Not retrieved | Not performed |

Structural metadata is not a PNG export. No matching current S37 app captures were available in the published evidence package, so no frame-by-frame visual comparison, pixel-parity claim, Figma backlog update, or design approval is asserted. The returned screenshot was not saved as a persistent public evidence artifact; temporary Figma asset URLs are not used as permanent evidence.

**Question for the Figma/design side:** Can you confirm that these eight node IDs are the authoritative S37 references, and whether the earlier empty MCP response was a transient retrieval/session issue? For a visual comparison, can the remaining seven frame screenshots be returned through the authorized Figma integration or supplied as durable exports?

The available Figma MCP operations in this session are read-only and do not provide a comment or messaging action. Therefore this question is recorded here for the design side; it has **not** been sent as a Figma comment.

### Not verified

- Visual comparison of S37 on Android in both themes and orientations; current-session Figma metadata alone is not a visual comparison.
- Physical phone behavior, iOS/X9 signing or device checks, real VoiceOver/TalkBack announcements, and maximum Dynamic Type.
- QoS, licensing/provenance, real routing or route safety, and release readiness.
- Public availability of test captures: this report is published, but no S37 evidence media was uploaded.

The source worktree remains dirty and uncommitted. No application-source commit or push was made.
