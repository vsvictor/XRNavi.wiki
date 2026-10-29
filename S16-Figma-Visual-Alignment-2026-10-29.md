# S16 — візуальне узгодження з Figma

**Стан:** звіт і вибрані PNG-докази опубліковані у [GitHub Wiki](https://github.com/vsvictor/XRNavi/wiki/S16-Figma-Visual-Alignment-2026-10-29).

**Базова ревізія:** `bf2da2f673021ece86f25ba116794e2b8814bf67`; робоче дерево було і залишається брудним. SHA ревізії не ідентифікує сам по собі зібраний локальний стан.

## Межі та Figma

Перевірені задані фрейми файлу `atSi2dQTrI7763POEO2w1a`:

| Тема | Телефон Portrait | Телефон Landscape | Планшет Portrait | Планшет Landscape |
|---|---|---|---|---|
| Dark | `8:4190` | `111:617` | `95:76330` | `81:61763` |
| Light | `179:1759` | `179:4592` | `179:7206` | `179:10734` |

Історичний вміст фреймів не перенесено в демодані XRNavi: корпоративні назви/автомобілі, політики й ліміти не стали властивостями Mustang або інших профілів.

## Figma → фактичний UI → відмінності

| Орієнтир | Фактичний UI | Відмінність / висновок |
|---|---|---|
| Ієрархія профілю й конфігурацій | Заголовок «Конфігурації», назва активного Ford Mustang GT, категорія та позначення локальних непідтверджених демоданих | Реальні корпоративні профілі з макетів навмисно замінені на наявний демопрофіль |
| Список і вибраний стан | Кількість береться з даних (`Конфігурації · 3`); видимо розділені «Застосовано», чернетка та неповні дані | Три — поточний фактичний набір, не зашите універсальне значення |
| Параметри й обмеження | Невідомі значення відображаються як «Не задано»; дані конфігурацій позначені синтетичними | Не додано вигадані характеристики, максимальні ліміти чи зовнішнє підтвердження |
| Основні дії | Apply недоступний для неповної конфігурації та конфігурації неактивного авто; причина показана поруч. Cancel/Back не застосовують чернетку | Немає диспетчерської дії чи реального запуску маршруту |
| Адаптивність | Планшет Portrait — дві колонки; Landscape — дві колонки з боковою навігацією. У Landscape перевірені Light і Dark | Розмірні компонування зіставлено структурно; Android px не прирівнювали до Figma px, піксельну рівність не заявляємо |

### Опубліковані captures

| SM-X135F · Android 16 | Light | Dark |
|---|---|---|
| Планшет Portrait | ![S16 Tablet Portrait Light](images/xrnavi-s16-figma-visual-2026-10-29/S16-portrait-Light.png) | ![S16 Tablet Portrait Dark](images/xrnavi-s16-figma-visual-2026-10-29/S16-portrait-Dark.png) |
| Планшет Landscape | ![S16 Tablet Landscape Light](images/xrnavi-s16-figma-visual-2026-10-29/S16-landscape-Light.png) | ![S16 Tablet Landscape Dark](images/xrnavi-s16-figma-visual-2026-10-29/S16-landscape-Dark.png) |

Додаткові докази станів: [чернетка](images/xrnavi-s16-figma-visual-2026-10-29/S16-configuration-draft.png), [неповна конфігурація та недоступний Apply](images/xrnavi-s16-figma-visual-2026-10-29/S16-incomplete-configuration.png), [Map після застосування](images/xrnavi-s16-figma-visual-2026-10-29/S16-applied-configuration-map.png), [Preview після повторного застосування незмінених параметрів](images/xrnavi-s16-figma-visual-2026-10-29/S16-preview-preserved-same-configuration.png), [гараж до перегляду іншого авто](images/xrnavi-s16-figma-visual-2026-10-29/S16-garage-before-inactive-profile.png), [профіль неактивного авто](images/xrnavi-s16-figma-visual-2026-10-29/S16-inactive-vehicle-profile.png), [конфігурація неактивного авто](images/xrnavi-s16-figma-visual-2026-10-29/S16-inactive-vehicle.png), [Map до конфігурацій](images/xrnavi-s16-figma-visual-2026-10-29/S16-before-configuration.png), а також чернетки в [Portrait Light](images/xrnavi-s16-figma-visual-2026-10-29/S16-draft-portrait-Light.png), [Portrait Dark](images/xrnavi-s16-figma-visual-2026-10-29/S16-draft-portrait-Dark.png), [Landscape Light](images/xrnavi-s16-figma-visual-2026-10-29/S16-draft-landscape-Light.png) і [Landscape Dark](images/xrnavi-s16-figma-visual-2026-10-29/S16-draft-landscape-Dark.png).

Виправлено візуальне переповнення заголовка/статусів у планшетному Portrait: назва й статус переходять у вертикальну ієрархію, коли горизонтального місця недостатньо. Уніфіковано огляд автомобіля, динамічний лічильник, бейджі станів і пояснення недоступного Apply. На телефоні в портретному режимі збережено вертикальне компонування, але фактичного телефонного прогону в цьому циклі не було.

## A — нові незалежні результати

- На фізичному планшеті **Samsung SM-X135F**, **Android 16 / API 36**, перевірено S16 у Light і Dark, Portrait і Landscape; UI-тест класу сам перемикає орієнтацію та тему. Це один фізичний планшет, не телефон.
- Підтверджено перехід до локальної чернетки, незастосування неповних/неактивних конфігурацій, повернення та незмінність підтверджених адрес. Зміна активної конфігурації робить попередній Preview неактуальним; повторне застосування тих самих параметрів зберігає Preview.
- Недоступність Apply перевіряється через відсутність clickable/action і незмінність стану після спроби дотику. Compose-вузол у цьому сценарії може мати `isEnabled=true` при `isClickable=false`; тест більше не трактує це поле як доказ доступності кнопки.
- `:shared:testAndroidHostTest --rerun-tasks` — **успішно**.
- `:androidApp:assembleDebug` — **успішно**.
- Повний `ProfileSettingsRuntimeTest` на пристрої — **4/4 успішно**. Перший повний запуск не зміг перейти в Landscape через системне `ignoreOrientationRequest=true`; повторний запуск використав тимчасовий WindowManager override. Автоповоротання (`accelerometer_rotation=1`) і `user_rotation=0` не змінювалися; початковий override відновлено (`ignoreOrientationRequest=true`).
- Умови: фактичний дисплей 800×1340 px, 213 dpi; у Landscape вікно було альбомним; font scale 1.0. Перед і після тесту активних accessibility services не було (`enabled_accessibility_services=null`, `accessibility_enabled=0`). UIAutomation/accessibility tree не вважаються перевіркою озвучення.

## Ідентифікація збірки та доказів

Версія Android-застосунку за build-конфігурацією: `1.0` (`versionCode=1`).

| Артефакт | SHA-256 |
|---|---|
| `androidApp-debug.apk` | `b0c014b06ba90a4d39d9364cf978cb3747ef0f5d5ab7b72062fdb26686d9513c` |
| `androidApp-debug-androidTest.apk` | `f2cb27c8a2e8e7cf19a393c93c719ab500f60e62c899b92f59c79715f7004cba` |
| S16 Tablet Portrait Light PNG | `972a2438883abd36a8a6f386730c7bf21a3687dc0e1c174ef0b949d8033926bb` |
| S16 Tablet Portrait Dark PNG | `696a3f29bc0fe24bd0aad0572e99e906bfb27e9bb100073728678870c0029757` |
| S16 Tablet Landscape Light PNG | `86312de4a20f479a7d32ada4613fec20717e1a6798c37ab462ea26a27ffc5e69` |
| S16 Tablet Landscape Dark PNG | `639fe849f3f01d73443d71d5014211e2e7284552eecd32b5f21e11903c443663` |
| Повний `ProfileSettingsRuntimeTest.xml` | `bdb00f08fe8ca3f9d1e2fc1edee4d48b04663766e15ba4273503aa9360a4f950` |

16 вибраних S16 PNG опубліковано та перелічено посиланнями вище. Повні SHA-256 локальних PNG, APK, instrumentation APK і XML-результату збережені у `SHA256SUMS.txt` локального доказового пакета; сам APK, XML і повний набір runtime captures не публікувалися. Перший неповний запуск не використовується як фінальний доказ.

## B — повідомлено користувачем

Окремих результатів фізичної перевірки, виконаної користувачем, для цього візуального пакета не отримано.

## C — історичні підтвердження

Попередній звіт S16 про локальні конфігурації є вихідним контекстом, а не підтвердженням цієї збірки. Нові результати вище належать лише поточному прогону.

## D — неперевірене або відкладене

- Фізичний телефон і окремі телефонні формати; у цьому середовищі доступний тільки SM-X135F.
- Реальне озвучення та навігація VoiceOver/TalkBack; максимальний Dynamic Type.
- iOS/X9 signing, QoS warning, походження/ліцензії ресурсів і release readiness.
- Повна піксельна відповідність кожному Figma-фрейму та дизайн-схвалення.

Figma backlog не змінювався. Цей звіт не заявляє готовність етапу або релізу.
