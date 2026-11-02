# VoiceOver та TalkBack — фізична перевірка доступності — 2 листопада 2026

## Підсумок

**VoiceOver:** три UI-сценарії пройшли на фізичному iPhone 17 Pro та фізичному iPad mini 7 (A17 Pro): 3/3 на кожному пристрої, без помилок.

**TalkBack:** повного проходу немає. На фізичному Pixel 9 Pro XL (Android 17, `uk-UA`) XRNavi відкрився з увімкненим TalkBack. Знімок accessibility tree виявив потенційно немарковану кнопку «Увійти», але фактичні оголошення та активація з TalkBack не підтверджені.

Цей звіт охоплює перевірку керування фокусом і UI-взаємодії під час активного VoiceOver та обмежене структурне спостереження Android accessibility tree. Він не підтверджує якість фактично почутих оголошень, повну доступність для TalkBack, підписання для Apple Team X9 або готовність до випуску.

## A — незалежно виконано: VoiceOver

| Пристрій | Умови | Результат |
|---|---|---|
| iPhone 17 Pro, фізичний пристрій, iOS 27.0.1 | VoiceOver увімкнений на час UI-тестів | 3 тести, 0 помилок |
| iPad mini 7 (A17 Pro), фізичний пристрій, iOS 27.0.1 | VoiceOver увімкнений на час UI-тестів | 3 тести, 0 помилок |

На кожному пристрої виконано:

- `testVoiceOverFocusTraversalOnSignIn` — обхід доступного фокуса на екрані входу;
- `testVoiceOverDoubleTapActivatesDemoEntry` — активація входу в деморежим подвійним дотиком;
- `testVoiceOverCompletesMapPreviewAndSheetActions` — проходження сценарію попереднього перегляду карти та дій панелі.

На iPad mini 7 фінальний прогін виконав усі три тести: **3 пройшли, 0 невдалих**, загальна тривалість — 285,191 с. Для iPhone 17 Pro раніше підтверджено успішне виконання всіх трьох сценаріїв; повторний запуск на iPhone у цьому циклі не проводився.

VoiceOver був вимкнений до тестів, тимчасово ввімкнений для проходу й після завершення вимкнений на обох пристроях. Стан «вимкнено» перевірено через `devicectl`.

### Межі доказів

- XCTest перевірив доступність навігації фокусом і виконання сценаріїв із VoiceOver активним.
- Запис або незалежне прослуховування синтезованих оголошень не виконувалися. Формулювання, порядок і зрозумілість вимовлених назв, ролей та станів залишаються **не підтвердженими**.
- Цей прогін не є повною перевіркою всіх екранів, локалей, TTS-голосів, розміру тексту чи орієнтацій.
- Запуск на фізичному пристрої не підтверджує підписання для Apple Team `X9VB8434PD`; ця перевірка була поза обсягом.

## D — TalkBack не завершено

На фізичному Pixel 9 Pro XL (Android 17, `uk-UA`) TalkBack був активний, і XRNavi відкрився на екрані входу. У знімку accessibility tree поля електронної пошти й пароля представлені як `EditText`, а «Забули пароль?» — як підписана кнопка. «Увійти» натомість представлена фокусованим/клікабельним загальним `android.view.View` без тексту чи `contentDescription`; видимий текст «Увійти» є окремим нефокусованим дочірнім `TextView`. Це **потенційна проблема мітки**, виявлена структурним знімком, а не підтверджена оцінкою вимовленого оголошення.

ADB-тапи не дали змоги підтвердити переміщення accessibility-фокуса TalkBack до кнопки. Фактичні оголошення не записувалися й не оцінювалися, а дію через TalkBack не виконано. Тому прохід залишається **незавершеним** і жодних TalkBack UI-тестів як успішних не зараховано. Android debug build із поточним кодом зібрався успішно. Після перевірки TalkBack було вимкнено; `enabled_accessibility_services=null`, `touch_exploration_enabled=0` та `accessibility_enabled=0` перевірені.

## English

### Summary

**VoiceOver:** all three UI scenarios passed on both a physical iPhone 17 Pro and a physical iPad mini 7 (A17 Pro): 3/3 per device, with no failures.

**TalkBack:** no full pass is available. XRNavi opened with TalkBack enabled on a physical Pixel 9 Pro XL (Android 17, `uk-UA`). An accessibility-tree snapshot revealed a potentially unlabeled “Sign in” button, but spoken announcements and activation through TalkBack were not verified.

This report covers focus navigation and UI interaction while VoiceOver was active, plus a limited structural observation of the Android accessibility tree. It does not confirm the quality of spoken announcements, complete TalkBack accessibility, Apple Team X9 signing, or release readiness.

### A — independently completed: VoiceOver

| Device | Conditions | Result |
|---|---|---|
| iPhone 17 Pro, physical device, iOS 27.0.1 | VoiceOver enabled during UI tests | 3 tests, 0 failures |
| iPad mini 7 (A17 Pro), physical device, iOS 27.0.1 | VoiceOver enabled during UI tests | 3 tests, 0 failures |

The following tests ran on each device:

- `testVoiceOverFocusTraversalOnSignIn` — focus traversal on the sign-in screen;
- `testVoiceOverDoubleTapActivatesDemoEntry` — double-tap activation of the demo entry;
- `testVoiceOverCompletesMapPreviewAndSheetActions` — map preview and sheet actions.

The final iPad mini 7 run completed all three tests: **3 passed, 0 failed**, in 285.191 seconds. All three scenarios had passed earlier on the iPhone 17 Pro; they were not rerun on the iPhone in this cycle.

VoiceOver was disabled before testing, temporarily enabled for the runs, and disabled on both devices afterward. The disabled state was verified with `devicectl`.

#### Evidence limitations

- XCTest verified focus navigation and scenario interaction while VoiceOver was active.
- Spoken announcements were not recorded or independently assessed. The wording, order, and clarity of spoken labels, roles, and states remain **unverified**.
- This was not a complete assessment of all screens, locales, TTS voices, text sizes, or orientations.
- Running on a physical device does not verify signing for Apple Team `X9VB8434PD`; signing validation was outside this task's scope.

### D — TalkBack not completed

TalkBack was active on a physical Pixel 9 Pro XL (Android 17, `uk-UA`), and XRNavi opened to the sign-in screen. In the accessibility-tree snapshot, the email and password fields appeared as `EditText` nodes and “Forgot password?” as a labeled button. “Sign in” appeared instead as a focusable/clickable generic `android.view.View` without text or `contentDescription`; its visible “Увійти” label appeared as a separate non-focusable child `TextView`. This is a **potential labeling issue** based on the structural snapshot, not a confirmed assessment of spoken output.

ADB taps did not allow us to confirm TalkBack accessibility-focus movement to the button. Spoken output was not recorded or assessed, and no action was activated through TalkBack. The pass is therefore **incomplete**, and no TalkBack UI tests are counted as passed. The Android debug build with the current source compiled successfully. TalkBack was disabled after the check; `enabled_accessibility_services=null`, `touch_exploration_enabled=0`, and `accessibility_enabled=0` were verified.
