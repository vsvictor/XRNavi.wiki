# S08 Phone Portrait Light — controlled visual comparison

## Pre-measurement protocol

Reference: Figma node `179:970`, full-frame PNG, native 402 × 874 raster, SHA-256 `ce7a0c6280835c7e956cb108880b7b64c704985c33bfd5aed55a515a7c29e321`.

The comparison uses a fresh iPhone 16 Pro Simulator capture on iOS 18.6, app theme Light, system appearance Light, VoiceOver off, content size Large, and the profile scroll position at the top. Record the test-time source revision, dirty path list (without reading secret/unrelated files), runtime screenshot hash, app executable hash, logical viewport, raster size, and orientation.

No geometric registration, translation, crop-to-fit, rotation, or stretching is allowed. Confirm the runtime raster-to-logical ratio from measured dimensions before normalization. If the runtime is exactly 3× the Figma raster, normalize once with Pillow `BOX` resampling (area averaging over each 3 × 3 source block); preserve and publish the original runtime capture unchanged. Otherwise, report the viewport mismatch and do not compute a full-frame pixel metric.

The Figma frame regions are fixed before comparison: status bar y=0–48; app header y=48–118; profile y=118–787; application navigation y=787–848; home-indicator area y=848–874. Runtime accessibility geometry measures the app header at y=62–132, profile content at y=132–779, application navigation at y=779–840, and the main window at 402 × 874 points. The resulting runtime top and bottom native regions are y=0–62 and y=840–874. Compare without geometric alignment: use the common raster coordinate system and exclude the union y=0–62 and y=840–874. This excludes 96 × 402 of 402 × 874 pixels (10.984%). The 61 px runtime application navigation remains in the comparison; the 8 px Figma navigation tail at y=840–848 is masked only because those coordinates fall inside the runtime home-area exclusion. Do not mask the 61 px application navigation.

Predeclared demo-content treatment: no demo-data pixels are masked. The differing identity content, verification status, trip statistics, and organization/membership statements are retained in the pixel metric and classified as semantic/demo-content differences. Candidate text boxes overlap vertically between the two layouts; masking their rectangular bounds would hide labels, whitespace, and/or layout displacement, while a glyph-only mask cannot be validated independently from this raster pair. The Mustang image, all cards, buttons, labels, and spacing remain included. The only exclusions are the measured native status/home areas above.

Report unregistered pixel MAE (mean absolute RGB channel error on a 0–255 scale), RMSE, and changed-pixel percentage on the chrome-excluded app region. Classify demo-content differences without masking their pixels; do not generate a demo-text-masked metric. Also produce side-by-side, 50% alpha overlay, and absolute-difference images. No pass/fail threshold is assumed; metrics are descriptive and do not assert pixel-perfect compliance.

## Figma answers and downloaded references

The temporary Figma links were downloaded immediately and are not written into repository or Wiki content. Hashes and dimensions are:

| Asset | Raster | SHA-256 |
|---|---:|---|
| Mustang Light original | 1584 × 672 JPEG | `ecdf69851874a01c9fdeabf2fff760b2e81491de8918c8962ac4070fc444ba52` |
| Mustang Dark original | 1584 × 672 JPEG | `79981d63c7f16dc30431211c152faf0a4b2ae15676079a8965f01b52f6d1cfca` |
| S08 Phone Portrait Light full frame | 402 × 874 PNG | `ce7a0c6280835c7e956cb108880b7b64c704985c33bfd5aed55a515a7c29e321` |

Figma confirmed the paired light nodes share one source and the paired dark nodes share a different source. Both downloaded photos are original JPEGs without card, CTA, or text overlays. Asset presence and byte equality do not establish licensing.

## New runtime run and comparison result

The fresh UI-test run was `ProfileSettingsUITests/testFigmaVariantMatrix()` on iPhone 16 Pro Simulator, iOS 18.6 build 22G86, using Xcode 27.1 (27A9275). The test passed: 1 passed, 0 failures, 0 skipped. The matrix captured S07/S08 light/dark in portrait/landscape; the target S08 Phone Portrait Light screenshot was captured at the profile scroll origin. App theme and system appearance were Light. The preserved `runtime-conditions` attachment reports VoiceOver `false`, content size `UICTContentSizeCategoryL`, device iPhone / iOS 18.6. `simctl` independently reported system appearance `light` and content size `large`.

The XCTest window was 402 × 874 logical points. The screenshot is 1206 × 2622, EXIF orientation 1, therefore exactly 3× in portrait. No crop, rotation, translation, or registration was applied. Pillow `Image.Resampling.BOX` downsampled the runtime screenshot by exact 3 × 3 area averaging to 402 × 874. The raw runtime screenshot is preserved unchanged.

Runtime accessibility geometry reports app header y=62–132, profile content y=132–779, and bottom app navigation y=779–840. The native status area is y=0–62; the bottom native home area is y=840–874. Figma draws status y=0–48, app header y=48–118, profile y=118–787, app navigation y=787–848, and home-indicator area y=848–874. The 14 px top-safe-area and 8 px bottom-safe-area differences are retained as alignment differences, not corrected by shifting either image. As a result this is a controlled, masked app-region pixel baseline, not a full-frame pixel match.

Masks: runtime native status/home areas and their Figma counterparts only; effective union is y=0–62 and y=840–874, 38,592 of 351,348 pixels (10.984%). The runtime 61 px app navigation remains included. The bottom 8 Figma navigation pixels fall within the measured runtime home-area mask and therefore are not compared at common absolute coordinates. No demo-data pixels are masked (0%): every text/card area is retained because a bounding-box mask would suppress labels or positional differences. The Mustang image, all controls, containers, labels, and spacing are included.

| Metric on 312,756 unmasked pixels | Result |
|---|---:|
| RGB MAE (0–255) | 37.079 |
| RGB RMSE (0–255) | 75.632 |
| Pixels with any differing RGB channel | 51.283% |

These are descriptive raw-RGB values, not pass/fail scores. No threshold was agreed or inferred after measurement. Text rasterization, demo-profile content, and geometry all contribute; the global metric does not attribute every differing pixel to a defect.

Visual review classifies the dominant differences as:

- **Native chrome/insets:** the runtime top inset is 62 points vs Figma's 48 px status region; runtime bottom inset is 34 points vs Figma's 26 px home region. This accounts for a shifted app header and bottom navigation; no safe-area override was made.
- **Intentionally different demo facts:** Figma shows a person's portrait, name, email and verified state, populated trip statistics, and a named organization/role. Runtime uses an initials placeholder, unauthenticated demo wording, empty statistics and explicit unconnected/unverified organization wording. These remain unmasked and were not copied into product data.
- **Action semantics:** the Figma edit-profile label is replaced by the app's explicit “not connected” action. The button and its hit area remain in the metric.
- **Typography/layout:** Large content size is verified for runtime; the Figma export has no Dynamic Type setting. Runtime identity and vehicle content, statistic placeholders, and organization warnings occupy different vertical positions and lengths. The numeric difference alone does not establish that these are erroneous. The navigation, buttons, card, and photo were not masked.
- **Photo:** both original JPEG byte streams match the corresponding local Light/Dark app resources by SHA-256. The runtime uses `ContentScale.Crop`; the target screenshot does not isolate a proven crop defect that would justify a code change.

No product UI change was made: no measured difference was isolated as a defect rather than native inset, demo semantics, or a large-text/layout adaptation. This baseline does not claim pixel-perfect equivalence.

## Orientation audit for S07/S08 evidence

All 16 screenshot attachments from the previous published matrix were checked against their paired accessibility-tree attachment. Stored raster dimensions are raw file dimensions; EXIF orientation carries the display rotation:

| Device/layout | Stored raster | EXIF | Logical window from tree | Figma viewport |
|---|---:|---:|---:|---:|
| iPhone Portrait | 1206 × 2622 | 1 | 402 × 874 | 402 × 874 |
| iPhone Landscape | 1206 × 2622 | 8 | 874 × 402 | 874 × 402 |
| iPad Portrait | 1668 × 2420 | 1 | 834 × 1210 | 834 × 1194 |
| iPad Landscape | 1668 × 2420 | 8 | 1210 × 834 | 1120 × 768 |

EXIF 8 correctly rotates the landscape raster for display; the landscape captures are not portrait-layout screenshots. The iPad dimensions remain different from Figma and were not resized. The matrix's screenshot helper waits for the relevant layout anchor frame to remain unchanged for 0.7 seconds; the accessibility trees also report the expected landscape logical window and layout. Thus the captures were taken after the layout settled by those checks, not immediately on orientation change.

## Regression/build and run identity

- Shared multiplatform suite: `:shared:allTests` freshly rerun with `--rerun-tasks`; 52 tests on Android Host and 52 on iOS Simulator (104 target executions total), 0 failures, 0 errors, 0 skipped.
- Android Debug: `:androidApp:assembleDebug` succeeded. APK SHA-256 `e451f1d7fd0ed854066875dbfae1118840d4567a99bc393614a957382b6498ba`.
- iOS UI matrix: 1 test passed, 0 failures, 0 skipped; the result bundle reports 0 runtime warnings for this run. The previously observed `dispatch_semaphore_wait` QoS warning remains a separate unresolved issue; this clean result does not establish its cause or resolution.
- The Xcode build log contains a linker warning that an object was built for iOS Simulator 18.5 but linked for 18.2, plus AppIntents metadata extraction skipped because the framework is not a dependency. The Gradle run emitted the existing `BackHandler` deprecation warning in `Platform.ios.kt`.
- App executable installed by the UI test, SHA-256 `d039b6ecf777fd8d3d1e92a11b4c2821d927ba56783dfb1502ce36a97a7e1346`.
- Light and Dark Mustang resources in the current worktree match the downloaded Figma bytes: `ecdf69851874a01c9fdeabf2fff760b2e81491de8918c8962ac4070fc444ba52` and `79981d63c7f16dc30431211c152faf0a4b2ae15676079a8965f01b52f6d1cfca`.

Test-time source revision was HEAD `30be278edb7538f219f95400c8513d109ad931bc`. The worktree was dirty, but no application source file was modified; it contained the existing S07 report edit, this new protocol/report, and unrelated untracked paths whose contents were not inspected. The comparison script was added after the UI test and did not affect the tested build. The exact runtime executable and screenshot hashes above identify the build artifacts; HEAD alone is not used as a claim about a clean snapshot.

## Figma answers, evidence classes, and artifacts

The previous Figma question is answered for this comparison: the user supplied Figma's confirmation that Light nodes `302:310`/`302:340` share one source, Dark nodes `302:134`/`302:164` share another, and that both are original 1584 × 672 JPEGs without card/CTA/text. The temporary source downloads independently verified as those JPEG dimensions and expected hashes. The supplied full-frame export for node `179:970` was downloaded and verified at 402 × 874 PNG with SHA-256 `ce7a0c6280835c7e956cb108880b7b64c704985c33bfd5aed55a515a7c29e321`. This closes the missing-byte/export blocker, not licensing.

- **A — Independently performed:** fetched and hashed the three temporary references; checked the S08 iOS 18.6 run, accessibility state, viewport and insets; generated the baseline metrics and images; audited all 16 prior orientation records; freshly reran shared tests and Android Debug build.
- **B — User-reported:** Figma's grouping/provenance explanation for the paired photo nodes and their lack of overlays. The actual bytes and expected hashes were independently checked.
- **C — Historical:** previous cycle's geometry assertions, old build identities, and prior test totals are not reused as current-run results. Previous screenshot files were used only for the explicit orientation audit described above.
- **D — Still open:** licensing/usage rights for the photo and fonts; provenance of app-wide navigation PNGs; physical X9 signing/device check; real VoiceOver/TalkBack announcement/navigation; release readiness; root cause of the earlier QoS warning. No full-frame pixel-match claim or pass threshold is made.

The raw Figma reference, unchanged runtime screenshot, targeted `.xcresult`, all eight screenshots and accessibility trees from the fresh matrix, `metrics.json`, side-by-side, overlay, and difference image are retained as local session evidence. They have not been uploaded to this Wiki; the hashes below identify the files but are not public evidence links.

Key image hashes:

| Artifact | SHA-256 |
|---|---|
| Figma reference PNG | `ce7a0c6280835c7e956cb108880b7b64c704985c33bfd5aed55a515a7c29e321` |
| Original runtime PNG | `582fe74ea6699a1684df3a8da74f6505829cb8bccefdd6f1c37518c57ac10ed7` |
| Side-by-side | `c7ae6b96853b086c4c785c5aa429a194a5d6462115a6c5e2a41ec066d1229fa1` |
| 50% overlay | `336624fc10e5819325458be2274904b6344c78a256613954d6261ace1db76d64` |
| Absolute difference | `6253e7aa8016ea53c52e5010484198656b0df565f66a1d6b635d63bff9aa9eb7` |
| Metrics JSON | `6497bf59571e5edfd94334af8a6ce8be83e0bb92e70003a2ae789f17094cc597` |

These artifacts are local session evidence, not public links. No commit, push, or publication was performed.
