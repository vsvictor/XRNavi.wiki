# S18 — локальний редактор проміжних зупинок: реалізація та перевірка — 2026-10-30

## Підсумок

У Map додано локальний редактор проміжних зупинок. Він працює з підтвердженими демоадресами та місцями з локального «Обраного», зберігає зміни як чернетку до явного Save і не змінює Origin/Destination. Для плану з проміжними зупинками застосунок чесно показує, що багатоточковий Preview не підключено; старий двоточковий маршрут, ETA, відстань і запуск навігації не подаються як результат такого плану.

Спільні тести й Android-збірки пройшли. Цільовий S18-прохід на фізичному планшеті SM-X135F / Android 16 — 1/1; повний `ProfileSettingsRuntimeTest` — 7/7. Figma-зображення не отримані, тому візуальне зіставлення не виконане. У цьому циклі перевірено планшет, не телефон.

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
- UI-сценарій виконував знімки екрана, але після завершення їх не вдалося отримати з пристрою як файли. Формат і байти зображень не перевірені, SHA-256 captures не обчислювалися. До цієї wiki-сторінки медіа не додано; локальні чи тимчасові шляхи не є публічними доказами.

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
- Телефонні Portrait/Landscape формати — не перевірялися; фізичний планшет не є заміною телефону.
- iOS-збірка та iOS runtime — не перевірялися.
- Реальні VoiceOver/TalkBack оголошення й навігація фокусом — не перевірялися.
- Перевірені байти PNG та хеші скриншотів — відсутні.
- P0–P4, QoS, ліцензування та release readiness залишаються у попередньому статусі.

## Незмінені межі

S18 додає локальне керування планом зупинок, але не маршрутизатор, GPS, геокодування, серверні рейси чи корпоративне адміністрування. Не додавався новий основний розділ навігації. Цей звіт не заявляє про готовність етапу або релізу.

---

# S18 — Local Route Stops Editor: implementation and verification — 2026-10-30

## Summary

A local intermediate-stops editor is now available from Map. It uses confirmed demo addresses and locally saved places, keeps edits as a draft until explicit Save, and does not modify Origin or Destination. For plans containing intermediate stops, the app clearly states that multi-stop Preview is not connected; it does not present the old two-point route, ETA, distance, or navigation launch as the result of that plan.

Shared tests and Android builds passed. The focused S18 run on a physical SM-X135F tablet / Android 16 passed 1/1; the full `ProfileSettingsRuntimeTest` passed 7/7. Figma images were not obtained, so no visual comparison was performed. This cycle tested a tablet, not a phone.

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
- The UI scenario took screenshots, but they could not be retrieved from the device as files after the run. Image bytes and format were not verified, screenshot SHA-256 values were not calculated, and no media is attached to this wiki page. Local or temporary paths are not public evidence.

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
- Phone Portrait/Landscape formats were not checked; a physical tablet does not substitute for a phone.
- iOS build and runtime were not checked.
- Real VoiceOver/TalkBack announcements and focus navigation were not checked.
- Verified screenshot PNG bytes and screenshot hashes are unavailable.
- P0–P4, QoS, licensing, and release readiness remain at their prior status.

## Unchanged boundaries

S18 adds local route-stop plan editing, not a router, GPS, geocoding, server-side trips, or corporate administration. No new permanent primary navigation section was added. This report does not claim stage or release readiness.
