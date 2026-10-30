# S18 — локальний редактор проміжних зупинок: реалізація та перевірка — 2026-10-30

## Підсумок

У Map додано локальний редактор проміжних зупинок. Він працює з підтвердженими демоадресами та місцями з локального «Обраного», зберігає зміни як чернетку до явного Save і не змінює Origin/Destination. Для плану з проміжними зупинками застосунок чесно показує, що багатоточковий Preview не підключено; старий двоточковий маршрут, ETA, відстань і запуск навігації не подаються як результат такого плану.

Спільні тести й Android-збірки пройшли. S18 UI-прохід перевірено на фізичному планшеті Samsung SM-X135F / Android 16 (1/1) і фізичному телефоні Pixel 9 Pro XL / Android 17 (1/1); повний `ProfileSettingsRuntimeTest` на планшеті — 7/7. На телефоні окремо перевірено Light/Dark, Portrait/Landscape та фактичний колір фону у збережених кадрах. Figma-зображення не отримані, тому візуальне зіставлення з макетами не виконане.

Цей звіт продовжує [S37 — довгі ярлики, редагування та клавіатура](S37-Long-Labels-Editing-Keyboard-2026-10-30) і використовує дизайн-орієнтири, наведені в запиті S18 для Figma-файлу `atSi2dQTrI7763POEO2w1a`.

## A — незалежно виконано в цьому циклі

### Реалізація

- Додано маршрутний список проміжних зупинок із незалежними стабільними `stopId`, чернеткою та явними діями «Зберегти зупинки» / «Скасувати».
- Редактор показує підтверджені початок і призначення лише для перегляду; якщо адреси немає, показує «Не обрано» без підстановки GPS.
- Додано порожній стан, додавання, заміну адреси, видалення та явну зміну порядку «Вище» / «Нижче». Пошук закріплений за `stopId`, тому перестановка не змінює адресата результату; видалена ціль не може перенаправити результат на іншу зупинку чи Destination.
- Адреси копіюються у план як підтверджені значення й не залежать від подальшого перейменування чи видалення запису «Обраного». Довільний текст не стає геокодованою адресою.
- Save застосовує список; Cancel/Back відкидають чернетку. Спільні перевірки покривають стабільність ID, скасування, адресну ціль пошуку, незалежність глобальних адрес, інвалідацію Preview та локальне збереження.
- Для списку з проміжними зупинками блокується старий двоточковий Preview: не показуються його лінія, ETA чи відстань і не запускається навігація. Після очищення списку двоточковий Preview доступний лише через явну дію, не автоматично.
- Додано локальне сховище Android `SharedPreferences` та iOS `NSUserDefaults`. У межах цього циклу iOS-реалізація не збиралася й не запускалася.

### Перевірки та умови

| Перевірка | Результат |
|---|---|
| `:shared:testAndroidHostTest --rerun-tasks` | Успішно: 83 тести, 0 невдалих |
| `:androidApp:assembleDebug` | Успішно |
| `:androidApp:assembleDebugAndroidTest` | Успішно |
| Цільовий `RouteStopsRuntimeTest.routeStopsDraftSearchSaveCancelThemeAndRotationStayConsistent` | Успішно: 1/1 |
| Повний `ProfileSettingsRuntimeTest` | Успішно: 7/7, 0 невдалих і 0 пропущених |

- Пристрій: фізичний планшет Samsung SM-X135F, Android 16 / API 36. Це не телефон.
- Цільовий S18-прохід охопив Light і Dark, Portrait і Landscape; застосунок починав тест у Portrait, тест виконав поворот у Landscape та повернувся до Portrait. Масштаб шрифту зафіксовано як 1.0.
- UI-тест перевіряє, що звичайні touch-перевірки запускаються окремо від читачів екрана; реального VoiceOver/TalkBack-проходу це не замінює.
- Тимчасові налаштування повороту відновлено: `accelerometer_rotation=1`, `user_rotation=0`.
- Під час налагодження інструментованого тесту були виправлені його пошук часткових збігів адрес і прив’язка натискання дії до видимої картки. Успішний результат вище отримано після цих виправлень; помилкові попередні падіння тесту не трактувалися як дефекти продукту.

### Ідентифікація збірки та артефактів

- Application ID: `com.mobilespace.xrnavi`; `versionName=1.0`, `versionCode=1`.
- Джерельний HEAD під час фіксації результатів: `2b3b201`. У робочому дереві залишалися сторонні untracked-файли, не змінені цим циклом; тому SHA коміту не є самодостатнім ідентифікатором повного стану джерел.
- Debug APK SHA-256: `7e81e6b9dfff0727f38d1343a81bd67fe2cbbda898ed5027e88e6703436c4be9`.
- AndroidTest APK SHA-256: `99816e2a0589a530632029eafa33f86a38433e97d35ae0395fc75f957457d316`.
- XML-результат цільового тесту ідентифікує пристрій як `SM-X135F - 16`; повний клас має результат 7/7.
- Під час планшетного UI-сценарію виконувалися знімки екрана, але після того прогону їх не вдалося отримати з пристрою як файли. Формат і байти планшетних зображень не перевірені, SHA-256 captures для них не обчислювалися. До цієї wiki-сторінки медіа не додано; локальні чи тимчасові шляхи не є публічними доказами. Телефонні артефакти наведено окремо нижче.

### Додатковий фізичний телефонний прохід — Pixel 9 Pro XL

- Успішний цільовий запуск: `RouteStopsRuntimeTest.routeStopsDraftSearchSaveCancelThemeAndRotationStayConsistent`, 1/1, без пропусків; XML результату — `2026-10-30T09:32:23Z`.
- Пристрій: фізичний Pixel 9 Pro XL, Android 17 / API 37; фізичний дисплей 1344×2992 px, налаштована щільність 608 dpi. Початковий системний режим — Light; font scale 1.0; `ENABLED_ACCESSIBILITY_SERVICES` порожній, `accessibility_enabled=0`. Тест стартував у Portrait, перевірив Light і Dark, повернувся через Landscape до Portrait. Автоповорот до та після тесту був вимкнений (`accelerometer_rotation=0`, `user_rotation=0`); тимчасовий `user_rotation` відновлено до 0.
- UI-прохід охопив створення двох демозупинок, перестановку, заміну адреси, видалення, Save, блокування двоточкового Preview для багатоточкового плану, Cancel доданої чернеткової зупинки та збереження застосованого плану.
- На першій фізичній перевірці знімок Dark/Landscape показав заголовок редактора з низьким контрастом. Заголовку задано явний `MaterialTheme.colorScheme.onBackground`; у фінальному Dark/Landscape кадрі заголовок контрастний. У тесті також додано перевірку фактично відрендереного кольору фону, а не лише збереженого значення налаштування.
- Для phone viewport уточнено інструментовані жести: CTA деморежиму тепер прокручується до видимої області, а дія зупинки шукається з відстанню, масштабованою за щільністю дисплея. Це коригування тестового наведення, а не зміна поведінки редактора зупинок.
- Після спільних тестів і Android-збірок: `:shared:testAndroidHostTest --rerun-tasks` — 83/83; `:androidApp:assembleDebug` і `:androidApp:assembleDebugAndroidTest` — успішно. Після змін тестового проходу фінальний фізичний UI-прогін — 1/1.
- Фінальний Debug APK SHA-256: `8eb8a20b845a9006e9078e0ef201b079caaac0903c2cd1d594d92229e41d3412`. AndroidTest APK SHA-256: `747ec041588f59ad372ac6fc5ec92fb17ab7934cbbad4392dc803d4a2bb75770`. Це локальна збірка над HEAD `2b3b201` із незакоміченими змінами цього циклу; ці хеші не описують незмінений коміт.
- З фінального запуску збережено 9 справжніх PNG і окремі текстові UI-дерева. Усі PNG перевірені за форматом та SHA-256; Portrait — 1344×2992 px, Landscape — 2992×1344 px. Файли залишилися лише у локальних session artifacts; вони не завантажені й не мають публічних URL.
- Після підтвердження користувача той самий Debug APK встановлено на Pixel і запущено: `versionName=1.0`, `versionCode=1`, пакет `com.mobilespace.xrnavi` присутній. Попередні локальні дані не перевірялися й не вважаються відновленими.

| Файл | Тема / стан | SHA-256 |
|---|---|---|
| `s18-light-empty.png` | Light / Portrait, порожній список | `b9440c2f2e3bc2eb124b0351e5bbe9a76e92d1442622a8440007dd0ca234d67e` |
| `s18-light-first-stop.png` | Light / Portrait, перша зупинка | `ab20a1212b1523bb4a0fa5c546733a62b147c49e14b55528bad2c527f16bdcbf` |
| `s18-two-stops-before-reorder.png` | Light / Portrait, дві зупинки до перестановки | `54c405d8fc1ad12bd248cae1128959c6165b9813e53d3e39e9de50eefd752ffe` |
| `s18-light-reordered.png` | Light / Portrait, після перестановки | `adfcd55cc6dbe9bab9a3b35605e1c173a3810c1eb4d8be4459ee503b698d3917` |
| `s18-dark-draft.png` | Dark / Portrait, чернетка | `bf7c43def0bc9d1452e98bc4ea51c7a20b55a175412bb749f411e39810d4a837` |
| `s18-dark-landscape.png` | Dark / Landscape | `d7937ba94d23b221e47fa635d18c4d9ca3aa138407c3d4c5aa5ef2ed04581752` |
| `s18-light-landscape.png` | Light / Landscape | `17bca5e22c048ec67a8c6f669d44e813625dfdff5688e5d60b6ba445aa6e5202` |
| `s18-saved-multipoint-blocked.png` | Light / Portrait, збережений багатоточковий план | `9dfb4804c953644200c5891ee34d8196c4a0e69e80fc09fc182f44d36fca541c` |
| `s18-cancel-keeps-applied-plan.png` | Light / Portrait, після Cancel | `fae0a5fe580b0d634835a722ddb49a1ac6d10120592af460e4457af6b6ac45d8` |

Після завершення Gradle instrumented test перевірка `pm path com.mobilespace.xrnavi` на Pixel не повернула встановленого пакета. Пізніше, за згодою користувача, фінальну Debug-збірку встановлено й запущено. Стан попередніх локальних даних лишається невідомим і не вважається відновленим.

## B — повідомлено користувачем

У цьому S18-циклі нових ручних дій користувача не заявлено. Попередній фізичний Samsung Keyboard Done, підтверджений користувачем у S37, залишається категорією B і не повторювався та не перекласифіковувався.

## C — історичні результати

Історичні S37 результати та попередні огляди не зараховуються як нові докази S18. Усі результати тестів, наведені в категорії A, отримані в цьому циклі.

## D — не перевірено, запитання та межі

### Потрібна відповідь дизайн-сторони

У запиті були наведені вісім S18-вузлів Figma:

| Тема | Формат | Figma node ID |
|---|---|---:|
| Dark | Phone Portrait | `8:4320` |
| Dark | Phone Landscape | `111:991` |
| Dark | Tablet Portrait | `95:77090` |
| Dark | Tablet Landscape | `81:62490` |
| Light | Phone Portrait | `179:1900` |
| Light | Phone Landscape | `179:4683` |
| Light | Tablet Portrait | `179:7385` |
| Light | Tablet Landscape | `179:10900` |

Зображення жодного з цих фреймів у цьому циклі не отримано. Потрібні саме експорти зображень, а не лише структурні метадані. Просимо дизайн-сторону відповісти на такі питання або надати відповідь у Figma:

1. Чи є наведені вісім вузлів актуальними авторитетними орієнтирами S18? Якщо так, надайте PNG/JPEG-експорт кожного фрейму з відповідністю `node ID → файл`, фактичними розмірами в px і датою експорту.
2. Які зображені стани призначені для порожнього списку та списку з кількома зупинками? Чи відповідає один фрейм лише одному стану даних?
3. Яка очікувана ієрархія назви зупинки, повної адреси та адресних дій? Які правила перенесення/скорочення довгих значень очікуються?
4. Для короткого Landscape: чи Save/Cancel мають лишатися закріпленими, чи можуть бути доступні прокручуванням? Які обмеження потрібні для карток і кнопок у компактній висоті?
5. Який нейтральний стан має показуватися для збереженого багатоточкового плану, якщо маршрутизатор не підключений? Підтвердіть, що дизайн не повинен показувати застарілу двоточкову лінію, ETA, відстань або навігаційну дію.
6. Підтвердіть, що для цього локального демопакета не слід переносити корпоративні дані/погодження, GPS-позицію чи твердження про реальну маршрутизацію.

Запитання включені до опублікованого звіту, щоб дизайн-сторона могла відповісти. Доступні в цій сесії Figma-операції не надають дії для створення коментаря чи повідомлення, тому **коментар у Figma не надсилався**. Немає підстав стверджувати, що питання вже отримали відповідь.

### Інші неперевірені пункти

- Візуальне зіставлення з Figma, дизайн-схвалення та pixel parity — не виконувалися.
- Функціональний телефонний прохід Pixel наведено вище; зіставлення телефонних кадрів із Figma, інші моделі телефонів та максимальний Dynamic Type не перевірялися.
- iOS-збірка та iOS runtime — не перевірялися.
- Реальні VoiceOver/TalkBack оголошення й навігація фокусом — не перевірялися.
- PNG доступні лише як локальні артефакти, не як публічні посилання. Фінальну Debug-збірку після тесту встановлено й запущено за згодою користувача; попередні локальні дані не перевірялися й не відновлювалися.
- P0–P4, QoS, ліцензування та release readiness залишаються у попередньому статусі.

## Незмінені межі

S18 додає локальне керування планом зупинок, але не маршрутизатор, GPS, геокодування, серверні рейси чи корпоративне адміністрування. Не додавався новий основний розділ навігації. Цей звіт не заявляє про готовність етапу або релізу.

---

# S18 — Local Route Stops Editor: implementation and verification — 2026-10-30

## Summary

A local intermediate-stops editor is now available from Map. It uses confirmed demo addresses and locally saved places, keeps edits as a draft until explicit Save, and does not modify Origin or Destination. For plans containing intermediate stops, the app clearly states that multi-stop Preview is not connected; it does not present the old two-point route, ETA, distance, or navigation launch as the result of that plan.

Shared tests and Android builds passed. The S18 UI flow passed on a physical Samsung SM-X135F tablet / Android 16 (1/1) and a physical Pixel 9 Pro XL phone / Android 17 (1/1); the full `ProfileSettingsRuntimeTest` passed 7/7 on the tablet. Light/Dark, Portrait/Landscape, and the rendered background color were separately checked on the phone. Figma images were not obtained, so no comparison with design frames was performed.

This report follows [S37 — long labels, editing, and keyboard](S37-Long-Labels-Editing-Keyboard-2026-10-30) and uses the S18 Figma design references supplied in the task for file `atSi2dQTrI7763POEO2w1a`.

## A — independently completed in this cycle

### Implementation

- Added a local route-stop list with stable `stopId` values independent of list position, a draft, and explicit Save/Cancel actions.
- The editor shows confirmed origin and destination as read-only. Missing addresses are shown as “Не обрано” (“Not selected”); no GPS value is substituted.
- Added the empty state, add, replace-address, delete, and explicit “Вище” / “Нижче” reorder actions. Address search is bound to a `stopId`, so reordering does not change the result target; a deleted target cannot redirect a result to another stop or Destination.
- Confirmed address values are copied into the route plan and do not depend on later saved-place rename or deletion. Arbitrary query text is not treated as a geocoded address.
- Save applies the list; Cancel/Back discard the draft. Shared tests cover stable IDs, cancellation, search target identity, independence of global addresses, Preview invalidation, and local persistence.
- The old two-point Preview is blocked while intermediate stops exist: its line, ETA, and distance are not shown, and navigation is not launched. After clearing stops, a two-point Preview is available only through an explicit action, never automatically.
- Added local persistence using Android `SharedPreferences` and iOS `NSUserDefaults`. The iOS implementation was not built or run in this cycle.

### Checks and conditions

| Check | Result |
|---|---|
| `:shared:testAndroidHostTest --rerun-tasks` | Passed: 83 tests, 0 failures |
| `:androidApp:assembleDebug` | Passed |
| `:androidApp:assembleDebugAndroidTest` | Passed |
| Focused `RouteStopsRuntimeTest.routeStopsDraftSearchSaveCancelThemeAndRotationStayConsistent` | Passed: 1/1 |
| Full `ProfileSettingsRuntimeTest` | Passed: 7/7, 0 failures and 0 skipped |

- Device: physical Samsung SM-X135F tablet, Android 16 / API 36. It is not a phone.
- The focused S18 run covered Light and Dark, Portrait and Landscape; the test began in Portrait, rotated to Landscape, and returned to Portrait. Font scale was 1.0.
- The UI test keeps ordinary touch checks separate from screen-reader services; this is not a real VoiceOver/TalkBack pass.
- Temporary rotation settings were restored: `accelerometer_rotation=1`, `user_rotation=0`.
- While debugging the instrumentation test, its partial address matching and action-to-visible-card targeting were corrected. The successful result above is after those test fixes; the earlier false test failures were not treated as product defects.

### Build and artifact identity

- Application ID: `com.mobilespace.xrnavi`; `versionName=1.0`, `versionCode=1`.
- Source HEAD when results were recorded: `2b3b201`. The working tree still contained unrelated untracked files that were not changed during this cycle; therefore the commit SHA alone does not identify the complete source state.
- Debug APK SHA-256: `7e81e6b9dfff0727f38d1343a81bd67fe2cbbda898ed5027e88e6703436c4be9`.
- AndroidTest APK SHA-256: `99816e2a0589a530632029eafa33f86a38433e97d35ae0395fc75f957457d316`.
- The focused test XML identifies the device as `SM-X135F - 16`; the full class result is 7/7.
- The tablet UI run took screenshots, but they could not be retrieved from the device as files after that run. Tablet image bytes and format were not verified, and screenshot SHA-256 values were not calculated for them. No media is attached to this wiki page; local or temporary paths are not public evidence. Phone artifacts are listed separately below.

### Additional physical phone run — Pixel 9 Pro XL

- Successful focused run: `RouteStopsRuntimeTest.routeStopsDraftSearchSaveCancelThemeAndRotationStayConsistent`, 1/1, no skips; result XML timestamp `2026-10-30T09:32:23Z`.
- Device: physical Pixel 9 Pro XL, Android 17 / API 37; physical display 1344×2992 px, configured density 608 dpi. Initial system mode was Light; font scale 1.0; `ENABLED_ACCESSIBILITY_SERVICES` was empty and `accessibility_enabled=0`. The test started in Portrait, checked Light and Dark, rotated through Landscape, and returned to Portrait. Auto-rotate was disabled before and after the test (`accelerometer_rotation=0`, `user_rotation=0`); temporary `user_rotation` was restored to 0.
- The UI flow covered adding two demo stops, reordering, replacing an address, deleting a stop, Save, blocking two-point Preview for a multi-stop plan, cancelling a draft stop, and retaining the applied plan.
- The first physical capture revealed low contrast for the editor header in Dark/Landscape. The header now explicitly uses `MaterialTheme.colorScheme.onBackground`; the final Dark/Landscape capture shows a contrasting title. The test also checks the actually rendered background color, not only the stored theme preference.
- Instrumented interactions were adapted to the phone viewport: the demo-mode CTA is scrolled into view, and stop actions are matched using a density-scaled distance. These are test-targeting corrections, not changes to route-stop behavior.
- After shared tests and Android builds: `:shared:testAndroidHostTest --rerun-tasks` passed 83/83; `:androidApp:assembleDebug` and `:androidApp:assembleDebugAndroidTest` passed. The final physical UI run after the test changes passed 1/1.
- Final Debug APK SHA-256: `8eb8a20b845a9006e9078e0ef201b079caaac0903c2cd1d594d92229e41d3412`. AndroidTest APK SHA-256: `747ec041588f59ad372ac6fc5ec92fb17ab7934cbbad4392dc803d4a2bb75770`. These are local builds on top of HEAD `2b3b201` with uncommitted changes from this cycle; the hashes do not identify the unchanged commit alone.
- Nine actual PNGs and separate text UI trees were preserved from the final run. All PNG formats and SHA-256 values were verified; Portrait images are 1344×2992 px and Landscape images are 2992×1344 px. Files remain only in local session artifacts; they were not uploaded and have no public URLs.
- After user approval, the same Debug APK was installed on the Pixel and launched: `versionName=1.0`, `versionCode=1`, package `com.mobilespace.xrnavi` present. Prior local data was not checked and is not considered restored.

| File | Theme / state | SHA-256 |
|---|---|---|
| `s18-light-empty.png` | Light / Portrait, empty list | `b9440c2f2e3bc2eb124b0351e5bbe9a76e92d1442622a8440007dd0ca234d67e` |
| `s18-light-first-stop.png` | Light / Portrait, first stop | `ab20a1212b1523bb4a0fa5c546733a62b147c49e14b55528bad2c527f16bdcbf` |
| `s18-two-stops-before-reorder.png` | Light / Portrait, two stops before reorder | `54c405d8fc1ad12bd248cae1128959c6165b9813e53d3e39e9de50eefd752ffe` |
| `s18-light-reordered.png` | Light / Portrait, after reorder | `adfcd55cc6dbe9bab9a3b35605e1c173a3810c1eb4d8be4459ee503b698d3917` |
| `s18-dark-draft.png` | Dark / Portrait, draft | `bf7c43def0bc9d1452e98bc4ea51c7a20b55a175412bb749f411e39810d4a837` |
| `s18-dark-landscape.png` | Dark / Landscape | `d7937ba94d23b221e47fa635d18c4d9ca3aa138407c3d4c5aa5ef2ed04581752` |
| `s18-light-landscape.png` | Light / Landscape | `17bca5e22c048ec67a8c6f669d44e813625dfdff5688e5d60b6ba445aa6e5202` |
| `s18-saved-multipoint-blocked.png` | Light / Portrait, saved multi-stop plan | `9dfb4804c953644200c5891ee34d8196c4a0e69e80fc09fc182f44d36fca541c` |
| `s18-cancel-keeps-applied-plan.png` | Light / Portrait, after Cancel | `fae0a5fe580b0d634835a722ddb49a1ac6d10120592af460e4457af6b6ac45d8` |

After the Gradle instrumented test completed, `pm path com.mobilespace.xrnavi` on the Pixel returned no installed package. Later, with the user's approval, the final Debug build was installed and launched. The state of prior local data remains unknown and is not considered restored.

## B — user-reported

No new manual user actions are claimed for this S18 cycle. The earlier physical Samsung Keyboard Done result confirmed by the user for S37 remains category B; it was neither repeated nor reclassified.

## C — historical results

Historical S37 results and prior reviews are context only and are not counted as new S18 evidence. All test results listed in category A were run in this cycle.

## D — not verified, questions, and limits

### Information requested from the design side

The task supplied these eight S18 Figma node IDs:

| Theme | Format | Figma node ID |
|---|---|---:|
| Dark | Phone Portrait | `8:4320` |
| Dark | Phone Landscape | `111:991` |
| Dark | Tablet Portrait | `95:77090` |
| Dark | Tablet Landscape | `81:62490` |
| Light | Phone Portrait | `179:1900` |
| Light | Phone Landscape | `179:4683` |
| Light | Tablet Portrait | `179:7385` |
| Light | Tablet Landscape | `179:10900` |

No image for any of these frames was obtained in this cycle. Actual image exports are needed, not only structural metadata. Please have the design side answer the following questions or respond through Figma:

1. Are these eight node IDs the current authoritative S18 references? If so, please provide a PNG/JPEG export for every frame with a `node ID → file` mapping, actual pixel dimensions, and export date.
2. Which depicted states represent an empty list versus a list with multiple stops? Does each frame correspond to only one data state?
3. What is the intended hierarchy for stop title, full address, and address actions? What wrapping or truncation rules apply to long values?
4. In short Landscape, should Save/Cancel remain pinned or may they be reached by scrolling? What constraints apply to cards and actions at compact height?
5. What neutral state should be shown for a saved multi-stop plan while a router is unavailable? Please confirm that the design should not show a stale two-point line, ETA, distance, or navigation action.
6. Please confirm that this local demo package should not present corporate data/approvals, a GPS position, or claims of real routing.

These questions are included in the published report for the design side to answer. The Figma operations available in this session do not include creating a comment or message, so **no Figma comment was sent**. There is no evidence that these questions have already been answered.

### Other unverified items

- Figma visual comparison, design approval, and pixel parity were not performed.
- The functional Pixel phone pass is listed above; comparison of phone captures with Figma, other phone models, and maximum Dynamic Type were not checked.
- iOS build and runtime were not checked.
- Real VoiceOver/TalkBack announcements and focus navigation were not checked.
- PNGs are available only as local artifacts, not public links. The final Debug build was installed and launched after the test with the user's approval; prior local data was not checked or restored.
- P0–P4, QoS, licensing, and release readiness remain at their prior status.

## Unchanged boundaries

S18 adds local route-stop plan editing, not a router, GPS, geocoding, server-side trips, or corporate administration. No new permanent primary navigation section was added. This report does not claim stage or release readiness.
