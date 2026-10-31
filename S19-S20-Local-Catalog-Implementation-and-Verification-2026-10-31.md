# S19–S20: локальна перевірка / Local verification — 2026-10-31

**Статус / Status:** локальний Android-пакет S19–S20 завершено в перевіреному обсязі:
Pixel і Samsung, Light/Dark × Portrait/Landscape; фінальні регресії проходять.
The local Android S19–S20 package is complete within the verified scope:
Pixel and Samsung, Light/Dark × Portrait/Landscape; final regressions pass.

Контекст / Context:
[закритий обсяг S18 / closed S18 scope](https://github.com/vsvictor/XRNavi/wiki/S18-Android-Regression-Verification-2026-10-31).
Цей документ не є схваленням дизайну, завершенням усіх платформ або готовністю релізу.
This document is not design approval, completion of all platforms, or release readiness.

## A — Незалежно виконано в цьому циклі / Independently executed this cycle

### Реалізація / Implementation

Каталог містить три синтетичні об’єкти: стоянку, місце відпочинку та АЗС.
Адреси взято з чинного `demoPlaces`; існування цих об’єктів за адресами не підтверджується.
Сім категорій: стоянки, відпочинок, пальне, зарядки, сервіс, вагові, кордон.
Запит і категорія фільтрують лише локальні дані, без мережі або штучного завантаження.
Порожня категорія повідомляє про відсутність прикладів у демокаталозі, не про місцевість.

The catalog contains three synthetic objects: parking, rest, and fuel. Addresses come from
the existing `demoPlaces`; the objects' existence at those addresses is not verified.
Seven categories and a local query filter the fixtures without networking or fake loading.
Empty categories describe missing demo examples, not nearby availability.

`StopPlacesBloc` керує відкриттям, фільтрацією, деталями, поверненням і явним додаванням.
Перегляд не змінює застосований план, авто, адреси або Preview. Додавання з Map відкриває
S18 з копією наявного плану; додавання з пошуку S18 використовує зафіксовану ціль.
Нова зупинка отримує окремий `stopId`; заміна зберігає ID. Видалена або змінена ціль
відхиляється з явним повідомленням, без перенаправлення на сусідню зупинку.
Застосування — лише Save; Cancel/Back відкидає чернетку. Початок і фініш read-only у S18.

`StopPlacesBloc` handles opening, filtering, details, returning, and explicit addition.
Browsing does not change the applied plan, vehicle, endpoints, or Preview. Map addition opens
S18 with the existing plan copied into a draft; editor-source addition retains its search target.
New stops receive distinct IDs; replacement retains the original ID. Deleted or changed targets
are explicitly rejected without redirecting the result. Only Save applies the draft; Cancel/Back
discards it. Origin and Destination remain read-only in S18.

S20 показує повну демоадресу, опис і позначку синтетичності. Години, місткість і тарифи
не задані; вільні місця, габарити, маса й придатність для автомобіля не перевірені.
Немає активного телефону, live-карти, GPS, об’їзду чи працюючого запуску навігації.
Після Save багатоточковий Map нейтральний: локально збережений план, непідключений
багатоточковий перегляд, без старої лінії, ETA або відстані як результату нового плану.

S20 shows the full demo address, description, and synthetic disclosure. Hours, capacity, and
prices are unspecified; availability, dimensions, weight, and vehicle suitability are unverified.
There is no active phone, live map, GPS, detour, or working navigation. Saving a multipoint plan
leaves Map neutral: a locally saved plan and disconnected multipoint preview, without presenting
the old line, ETA, or distance as the new plan's result.

### Ідентифікація / Identification

База / Base commit: `1f923b86e7f896d6a756f178841b73f4d19ec7ac`.
Робоче дерево брудне; SHA коміту не описує перевірену реалізацію.
The worktree is dirty; the commit SHA does not describe the checked implementation.
Сторонні незавершені файли не змінювалися / Unrelated unfinished files were preserved.

| Артефакт / Artifact | Фінальний SHA-256 / Final SHA-256 |
|---|---|
| Debug app APK | `e219d160ccf16b24ebbc2bf3374323d94618a49b2cdc140a22db1b99eb8b07ef` |
| Instrumentation APK | `be877e9b8ecb0cca6a1c41b9238a6932c650c5d34b06f7bb34d22f792321cedf` |

Хеші встановлених app та instrumentation незалежно звірено через `pm path` і device
`sha256sum` на обох пристроях. Матеріали підписування, облікові дані й секрети не архівуються.
Installed app and instrumentation hashes were independently matched using `pm path` and
device `sha256sum` on both devices. Signing materials, credentials, and secrets are not archived.
Остання незалежна звірка після тестів / Last independent post-test check:
`2026-10-31T19:23:54.993728+00:00`.

| Пристрій / Device | ОС / OS | PNG Portrait / Landscape | Density / Font scale |
|---|---|---|---|
| Pixel 9 Pro XL | Android 17, SDK 37 | 1344×2992 / 2992×1344 | 608 dpi override; physical 480 dpi / 1.0 |
| Samsung SM-X135F | Android 16, SDK 36 | 800×1340 / 1340×800 | 213 dpi / 1.0 |

Розміри PNG — фізичні пікселі, не Figma-фрейми або Android dp.
PNG dimensions are physical pixels, not Figma frame sizes or Android dp.

### Фінальні запуски / Final runs

Виконано / Executed:
`./gradlew --quiet :shared:testAndroidHostTest --rerun-tasks :androidApp:assembleDebug :androidApp:assembleDebugAndroidTest`.
Усі три задачі успішні / All three tasks succeeded.
Також успішна `:shared:compileKotlinIosSimulatorArm64`: перевірено переносимість shared-коду,
не iOS UI, фізичний пристрій або підписування.
`:shared:compileKotlinIosSimulatorArm64` also succeeded: this verifies shared-code portability,
not iOS UI, a physical device, or signing.

| Перевірка / Check | Pixel | Samsung |
|---|---|---|
| Shared Android host | 95/95; failures 0, errors 0, skipped 0 (спільний запуск / single shared run) | той самий запуск / same run |
| Повний / Full `RouteStopsRuntimeTest` | 2/2, 65.637 s | 2/2, 87.736 s |
| Повний / Full `ProfileSettingsRuntimeTest` | 7/7, 807.237 s | 7/7, 430.169 s |

95 включає 12 нових спільних тестів S19–S20 та суміжної геометрії; це не історичні 83.
Runtime-клас містить незнятий S18-тест і новий S19–S20-тест, який проходить чотири
тематично-орієнтаційні конфігурації на кожному пристрої. У ProfileSettings збережено сім тестів.
У завершених runtime-запусках немає вилучених або приховано пропущених тестів.

The 95 tests include 12 new catalog/integration/geometry tests, rather than reusing the historical
83 result. RouteStops retains the S18 test and adds one S19–S20 test covering four theme/orientation
combinations per device. ProfileSettings retains all seven tests. Completed runtime runs contain
no removed or hidden skipped tests.

Для фінальних повних ProfileSettings задано явну початкову fixture
`-e testOrientation portrait`. Внутрішні Portrait/Landscape-переходи збережено;
це не `portraitOnly` і не вилучення конфігурацій. Код ProfileSettings не змінювався.
The final full ProfileSettings runs use the explicit initial fixture
`-e testOrientation portrait`. Internal Portrait/Landscape transitions remain enabled;
this is not `portraitOnly` or removal of configurations. ProfileSettings code was unchanged.

### Сценарій та captures / Scenario and captures

Звичайний автоматизований touch-прохід; перед ним enabled accessibility services порожній.
Це не перевірка реального TalkBack або VoiceOver. Тести тимчасово задають ізольований
застосований список зупинок, тему й орієнтацію, зберігають попередні значення та відновлюють
їх у `finally`; не очищують усе сховище. Зовнішня rotation-fixture також має EXIT trap.
Після фінальних класів незалежно підтверджено на обох пристроях: auto-rotation 1,
user_rotation 0 — точний збіг із зафіксованими попередніми значеннями.
Enabled accessibility services: Pixel — порожній рядок, Samsung — `null`.
Налаштування читачів і системних повідомлень не змінювалися.

These are automated ordinary-touch runs with an empty enabled-accessibility-services setting,
not actual TalkBack/VoiceOver verification. Fixtures temporarily set an isolated applied stop list,
theme, and orientation, retain previous values, and restore them in `finally`; they do not clear all
storage. The outer rotation fixture also has an EXIT trap. Independent post-run checks on both
devices confirmed auto-rotation 1 and user_rotation 0, exactly matching their recorded baselines.
Enabled accessibility services were empty on Pixel and `null` on Samsung.
Reader and notification settings were not changed.

У кожній комбінації нижче виконано: підтверджені Origin «площа Ринок, 10» та Destination
«площа Ринок, 1» → Map-каталог → порожня категорія «Зарядки» → «Відпочинок» →
порожній запит → запит «відпочинку» → деталі → Back до списку й Map →
повторний перегляд → Add до S18 → перевірка обох незмінних адрес → Cancel →
S18 → додавання з каталогу → Save → нейтральний розгорнутий Map.
Застосований список протягом матриці зростає від 0 до 4; після тесту відновлюється.

Each combination follows: confirmed Origin and Destination → Map catalog → empty Charging
category → Rest → unmatched query → “відпочинку” query → details → Back to list and Map →
reopen → Add to S18 → assert both unchanged endpoints → Cancel → editor-source catalog
addition → Save → neutral expanded Map. The applied list grows from 0 to 4 during the matrix
and is restored afterward.

| Формат / Format | Тема / Theme | Каталог і деталі / Catalog and details | Add / Cancel / Save / neutral Map | Візуальне зіставлення / Visual comparison |
|---|---|---|---|---|
| Pixel phone Portrait | Light | pass | pass | S19 + S20 entry PNG |
| Pixel phone Landscape | Light | pass, scroll | pass, scroll | S19 + S20 entry PNG |
| Pixel phone Portrait | Dark | pass, foreground pixels asserted | pass | S19 + S20 entry PNG |
| Pixel phone Landscape | Dark | pass, scroll, foreground asserted | pass, scroll | S19 + S20 entry PNG |
| Samsung tablet Portrait | Light | pass | pass | S19 + S20 entry PNG |
| Samsung tablet Landscape | Light | pass | pass | S19 + S20 entry PNG |
| Samsung tablet Portrait | Dark | pass, foreground pixels asserted | pass | S19 + S20 entry PNG |
| Samsung tablet Landscape | Dark | pass, foreground asserted | pass | S19 + S20 entry PNG |

48 фінальних PNG перевірено: signature, фактичні розміри, chunk CRC, IDAT decompression,
довжина декодованих рядків і PNG filter bytes. Кожен має окремий `.txt` UI dump,
`-conditions.txt` з пристроєм, ОС, темою, орієнтацією, density, font scale, readers і timestamp,
та SHA-256 усіх трьох файлів. Фінальний архів відбирає лише ці іменовані captures:
старі `failure`-файли з device directory не зараховані до успішного фінального запуску.

All 48 final PNGs were checked for signature, actual dimensions, chunk CRC, IDAT decompression,
decoded row length, and filter bytes. Each has a separate UI dump, conditions file, and hashes
for all three files. The final archive selects only these named captures; stale device-directory
failure files are not counted as evidence from successful final runs.

Для кожного device та `light-portrait`, `light-landscape`, `dark-portrait`, `dark-landscape`:

| Capture stem | Очікування і фактичний результат / Expected and actual result |
|---|---|
| `s19-{suffix}-entry` | Каталог до scroll; синтетичний disclosure / Catalog before scrolling; synthetic disclosure |
| `s19-{suffix}-empty-category` | Немає демоприкладів категорії / No demo examples in category |
| `s19-{suffix}-empty-query` | Немає результатів локального запиту / No local query results |
| `s20-{suffix}-details-entry` | Назва, категорія, повна адреса доступна у scroll; Add досяжний / Name, category, full address available by scrolling; reachable Add |
| `s20-{suffix}-added-draft` | Нова зупинка лише у draft; застосований план незмінний / New draft-only stop; unchanged applied plan |
| `s20-{suffix}-saved-map` | Локальний multipoint план; немає navigation, старої лінії або 540 км / Local multipoint plan; no navigation, stale line, or 540 km |

Короткий Pixel Landscape не вміщує весь каталог або деталі у початковий viewport.
Це scroll-вміст, не обрізання збережених даних: точні вузли знаходяться у контейнері,
довгі рядки переносяться, основна дія деталей і footer S18 лишаються доступними.
На Map навіть після розширення viewport увесь довгий disclosure не показаний одночасно:
saved-map PNG не є доказом одночасної видимості всього абзацу.

Short Pixel Landscape does not show the entire catalog/details in the entry viewport.
The remaining content is scrollable rather than truncated data: exact nodes are reached within
their container, long text wraps, and the details action/S18 footer remain reachable.
Even with the enlarged Map viewport, its long disclosure is not simultaneously visible in full;
the saved-map PNG is not evidence that the entire paragraph fits at once.

### Встановлені нові дефекти / Newly established defects

| Симптом / Symptom | Причина / Cause | Зміна / Change | Повторна перевірка / Recheck |
|---|---|---|---|
| Dark S19/S20: чорний текст поза картками / Black text outside cards | Root did not provide `LocalContentColor` | `Surface(background, onBackground)`; theme-specific foreground pixel assertion | Both devices, both orientations |
| Category/result action not reached | Horizontal scroll chosen instead of active vertical content; merged card semantics/stale input node | Exported exact container tags; fresh editable nodes; exact text/description actions | Full new scenario on both devices |
| Pixel expanded multipoint status: ~23 dp strip | External attribution band still reserved although attribution was moved inside the short-layout sheet | Explicit inline-attribution geometry, no external reserved band; shared regression and runtime viewport ≥48 dp assertion | Both final RouteStops classes and both full ProfileSettings classes pass |
| Eight scroll steps insufficient in short layouts | Small actual viewport and multiple wrapped cards | Bounded 32-step scrolling of the identified S18/Map container, without timeout increase or assertion weakening | Both final RouteStops classes pass |
| Samsung catalog panel stopped at applied count 3 | Two panel taps could precede the observed state transition | Wait for a changed panel stateDescription after each tap | Both final RouteStops classes pass |
| Pixel retained S18 test could not reach entry in initial Landscape | Entry was hidden behind the short-layout sheet | Explicit Portrait entry fixture with restoration; exact entry assertion retained | Both final RouteStops classes pass |
| iOS shared compilation: unresolved `testTagsAsResourceId` | Android-only semantics imported into commonMain | `Modifier.exportTestTags()` expect/actual: Android semantics, iOS identity modifier | Android builds and iOS Simulator shared compilation pass |

Перемикачі панелі й її стани збережено. Звичайна геометрія з зовнішньою attribution
зберігає попередній default-контракт і його тести. Нову дію Map вміщено в чинний header,
без постійної нової вкладки. Закриті регресії S18 не діагностували повторно навмання.
Inline attribution використовується лише коли висота layout <500 dp і панель не Collapsed;
Collapsed зберігає зовнішню attribution та попередні anchors.

Panel controls and states remain intact. External-attribution geometry retains its existing default
contract and tests. Map's new action lives in the existing header, not a new permanent tab.
Previously closed S18 regression causes were not speculatively re-diagnosed.
Inline attribution applies only when layout height is below 500 dp and the panel is not Collapsed;
Collapsed retains external attribution and the previous anchors.

### Figma — отримане й порівняне / Received and compared

Файл / File: `atSi2dQTrI7763POEO2w1a`.
У цьому циклі авторизована інтеграція повернула візуальні screenshot-відповіді всіх 16
конкретних фреймів. Метадані окремо не отримувалися; завантажуваних export PNG,
їхніх хешів і дати файлового експорту немає. Це не відсутність візуального джерела.

The authorized integration returned visual screenshot responses for all 16 concrete frames in
this cycle. Separate metadata, downloadable export PNGs, export hashes, and file-export dates
were not obtained. This is not an absence of visual source material.

| Screen/theme | Phone P | Phone L | Tablet P | Tablet L |
|---|---|---|---|---|
| S19 Dark | `8:4379` | `111:383` | `95:75801` | `81:61243` |
| S19 Light | `179:1965` | `179:4718` | `179:7470` | `179:10986` |
| S20 Dark | `8:4473` | `111:422` | `95:75896` | `81:61335` |
| S20 Light | `179:2074` | `179:4757` | `179:7565` | `179:11080` |

Порівняно 16 runtime entry/details PNG: вісім телефонних Pixel та вісім планшетних Samsung.
Фінальні S19/S20 зображення переглянуто; остання Map-геометрія не змінює їхній вигляд.
Зіставлення структурне й візуальне, не повна піксельна відповідність або дизайн-схвалення.
Палітра, Orbit-wordmark і компоненти беруться з чинного XRNavi UI.

Sixteen runtime entry/details PNGs were visually compared: eight Pixel phone images and eight
Samsung tablet images. Final catalog/detail images were reviewed; the last Map geometry change
does not change their appearance. Comparison is structural/visual, not pixel equivalence or
design approval. Palette, Orbit wordmark, and components come from the existing XRNavi UI.

Навмисні відмінності: немає історичної route map, MAN-контексту, телефону, 24/7,
місткості, тарифів, timestamp, GPS-відстані, перевіреного об’їзду або vehicle suitability.
Планшетний локальний пакет має один scroll-стовпець замість історичних двоколонкових
map/details-композицій. Корпоративні приклади не імпортовані задля зовнішньої схожості.

Intentional differences: no historical route map, MAN context, phone, 24/7, capacity, pricing,
timestamp, GPS distance, verified detour, or vehicle suitability. Tablet layouts use a single
scrolling column instead of historical two-column map/details compositions. Corporate content
was not imported merely to reproduce the historical appearance.

## B — Повідомлено користувачем / User-reported

Користувач повідомив про підключення Pixel. Нового ручного S19–S20 проходу,
дизайн-схвалення або результату реального читача екрана не повідомлено.
The user reported connecting Pixel. No new manual S19–S20 run, design approval, or actual
screen-reader result was reported.

## Запитання до Figma / Questions for Figma

Візуальні відповіді всіх 16 S19/S20-фреймів отримано й використано для зіставлення.
Нижче запитується відсутня архівна ідентифікація, не повторне підтвердження наявності зображень.
Visual responses for all 16 S19/S20 frames were received and used for comparison.
The requests below concern missing archival identification, not whether visual sources exist.

1. Надайте окремі актуальні метадані перелічених фреймів файлу
   `atSi2dQTrI7763POEO2w1a`: ID, назву, розміри, тему, формат і доступний ідентифікатор
   версії дизайну. / Provide current separate metadata for the listed frames: ID, name,
   dimensions, theme, format, and an available design-version identifier.
2. Надайте завантажувані PNG-експорти всіх 16 фреймів із відповідністю «файл → node ID»,
   масштабом експорту, фактичними розмірами та датою/часом файлового експорту з часовим поясом.
   / Provide downloadable PNG exports for all 16 frames, mapping each file to its node ID,
   with export scale, actual dimensions, and file-export date/time including the time zone.
3. Надайте SHA-256 фактичних файлів або самі файли для незалежного обчислення хешів.
   Поточних хешів чи дат експорту немає; вони не вигадуються. /
   Provide SHA-256 hashes of the actual files, or the files for independent hashing.
   Export hashes and dates are currently unavailable and are not fabricated.

## C — Історія та проміжні кандидати / History and intermediate candidates

S18: історичні 83/83, RouteStops 1/1 та ProfileSettings 7/7 на обох пристроях —
контекст попереднього wiki-звіту, не поточний результат S19–S20.

Historical S18 results (83/83 shared, 1/1 RouteStops, 7/7 ProfileSettings on each device)
belong to the preceding wiki report and are not counted as current S19–S20 evidence.

Проміжний S19–S20 candidate `c8838acd…` / instrumentation `75cd2339…` мав 94 shared,
2/2 RouteStops і 7/7 ProfileSettings на обох пристроях, але ще мав Dark foreground дефект.
Наступні кандидати `f323448e…` та `61489524…` не підмінюють фінальні APK.
На `61489524…` ProfileSettings: Pixel 7/7, 805.934 s; Samsung 7/7, 436.401 s.
Ці результати передують остаточному inline-attribution geometry виправленню.

The intermediate `c8838acd…` app / `75cd2339…` instrumentation candidate passed 94 shared,
2/2 RouteStops, and 7/7 ProfileSettings on both devices but still had the Dark foreground defect.
Later `f323448e…` and `61489524…` candidates do not substitute for the final APKs.
On `61489524…`, ProfileSettings passed Pixel 7/7 in 805.934 s and Samsung 7/7 in
436.401 s; those results precede the final inline-attribution geometry correction.

На проміжному `1a9a6812…` / `dab0063d…` Pixel ProfileSettings мав 6/7:
`themesRotationDialogsAndLocalPersistence`, assertion повернення до Map, рядок 615.
Повернутий PNG показав heads-up повідомлення поверх координат Back; dump лишався Settings.
Це зафіксований вплив оточення, не доведений дефект каталогу. Приватний вміст повідомлення
вилучено з локального набору; збережено лише redacted PNG, app-only dump та умови.

On intermediate `1a9a6812…` / `dab0063d…`, Pixel ProfileSettings returned 6/7:
`themesRotationDialogsAndLocalPersistence`, return-to-Map assertion at line 615.
The returned PNG showed a heads-up notification over the Back coordinates; the dump remained
on Settings. This is observed environmental interference, not an established catalog defect.
Private notification content was excluded from the local evidence set; only a redacted PNG,
app-only dump, and conditions were retained.

Проміжний portable candidate `1a6b32ee…` / `dab0063d…`:
RouteStops Pixel 1/2 (початкова Landscape й прихована S18 entry), Samsung 1/2
(неусталений перехід панелі нового сценарію). Ці дві тестові причини виправлено вище.
Ізольований Pixel `themesRotationDialogsAndLocalPersistence` пройшов 1/1, 223.173 s;
Samsung повний ProfileSettings — 7/7, 434.538 s.

Intermediate portable candidate `1a6b32ee…` / `dab0063d…`:
RouteStops returned Pixel 1/2 (initial Landscape and hidden S18 entry), Samsung 1/2
(an unsettled panel transition in the new scenario). Both test causes were fixed as listed above.
Isolated Pixel `themesRotationDialogsAndLocalPersistence` passed 1/1 in 223.173 s;
Samsung full ProfileSettings passed 7/7 in 434.538 s.

Той самий проміжний Pixel full ProfileSettings із невизначеною початковою орієнтацією
мав 4/7, 861.807 s. Невдалі методи й місця assertions:
`explicitCargoSelectionUpdatesTheMapProfileWithoutStartingNavigation` — 158;
`savedPlacesSearchProfileAndLocalRestoreAcrossThemesAndOrientations` — 762;
`vehicleConfigurationsRequireApplyAndPreserveMapStateUntilParametersChange` — 224.
Початкова Landscape, прихований вміст і ще відкритий rename-dialog є спостереженнями,
але точні причини всіх трьох падінь не встановлено достатніми точковими доказами.
Не приписуємо їх S19/S20 або одній спільній продуктовій причині.
Фінальний повний повтор із явною початковою Portrait fixture пройшов усі сім тестів;
це не ретроспективне доведення причин проміжних невдач.

The same intermediate Pixel full ProfileSettings run with an unspecified initial orientation
returned 4/7 in 861.807 s. Failed methods and assertion lines:
`explicitCargoSelectionUpdatesTheMapProfileWithoutStartingNavigation` — 158;
`savedPlacesSearchProfileAndLocalRestoreAcrossThemesAndOrientations` — 762;
`vehicleConfigurationsRequireApplyAndPreserveMapStateUntilParametersChange` — 224.
Initial Landscape, hidden content, and a still-open rename dialog are observations, but sufficient
point-of-failure evidence did not establish every exact cause. These are not attributed to S19/S20
or a single product cause. The final full rerun with an explicit initial Portrait fixture passed all
seven tests; that does not retrospectively prove the causes of the intermediate failures.

## D — Поза перевіреним обсягом / Outside verified scope

### Подальше виправлення S37 / Subsequent S37 test correction

Після основної матриці відновлено точний історичний `reveal-failed` PNG і app-only dump
Pixel із `2026-10-31T18:56:43.466+00:00`, Light/Landscape, 2992×1344.
Клавіатура перекривала координати кнопки Save (центр 1852,686); фізичний tap дописав «ш»,
залишивши «Дімш» у відкритому діалозі. Підрядкове `find("Дім")` хибно прийняло це за
збережений ярлик. Це встановлена тестова причина історичного S37-падіння.

After the main matrix, the exact historical Pixel `reveal-failed` PNG and app-only dump
were recovered: `2026-10-31T18:56:43.466+00:00`, Light/Landscape, 2992×1344.
The IME covered Save's coordinates (center 1852,686); the physical tap appended “ш”,
leaving “Дімш” in the open dialog. Substring `find("Дім")` falsely accepted that as a saved
label. This establishes the test cause of the historical S37 failure.

Тест тепер використовує чинний exact-action helper і `ACTION_CLICK`, чекає закриття
редактора, прокручує до точного «Дім» та перевіряє його у списку. Нові повтори також
відтворили недосяжні без scroll дії Origin/Destination/Delete у Landscape; додано явне
наведення до цих точних дій перед assertions, без зміни продуктової логіки.

The test now uses the existing exact-action helper and `ACTION_CLICK`, waits for the editor
to close, scrolls to exact “Дім”, and verifies it in the list. New reruns also reproduced
off-viewport Origin/Destination/Delete actions in Landscape; explicit scrolling to those exact
actions was added before assertions without changing product logic.

Повний ізольований S37 на Pixel із початковою Landscape, без `testOrientation=portrait`:
1/1, 120.792 s. App APK незмінний; новий instrumentation SHA-256:
`0021ac9be425331a194be7fd91c39c5bf846e20ecd072e33c5ab38e015ac69ab`.
Результат: локальний `pixel/s37-save-fix-complete-result.txt`.
Цей новий test APK не підмінює ідентифікований вище основний архів 7/7:
повний клас і Samsung після цієї тестової зміни ще не повторено.
Точні історичні причини падінь cargo/S16 залишаються невстановленими.

The complete isolated Pixel S37 scenario with initial Landscape and no `testOrientation=portrait`
passed 1/1 in 120.792 s. The app APK is unchanged; the new instrumentation SHA-256 is
`0021ac9be425331a194be7fd91c39c5bf846e20ecd072e33c5ab38e015ac69ab`.
Result: local `pixel/s37-save-fix-complete-result.txt`. This new test APK does not replace
the identified main 7/7 archive above: the full class and Samsung have not been rerun after
this test change. Exact historical cargo/S16 failure causes remain unestablished.

iOS/X9, реальні VoiceOver/TalkBack, максимальний Dynamic Type, QoS, ліцензування,
P0–P4 та release readiness залишаються у попередньому статусі. Інші Android-пристрої,
текстові масштаби й ручний IME-прохід цього пакета не підтверджені.
Закритий ручний Samsung Done-прохід не повторювався.
Signing, Splash, авторизація й зовнішні інтеграції не змінювалися.

iOS/X9, actual VoiceOver/TalkBack, maximum Dynamic Type, QoS, licensing, P0–P4,
and release readiness retain their previous status. Other Android devices, font scales,
and a manual IME run for this package are not confirmed. The closed manual Samsung Done
run was not repeated. Signing, Splash, authentication, and external integrations were unchanged.

## Локальний архів / Local archive

Архів / Archive:
`s19-s20-local/final-evidence/` у локальному сховищі перевірки /
in the local verification storage; not a downloadable public archive.

`manifest.json`, `SHA256SUMS`, `capture-validation.json`, `installed-identities.json`,
`post-run-device-state.json`,
ідентифіковані APK, snapshots змінених джерел, shared XML та завершені runtime logs.
Final identified APKs, selected source snapshots, shared XML, and completed runtime logs
are stored alongside the manifests.

У фінальному перевіреному Android-обсязі невирішених відтворених дефектів немає.
Невстановлені точні причини проміжних падінь залишаються обмеженням історичної діагностики,
а не оголошуються виправленими продуктовими дефектами.
There are no unresolved reproduced defects in the final verified Android scope.
Unestablished exact causes of intermediate failures remain a historical diagnostic limitation,
not product defects claimed to have been fixed.

Це локальне сховище, не публічне посилання. Користувач окремо дозволив публікацію цього
звіту на wiki; публікація сторінки не означає публікацію PNG, dumps, APK або локального архіву.
Основне робоче дерево не комітиться й не відправляється цим дозволом.
This is local storage, not a public evidence URL. The user separately authorized publishing
this report to the wiki; publishing the page does not publish PNGs, dumps, APKs, or the local
archive. This permission does not commit or push the main worktree.
