# S18 — Android-регресії / Android regression verification — 2026-10-31

## Підсумок / Summary

**Повний `ProfileSettingsRuntimeTest` повторено після останніх змін: Pixel 9 Pro XL / Android 17 — 7/7, Samsung SM-X135F / Android 16 — 7/7, без падінь або пропусків.** Початкові 4/7 і 6/7 у [попередньому звіті S18](S18-Route-Stops-Implementation-and-Verification-2026-10-30) більше не описують поточний стан.

**The complete `ProfileSettingsRuntimeTest` was rerun after the latest changes: Pixel 9 Pro XL / Android 17 — 7/7; Samsung SM-X135F / Android 16 — 7/7, with no failures or skips.** The initial 4/7 and 6/7 in the [previous S18 report](S18-Route-Stops-Implementation-and-Verification-2026-10-30) no longer describe the current state.

У перевіреному Android-обсязі невирішених відтворених регресій немає. Це завершення регресійного бар'єра локального Android-пакета, не всіх платформ і не готовність релізу. Архів точних кадрів усіх початкових падінь неповний; ця прогалина не приховується успішними повторними запусками.

No unresolved reproduced regressions remain in the tested Android scope. This closes the local Android package's regression gate, not all platforms or release readiness. Exact captures of every original failure are not available; passing reruns do not replace that missing historical evidence.

## A — незалежно виконано / Independently executed

| Перевірка / Check | Pixel | Samsung |
|---|---|---|
| Повний / Complete `ProfileSettingsRuntimeTest`, останній запуск / latest run | **7/7**, 807.952 s | **7/7**, 436.473 s |
| S37 Cancel та search/delete, новий запуск із діагностикою локаторів / new locator-evidence run | **2/2**, 110.681 s | **2/2**, 63.788 s |
| `RouteStopsRuntimeTest`, попередній запуск цього циклу / preceding run in this cycle | **1/1** | **1/1** |

`:shared:testAndroidHostTest --rerun-tasks` у цьому циклі: **83 тести, 0 failures, 0 errors, 0 skipped**. `:androidApp:assembleDebug` і `:androidApp:assembleDebugAndroidTest` успішні. Після додавання діагностики timeout/click-target тестовий APK зібрано знову, а повний клас повторено на обох пристроях. Спільні тести та RouteStops не запускалися повторно після суто діагностичного доповнення.

In this cycle, `:shared:testAndroidHostTest --rerun-tasks` passed **83 tests, 0 failures, errors or skips**; both Debug builds succeeded. After adding timeout/click-target diagnostics, the instrumentation APK was rebuilt and the complete class rerun on both devices. Shared tests and RouteStops were not rerun after this diagnostics-only addition.

### Причини та зміни / Causes and changes

| Симптом / Symptom | Причина і виправлення / Cause and correction | Підтвердження / Confirmation |
|---|---|---|
| Pixel S04: не знайдено адресу / address not found | Тестове наведення, видимість і прокрутка активного контейнера уточнені; початковий стан адрес перевіряється явно. Точну причину першого історичного падіння без його PNG не оголошуємо доведеною. / Test targeting, visibility and active-container scrolling were corrected; address state is checked explicitly. The first historical failure's exact cause is not claimed proven without its PNG. | Цільовий S04 пройшов раніше в циклі; повний клас 7/7. / Targeted S04 passed earlier in the cycle; complete class 7/7. |
| Pixel S16 Landscape: timeout конфігурацій / configuration timeout | Однаковий частковий текст «Налаштування» міг спрямовувати тест до іншої дії; перевірено активний розділ, додано точне наведення та прокрутку видимого контейнера. / Ambiguous partial “Settings” text could target a different action; section identity, exact targeting and visible-container scrolling were added. | Повний клас 7/7; точного старого PNG немає. / Complete class 7/7; exact original PNG unavailable. |
| Pixel: неповна конфігурація / incomplete configuration | Accessibility `stateDescription` перевіряється як стан, а не як текст; assertions рознесено за фактичними видимими позиціями. / Accessibility state is checked via `stateDescription`, not text; assertions follow actual visible positions. | Ізольований сценарій пройшов раніше; повний клас 7/7. / Isolated scenario passed earlier; complete class 7/7. |
| Samsung: не знайдено «Уникати платних доріг» / toll-road option not found | Прокрутка та locator працюють із контейнером активного екрана, не всім дисплеєм. Старий capture показує viewport після прокрутки, але не має однозначної прив'язки до першого assertion. / Scrolling and targeting use the active screen's container, not the whole display. The old capture shows the scrolled viewport but is not uniquely correlated to the first assertion. | Повний клас 7/7. / Complete class 7/7. |
| S37 Cancel залишає редактор відкритим / Cancel leaves editor open | Підрядковий `find("Скасувати")` вибирає editable чернетку, бо її текст містить це слово. Точний locator знаходить кнопку з клікабельним предком. / Substring lookup selects the editable draft containing “Cancel”; exact lookup finds the button's clickable ancestor. | Нові action-target dumps підтверджують на обох пристроях; 2/2 і повний 7/7. / New action-target dumps confirm this on both devices; 2/2 and complete 7/7. |
| S37 Delete не знаходить дію / Delete action not found | Підрядковий locator вибирає заголовок «Видалити з обраного?» без `ACTION_CLICK`, не кнопку. / Substring lookup selects the confirmation heading without `ACTION_CLICK`, not the button. | Окремі exact/substring/action bounds і actions на обох пристроях; 2/2 і 7/7. / Separate exact/substring/action bounds and actions on both devices; 2/2 and 7/7. |

Продуктові зміни відокремлені від тестових: доступ до параметрів маршруту винесено з залежності від двоточкового preview; після відмови запуску демонавігації попередження залишається видимим у вимкненій основній дії. Редактор S18 не переписувався, зупинки не стираються заради тестів. Експериментальне масштабування tap за density прибрано як непідтверджене.

Product changes are separate from test changes: route settings access no longer depends on a two-point preview; after a demo-navigation attempt, the unavailable warning remains visible in the disabled main action. The S18 editor was not rewritten and stops are not cleared to satisfy tests. Unproven density-based tap scaling was removed.

### Публічні докази / Public evidence

Базовий каталог / Base directory: [evidence/s18-2026-10-31](https://github.com/vsvictor/XRNavi/wiki/evidence/s18-2026-10-31). Прямі файли наведено нижче. / Direct file links follow.

| Пристрій, умови / Device, conditions | Крок і фактичний результат / Step and actual result | PNG / dump |
|---|---|---|
| Pixel / Android 17, Light, Portrait, fontScale 1.0, 1344×2992 | S37: чернетка, IME закрита, до Cancel; підрядковий locator вибирає поле, exact — кнопку. / Draft, IME hidden, before Cancel; substring targets field, exact targets button. | [PNG](https://raw.githubusercontent.com/wiki/vsvictor/XRNavi/evidence/s18-2026-10-31/pixel/action-target-скасувати-53482351.png), [dump](https://raw.githubusercontent.com/wiki/vsvictor/XRNavi/evidence/s18-2026-10-31/pixel/action-target-скасувати-53482351.txt), [targets](https://raw.githubusercontent.com/wiki/vsvictor/XRNavi/evidence/s18-2026-10-31/pixel/action-target-скасувати-53482351-action.txt) |
| Pixel, ті самі умови / same conditions | Підтвердження Delete: заголовок і кнопка різні вузли. / Delete confirmation: heading and button are different nodes. | [PNG](https://raw.githubusercontent.com/wiki/vsvictor/XRNavi/evidence/s18-2026-10-31/pixel/action-target-видалити-53454602.png), [dump](https://raw.githubusercontent.com/wiki/vsvictor/XRNavi/evidence/s18-2026-10-31/pixel/action-target-видалити-53454602.txt), [targets](https://raw.githubusercontent.com/wiki/vsvictor/XRNavi/evidence/s18-2026-10-31/pixel/action-target-видалити-53454602-action.txt) |
| Samsung / Android 16, Light, Portrait, fontScale 1.0, 800×1340 | S37: до Cancel, IME закрита; та сама помилка підрядкового locator. / Before Cancel, IME hidden; same substring-locator error. | [PNG](https://raw.githubusercontent.com/wiki/vsvictor/XRNavi/evidence/s18-2026-10-31/samsung/action-target-скасувати-1344747202.png), [dump](https://raw.githubusercontent.com/wiki/vsvictor/XRNavi/evidence/s18-2026-10-31/samsung/action-target-скасувати-1344747202.txt), [targets](https://raw.githubusercontent.com/wiki/vsvictor/XRNavi/evidence/s18-2026-10-31/samsung/action-target-скасувати-1344747202-action.txt) |
| Samsung, ті самі умови / same conditions | До Delete: exact знаходить предка кнопки з `ACTION_CLICK`. / Before Delete: exact finds button ancestor with `ACTION_CLICK`. | [PNG](https://raw.githubusercontent.com/wiki/vsvictor/XRNavi/evidence/s18-2026-10-31/samsung/action-target-видалити-1344729284.png), [dump](https://raw.githubusercontent.com/wiki/vsvictor/XRNavi/evidence/s18-2026-10-31/samsung/action-target-видалити-1344729284.txt), [targets](https://raw.githubusercontent.com/wiki/vsvictor/XRNavi/evidence/s18-2026-10-31/samsung/action-target-видалити-1344729284-action.txt) |

Це captures нового успішного проходу, не нові captures падіння. Екран — діалог збережених місць; стан панелі Map тут не застосовується. Читачі екрана не активні; фактичне озвучення не перевірено.

These are captures from a new passing run, not new failure captures. The active screen is a saved-place dialog; Map panel state is not applicable. Screen readers were inactive; actual spoken output was not tested.

Публічні повні логи: [Pixel 7/7](https://raw.githubusercontent.com/wiki/vsvictor/XRNavi/evidence/s18-2026-10-31/pixel/full-class-result.txt), [Samsung 7/7](https://raw.githubusercontent.com/wiki/vsvictor/XRNavi/evidence/s18-2026-10-31/samsung/full-class-result.txt). Каталог також містить результати після Cancel/Delete, умови та логи 2/2. [Маніфест SHA-256](https://raw.githubusercontent.com/wiki/vsvictor/XRNavi/evidence/s18-2026-10-31/manifest.json) ідентифікує опубліковані файли; кожен PNG декодовано й має окремий текстовий dump.

Public complete logs: Pixel and Samsung links above. The directory also contains after-action captures, conditions and 2/2 logs. The SHA-256 manifest identifies the published files; every PNG was decoded and has a separate text dump.

### Ідентифікація / Artifact identity

- Source HEAD: `2b3b201f528bf98abf583f3faac8539a02542f54`; робоче дерево брудне / source worktree dirty.
- Installed app APK SHA-256: `185b88dac01adefd9a195f4e7325c5a7cf75095c85eac5aa463296a79a301e24`.
- Installed capture-enabled AndroidTest APK SHA-256: `15bf939c52ca1d606905db9a8fc9e3388aec996b0f701a35db1fe5df8a55bc46`.
- Хеші прочитано зі встановлених APK на обох пристроях і повторно звірено після повного класу. / Hashes were computed from installed APKs on both devices and verified again after the complete class.
- Попередні 7/7 і RouteStops 1/1 цього циклу використовували той самий app APK, але AndroidTest `7b1f4df85e9edb654d5596e038f531645238d061114d97d9f2ec79ab45903575`; це окремий запуск, не останній capture-enabled APK. / The preceding 7/7 and RouteStops 1/1 used the same app APK but that different instrumentation APK.
- APK, signing profiles, credentials та сторонні локальні файли не публікуються. / APKs, signing profiles, credentials and unrelated local files are not published.

## B — повідомлено користувачем / User-reported

Нових ручних результатів немає. Попередній Samsung Done залишається B і не повторювався. / No new manual results. The earlier Samsung Done result remains B and was not repeated.

## C — історичне / Historical

Попередній звіт містить структурне порівняння runtime S18 із візуальними відповідями восьми Figma-фреймів для телефонних і планшетних Light/Dark × Portrait/Landscape форматів. У цьому циклі **жоден новий телефонний capture не порівнювався з Figma**: нові діалогові кадри функціонально перевірено, вони не є фреймами S18. Figma повторно не запитувалася; архівних PNG/хешів експорту не вигадано.

The previous report records structural comparison against eight Figma visual responses across phone/tablet themes and orientations. **No new phone capture in this cycle was compared with Figma**: these new dialog captures were checked functionally, not as S18 design frames. Figma was not queried again; no archived export PNGs or hashes are invented.

Раніше збережені PNG/dumps невдалого Pixel Cancel та Map-warning-scroll декодовано й хешовано локально. Старий Samsung route-scroll кадр також придатний, але прив'язка саме до першого assertion неоднозначна; повна ідентифікація старих APK недоступна. Вони не змішані з новими доказами A.

Previously preserved Pixel Cancel and Map-warning-scroll failure PNG/dumps were decoded and hashed locally. The old Samsung route-scroll capture is valid but cannot be uniquely attributed to the first assertion; full old APK identity is unavailable. They are not mixed with new A evidence.

## D — прогалини й межі / Gaps and boundaries

Точних PNG/UI dump пар **усіх чотирьох початкових падінь** заднім числом не відновлено, особливо Pixel S16 timeout і assertion неповної конфігурації. Новий timeout-hook знімає активне вікно перед throw/finally; у новому повному прогоні timeout не виникав, тому нових failure-captures немає.

Exact PNG/UI dump pairs for **all four initial failures** were not recovered retroactively, particularly the Pixel S16 timeout and incomplete-configuration assertion. The new timeout hook captures the active window before throw/finally; no timeout occurred in the new complete run, so no new failure captures exist.

iOS/X9, справжні VoiceOver/TalkBack, максимальний Dynamic Type, QoS, ліцензування, P0–P4 і release readiness залишаються в попередньому статусі. Signing, Splash, авторизація та інтеграції не змінювалися. / iOS/X9, real VoiceOver/TalkBack, maximum Dynamic Type, QoS, licensing, P0–P4 and release readiness retain their previous status. Signing, Splash, authentication and integrations were not changed.
