# XRNavi — стабілізація стартового UI: звіт перевірки

**Оновлено:** 25 жовтня 2026 року  
**Статус:** частково підтверджено. Android-планшет перевірено на пристрої, включно з адресним вводом після останнього виправлення. iOS-збірки пройшли для симулятора й фізичного iPad; фізичний iPad запущено та знято у SignIn. Повний iOS Map-сценарій, звичайний iOS-поворот, Android-телефон і частина перевірок доступності залишаються неперевіреними.

**Середовища:** Samsung SM-X135F / Android 16, viewport Portrait 800×1340 px (213 dpi); iPhone 16 Pro та iPad Pro 13-inch (M4) Simulator / iOS 18.6. Розміри кадрів симуляторів: 1206×2622 та 2064×2752 px відповідно. Ці значення — пікселі знімків, не перерахунок Figma px у dp.

Цей звіт відокремлює нові докази поточного циклу від попередніх результатів. Усі зображення — свіжі кадри фінальних збірок, якщо прямо не позначено інакше. Демо-мапа, адреси та preview залишаються демонстраційними; Map SDK, геокодування, геолокація, реальна маршрутизація та серверна авторизація не підключені.

## Зміни

- Вирівнювання Bottom Sheet рахує три семантичні рівні від доступної висоти, системного відступу, щільності й масштабу тексту. Атрибуція мапи має зарезервовану видиму смугу; на низькому viewport вона переноситься всередину панелі. Основна кнопка закріплена над нижньою навігацією, а довший вміст панелі прокручується.
- На Samsung SM-X135F повторно перевірено Collapsed / Partial / Expanded у Portrait і Landscape. Короткий вміст Collapsed не обрізається; CTA та атрибуція видимі. Натискання CTA показує попередження про демо, а не запускає навігацію.
- Після попереднього циклу Compose-заставку прибрано зі стартового маршруту: без налаштованої сесії відразу показується SignIn, з налаштованою — Map. Це не імітує вхід і не додає таймер очікування. Android platform splash та статичний iOS LaunchScreen залишено.
- Для iOS `ContentView` тепер задає тло кореневого `UIViewController` динамічним `LaunchBackgroundColor` з asset catalog. Під час нових холодних запусків iPhone Simulator у Light і Dark записах видно нативну заставку з Orbit, XRNavi і підписом Mobile space, далі SignIn; чорного проміжного кадру в записах не видно.
- Збереження екрана, деморежиму, адрес, запиту, результату пошуку, транспорту й семантичного рівня Bottom Sheet залишається через `rememberSaveable`. Пароль залишається у ViewModel в оперативній пам’яті; на переході в демо він очищується. Постійне збереження пароля не додавалося.
- Виправлено перемикання між полями старту й призначення: при зміні цілі попередній спільний пошуковий запит очищується, а фокус передається саме новому активному полю. Запит фокусується на рівні картки адрес, щоб не загубитися разом із попереднім рядком. На Samsung SM-X135F перевірено введення запиту, перехід до іншого поля, очищення старого запиту та введення в нове поле.

## Нові збірки та докази

«Візуально перевірено» означає перегляд фактичного знімка або запису цього запуску, а не автоматичне pixel-diff з Figma. «Поведінку перевірено» означає виконання вказаної взаємодії; компіляція сама по собі цього не підтверджує.

| Пристрій / сценарій | Тема | Орієнтація | Стан панелі | Зібрано | Запущено | Візуально перевірено | Поведінку перевірено |
|---|---|---|---|---|---|---|---|
| `:androidApp:assembleDebug` | — | — | — | Так; Gradle успішно, task up-to-date | На SM-X135F | — | — |
| `:shared:testAndroidHostTest` | — | — | — | Так | Host test runner | — | Так; тести пройшли |
| `:shared:iosSimulatorArm64Test` | — | — | — | Так | iOS Simulator test runner | — | Так; тести пройшли, це не UI-тест |
| Xcode Debug, iPhone 16 Pro Simulator | — | — | — | Так; `BUILD SUCCEEDED` після адресного виправлення | Збірка створена; повний UI-сценарій не керувався | — | Ні |
| Xcode Debug, фізичний iPad mini (A17 Pro) | Light | Portrait | — | Так; підписано Team `X9VB8434PD`, `BUILD SUCCEEDED` | Так; актуальну збірку встановлено й запущено | Так; [поточний SignIn](images/xrnavi-stabilization-2026-10-24/ios-ipadmini-signin-portrait-light-2026-10-25.png) | Ні; знімок підтверджує запуск, а не повний сценарій |
| Samsung SM-X135F — холодний старт → SignIn | Light | Portrait | — | Так | Так; холодний старт, `TotalTime: 1558 ms` | Так; [відео](images/xrnavi-stabilization-2026-10-24/android-startup-cold.mp4), [кадри](images/xrnavi-stabilization-2026-10-24/android-startup-contact.png) | Так; відкрився SignIn без сесії, штучної затримки та повторної Compose-заставки |
| Samsung SM-X135F — Map / Preview | Light | Portrait | Collapsed | Так | Так | Так; [знімок](images/xrnavi-stabilization-2026-10-24/android-map-collapsed-portrait-light.png) | Так; адреси, preview, CTA та перехід рівня перевірено |
| Samsung SM-X135F — Map / Preview | Light | Portrait | Partial | Так | Так | Так; [знімок](images/xrnavi-stabilization-2026-10-24/android-map-partial-portrait-light.png) | Так; перетягування й прокручування вмісту перевірено |
| Samsung SM-X135F — Map / Preview | Light | Portrait | Expanded | Так | Так | Так; [знімок](images/xrnavi-stabilization-2026-10-24/android-map-expanded-portrait-light.png) | Так; CTA лишається доступною |
| Samsung SM-X135F — Map / Preview | Light | Landscape | Collapsed | Так | Так | Так; [знімок](images/xrnavi-stabilization-2026-10-24/android-map-collapsed-landscape-light.png) | Так; короткий вміст, CTA й атрибуція видимі |
| Samsung SM-X135F — Map / Preview | Light | Landscape | Partial | Так | Так | Так; [знімок](images/xrnavi-stabilization-2026-10-24/android-map-partial-landscape-light.png) | Так; CTA доступна, вміст панелі прокручується |
| Samsung SM-X135F — Map / Preview | Light | Landscape | Expanded | Так | Так | Так; [знімок](images/xrnavi-stabilization-2026-10-24/android-map-expanded-landscape-light.png) | Так; CTA й атрибуція видимі |
| Samsung SM-X135F — Map / Preview | Dark | Landscape | Expanded | Так | Так | Так; [знімок](images/xrnavi-stabilization-2026-10-24/android-map-expanded-landscape-dark.png) | Так; зміна теми не повернула на SignIn |
| Samsung SM-X135F — демо-попередження CTA | Dark | Portrait і Landscape | Expanded | Так | Так | Так; [Portrait](images/xrnavi-stabilization-2026-10-24/android-demo-warning-expanded-portrait-dark.png), [Landscape](images/xrnavi-stabilization-2026-10-24/android-demo-warning-expanded-landscape-dark.png) | Так; дія чесно повідомляє, що навігацію не підключено |
| Samsung SM-X135F — пошук адреси призначення, введення запиту | Light | Portrait | — | Так; актуальний APK | Так | Так; [запит у полі призначення](images/xrnavi-stabilization-2026-10-24/android-address-fix-destination-query.png) | Так; поле приймає текст |
| Samsung SM-X135F — перемикання цілі призначення → старт та повторне введення | Light | Portrait | — | Так; актуальний APK | Так | Так; [стартове поле у фокусі](images/xrnavi-stabilization-2026-10-24/android-address-fix-origin-focused.png), [новий запит](images/xrnavi-stabilization-2026-10-24/android-address-fix-origin-query.png) | Так; старий запит очищено, фокус перейшов, новий текст введено без перенесення попереднього запиту |
| iPhone 16 Pro Simulator — SignIn | Light / Dark | Portrait | — | Так | Так | Так; [Light](images/xrnavi-stabilization-2026-10-24/ios-iphone16pro-signin-portrait-light.png), [Dark](images/xrnavi-stabilization-2026-10-24/ios-iphone16pro-signin-portrait-dark.png) | Ні; знімки екрана не є перевіркою входу |
| iPad Pro 13-inch (M4) Simulator — SignIn | Light / Dark | Portrait | — | Так | Так | Так; [Light](images/xrnavi-stabilization-2026-10-24/ios-ipadpro13-signin-portrait-light.png), [Dark](images/xrnavi-stabilization-2026-10-24/ios-ipadpro13-signin-portrait-dark.png) | Ні; знімки екрана не є перевіркою входу |
| iPhone 16 Pro Simulator — нативний холодний запуск | Light | Portrait | — | Так | Так | Так; [відео](images/xrnavi-stabilization-2026-10-24/ios-iphone16pro-cold-launch.mp4), [кадри](images/xrnavi-stabilization-2026-10-24/ios-iphone16pro-cold-launch-contact.png) | Частково; LaunchScreen → SignIn зафіксовано, але взаємодію з Map не виконано |
| iPhone 16 Pro Simulator — нативний холодний запуск | Dark | Portrait | — | Так | Так | Так; [відео](images/xrnavi-stabilization-2026-10-24/ios-iphone16pro-cold-launch-dark.mp4), [кадри](images/xrnavi-stabilization-2026-10-24/ios-iphone16pro-cold-launch-contact-dark.png) | Частково; LaunchScreen → SignIn зафіксовано, але взаємодію з Map не виконано |
| iOS Map, тема під час відкритої мапи, поворот, клавіатура, VoiceOver | — | Landscape та Portrait | Усі | Так, симуляторна збірка | Не виконано | Ні | Не перевірено: GUI Simulator та керування дотиками недоступні |
| Фізичний iPad mini (A17 Pro) — актуальна Debug-збірка | Light | Portrait | — | Так; Team `X9VB8434PD` і provisioning profile | Так; встановлено та запущено | Так; [поточний SignIn](images/xrnavi-stabilization-2026-10-24/ios-ipadmini-signin-portrait-light-2026-10-25.png) | Ні; адресне/маршрутне UI на iOS цього запуску не проходило |
| Android-телефон / телефонний AVD | — | Portrait і Landscape | — | APK зібрано, окремий телефонний запуск — ні | Ні | Ні | Не перевірено; доступного телефонного AVD/пристрою немає |

На Samsung перед фінальними знімками додатково перевірено звичайний поворот Portrait ↔ Landscape, зміну теми та збереження деморежиму, адрес, транспорту, preview і семантичного рівня панелі. Це нова перевірка Android на пристрої; вона не є доказом відповідної поведінки iOS.

Після попереднього звіту користувач повідомив, що на фізичному iPad після переходу в деморежим Map зберігався при зміні теми, а адреси, транспорт, Preview і рівень Bottom Sheet — після повороту та повернення з фону. Це позначено як повідомлений користувачем результат, а не як незалежно відтворена перевірка в цьому циклі. Поточний фізичний iPad-знімок підтверджує лише встановлення/запуск актуальної збірки та екран SignIn.

Перемикання адресних цілей було перевірено після останнього виправлення на фізичному Samsung SM-X135F: Destination отримав текст запиту, при виборі Origin попередній текст не переносився, Origin отримав фокус і прийняв новий текст. Цей UI-тест не доводить аналогічну поведінку на iOS; поточна iOS збірка зібрана та запущена на iPad, але дотиковий сценарій полів там ще не проходив.

## Скріншоти

### Android — демонстраційний preview, Light

| Рівень панелі | Portrait | Landscape |
|---|---|---|
| Collapsed | ![Collapsed Portrait](images/xrnavi-stabilization-2026-10-24/android-map-collapsed-portrait-light.png) | ![Collapsed Landscape](images/xrnavi-stabilization-2026-10-24/android-map-collapsed-landscape-light.png) |
| Partial | ![Partial Portrait](images/xrnavi-stabilization-2026-10-24/android-map-partial-portrait-light.png) | ![Partial Landscape](images/xrnavi-stabilization-2026-10-24/android-map-partial-landscape-light.png) |
| Expanded | ![Expanded Portrait](images/xrnavi-stabilization-2026-10-24/android-map-expanded-portrait-light.png) | ![Expanded Landscape](images/xrnavi-stabilization-2026-10-24/android-map-expanded-landscape-light.png) |

### Android — темна тема та CTA

![Expanded Landscape / Dark](images/xrnavi-stabilization-2026-10-24/android-map-expanded-landscape-dark.png)

![Демо-попередження у Portrait](images/xrnavi-stabilization-2026-10-24/android-demo-warning-expanded-portrait-dark.png)

![Демо-попередження у Landscape](images/xrnavi-stabilization-2026-10-24/android-demo-warning-expanded-landscape-dark.png)

### Android — SignIn і холодний запуск

![Samsung SM-X135F — SignIn Portrait / Light](images/xrnavi-stabilization-2026-10-24/android-signin-portrait-light.png)

![Кадри холодного запуску Samsung SM-X135F](images/xrnavi-stabilization-2026-10-24/android-startup-contact.png)

### iOS — SignIn у портретній орієнтації

| Пристрій | Light | Dark |
|---|---|---|
| iPhone 16 Pro Simulator | ![iPhone Light](images/xrnavi-stabilization-2026-10-24/ios-iphone16pro-signin-portrait-light.png) | ![iPhone Dark](images/xrnavi-stabilization-2026-10-24/ios-iphone16pro-signin-portrait-dark.png) |
| iPad Pro 13-inch Simulator | ![iPad Light](images/xrnavi-stabilization-2026-10-24/ios-ipadpro13-signin-portrait-light.png) | ![iPad Dark](images/xrnavi-stabilization-2026-10-24/ios-ipadpro13-signin-portrait-dark.png) |

![Кадри холодного запуску iPhone 16 Pro Simulator — нативний статичний LaunchScreen, потім SignIn](images/xrnavi-stabilization-2026-10-24/ios-iphone16pro-cold-launch-contact.png)

![Кадри холодного запуску iPhone 16 Pro Simulator у темній темі](images/xrnavi-stabilization-2026-10-24/ios-iphone16pro-cold-launch-contact-dark.png)

## Що залишилося неперевіреним

- iOS Map та повний сценарій SignIn → деморежим → адреси → Preview → три рівні панелі. Наявні повідомлення користувача про збереження стану на iPad не замінюють незалежно відтворювану перевірку.
- Зміна системної теми під час відкритої iOS Map, збереження адрес/транспорту/preview/стану панелі на iOS, звичайний поворот iPhone/iPad у Landscape та повернення iOS-застосунку з фону.
- iOS клавіатура, великий системний текст, VoiceOver і стан дій із відкритою клавіатурою. LaunchScreen окремо записано для iPhone 16 Pro Simulator у Light і Dark; фізичний пристрій та iPad launch не перевірені.
- Фізичний iPad mini тепер має налаштований Development Team / provisioning; актуальну збірку встановлено й запущено. Дотиковий UI-сценарій та Splash-запис на фізичному пристрої не виконувалися. `Simulator.app` у Xcode Developer Applications відсутній, тому GUI-керування симулятором недоступне; збірка для iPhone 16 Pro Simulator успішна, але її Map-сценарій не запускався.
- Android-телефон не перевірено окремо від Samsung-планшета. У цьому циклі не повторювався фізичний тест зі збільшеним системним шрифтом; спільний тест `sheetAnchorsReserveAttributionAndFitExpandedTextScale` перевіряє розрахунок anchors при `fontScale = 2.0`, але не замінює UI-перевірку.
- TalkBack / VoiceOver не перевірялися. Із попереднього Android-циклу є підтвердження роботи пошуку з клавіатурою; воно не є новим доказом iOS поведінки.
- Автоматичне pixel-diff порівняння зі скриншотами Figma не запускалося. Наведені кадри підтверджують фактичне відображення, але не сертифікують повну піксельну відповідність усіх екранів.
- Xcode успішно зібрав симуляторний застосунок, але видав нефатальне попередження, що ICU object у `Shared.framework` зібрано для iOS Simulator 18.5, а лінкування виконується з deployment target 18.2.

## Результати попереднього циклу — не нові підтвердження

Попередній звіт [Android-UI-Report-2026-10-24](Android-UI-Report-2026-10-24) містить перевірки стартового входу, пошуку з клавіатурою, попередніх iOS SignIn/Map знімків і загальну історію UI. Ті кадри не використано як доказ нових iOS Map, Landscape або фізичних запусків. Знімки цієї сторінки взято з фінальних APK/Xcode артефактів поточного циклу; історичні кадри в попередньому звіті залишаються історичними.

## Статус публікації

Оновлення звіту й додані зображення опубліковано у [XRNavi Wiki](https://github.com/vsvictor/XRNavi/wiki/Android-UI-Stabilization-2026-10-24). Репозиторій Wiki оновлено окремим commit/push; вихідний застосунок не комітився.
