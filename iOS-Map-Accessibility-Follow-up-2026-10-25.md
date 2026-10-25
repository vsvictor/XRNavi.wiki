# XRNavi — продовження перевірок доступності, клавіатури та фізичних пристроїв

**Дата перевірки:** 25 жовтня 2026 року
**Статус:** додатковий iPad Pro Simulator сценарій із максимальною категорією Dynamic Type, зміною системної теми та клавіатурою пройшов. Відтворено й виправлено обрізання характеристик авто на великих системних розмірах тексту. На фізичному Samsung виконано цільову перевірку UI з масштабом шрифту 200% і видимою клавіатурою. Фізичний iPad mini тепер підключений і розблокований, застосунок запускається; повний Map/XCTest сценарій усе ще заблокований підписуванням runner-а. VoiceOver, TalkBack і холодний Splash незалежно не підтверджені.

Цей звіт доповнює [незалежну перевірку iOS Map-сценарію](iOS-Map-Scenario-Accessibility-2026-10-25) та [звіт Android UI стабілізації](Android-UI-Stabilization-2026-10-24). Результати попередніх циклів не зараховуються як нові докази. Реальний Map SDK, геокодування, геолокація, маршрутизація та серверна авторизація не підключені.

## Відтворений дефект і виправлення

На iPad Pro 13-inch (M4) Simulator з максимальною доступною категорією Dynamic Type текст характеристик автомобіля в картці міг обрізатися через фіксовану висоту рядка. Такий самий фіксований розмір був у картці вибору авто на екрані пошуку.

- У `shared/src/commonMain/kotlin/com/mobilespace/xrnavi/XrnaviScreens.kt` фіксовану висоту обох рядків замінено на мінімальну висоту з вертикальними відступами. Текст не стискається; контейнер росте за потреби.
- У `iosApp/iosAppUITests/MapScenarioUITests.swift` додано перевірку видимості характеристик вибраного авто в Expanded. Координатне натискання поля в Landscape перенесено від контекстного меню редагування до безпечнішої ділянки поля.
- Після змін повторено Android build, спільні Android/iOS simulator тести, фінальний iPad UI test і Xcode Debug build.

**Результат:** у фінальних кадрах iPad з максимальним Dynamic Type рядок `Легковий · 1,4 м · 1,8 т` повністю відображається в Expanded. На фізичному Samsung за шрифту 200% характеристики картки авто на пошуковому екрані також не обрізані; у початковому кадрі Map CTA та атрибуція видимі.

## Перевірки цього циклу

### A — незалежно виконано

| Пристрій / конфігурація | Кроки, очікуваний і фактичний результат | Зібрано / запущено / візуально перевірено / поведінку перевірено | Доказ |
|---|---|---|---|
| iPad Pro 13-inch (M4) Simulator, iOS 18.6; iPadOS content size `accessibility-extra-extra-extra-large`; початково Dark | Запущено `MapScenarioUITests.testDemoAddressSelectionAndPreview()`: деморежим, запити й вибір двох адрес, транспорт, Preview, панель Collapsed/Partial/Expanded, drag/scroll, CTA, звичайні повороти Portrait ↔ Landscape, перехід у фон і назад. Очікування: стан Map зберігається, потрібні елементи доступні. Фактично: тест 1/1 успішний; адреси, транспорт і Expanded залишилися після повороту, зміни теми та повернення з фону; CTA й атрибуція відображалися. | Так / Так / Так, XCTest attachments / Так, XCTest UI-взаємодії та assertions | Result bundle `/tmp/xrnavi-ipad-final2.xcresult`; PNG у `images/xrnavi-accessibility-follow-up-2026-10-25/` |
| iPad Pro 13-inch (M4) Simulator, iOS 18.6; Dark → Light → Dark під час активного Map, максимальний Dynamic Type | Системну appearance змінили в обох напрямках у синхронізованих точках тесту. Очікування: не повертатися на SignIn і зберегти адреси, транспорт та рівень панелі. Фактично: перевірки пройшли, обрані адреси/транспорт і Expanded збережені; кадри відповідають світлій та темній темам. | Так / Так / Так / Так | `ipad-pro-map-light-live-theme.png`, `ipad-pro-map-dark-live-theme.png`; result bundle вище |
| iPad Pro 13-inch (M4) Simulator, iOS 18.6; пошук адрес, Portrait і Landscape, видима програмна клавіатура | У Destination введено запит і вибрано адресу; потім активовано Origin, перевірено очищення спільного запиту, введено інший запит і вибрано адресу. Очікування: нове поле отримує фокус, старий пошуковий запит не переноситься, вже вибрана адреса зберігається. Фактично: XCTest перевірив запит, результат і збереження Origin; кадри показують екранну клавіатуру в обох орієнтаціях. | Так / Так / Так / Так, UI assertions і введення | `ipad-pro-search-portrait-keyboard.png`, `ipad-pro-search-landscape-keyboard.png`; `/tmp/xrnavi-ipad-final2.xcresult` |
| Samsung SM-X135F, Android 16/API 36, системний `font_scale=2.0` | На фінальному APK пройдено демовхід до Map та відкрито пошук Destination. Перевірено великий текст, картку авто й її характеристики; після фокусування поля введено `Lviv`. Очікування: UI лишається читабельним, IME видима, поле приймає введення. Фактично: характеристики повністю видно; клавіатуру підтверджено кадром і станом Android Input Method `mInputShown=true`. Повний маршрутний сценарій із цим масштабом не виконувався. | Так / Так на фізичному пристрої / Так / Так для входу в демо й пошукового поля, не для повного маршруту | `samsung-sm-x135f-map-font-200.png`, `samsung-sm-x135f-search-keyboard-font-200.png`; локальний APK SHA-256 наведено нижче |
| Фізичний iPad mini (A17 Pro), iOS 27.0.1 | CoreDevice бачить paired USB-пристрій, стан unlocked, Developer Mode enabled. Встановлений XRNavi запущено через `devicectl`; отримано скриншот SignIn. Очікування для цього кроку: підтвердити доступність звичайного запуску. Фактично: застосунок відкрився. Це не Map-сценарій, не перевірка повороту й не доказ поточної зміненої збірки. | Застосунок запущено / Так / Так, лише SignIn / Ні для Map-сценарію | `physical-ipad-mini-signin-launch.png`; SHA-256 наведено нижче |
| Android та спільні тести, фінальне локальне дерево | `./gradlew :androidApp:assembleDebug :shared:testAndroidHostTest :shared:iosSimulatorArm64Test --rerun-tasks --no-daemon` завершився `BUILD SUCCESSFUL`; Gradle виконав 92 задачі. Це не Android UI чи iOS end-to-end тест. | Так / Так / Ні / Так для build та відповідних test runners | Локальний Gradle результат: `BUILD SUCCESSFUL` |
| Xcode Debug, iOS Simulator | Збірка фінального застосунку для iPad Simulator завершилася `BUILD SUCCEEDED`. | Так / Так / Ні окремо від XCTest / Не є UI-перевіркою | `/tmp/xrnavi-final2-build.log` |

### B — повідомлено користувачем, цього циклу незалежно не відтворено

- Попереднє повідомлення користувача про працездатність застосунку на iPad. Воно лишається окремим джерелом і не зараховується як повний фізичний Map-сценарій.

### C — історичні результати

- Основний iPhone 16 Pro та iPad Simulator Map-сценарій, попередній iPhone `accessibility-large`, iPhone live theme/background та попередні Android результати описані в [попередньому звіті](iOS-Map-Scenario-Accessibility-2026-10-25) і [звіті стабілізації](Android-UI-Stabilization-2026-10-24). Вони не повторювалися й не зараховуються як нові проходи цього циклу.
- Попередні відео холодного запуску iPhone Light/Dark — історичні. Чорний проміжний кадр було помічено, але причина не локалізована; у цьому циклі холодний перехід не записувався.

### D — не перевірено або заблоковано

| Сценарій | Статус і конкретний блокер |
|---|---|
| Фізичний iPad mini: повний Map UI test | Пристрій зараз розблокований і застосунок можна звичайно запустити. Окремо бракує provisioning profile для `com.mobilespace.xrnavi.iosAppUITests.xctrunner`; основний app signing цього не вирішує. У локальному `~/Library/MobileDevice/Provisioning Profiles` профілів не знайдено. `gh`/Xcode account та runner profile не вдалося підтвердити через доступну CLI-конфігурацію. Повний XCTest на пристрої не запускався. |
| VoiceOver на iOS | Не перевірено з увімкненим VoiceOver. `devicectl` повідомляв, що VoiceOver вимкнений. Accessibility tree та XCTest не є заміною озвучуванню й фактичній навігації фокусом. |
| TalkBack на Android | Не перевірено як реальну взаємодію з озвученням/фокусом. TalkBack після невдалої спроби вимкнено; системний шрифт Samsung відновлено до 100%. |
| Холодний Splash iOS | Не перевірено записом, який починається до холодного запуску. Знімок SignIn після запуску не підтверджує вигляд LaunchScreen, спалах тла чи перехід. |
| Фізичний iPad mini: поворот, тема, фон, клавіатура й доступність на Map | Не перевірено. Наявний кадр показує лише SignIn після звичайного запуску. |
| Максимальний Dynamic Type на iPhone; клавіатура в усіх iOS конфігураціях; повний Android сценарій з адресами/Preview/Bottom Sheet під час великого тексту | Не перевірено в цьому циклі. |

## Артефакти та відтворюваність

- **Xcode:** 27.1 (`27A9275`); **macOS:** 27.0.1.
- **iPad Simulator:** iPad Pro 13-inch (M4), iOS 18.6, iOS build `22G86`.
- **Android пристрій:** Samsung SM-X135F, Android 16/API 36.
- **iOS test:** `MapScenarioUITests.testDemoAddressSelectionAndPreview()`, фінальний запуск 1 passed, 0 failed.
- **Android APK:** `/Users/victor/XRNavi/androidApp/build/outputs/apk/debug/androidApp-debug.apk`, SHA-256 `18b37964b5aa145fba74f02827ff4c1c0ab420320f47758898e0545878b6c4cf`.
- **iOS Simulator Debug app ZIP:** `/tmp/xrnavi-final-debug-ipad.app.zip`, SHA-256 `fd92c645e47ba5c147d0bab0f013cc79d384cdee27058d22e0294fbf2c45f624`.
- **Фізичний iPad mini SignIn screenshot:** SHA-256 `189ef40ffb08443ca4c2a6ed3d645027481c84208dbbc427c699ba23f88b0eb1`.
- Застосункова директорія `/Users/victor/XRNavi` не є Git root і не має вкладеного `.git`; застосункову ревізію/стан Git для перевіреної збірки визначити неможливо. Новий Git-репозиторій не створювався.
- Скріншоти в цій сторінці отримані з XCTest attachments фінального iPad-запуску, фізичного Samsung SM-X135F та фізичного iPad mini. Локальні шляхи до логів і result bundle наведені для походження, але вони не є посиланнями для читачів Wiki.

## Доказові кадри

### iPad Pro 13-inch Simulator — максимальний Dynamic Type, темна тема

| Collapsed | Partial | Expanded |
|---|---|---|
| ![Collapsed, dark, max Dynamic Type](images/xrnavi-accessibility-follow-up-2026-10-25/ipad-pro-collapsed-dark-max-text.png) | ![Partial, dark, max Dynamic Type](images/xrnavi-accessibility-follow-up-2026-10-25/ipad-pro-partial-dark-max-text.png) | ![Expanded, dark, max Dynamic Type](images/xrnavi-accessibility-follow-up-2026-10-25/ipad-pro-expanded-dark-max-text.png) |

### iPad Pro Simulator — пошук із системною клавіатурою

| Portrait | Landscape |
|---|---|
| ![Search keyboard in Portrait](images/xrnavi-accessibility-follow-up-2026-10-25/ipad-pro-search-portrait-keyboard.png) | ![Search keyboard in Landscape](images/xrnavi-accessibility-follow-up-2026-10-25/ipad-pro-search-landscape-keyboard.png) |

### Фізичні пристрої

| Samsung SM-X135F — Map, шрифт 200% | Samsung — пошук і видима клавіатура, шрифт 200% | iPad mini — звичайний запуск до SignIn |
|---|---|---|
| ![Samsung Map at font scale 200 percent](images/xrnavi-accessibility-follow-up-2026-10-25/samsung-sm-x135f-map-font-200.png) | ![Samsung search with keyboard at font scale 200 percent](images/xrnavi-accessibility-follow-up-2026-10-25/samsung-sm-x135f-search-keyboard-font-200.png) | ![Physical iPad mini SignIn launch](images/xrnavi-accessibility-follow-up-2026-10-25/physical-ipad-mini-signin-launch.png) |

## Наступна дія для фізичного iPad mini

У Xcode **Settings → Accounts** перевірити/додати Developer Team `X9VB8434PD`; зареєструвати пристрій і створити або завантажити development provisioning profile саме для `com.mobilespace.xrnavi.iosAppUITests.xctrunner`; у target `iosAppUITests` вибрати цю команду й увімкнути автоматичне підписування. Після появи runner profile повторити XCTest на iPad mini. Не надсилати паролі чи приватні ключі.

## Підсумок

Відтворений дефект обрізання карток на великих розмірах Dynamic Type виправлено, а фінальні iPad Simulator сценарій і цільову Samsung перевірку великого системного шрифту/клавіатури виконано. Фізичний iPad mini тепер доступний для звичайного запуску, проте UI-тест runner ще потребує окремого профілю. VoiceOver, TalkBack, фізичний Map-сценарій та холодний Splash лишаються неперевіреними; увесь етап не оголошується завершеним.
