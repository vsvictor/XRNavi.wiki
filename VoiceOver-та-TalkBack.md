# VoiceOver та TalkBack — фізична перевірка доступності — 2 листопада 2026

## Підсумок

**VoiceOver:** три UI-сценарії пройшли на фізичному iPhone 17 Pro та фізичному iPad mini 7 (A17 Pro): 3/3 на кожному пристрої, без помилок.

**TalkBack:** завершеного проходу немає. Попередня спроба на Pixel зупинилася на системному екрані запиту дозволу; взаємодія з XRNavi та оголошення TalkBack не підтверджені.

Цей звіт охоплює перевірку керування фокусом і UI-взаємодії під час активного VoiceOver. Він не підтверджує якість фактично почутих оголошень, доступність для TalkBack, підписання для Apple Team X9 або готовність до випуску.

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

Раніше на Pixel TalkBack було ввімкнено для підготовки перевірки, але запуск XRNavi зупинився на системному екрані запиту дозволу. Проходу фокусом, активації дій або оцінювання озвучення в цьому стані не завершили. Відповідно, жодних TalkBack UI-тестів як успішних не зараховано.

Поточний стан TalkBack на Pixel окремо в цьому циклі не перевірявся. Потрібен новий прохід на доступному пристрої: зафіксувати початковий стан, розібрати системний запит дозволу, пройти сценарії з реальним читачем і відновити початкові системні налаштування.

## English

### Summary

**VoiceOver:** all three UI scenarios passed on both a physical iPhone 17 Pro and a physical iPad mini 7 (A17 Pro): 3/3 per device, with no failures.

**TalkBack:** no completed pass is available. The earlier attempt on a Pixel stopped at an Android system permission prompt; interaction with XRNavi and TalkBack announcements were not verified.

This report covers focus navigation and UI interaction while VoiceOver was active. It does not confirm the quality of spoken announcements, TalkBack accessibility, Apple Team X9 signing, or release readiness.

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

TalkBack was previously enabled on a Pixel in preparation for testing, but launching XRNavi stopped at an Android system permission prompt. Focus traversal, action activation, and spoken output were not assessed. No TalkBack UI test is counted as passed.

The current TalkBack state on the Pixel was not checked during this cycle. A new run is needed on an available device: record the initial state, resolve the system permission prompt, test with the actual screen reader, and restore the original system settings afterward.
