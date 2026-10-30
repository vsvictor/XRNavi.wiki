# S37 — довгі ярлики, редагування та клавіатура — 2026-10-30

## Додаток — фізичне підтвердження Samsung Keyboard Done — 2026-10-30

Цей додаток оновлює статус IME Done з попереднього звіту. Ручні натискання виконані користувачем і його підтвердження зараховано як **B**, не як незалежно виконаний прохід. На прохання користувача цього разу не записували відео чи ручні натискання.

### A — незалежно перевірені умови та стани

- Фізичний пристрій: планшет Samsung SM-X135F, Android 16 / API 36; це не телефон.
- Під час перевірки підтверджені Samsung Keyboard (`com.samsung.android.honeyboard/.service.HoneyBoardService`, версія 5.9.30.97), font scale 1.0 і відсутність активної служби читача екрана.
- На пристрої після взаємодій перевірено, що IME сховалася, редактор/список лишився у відповідному стані, а після Cancel збережений ярлик залишився початковим. У проході Save дерево UI показало змінений ярлик `площа Ринок, 1 інша`, тоді як підтверджена адреса залишилась `площа Ринок, 1`.
- Умови інстальованого debug APK ідентифікуються SHA-256 `697ac3ced445e87da9df3d24c61634953071e05adde3445ea74f9e37c1bec93c`. Цей артефакт було побудовано й зафіксовано до ручного проходу; у цьому додатку код не змінювався і збірки/тести повторно не запускалися.
- Кодовий репозиторій мав локальні зміни на момент перевірки (3 tracked-файли та 5 untracked-об'єктів); HEAD `0888692307fcf87165dcef480477333871a24a9f` не є самодостатнім ідентифікатором брудного дерева. Зміни кодового репозиторію не комічено і не публікувалося.

### B — вручну виконано та підтверджено користувачем

| Тема | Орієнтація | Підтверджений користувачем результат |
|---|---|---|
| Light | Portrait | Фізичне натискання Done сховало клавіатуру, чернетка лишилась у редакторі; Cancel відкинув чернетку і зберіг початковий ярлик. Окремий повтор Done → Save застосував зміну ярлика. |
| Dark | Portrait | Фізичне натискання Done сховало клавіатуру; Cancel відкинув чернетку. |
| Light | Landscape | Фізичне натискання Done сховало клавіатуру; Cancel відкинув чернетку. |
| Dark | Landscape | Фізичне натискання Done сховало клавіатуру; Cancel відкинув чернетку. |

У всіх комбінаціях користувач підтвердив проходження. Ручний досвід належить категорії **B**; перевірки UI-стану після кроків — категорії **A**. Цей додаток не стверджує, що агент самостійно натискав фізичну кнопку. Відео/скриншоти ручного натискання не зберігалися за прямою вказівкою користувача.

### C — історичні автоматизовані результати

Попередній звіт фіксує успішні `:shared:testAndroidHostTest --rerun-tasks`, `:androidApp:assembleDebug`, `:androidApp:assembleDebugAndroidTest`, S37 UI-перевірку та повний `ProfileSettingsRuntimeTest` (7/7). Це результати попереднього прогону, а не нові запуски цього додатка.

### D — що лишається поза цим підтвердженням

- Фізичний Samsung Done підтверджено в усіх чотирьох комбінаціях Light/Dark × Portrait/Landscape; це закриває попередній пункт «IME Done залишається неперевіреним».
- Незалежний запис ручного проходу не створювався. Реальне озвучення VoiceOver/TalkBack, максимальний Dynamic Type, фізичний телефон, iOS/X9, Figma-візуальне зіставлення, QoS, ліцензування та release readiness цим додатком не перевірялися; їхній попередній статус не змінено.
- Звіт і локальні артефакти не є записом чи публічним доказом ручних натискань.

## Addendum — physical Samsung Keyboard Done confirmation — 2026-10-30

This addendum updates the IME Done status from the original report. The user performed and confirmed the physical interactions; they are classified as **B**, not as an independently performed pass. At the user's request, no video or recording of the manual presses was made.

### A — independently checked conditions and states

- Physical device: Samsung SM-X135F tablet, Android 16 / API 36; this is not a phone.
- The active keyboard was confirmed as Samsung Keyboard (`com.samsung.android.honeyboard/.service.HoneyBoardService`, version 5.9.30.97); font scale was 1.0 and no screen-reader service was active.
- After interactions, device state checks confirmed that the IME was hidden and the editor/list was in the expected state. After Cancel, the saved label remained unchanged. After the Save pass, the UI tree showed the changed label `площа Ринок, 1 інша`, while the confirmed address remained `площа Ринок, 1`.
- The installed debug APK is identified by SHA-256 `697ac3ced445e87da9df3d24c61634953071e05adde3445ea74f9e37c1bec93c`. This artifact had been built and recorded before the manual pass; no code was changed and no build/tests were rerun for this addendum.
- The source repository had local changes at verification time (3 tracked files and 5 untracked objects); HEAD was `0888692307fcf87165dcef480477333871a24a9f`, which alone does not identify the dirty working tree. No source-repository changes were committed or published.

### B — performed manually and confirmed by the user

| Theme | Orientation | User-confirmed result |
|---|---|---|
| Light | Portrait | Physical Done press hid the keyboard and left the draft in the editor; Cancel discarded the draft and preserved the original label. A separate Done → Save repetition applied the label change. |
| Dark | Portrait | Physical Done press hid the keyboard; Cancel discarded the draft. |
| Light | Landscape | Physical Done press hid the keyboard; Cancel discarded the draft. |
| Dark | Landscape | Physical Done press hid the keyboard; Cancel discarded the draft. |

The user confirmed all four combinations. The manual interactions are category **B**; post-step UI-state checks are category **A**. This report does not claim that the agent itself physically pressed the device button. No video/screenshots of the manual presses were saved, as explicitly requested.

### C — historical automated results

The preceding report records successful `:shared:testAndroidHostTest --rerun-tasks`, `:androidApp:assembleDebug`, `:androidApp:assembleDebugAndroidTest`, the S37 UI check, and the full `ProfileSettingsRuntimeTest` (7/7). These are results from the earlier run, not new executions for this addendum.

### D — outside the scope of this confirmation

- Physical Samsung Done is confirmed in all four Light/Dark × Portrait/Landscape combinations; this closes the previous “IME Done remains unverified” item.
- No independent recording of the manual pass was made. Real VoiceOver/TalkBack announcements, maximum Dynamic Type, a physical phone, iOS/X9, Figma visual comparison, QoS, licensing, and release readiness were not checked by this addendum; their prior status is unchanged.
- This report and local artifacts are not a recording or public evidence of the physical presses.

## Підсумок

У перевіреному сценарії перейменування локального обраного виправлено відсутність початкового фокуса: поле отримує фокус і клавіатуру при відкритті редактора. Діалог має адаптивне прокручуване тіло; Save і Cancel залишаються доступними, збереження відбувається лише явною дією Save, а Android Back спочатку закриває клавіатуру. Довгий ярлик зберігається повністю, підтверджена адреса не змінюється. Перевірки виконано на фізичному планшеті Android; це не перевірка телефону, максимального Dynamic Type або читача екрана.

Цей звіт продовжує [S37: локальне збереження місць](https://github.com/vsvictor/XRNavi/wiki/S37-Saved-Places-Implementation-and-Verification-2026-10-29) і [S37: попереднє візуальне зіставлення](https://github.com/vsvictor/XRNavi/wiki/S37-Figma-Visual-Comparison-2026-10-29). У цьому циклі Figma-фрейми не отримувалися, візуальне порівняння та дизайн-схвалення не проводилися.

## A — незалежно виконано в цьому циклі

### Відтворення та зміни

На початку цього циклу на фізичному Samsung SM-X135F було відтворено, що при відкритті перейменування редактор не переводив фокус на поле автоматично. Внесено цільові зміни у спільний UI: явний фокус і виклик IME, адаптивне прокручування діалогу та керування фокусом/клавіатурою для явних дій. Обробник IME Done передбачено так, щоб приховати клавіатуру, не зберігаючи чернетку.

UI-регресія перевіряє довгий ярлик, початковий фокус і видиму IME; доступність Save/Cancel під час відкритої клавіатури; збереження чернетки до явного Save; збереження повної підтвердженої адреси; Back для закриття клавіатури; Cancel без збереження чернетки. Спільні тести охоплюють довгі ярлики, повну адресу та різні адреси зі схожим початком. Текстовий ліміт не вводився.

### Фактичні перевірки

| Перевірка | Результат |
|---|---|
| `:shared:testAndroidHostTest --rerun-tasks` | Успішно |
| `:androidApp:assembleDebug` | Успішно |
| `:androidApp:assembleDebugAndroidTest` | Успішно |
| Цільовий S37 `savedPlaceLongLabelEditorHandlesImeSaveCancelAndKeepsAddress` | Успішно для Light/Dark × Portrait/Landscape на SM-X135F; останній окремий прогін завершився 1/1 |
| Повний `ProfileSettingsRuntimeTest` | 7/7 успішно, 0 невдалих, 0 пропущених |

У цільовій перевірці звичайних дотиків screen reader не був активний; UI-тест окремо пропускає запуск, якщо ввімкнені служби доступності. Тимчасові налаштування орієнтації/розміру відновлювалися тестовим оточенням.

### Умови та збірка

- Пристрій: фізичний планшет Samsung SM-X135F, Android 16/API 36, 800×1340 px, 213 dpi, масштаб тексту 1.0. Це не фізичний телефон.
- Тема/орієнтація матриці: Light і Dark, Portrait і Landscape. Підтверджена параметризованими інструментальними прогонами; не всі комбінації мають окремо збережені зображення.
- Найновіший окремий цільовий тест завершився 2026-10-29 о 20:19:18 UTC на пристрої SM-X135F - 16.
- Application ID: `com.mobilespace.xrnavi`, versionName `1.0`.
- Поточний кодовий репозиторій мав локальні зміни на момент перевірки: три змінені tracked-файли; також у робочому дереві були п’ять сторонніх untracked-об’єктів, яких не змінювали. Короткий `HEAD` на момент звіту: `0888692`; SHA коміту сам по собі не ідентифікує зібраний брудний worktree.
- Debug APK SHA-256: `961bdfdb093b71736baf532db6f3bd29e272f6117482652325544b3018ac6fc8`.
- AndroidTest APK SHA-256: `fdb4bf72c30519bb96ceb5d23de4bbf37428d19db2311b0d9d38e06b27b62b82`.

### Локальні captures

Збережено п’ять справжніх PNG для Light Portrait: редактор із початковим ярликом; довгий ярлик із відкритою клавіатурою (два контрольні captures до Save); збережений довгий ярлик; і чернетка після Back, але до натискання Cancel. Розмір PNG — 800×1340. Окремого PNG до відкриття редактора немає: артефакт із назвою `S37-light-portrait-long-label-before-edit.png` виявився текстовим accessibility dump і був перейменований у `.txt`, а не зарахований як зображення. Файли зберігаються локально в каталозі доказів цієї сесії; вони **не прикріплені до Wiki**, не мають публічних URL і не є публічно доступними доказами. Хеші ідентифікують локальні PNG, а не підтверджують доступ до них:

| Файл | SHA-256 |
|---|---|
| `S37-light-portrait-editor-open.png` | `c0acddd29b3f7c4daa2026991100ae99610bbb5c8d0c4edf20df2563859b9cbd` |
| `S37-light-portrait-editor-long-label-ime.png` | `95c1286f4f14ca88742eb1037c10fe3b156a871cb345c6fd91618ae3b88d3a2d` |
| `S37-light-portrait-editor-long-label-draft.png` | `d3653fa52945d35781e0c75a7344aa97c502e01d1fb18c97cd5ec0cd84c5c4c0` |
| `S37-light-portrait-long-label-saved.png` | `d9b78d9bdba706c05b5dfb8b2dda22221cd8e5004c6e90b5b132eb5d837dcccb` |
| `S37-light-portrait-cancel-draft.png` | `a75e41bacd11a1bb5074fd56d15150d5b885794aab0c26a706dad46322fff973` |

Screenshot `cancel-draft` зроблено після першого Back, коли IME вже закрита, але до натискання Cancel; результат Cancel підтверджується assertions тесту, а не окремим скриншотом після Cancel.

## B — повідомлено користувачем

У цьому циклі немає додаткових результатів фізичної перевірки, повідомлених користувачем. Попередні спостереження та історичні S37 результати не зараховуються як нові докази цього циклу.

## C — історичні результати

Попередні звіти S37 залишаються контекстом щодо базового функціонального контракту та Figma-порівняння. Їхні captures і тести не зараховуються до поточних прогонів.

## D — не перевірено або потребує дії

- **Історичний статус IME Done у момент публікації цього звіту був неперевіреним.** Його оновлено додатком вище: користувач підтвердив фізичне натискання Samsung Keyboard Done у чотирьох комбінаціях теми/орієнтації, а також повтор Done → Save у Light/Portrait.
- Скриншоти є лише для Light Portrait. Інші тема-орієнтаційні комбінації підтверджені UI-тестом, але окремих локальних captures цього циклу для них немає.
- Dark/Light із максимальним системним масштабом тексту, телефонний пристрій, VoiceOver/TalkBack та їхнє реальне озвучення не перевірялися.
- Цей звіт не є Figma-візуальним порівнянням; Figma-доступ, нові експорти, дизайн-схвалення та pixel parity не підтверджувалися.
- Поточний runtime-пакет не має окремих запитань до Figma. Якщо буде потрібен окремий дизайн-рев’ю, його слід замовити з конкретними S37-вузлами та підтвердженими експортуваннями; це не є блокером для описаного функціонального тесту.
- P0–P4, iOS/X9, QoS, ліцензування та release readiness залишаються у попередньому статусі.

## Незмінені межі

Зміни цього циклу обмежені редактором ярлика, фокусом/IME та тестами. Не змінювали signing, Splash, авторизацію, GPS, геокодування, хмарну синхронізацію, корпоративні місця або поведінку маршруту. Перейменування не змінює підтвердженої адреси; маршрут не повинен змінюватися від Save/Cancel редактора.
