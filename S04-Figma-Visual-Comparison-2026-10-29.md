# S04 — Figma visual comparison (2026-10-29)

## Result

The eight supplied S04 PNG exports were received and compared with current UI captures where the UI was available. Direct Figma page access returned HTTP 403, so this is a PNG-only comparison; Figma structural data was unavailable. The comparison found no reproducible layout defect requiring a product UI change. No UI source was changed in this cycle. The test-only capture adjustment records the screen immediately after entering S04 and before scrolling, so the entry evidence is not confused with the previously captured scrolled position.

This is not a claim of pixel parity or design approval. The historical Figma frame content (truck fleet, corporate controls, routes, time/distance and approval claims) is not current demo data and was not copied into the app.

## Sources received

All PNGs were downloaded and checked as PNG files. The dimensions below are the Figma frame dimensions, not Android dp.

| Theme / format | Figma node | PNG dimensions | PNG SHA-256 |
|---|---|---:|---|
| Dark / phone portrait | `3:11678` | 402×874 | `be7a18d1876dee41b6e9835e8f59256ddfdde733a8e2e48e8ed1e6d8a1b70e00` |
| Dark / phone landscape | `111:662` | 874×402 | `eb7ab6b520d2fa95541964b4ef51a1ac8b413bc7ba41b648f36061ff5711378a` |
| Dark / tablet portrait | `95:76413` | 834×1194 | `50578536ed8e0547f9953bc64d145ba7dfd5e7aed106c8dac649a9d5f4604140` |
| Dark / tablet landscape | `81:61835` | 1120×768 | `59ec0d364250cb29db5d1958f29fbc636884c45b6c049a6e1f2197fe4aa9e728` |
| Light / phone portrait | `179:563` | 402×874 | `a455711eee819f4b5e14e6a75c5bbae93c714b342df8f2f4e39ee6b11fc33751` |
| Light / phone landscape | `179:4105` | 874×402 | `ec60de3f7854cf846856f13e114cebe43a1fb9d6d22cecf8f58c49a384b4d473` |
| Light / tablet portrait | `179:6146` | 834×1194 | `873d0247cde5c1816b270c63c45077145f442af85af20145415ac13f88105833` |
| Light / tablet landscape | `179:9709` | 1120×768 | `0d476b4b7f2e530127c4ee1bb8b40e754f18bf19a7d652af51b3782e4cbf1f11` |

Direct links were tested in the current environment and returned HTTP 403; the table identifies the user-supplied node IDs, while visual assessment used the downloaded PNGs. The exports are retained locally and are not public evidence links.

## Actual UI evidence and conditions

- Device: physical Samsung SM-X135F tablet; Android 16 / API 36.
- Screen: 800×1340 portrait; 1340×800 landscape; density 213 dpi. These are device pixels, not dp.
- Font scale: 1.0. Enabled accessibility services: none (ordinary UI test only).
- Test: `ProfileSettingsRuntimeTest#routePreferencesDraftApplyAndPreviewAcrossThemesAndOrientations`; result `OK (1 test)`. It exercised S04 in Light and Dark, portrait and landscape, including draft/apply/cancel and the scrollable content path.
- Rotation policy before and after the test: `ignoreOrientationRequest=true`, auto-rotate enabled, user rotation 0. The test temporarily controlled activity orientation; system settings were restored.
- Installed application: `com.mobilespace.xrnavi`, versionName `1.0`, versionCode `1`; installed base APK SHA-256 `ba762ed1f300329e5db06d7b595467a351413548cd163aa58560bbe214c8024b`.
- Instrumentation APK used: `androidApp/build/outputs/apk/androidTest/debug/androidApp-debug-androidTest.apk`, SHA-256 `bbc4dc0a7018b2ee67d718457c9316fd2abf96ac57254782484fc1eae37a1f9b`.
- Repository revision at capture: `bf2da2f673021ece86f25ba116794e2b8814bf67`; the worktree is dirty with unrelated local changes. A SHA does not describe those changes.
- Fresh pre-scroll screenshots and UI trees are retained locally. These are local-only artifacts, not public links.

The new `entry` captures are made immediately after entering S04, before the helper scrolls to the vehicle, addresses, and router warning. The accessibility tree confirms that the content viewport is scrollable and that Apply/Cancel and the local-only routing warning remain outside it in a pinned footer. In landscape, content below the current viewport is intentionally reached by scrolling; this capture alone is not evidence of clipping or data loss. The target test then revealed and exercised the relevant content. No defect was reproduced.

## Eight-format comparison matrix

| Theme / format | Figma source | Actual S04 UI available | Compared / result | Intentional difference | Defect / not checked |
|---|---|---|---|---|---|
| Dark / phone portrait | PNG received, `3:11678` | No | Source layout only; no actual phone comparison | Current S04 is a child settings flow with local preference toggles and demo vehicle data | Actual phone UI not tested |
| Dark / phone landscape | PNG received, `111:662` | No | Source layout only; no actual phone comparison | Same; no historic truck/corporate routing claims imported | Actual phone UI not tested |
| Dark / tablet portrait | PNG received, `95:76413` | Yes, SM-X135F | Compared hierarchy, dark surfaces/borders/accents, vehicle summary, preference controls, router warning and pinned primary action | Historical fleet/category selector, route cards, bottom navigation and corporate approval are not current S04 behavior; current screen uses the active demo car and local preferences | No reproducible layout defect; pixel parity not claimed |
| Dark / tablet landscape | PNG received, `81:61835` | Yes, SM-X135F | Compared two-column use, card hierarchy, control spacing and action accessibility; actual content scrolls within viewport | Same historical-data and child-screen differences; current layout uses two columns where width permits | No reproducible clipping; lower content is scrollable. Exact text scaling beyond 1.0 not checked |
| Light / phone portrait | PNG received, `179:563` | No | Source layout only; no actual phone comparison | Current S04 flow and local-only controls differ from historical frame content | Actual phone UI not tested |
| Light / phone landscape | PNG received, `179:4105` | No | Source layout only; no actual phone comparison | Same; no claim about actual phone-landscape CTA or map attribution | Actual phone UI not tested |
| Light / tablet portrait | PNG received, `179:6146` | Yes, SM-X135F | Compared light theme, hierarchy, card shapes, address and vehicle summary, three preference switches, warning, Apply/Cancel footer | Current data and route-preference semantics intentionally replace historical truck route/corporate content | No reproducible layout defect; pixel parity not claimed |
| Light / tablet landscape | PNG received, `179:9709` | Yes, SM-X135F | Compared two-column layout, contrast, controls, warning and pinned actions; actual UI tree confirms scroll viewport and footer | Same historical-data and navigation differences | No reproducible clipping; lower content is scrollable. Exact text scaling beyond 1.0 not checked |

## Evidence categories

### A — independently performed in this cycle

- Re-ran the target S04 UI test on the physical tablet across both themes and orientations; 1/1 test passed.
- Captured four fresh `entry` screenshots before content scrolling and matching UI trees. Their SHA-256 values:
  - `S04-portrait-Світла-entry.png`: `2f1b765afa91f557ab8d1bbe0a311bc501f389e5a148a603d3850b0f29aa9713`
  - `S04-landscape-Світла-entry.png`: `d01a5e1d54dce54ef33a73617e3d3a174537abfd40ba099aba70dea46ba51227`
  - `S04-portrait-Темна-entry.png`: `df0e21e9b897307e4cb932560d2526bb7629d99d9b256fe70391133181168d43`
  - `S04-landscape-Темна-entry.png`: `c34a45eb04bec46740ea178be2496f1de63b9f8409275e98c9ffb3d593c3919a`
- Compared actual tablet captures with the four tablet PNGs. No reproducible visual issue was found; therefore no product UI change or UI rebuild was made.
- Confirmed system orientation settings were restored. No signing material or secrets are included in this report.

### B — supplied by the user/design side

- The eight Figma node IDs, PNG endpoints, dimensions and S04 visual/semantic constraints were supplied for this package.
- Historical copy is not authority for current demo vehicles, fleet policy, routing, safety or corporate approval.

### C — historical evidence, not rerun here

- The earlier S16 → Map regression was attributed to a gesture outside the actual scroll container; the strict assertion was retained and the full class previously passed 5/5. This visual-comparison cycle did not repeat that regression suite.

### D — not verified / unavailable

- Structural Figma node data: unavailable because direct page requests returned HTTP 403. Comparison is PNG-only.
- Actual phone portrait/landscape S04 UI: not tested; supplied phone PNGs are reference-only here.
- iOS/X9, VoiceOver/TalkBack real-reader navigation, maximum Dynamic Type, other Android device sizes, QoS, licensing, release readiness and design approval: not verified by this package.
- Shared host tests, Debug APK build and full `ProfileSettingsRuntimeTest` were not rerun in this cycle because the product UI was unchanged; only the target S04 runtime test was repeated after the test-only capture adjustment.

## Workspace and publication status

The working tree contains pre-existing modified and untracked files, including product sources and reports; they were preserved. This report is published on the XRNavi Wiki. The screenshots and UI trees remain local and are not linked as public evidence. No product-source commit, push, Figma backlog update or design approval was made.
