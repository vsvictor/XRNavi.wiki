# S37 — Figma visual comparison and targeted UI adaptation

**Date:** 2026-10-29  
**Status:** Published on the XRNavi Wiki. Android evidence remains local; no Figma comment or media upload.

## Result

The eight requested Figma frames were visually returned through the authorized Figma integration, and their frame dimensions were subsequently confirmed through Figma metadata. The integration did not expose downloadable PNG files, asset URLs, or raw image bytes, so the reference images could not be archived or SHA-256 hashed. This is not a claim that the references were unavailable: their visual output was received, but a durable export was not.

Compared the available Android S37 UI on a connected **SM-X135F tablet (Android 16 / API 36)** in Light and Dark, Portrait and Landscape. The S37 page is a dedicated child screen for personal, local saved places. A reproducible redundancy was found: new places whose default label equalled the address rendered that same value twice. The address line is now omitted only while it duplicates the label, ignoring case. The full runtime class passed after temporarily allowing app-requested orientation changes. No other visual defect was reproduced.

This is not pixel parity, a design approval, a phone test, or a full eight-format comparison. The Android screenshots are local evidence, not public links.

## Figma source and format matrix

Figma frame dimensions below are from retrieved Figma metadata, in design pixels. Android device screenshot dimensions are actual device pixels and are not Figma dimensions or dp.

| Theme / format | Figma node | Figma image received | Android UI available | Compared | Intentional difference / defect | Not verified |
|---|---|---|---|---|---|---|
| Dark — phone Portrait (402×874) | `111:1664` | Yes, visual MCP output; no export file or hash | No | No | S37 remains a local saved-places child screen; no fabricated live map/GPS or corporate data | Phone UI, persistent PNG |
| Dark — phone Landscape (874×402) | `111:1390` | Yes, visual MCP output; no export file or hash | No | No | Same local-only contract | Phone UI, compact-phone CTA behavior, persistent PNG |
| Dark — tablet Portrait (834×1194) | `111:1973` | Yes, visual MCP output; no export file or hash | Yes — 800×1340 px | Yes — heading, local-storage notice, saved/empty state, actions, organization notice, scrolling | Reference has map/section navigation; implementation avoids implying live GPS or corporate catalog; duplicate label/address corrected | Pixel parity, keyboard/long text |
| Dark — tablet Landscape (1120×768) | `111:2311` | Yes, visual MCP output; no export file or hash | Yes — 1340×800 px | Yes — compact composition, card actions, organization notice, visible scroll area | Same local-only contract; no overlap or clipping reproduced in the captured state | Pixel parity, keyboard/long text |
| Light — phone Portrait (402×874) | `179:3373` | Yes, visual MCP output; no export file or hash | No | No | S37 remains a local saved-places child screen | Phone UI, persistent PNG |
| Light — phone Landscape (874×402) | `179:5357` | Yes, visual MCP output; no export file or hash | No | No | Same local-only contract | Phone UI, compact-phone CTA behavior, persistent PNG |
| Light — tablet Portrait (834×1194) | `179:8849` | Yes, visual MCP output; no export file or hash | Yes — 800×1340 px | Yes — heading, local-storage notice, saved/empty state, actions, organization notice, scrolling | Reference has map/section navigation; implementation avoids implying live GPS or corporate catalog; duplicate label/address corrected | Pixel parity, keyboard/long text |
| Light — tablet Landscape (1120×768) | `179:12353` | Yes, visual MCP output; no export file or hash | Yes — 1340×800 px | Yes — compact composition, card actions, organization notice, visible scroll area | Same local-only contract; no overlap or clipping reproduced in the captured state | Pixel parity, keyboard/long text |

Figma PNG SHA-256 values are **unavailable** because the integration did not expose file bytes or downloadable asset URLs. The four Android captures above are actual tablet captures; the tablet is not represented as a physical phone.

## A / B / C / D evidence

### A — independently performed in this cycle

- Received visual outputs and frame metadata (including dimensions) for all eight specified Figma nodes through the Figma integration. The source PNGs were not persistable from the returned response, so no Figma image hashes are claimed.
- Compared the Android tablet UI in both themes and orientations. Captures include filled and empty states, rename, delete confirmation/cancel, and saved-place route actions. The standard list captures are 800×1340 px in Portrait and 1340×800 px in Landscape.
- Corrected the repeated default label/address in `shared/src/commonMain/kotlin/com/mobilespace/xrnavi/XrnaviScreens.kt`. Added a strict UI assertion and dialog capture points in `androidApp/src/androidTest/kotlin/com/mobilespace/xrnavi/ProfileSettingsRuntimeTest.kt`.
- `:shared:testAndroidHostTest --rerun-tasks` passed (75 tests); `:androidApp:assembleDebug` and `:androidApp:assembleDebugAndroidTest` passed.
- Target S37 UI test passed 1/1 in Portrait and 1/1 in Landscape in its targeted runs. The complete `ProfileSettingsRuntimeTest` rerun passed **6/6, 0 failures, 0 errors, 0 skipped** on SM-X135F.
- The first complete-class attempt failed 2/6 because the device had `ignoreOrientationRequest=true`, so app-requested Landscape transitions never occurred. The rerun began in Portrait with that override temporarily disabled; the tests then exercised their requested orientation transitions and passed. Original device settings were restored and verified afterward: `ignoreOrientationRequest=true`, `accelerometer_rotation=1`, `user_rotation=0`.
- Captures were taken with font scale 1.0 and no enabled accessibility service. This is not a VoiceOver/TalkBack or maximum text-scale test.

### B — supplied by the user

- The eight Figma node IDs and the local-only product/design constraints in the task request.
- The supplied source references are not treated as design approval or evidence of behavior.

### C — historical context, not counted as new execution

- Earlier S37 implementation and functional contract checks are background only. They are not added to this cycle's test totals.
- The current source revision at the start of this report was `0888692307fcf87165dcef480477333871a24a9f`; the working tree is dirty. Two tracked files were changed for this task, and pre-existing untracked items remain untouched. The revision alone does not identify the dirty tree.

### D — not verified / unavailable

- Android phone Portrait/Landscape; the only live UI used here was on a tablet.
- Persistent Figma PNG exports and Figma image hashes.
- Pixel parity, design approval, and Figma backlog/comment updates.
- Keyboard behavior with long labels or addresses; maximum Dynamic Type; real screen-reader announcements/navigation; iOS/X9; QoS, licensing, P0–P4, and release readiness.
- Public accessibility of local captures. No public media links were created.

## Build and evidence identity

**APK SHA-256**

- `androidApp/build/outputs/apk/debug/androidApp-debug.apk` — `b3c59d33323b14cea7e8926c758e06e186b5a0451be2b71321461be9dca5bb74`
- `androidApp/build/outputs/apk/androidTest/debug/androidApp-debug-androidTest.apk` — `996550c252b22274e9c8d81e420d50cc48f80873ed0ad0aeffdf4ba1eb8c6cd8`

**Android evidence:** Retained in the private session evidence directory; not uploaded or publicly linked.

Selected Android capture SHA-256 values:

| Capture | SHA-256 |
|---|---|
| Portrait Light — saved list | `d24d53796e2791613873732f50f35ca5c7e92ab866d0150ae5cbe8304a29dbe8` |
| Portrait Dark — saved list | `5642d8fcc845841be73130296dc144ad60a41a27aa07209dd243c0d16cf6df27` |
| Landscape Light — saved list | `43586cbab71887e9546431c7a05e57bbf091dfae594ab88c757a9c7bc3825dd7` |
| Landscape Dark — saved list | `c7a93556b4490c9b2aaa815df907fd77185bc8f75106f024cc5fa0aa35f3289f` |
| Portrait — rename dialog | `89f013978b1cee038f61988f7788c318e506ababe41dfe6874de5a1d0ac1c7b1` |
| Landscape — rename dialog | `be7d6426958a2403ea3da8e4d02b1fe91e63f2f21d5bd309db3b699833733549` |
| Portrait — delete confirmation | `5b0a8854d605f48cef3239573062560a8123cabca9f12b0da72ba8682d9e110d` |
| Portrait — cancel delete | `c2ac942de281414d0107f584a4bef1bb5d507ef6e3d38eadd26e5f246822e5fd` |
| Portrait — empty state after deletion | `603010e6d0fc17ad56ca40c56f77d46b56e1690bb4fb91ec00cd71afe3c26143` |

This report is published at [S37 — Figma Visual Comparison — 2026-10-29](https://github.com/vsvictor/XRNavi/wiki/S37-Figma-Visual-Comparison-2026-10-29). Android evidence remains in the local evidence directory above and is not publicly linked. No Figma comment or external media upload was performed. No application-source commit or push was made.
