# S18 — локальний редактор проміжних зупинок: реалізація та перевірка — 2026-10-30

> **Оновлення 2026-10-31:** поточний повний `ProfileSettingsRuntimeTest` — **Pixel 7/7, Samsung 7/7**, без падінь і пропусків. Наведені нижче 4/7 та 6/7 є історичними результатами, не поточним станом. Новий двомовний підсумок, A/B/C/D, ідентифікація APK та публічні PNG/UI dumps/логи: [S18 — завершення Android-регресій](S18-Android-Regression-Verification-2026-10-31).
>
> **Update 2026-10-31:** the current complete `ProfileSettingsRuntimeTest` passed **Pixel 7/7, Samsung 7/7**, with no failures or skips. The 4/7 and 6/7 results below are historical. See [S18 Android regression verification](S18-Android-Regression-Verification-2026-10-31) for the bilingual A/B/C/D update, APK identity and public PNG/UI dump/log evidence.

## Підсумок

У Map додано локальний редактор проміжних зупинок. Він працює з підтвердженими демоадресами та місцями з локального «Обраного», зберігає зміни як чернетку до явного Save і не змінює Origin/Destination. Для плану з проміжними зупинками застосунок чесно показує, що багатоточковий Preview не підключено; старий двоточковий маршрут, ETA, відстань і запуск навігації не подаються як результат такого плану.

Спільні тести й Android-збірки пройшли. Цільовий S18 UI-прохід пройшов на фізичному планшеті Samsung SM-X135F / Android 16 (1/1) і фізичному телефоні Pixel 9 Pro XL / Android 17 (1/1). Окремо зроблено повний `ProfileSettingsRuntimeTest`: Pixel — 4/7, три невдачі; Samsung — 6/7, одна невдача. Відтвореного дефекту саме редактора S18 не виявлено, але пакет не оголошується повністю закритим, доки ці регресійні збої не класифіковані. Captures обох пристроїв перевірені як PNG, для них збережено SHA-256 маніфест. У цьому продовженні через Figma отримано візуальні відповіді для всіх восьми фреймів та виконано структурне зіставлення; оригінальні PNG/JPEG-експорти не надані, тому їхні байти й хеші не архівовано.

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
| Повний `ProfileSettingsRuntimeTest` | Невдало: Pixel 4/7 (3 failures); Samsung 6/7 (1 failure) |

- Пристрої: фізичний телефон Google Pixel 9 Pro XL, Android 17 / API 37 (1344×2992 px), і фізичний планшет Samsung SM-X135F, Android 16 / API 36 (800×1340 px portrait; 1340×800 px landscape). Планшет не називається телефоном.
- Цільовий S18-прохід на обох пристроях охопив Light/Dark та Portrait/Landscape, порожній і наповнений план, додавання з пошуку й «Обраного», заміну, перестановку, видалення, Save/Cancel і нейтральний стан Map. Font scale був 1.0. У фінальному regression-прогоні також перевірено прокрутку до повної адреси в Landscape, при цьому Cancel і Save лишилися доступними у фіксованій нижній зоні.
- UI-тест перевіряє, що звичайні touch-перевірки запускаються окремо від читачів екрана; реального VoiceOver/TalkBack-проходу це не замінює.
- Тимчасові налаштування відновлено: `accelerometer_rotation=1`, `user_rotation=0`, `font_scale=1.0`, `accessibility_enabled=0`; тимчасове приглушення Pixel notification banners також скасовано.
- Під час налагодження інструментованого тесту були виправлені його пошук часткових збігів адрес і прив’язка натискання дії до видимої картки. Успішний результат вище отримано після цих виправлень; помилкові попередні падіння тесту не трактувалися як дефекти продукту.

### Ідентифікація збірки та артефактів

- Application ID: `com.mobilespace.xrnavi`; `versionName=1.0`, `versionCode=1`.
- Source HEAD: `2b3b201f528bf98abf583f3faac8539a02542f54`; джерела лишилися локально зміненими. Робоче дерево було брудним до цього циклу й лишається брудним; повний стан source tree не можна ідентифікувати одним commit SHA.
- Фінальний Debug APK SHA-256: `15011864bcc8dbaae2219365d61f94ffae353d87ae44699f17487c00ce70e662`.
- Фінальний AndroidTest APK SHA-256: `ecdbf1d1eda942ea50e7031a75e68556c1523072a0ff8e07681bff87ce4f86e0`.
- Final `RouteStopsRuntimeTest` XML: Pixel `2026-10-30T10:54:35`, Samsung `2026-10-30T10:54:39`, кожен 1 тест, 0 failures, 0 errors, 0 skipped. Повний `ProfileSettingsRuntimeTest` на кожному пристрої мав 7 тестів; точні падіння перелічені в D.
- У session artifacts збережено 18 декодованих PNG (по 9 на пристрій) і 18 окремих текстових UI dump. PNG: Pixel portrait 1344×2992, landscape 2992×1344; Samsung portrait 800×1340, landscape 1340×800. SHA-256 кожного файлу — у локальному `SHA256SUMS` (36 записів разом із текстовими dump). Хеш маніфесту: `67a78f5722d95f31baffdb15bbb0afe3027e3b8240caf59e44331ad4059357f3`. Локальні файли не є публічними URL і не завантажувалися на wiki.

### Матриця runtime-доказів

Усі кадри — з одного фінального APK (`versionName=1.0`, `versionCode=1`, Debug APK SHA-256 вище), звичайний touch UI-тест з вимкненим screen reader, font scale 1.0. Початковий крок: Map → деморежим → «Зупинки маршруту»; перед переходом відкрита панель Map, далі активний екран редактора з прокручуваним списком і фіксованим footer. Файли мають ті самі назви в каталогах `pixel/route-stops-runtime/` та `samsung/route-stops-runtime/`; кожен PNG має відповідний `.txt` UI dump.

| Пристрій / ОС | Тема / орієнтація | Captures | Очікування → фактичний результат | Підтвердження |
|---|---|---|---|---|
| Pixel 9 Pro XL / Android 17 | Light / Portrait | `s18-light-empty`, `s18-light-first-stop`, `s18-two-stops-before-reorder`, `s18-light-reordered` | Порожній стан та 0; адреса з «Обраного»; 2 зупинки; після «Вище» порядок змінений, адреси підтверджені → усі стани показані | PNG + UI dump, XML 1/1; 1344×2992 |
| Pixel 9 Pro XL / Android 17 | Dark / Portrait | `s18-dark-draft` | Після заміни/видалення лишається правильна чернеткова зупинка й темна тема → картка та дії видимі, темний фон перевірено | PNG + UI dump, XML 1/1; 1344×2992 |
| Pixel 9 Pro XL / Android 17 | Dark / Landscape | `s18-dark-landscape` | Редактор адаптується; картка прокручується; footer не є частиною списку → кадр показує viewport до прокручування; тест дістав повну адресу та підтвердив Cancel/Save | PNG + UI dump та runtime assertions; 2992×1344 |
| Pixel 9 Pro XL / Android 17 | Light / Landscape | `s18-light-landscape` | Перемикання теми зберігає чернетку, footer видно → assertions пройшли; повну адресу перевірено прокруткою безпосередньо перед перемиканням теми; кадр знято до прокручування | PNG + UI dump та runtime assertions; 2992×1344 |
| Pixel 9 Pro XL / Android 17 | Light / Portrait | `s18-saved-multipoint-blocked`, `s18-cancel-keeps-applied-plan` | Save показує локальний план без застарілого Preview/навігації; Cancel відкидає лише нову чернеткову зупинку → статус і застосований список лишилися | PNG + UI dump, XML 1/1; 1344×2992 |
| Samsung SM-X135F / Android 16 | Light / Portrait | `s18-light-empty`, `s18-light-first-stop`, `s18-two-stops-before-reorder`, `s18-light-reordered` | Ті самі сценарії порожнього стану, додавання з «Обраного», 2 зупинок і перестановки → фактичні стани відображені | PNG + UI dump, XML 1/1; 800×1340 |
| Samsung SM-X135F / Android 16 | Dark / Portrait | `s18-dark-draft` | Одна правильна зупинка після зміни чернетки, темна тема → відображено | PNG + UI dump, XML 1/1; 800×1340 |
| Samsung SM-X135F / Android 16 | Dark / Landscape | `s18-dark-landscape` | Короткий Landscape з прокручуваним списком і постійними діями → повну адресу дістали прокруткою; обидві дії залишилися доступними | PNG + UI dump та runtime assertions; 1340×800 |
| Samsung SM-X135F / Android 16 | Light / Landscape | `s18-light-landscape` | Light після перемикання теми, та сама чернетка, footer видно → assertions пройшли; повну адресу перевірено прокруткою безпосередньо перед перемиканням теми; кадр до прокручування | PNG + UI dump та runtime assertions; 1340×800 |
| Samsung SM-X135F / Android 16 | Light / Portrait | `s18-saved-multipoint-blocked`, `s18-cancel-keeps-applied-plan` | Збережений багатоточковий план не показує старий Preview; Cancel не застосовує нову зупинку → фактичний стан відповідає контракту | PNG + UI dump, XML 1/1; 800×1340 |

### Додатковий фізичний телефонний прохід — Pixel 9 Pro XL

- Фінальний цільовий запуск: `RouteStopsRuntimeTest.routeStopsDraftSearchSaveCancelThemeAndRotationStayConsistent`, 1/1, без пропусків; XML timestamp — `2026-10-30T10:54:35`.
- Фізичний Pixel 9 Pro XL, Android 17 / API 37; дисплей 1344×2992 px. Перед проходом: Light, font scale 1.0, screen reader services порожні, `accessibility_enabled=0`. Цільовий тест перевірив Light/Dark і Portrait/Landscape; орієнтацію та тимчасові налаштування після тесту відновлено.
- UI-прохід охопив створення двох демозупинок, перестановку, заміну адреси, видалення, Save, блокування двоточкового Preview для багатоточкового плану, Cancel доданої чернеткової зупинки та збереження застосованого плану.
- На першій фізичній перевірці знімок Dark/Landscape показав заголовок редактора з низьким контрастом. Заголовку задано явний `MaterialTheme.colorScheme.onBackground`; у фінальному Dark/Landscape кадрі заголовок контрастний. У тесті також додано перевірку фактично відрендереного кольору фону, а не лише збереженого значення налаштування.
- Для phone viewport уточнено інструментовані жести: CTA деморежиму тепер прокручується до видимої області, а дія зупинки шукається з відстанню, масштабованою за щільністю дисплея. Це коригування тестового наведення, а не зміна поведінки редактора зупинок.
- Перший фінальний Landscape capture був зроблений до прокручування; це прихована частина scroll-контенту, не обрізання адреси. Тест після цього прокручує картку, перевіряє повну адресу та присутність обох footer дій у Landscape.

## B — повідомлено користувачем

У цьому S18-циклі нових ручних дій користувача не заявлено. Попередній фізичний Samsung Keyboard Done, підтверджений користувачем у S37, залишається категорією B і не повторювався та не перекласифіковувався.

## C — історичні результати

Історичні S37 результати та попередні огляди не зараховуються як нові докази S18. Усі результати тестів, наведені в категорії A, отримані в цьому циклі.

## D — не перевірено, запитання та межі

### Застосовані відповіді дизайн-сторони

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

- Усі вісім node ID підтверджені як актуальні у Figma-файлі `atSi2dQTrI7763POEO2w1a`. Фрейми мають розміри: телефон 402×874 Portrait / 874×402 Landscape; планшет 834×1194 Portrait / 1120×768 Landscape. Це px макетів, не Android dp.
- Усі вісім візуалізацій — один заповнений корпоративний приклад у різних темах/форматах. Вони не задають порожній стан і не встановлюють постійну кількість зупинок. Експортні PNG/JPEG-файли, їхні хеші та дата експорту не передані.
- Порожній стан S18: «Проміжних зупинок немає» та «Додати зупинку». При N>0 показуються впорядковані картки. Ієрархія картки: «Зупинка N» і наявна назва місця, повна підтверджена адреса, далі окремі дії. Довгі адреси переносяться, не обрізаються та не зменшуються до нечитабельного розміру.
- У короткому Landscape прокручується вміст редактора; Save/Cancel залишаються у нижній зоні поза списком. Runtime test перевіряє, що повну адресу можна дістати прокруткою, а дії лишаються доступними.
- Після Save багатоточкового плану Map показує «План збережено локально» і «Багатоточковий перегляд ще не підключено», без лінії/ETA/відстані старого Preview і без запуску навігації. Доступне редагування зупинок; двоточковий Preview після очищення створюється лише явною дією.
- Корпоративні рейси, контакти, вантаж, часові вікна, погодження, фактичний GPS та твердження про реальну маршрутизацію не переносяться; точки не позначаються відвіданими.
- Через Figma отримано візуальні зображення всіх восьми фреймів і зіставлено їх із runtime captures. Вони показують заповнений корпоративний план: карту/підсумок рейсу, часові вікна та три прикладні точки; це не окремий порожній стан і не вимога переносити реальні корпоративні дані. S18 зберігає структуру списку та карток, але використовує лише локальні демодані, read-only Origin/Destination, лічильник, адресні дії та явні Save/Cancel. На короткому Landscape runtime редактор прокручує картки, лишаючи нижні дії доступними. Візуальна відповідь Figma доступна в сесії, але PNG/JPEG-експорти не були передані як файли: немає власних raw bytes, архівованих хешів чи дати експорту; pixel-parity не заявляється.

### Інші неперевірені пункти

- Порівняння всіх восьми візуальних Figma-відповідей зі структурою runtime виконано; дизайн-схвалення та pixel parity не заявляються. Експортні PNG/JPEG, їхні хеші та дата експорту не доступні.
- Повний `ProfileSettingsRuntimeTest` лишився невдалим: Pixel 4/7 пройшли, 3/7 впали (route-preferences пошук не знайшов адресу; S16 Landscape не дочекався конфігурацій; перевірка неповної конфігурації не побачила очікуваний стан). Samsung 6/7 пройшли, 1/7 впав (після прокрутки не знайдено контрол «Уникати платних доріг»). Ці результати не доводять S18-дефект; причина як продуктова поведінка чи тестова взаємодія не локалізована.
- Функціональний телефонний прохід Pixel наведено вище; зіставлення телефонних кадрів із Figma, інші моделі телефонів та максимальний Dynamic Type не перевірялися.
- iOS-збірка та iOS runtime — не перевірялися.
- Реальні VoiceOver/TalkBack оголошення й навігація фокусом — не перевірялися.
- PNG доступні лише як локальні артефакти, не як публічні посилання. Wiki-медіа не завантажувалися; публікується лише звітна сторінка.
- P0–P4, QoS, ліцензування та release readiness залишаються у попередньому статусі.

## Незмінені межі

S18 додає локальне керування планом зупинок, але не маршрутизатор, GPS, геокодування, серверні рейси чи корпоративне адміністрування. Не додавався новий основний розділ навігації. Цей звіт не заявляє про готовність етапу або релізу.

---

# S18 — Local Route Stops Editor: implementation and verification — 2026-10-30

## Summary

A local intermediate-stops editor is now available from Map. It uses confirmed demo addresses and locally saved places, keeps edits as a draft until explicit Save, and does not modify Origin or Destination. For plans containing intermediate stops, the app clearly states that multi-stop Preview is not connected; it does not present the old two-point route, ETA, distance, or navigation launch as the result of that plan.

Shared tests and Android builds passed. The focused S18 UI flow passed on the physical Samsung SM-X135F / Android 16 tablet (1/1) and physical Pixel 9 Pro XL / Android 17 phone (1/1). The full `ProfileSettingsRuntimeTest` was also run: Pixel 4/7 with three failures; Samsung 6/7 with one failure. No reproduced defect specific to the S18 editor was found, but the package is not declared fully closed while these regression failures remain unclassified. Captures from both devices were verified as PNGs and have a SHA-256 manifest. In this continuation, visual responses for all eight Figma frames were retrieved and structurally compared; original PNG/JPEG exports were not provided, so their bytes and hashes were not archived.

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
| Full `ProfileSettingsRuntimeTest` | Failed: Pixel 4/7 (3 failures); Samsung 6/7 (1 failure) |

- Devices: physical Google Pixel 9 Pro XL phone, Android 17 / API 37 (1344×2992 px), and physical Samsung SM-X135F tablet, Android 16 / API 36 (800×1340 px portrait; 1340×800 px landscape). The tablet is not described as a phone.
- The focused S18 runs on both devices covered Light/Dark and Portrait/Landscape, empty and populated plans, add via search and Saved Places, replace, reorder, delete, Save/Cancel, and the neutral Map state. Font scale was 1.0. The final regression run also checked scrolling to the full address in Landscape while Cancel and Save remained available in the fixed bottom action area.
- The UI test keeps ordinary touch checks separate from screen-reader services; this is not a real VoiceOver/TalkBack pass.
- Temporary settings were restored: `accelerometer_rotation=1`, `user_rotation=0`, `font_scale=1.0`, `accessibility_enabled=0`; temporary Pixel notification-banner suppression was also undone.
- While debugging the instrumentation test, its partial address matching and action-to-visible-card targeting were corrected. The successful result above is after those test fixes; the earlier false test failures were not treated as product defects.

### Build and artifact identity

- Application ID: `com.mobilespace.xrnavi`; `versionName=1.0`, `versionCode=1`.
- Source HEAD: `2b3b201f528bf98abf583f3faac8539a02542f54`; source changes remain local. The worktree was dirty before this cycle and remains dirty; a commit SHA alone cannot identify the complete source state.
- Final Debug APK SHA-256: `15011864bcc8dbaae2219365d61f94ffae353d87ae44699f17487c00ce70e662`.
- Final AndroidTest APK SHA-256: `ecdbf1d1eda942ea50e7031a75e68556c1523072a0ff8e07681bff87ce4f86e0`.
- Final `RouteStopsRuntimeTest` XML timestamps: Pixel `2026-10-30T10:54:35`, Samsung `2026-10-30T10:54:39`; each reports 1 test, 0 failures, 0 errors, and 0 skipped. The full `ProfileSettingsRuntimeTest` ran 7 tests on each device; failures are listed in D.
- Session artifacts contain 18 decoded PNGs (9 per device) and 18 separate text UI dumps. PNG sizes: Pixel portrait 1344×2992, landscape 2992×1344; Samsung portrait 800×1340, landscape 1340×800. SHA-256 hashes for all files are in the local `SHA256SUMS` manifest (36 entries including text dumps). Manifest hash: `67a78f5722d95f31baffdb15bbb0afe3027e3b8240caf59e44331ad4059357f3`. The local files are not public URLs and were not uploaded to the wiki.

### Additional physical phone run — Pixel 9 Pro XL

- Final focused run: `RouteStopsRuntimeTest.routeStopsDraftSearchSaveCancelThemeAndRotationStayConsistent`, 1/1, no skips; XML timestamp `2026-10-30T10:54:35`.
- Physical Pixel 9 Pro XL, Android 17 / API 37; display 1344×2992 px. Before the run: Light, font scale 1.0, screen-reader services empty, `accessibility_enabled=0`. The focused test checked Light/Dark and Portrait/Landscape; orientation and temporary settings were restored after the test.
- The UI flow covered adding two demo stops, reordering, replacing an address, deleting a stop, Save, blocking two-point Preview for a multi-stop plan, cancelling a draft stop, and retaining the applied plan.
- The first physical capture revealed low contrast for the editor header in Dark/Landscape. The header now explicitly uses `MaterialTheme.colorScheme.onBackground`; the final Dark/Landscape capture shows a contrasting title. The test also checks the actually rendered background color, not only the stored theme preference.
- Instrumented interactions were adapted to the phone viewport: the demo-mode CTA is scrolled into view, and stop actions are matched using a density-scaled distance. These are test-targeting corrections, not changes to route-stop behavior.
- The initial final Landscape capture was taken before scrolling; the hidden portion is scrollable content, not a truncated address. The test then scrolls the card, verifies the full address, and confirms both footer actions remain present in Landscape.

### Runtime evidence matrix

All captures are from the same final APK (`versionName=1.0`, `versionCode=1`, Debug APK SHA-256 above), in an ordinary touch UI test with screen readers disabled and font scale 1.0. Entry steps: Map → demo mode → “Зупинки маршруту” (“Route stops”); the Map panel was open before entering the editor, whose list scrolls independently from the fixed footer. Files have matching names under `pixel/route-stops-runtime/` and `samsung/route-stops-runtime/`; each PNG has a separate `.txt` UI dump.

| Device / OS | Theme / orientation | Captures | Expected → actual | Confirmation |
|---|---|---|---|---|
| Pixel 9 Pro XL / Android 17 | Light / Portrait | `s18-light-empty`, `s18-light-first-stop`, `s18-two-stops-before-reorder`, `s18-light-reordered` | Empty state/count 0; Saved Places address; two stops; “Move up” changes order while addresses stay confirmed → all states rendered | PNG + UI dump, XML 1/1; 1344×2992 |
| Pixel 9 Pro XL / Android 17 | Dark / Portrait | `s18-dark-draft` | After replace/delete, the correct draft stop remains in Dark theme → card/actions visible, dark background checked | PNG + UI dump, XML 1/1; 1344×2992 |
| Pixel 9 Pro XL / Android 17 | Dark / Landscape | `s18-dark-landscape` | Responsive editor, scrollable card, footer outside the list → capture shows pre-scroll viewport; test revealed full address and confirmed Cancel/Save | PNG + UI dump and runtime assertions; 2992×1344 |
| Pixel 9 Pro XL / Android 17 | Light / Landscape | `s18-light-landscape` | Theme switch retains draft and footer is visible → assertions passed; full-address scroll was checked immediately before theme switch; capture is pre-scroll | PNG + UI dump and runtime assertions; 2992×1344 |
| Pixel 9 Pro XL / Android 17 | Light / Portrait | `s18-saved-multipoint-blocked`, `s18-cancel-keeps-applied-plan` | Save shows local plan without stale Preview/navigation; Cancel discards only the new draft stop → status and applied list retained | PNG + UI dump, XML 1/1; 1344×2992 |
| Samsung SM-X135F / Android 16 | Light / Portrait | `s18-light-empty`, `s18-light-first-stop`, `s18-two-stops-before-reorder`, `s18-light-reordered` | Same empty, Saved Places add, two-stop, and reorder scenarios → expected states rendered | PNG + UI dump, XML 1/1; 800×1340 |
| Samsung SM-X135F / Android 16 | Dark / Portrait | `s18-dark-draft` | One correct draft stop in Dark theme → rendered | PNG + UI dump, XML 1/1; 800×1340 |
| Samsung SM-X135F / Android 16 | Dark / Landscape | `s18-dark-landscape` | Compact Landscape with scrollable list and persistent actions → full address revealed by scrolling; both actions remained available | PNG + UI dump and runtime assertions; 1340×800 |
| Samsung SM-X135F / Android 16 | Light / Landscape | `s18-light-landscape` | Light theme after switch, same draft, footer visible → assertions passed; full-address scroll was checked immediately before theme switch; capture is pre-scroll | PNG + UI dump and runtime assertions; 1340×800 |
| Samsung SM-X135F / Android 16 | Light / Portrait | `s18-saved-multipoint-blocked`, `s18-cancel-keeps-applied-plan` | Saved multi-stop plan does not show old Preview; Cancel does not apply the new stop → actual state matches contract | PNG + UI dump, XML 1/1; 800×1340 |

## B — user-reported

No new manual user actions are claimed for this S18 cycle. The earlier physical Samsung Keyboard Done result confirmed by the user for S37 remains category B; it was neither repeated nor reclassified.

## C — historical results

Historical S37 results and prior reviews are context only and are not counted as new S18 evidence. All test results listed in category A were run in this cycle.

## D — not verified, questions, and limits

### Design-side answers applied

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

- All eight node IDs are confirmed current in Figma file `atSi2dQTrI7763POEO2w1a`. Frame sizes: phone 402×874 Portrait / 874×402 Landscape; tablet 834×1194 Portrait / 1120×768 Landscape. These are design-frame pixels, not Android dp.
- All eight visuals are theme/format variants of one populated corporate example. They do not define the empty state or a fixed stop count. Exported PNG/JPEG files, their hashes, and the export date were not provided.
- S18 empty state: “Проміжних зупинок немає” (“No intermediate stops”) and “Додати зупинку” (“Add a stop”). With N>0, show ordered cards. Card hierarchy: “Зупинка N” and any place name, full confirmed address, then separate actions. Long addresses wrap; they are not truncated or shrunk to unreadable text.
- In short Landscape, editor content scrolls while Save/Cancel remain in the bottom action area outside the list. The runtime test checks that the full address can be revealed by scrolling and that actions remain available.
- After Save, Map shows “План збережено локально” (“Plan saved locally”) and “Багатоточковий перегляд ще не підключено” (“Multi-stop preview is not connected”), with no stale two-point route line/ETA/distance and no navigation launch. Editing stops remains available; after clearing stops, two-point Preview is created only by an explicit action.
- Corporate trips, contacts, cargo, time windows, approvals, actual GPS, and claims of real routing are excluded; stops are not marked visited.
- Visual images for all eight frames were retrieved through Figma and compared with runtime captures. They depict one populated corporate trip example with a map/route summary, time windows, and three sample stops; they do not define a separate empty state or require copying real corporate data. S18 keeps the list/card structure but uses only local demo values, read-only Origin/Destination, a count, address actions, and explicit Save/Cancel. In short Landscape the runtime editor scrolls its cards while keeping bottom actions available. Figma visual responses were available in-session, but PNG/JPEG exports were not supplied as files: raw bytes, archived hashes, and export date are unavailable; pixel parity is not claimed.

### Other unverified items

- Structural comparison against all eight visual Figma responses was completed; design approval and pixel parity are not claimed. Exported PNG/JPEG files, their hashes, and export date are unavailable.
- The full `ProfileSettingsRuntimeTest` remained unsuccessful: Pixel passed 4/7 and failed 3/7 (route-preferences search did not find the address; S16 Landscape did not find configurations; incomplete-configuration state assertion did not find its expected state). Samsung passed 6/7 and failed 1/7 (the “Avoid toll roads” control was not found after scrolling). These results do not prove an S18 defect; the cause has not been localized as product behavior or test interaction.
- Pixel phone captures were structurally compared with the visual Figma responses as described above; other phone models and maximum Dynamic Type were not checked.
- iOS build and runtime were not checked.
- Real VoiceOver/TalkBack announcements and focus navigation were not checked.
- PNGs are available only as local artifacts, not public links. Media was not uploaded to the wiki; only the report page is being published.
- P0–P4, QoS, licensing, and release readiness remain at their prior status.

## Unchanged boundaries

S18 adds local route-stop plan editing, not a router, GPS, geocoding, server-side trips, or corporate administration. No new permanent primary navigation section was added. This report does not claim stage or release readiness.
