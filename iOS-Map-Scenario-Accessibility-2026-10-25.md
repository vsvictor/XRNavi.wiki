# XRNavi — незалежна перевірка iOS Map-сценарію та доступності

**Дата перевірки:** 25 жовтня 2026 року

**Статус:** основний iOS Map-сценарій пройшов XCTest UI-взаємодії на iPhone 16 Pro Simulator та iPad Pro 13-inch (M4) Simulator. Live-зміну системної теми й повернення iPhone-застосунку з фону перевірено окремо. VoiceOver, фізичний iPad mini UI-сценарій і холодний Splash у цьому циклі не підтверджені.

Це продовження [звіту зі стабілізації стартового UI](Android-UI-Stabilization-2026-10-24). Поточні результати нижче відокремлені від повідомлень користувача та історичних доказів. Демомапа, адреси й маршрут лишаються демонстраційними; Map SDK, геокодування, геолокація, реальна маршрутизація та серверна авторизація не підключені.

## Що перевірено цього циклу

- Додано XCUITest UI test target `iosAppUITests` і тест `MapScenarioUITests.testDemoAddressSelectionAndPreview()`. Сценарій взаємодіє з реальним UI через XCTest: SignIn → деморежим → адреси → Preview → рівні Bottom Sheet → CTA.
- Введено адресу призначення, переключено ціль пошуку на початкову адресу, перевірено очищення спільного пошукового запиту та введено новий запит. Вибрано обидві адреси й транспорт.
- Перевірено Collapsed, Partial та Expanded, перетягування та прокручування панелі. CTA залишалася доступною, атрибуція демонстраційної мапи була в accessibility tree; натискання CTA показало демо-попередження.
- Виконано Portrait → Landscape → Portrait для кожного рівня панелі. У першому iPad-запуску перевірка координат стартувала до завершення системного повороту й отримала застарілий кадр. Тест скориговано: він чекає фактичної зміни пропорцій вікна; повторна перевірка пройшла. Цей результат не підтверджує окремий production-дефект CTA.
- Під час відкритої Map на iPhone системну тему змінено Light → Dark → Light. Після кожної зміни перевірено, що SignIn не з’явився та збереглися вибрані адреси, транспорт, Preview і Expanded-рівень панелі. Окремо застосунок відправлено у фон і повернуто; ті самі дані та рівень панелі збереглися.
- Окремий прохід на iPhone з Dynamic Type `accessibility-large` завершився успішно. Це XCTest-перевірка сценарію й доступності елементів через UI tree, а не ручний VoiceOver-тест.

Тест синхронізує орієнтацію з фактичною геометрією вікна; XCTest запускає застосунок і виконує натискання, введення, перетягування та прокручування. Відсутність GUI Simulator.app не завадила роботі симуляторного XCTest runner.

## Матриця перевірок

| Пристрій / сценарій | Зібрано | Запущено | Візуально перевірено | Поведінку перевірено | Джерело доказу |
|---|---|---|---|---|---|
| iPhone 16 Pro Simulator, iOS 18.6; Light; Portrait і Landscape; Collapsed / Partial / Expanded | Так, Xcode побудував app і UI test target із поточного дерева | Так | Так, XCTest screenshot attachments | Так: SignIn → демо → адреси й пошук → Preview → панель, drag/scroll, CTA та демо-попередження; звичайний поворот | Кадри наведені нижче; локальний XCTest result bundle: `/tmp/xrnavi-ios-iphone-final.xcresult` |
| iPhone 16 Pro Simulator, iOS 18.6; Light → Dark → Light під час Preview | Так | Так | Так, кадри після зміни теми | Так: SignIn не з’явився; адреси, транспорт, Preview і Expanded-рівень збережено; також перевірено поворот Landscape/Portrait у темному стані | `/tmp/xrnavi-ios-iphone-live-theme-v4.xcresult`; скриншоти наведені нижче |
| iPhone 16 Pro Simulator, iOS 18.6; повернення з фону | Так | Так | Так, кадр після повернення | Так: поточна Map, адреси, транспорт і Expanded-рівень збережені | `/tmp/xrnavi-ios-iphone-final.xcresult`; attachment `map-after-background` |
| iPhone 16 Pro Simulator, iOS 18.6; Dynamic Type `accessibility-large` | Так | Так | Так, XCTest screenshots | Так: основний Map-сценарій і звичайні повороти; це не VoiceOver | `/tmp/xrnavi-ios-iphone-accessibility-large.xcresult` |
| iPad Pro 13-inch (M4) Simulator, iOS 18.6; Light; Portrait і Landscape; усі три рівні панелі | Так, Xcode побудував app і UI test target із поточного дерева | Так | Так, XCTest screenshot attachments | Так: основний Map-сценарій, CTA, панель, drag/scroll і повороти; повтор після додавання очікування завершення повороту | `/tmp/xrnavi-ios-ipadpro-final.xcresult`; кадри нижче |
| Фізичний iPad mini (A17 Pro), iOS 27.0.1 | UI test runner не зібрано для пристрою | Ні | Ні | Ні | `xcodebuild test` зупинився: профіль для `com.mobilespace.xrnavi.iosAppUITests.xctrunner` відсутній; `-allowProvisioningUpdates` повідомив `No Accounts`. Окремий `devicectl` запуск також відхилено, бо iPad був заблокований. Запис екрана на пристрої недоступний |
| Android: `:androidApp:assembleDebug`, `:shared:testAndroidHostTest`, `:shared:iosSimulatorArm64Test` | Так | Збірку й тестові runner-и виконано | Ні; Android UI не проходив у цьому циклі | Так для відповідних build/host/shared тестів; це не Android UI або iOS end-to-end | `./gradlew :androidApp:assembleDebug :shared:testAndroidHostTest :shared:iosSimulatorArm64Test` — `BUILD SUCCESSFUL` |
| Xcode Debug для iPhone Simulator | Так | Так, build завершився | Не є окремою візуальною перевіркою | XCUITest-результати наведено окремими рядками | `/tmp/xrnavi-xcode-debug-final.log` — `BUILD SUCCEEDED` |
| VoiceOver на iOS, TalkBack на Android | — | Ні | Ні | Не перевірено | Accessibility tree та XCTest assertions не замінюють перевірку з увімкненим VoiceOver/TalkBack |
| Холодний запуск / системний LaunchScreen у цьому циклі | Так, платформний iOS LaunchScreen є в проєкті | Запуск застосунку після terminate виконано, але не зафіксовано сам кадр LaunchScreen | Ні для LaunchScreen у новому доказі | Не підтверджено окремим записом холодного переходу | Негайний знімок після запуску був чорним; кадр приблизно через секунду вже показував SignIn. Цього недостатньо, щоб стверджувати, що Splash був чорним або перевірений |

XCUITest збірки запускалися з поточного локального дерева; проєктний каталог `/Users/victor/XRNavi` не є Git root, тому commit SHA та повний Git diff для збірки недоступні. Результати Gradle/Xcode — компіляція і тести, а не підтвердження відображення Android UI.

## Нові кадри XCTest

Кадри — screenshot attachments успішних поточних XCTest запусків. Вони показують конкретний візуальний стан на симуляторі; факт поведінки підтверджується відповідною взаємодією та assertions у тесті.

### iPhone 16 Pro Simulator — Light, Portrait

| Collapsed | Partial | Expanded |
|---|---|---|
| ![iPhone Collapsed Portrait Light](images/ios-map-scenario-2026-10-25/iphone16pro-collapsed-portrait-light.png) | ![iPhone Partial Portrait Light](images/ios-map-scenario-2026-10-25/iphone16pro-partial-portrait-light.png) | ![iPhone Expanded Portrait Light](images/ios-map-scenario-2026-10-25/iphone16pro-expanded-portrait-light.png) |

### iPhone 16 Pro Simulator — Light, Landscape

| Collapsed | Partial | Expanded |
|---|---|---|
| ![iPhone Collapsed Landscape Light](images/ios-map-scenario-2026-10-25/iphone16pro-collapsed-landscape-light.png) | ![iPhone Partial Landscape Light](images/ios-map-scenario-2026-10-25/iphone16pro-partial-landscape-light.png) | ![iPhone Expanded Landscape Light](images/ios-map-scenario-2026-10-25/iphone16pro-expanded-landscape-light.png) |

### iPhone 16 Pro Simulator — зміна теми та повернення з фону

| Dark після системної зміни теми | Light після повернення теми | Map після повернення з фону |
|---|---|---|
| ![Map Dark after theme change](images/ios-map-scenario-2026-10-25/iphone16pro-map-dark-after-theme.png) | ![Map Light after theme change](images/ios-map-scenario-2026-10-25/iphone16pro-map-light-after-theme.png) | ![Map after background](images/ios-map-scenario-2026-10-25/iphone16pro-map-after-background.png) |

Демо-попередження після натискання «Почати маршрут»:

![iPhone demo route warning](images/ios-map-scenario-2026-10-25/iphone16pro-demo-warning.png)

### iPad Pro 13-inch (M4) Simulator — Light

| Орієнтація | Collapsed | Partial | Expanded |
|---|---|---|---|
| Portrait | ![iPad Pro Collapsed Portrait](images/ios-map-scenario-2026-10-25/ipadpro13-collapsed-portrait-light.png) | ![iPad Pro Partial Portrait](images/ios-map-scenario-2026-10-25/ipadpro13-partial-portrait-light.png) | ![iPad Pro Expanded Portrait](images/ios-map-scenario-2026-10-25/ipadpro13-expanded-portrait-light.png) |
| Landscape | ![iPad Pro Collapsed Landscape](images/ios-map-scenario-2026-10-25/ipadpro13-collapsed-landscape-light.png) | ![iPad Pro Partial Landscape](images/ios-map-scenario-2026-10-25/ipadpro13-partial-landscape-light.png) | ![iPad Pro Expanded Landscape](images/ios-map-scenario-2026-10-25/ipadpro13-expanded-landscape-light.png) |

## Відокремлення джерел

- **A — незалежно виконано в цьому циклі:** iPhone 16 Pro та iPad Pro 13-inch Simulator UI-сценарії, iPhone live Light/Dark перемикання, iPhone повернення з фону, iPhone Dynamic Type `accessibility-large`, Gradle перевірки та Xcode Debug build.
- **B — повідомлено користувачем, незалежно не відтворено:** попереднє повідомлення про працездатність актуальної збірки на фізичному iPad mini. Це не є результатом поточного UI-тесту.
- **C — історичні результати:** холодний Splash iPhone Light/Dark, Android UI та попередні перевірки збережені у [звіті стабілізації](Android-UI-Stabilization-2026-10-24). Вони не зараховуються як нові докази цього циклу.
- **D — не перевірено або заблоковано:** фізичний iPad mini XCTest runner через відсутній профіль тестового runner-а й відсутній Xcode Account; VoiceOver/TalkBack; холодний Splash у цьому циклі; Android UI; усі доступні рівні Dynamic Type поза `accessibility-large`.

У попередньому звіті холодний запуск iPhone у світлій і темній темах мав окремі відео/кадри. Ці історичні записи лишаються окремим доказом минулого циклу; цей цикл не додає нового підтвердження Splash.

## Невирішене

- Потрібно додати Xcode Account / provisioning для XCTest runner-а, розблокувати фізичний iPad mini та повторити UI-сценарій на самому пристрої. Поки що фізичний запуск застосунку/дотики там не підтверджені.
- Потрібна окрема перевірка VoiceOver і TalkBack, зокрема порядок фокусу, назви елементів, стан панелі та переміщення до CTA.
- Потрібен новий запис холодного запуску iOS для цього циклу, щоб незалежно підтвердити саме LaunchScreen, теми та перехід до SignIn. Історичні відео є лише у попередньому звіті.
- Не перевірено iPhone/iPad UI з реально відкритою клавіатурою в усіх орієнтаціях, фізичний великий системний текст та Android UI у цьому циклі.

Не виконувалися commit, push застосункового репозиторію чи зміни продуктового UI в межах цього циклу. Публікація цієї wiki-сторінки додає звіт і зображення доказів.
