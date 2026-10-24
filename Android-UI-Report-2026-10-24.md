# XRNavi — звіт перевірки стартового UI

**Оновлено:** 24 жовтня 2026 року

**Android:** фізичний Samsung SM-X135F, Android 16

**iOS:** iPhone 16 Pro Simulator та iPad Pro 13-inch (M4) Simulator
**Статус:** часткова перевірка; неперевірені конфігурації нижче не вважаються завершеними.

## Що змінено та підтверджено

- 77 Figma SVG-ресурсів конвертовано у PNG для сумісності з Android Compose Resources; Android більше не падає під час декодування SVG. Фото Mustang залишаються окремими локальними JPEG.
- Екран входу має окреме адаптивне компонування для Portrait та Landscape; додано заголовок «З поверненням».
- У маршрутному preview виправлено Expanded: «Почати маршрут» видима й натискається. Дія показує попередження, що навігацію не підключено, і не запускає справжній маршрут.
- На фізичному Android-планшеті перевірено пошук демо-адрес, клавіатуру, вибір транспорту, preview та перетягування Bottom Sheet між Collapsed / Partial / Expanded.
- Повторна перевірка Android-повороту залишила мапу відкритою з обома адресами та вибраним транспортом. Скріншоти трьох рівнів у Landscape показують збережений маршрут і видиму основну дію.
- Виявлено залишкову проблему: у Collapsed Landscape частина короткого вмісту панелі обрізається; основна кнопка при цьому залишається видимою. У Expanded Landscape підпис-атрибуція мапи не видимий на знімку.
- iOS Simulator-збірку запущено на iPhone 16 Pro та iPad Pro 13-inch. Під час знімання iPad у темній системній темі застосунок показав SignIn, а не попередній Map; темну тему мапи та збереження цього стану не підтверджено.
- Демонстраційна мапа статична. Map SDK, геолокація, геокодування, авторизація та реальна маршрутизація не підключені.

## Збірки, запуск і перевірки

| Конфігурація | Зібрано | Запущено | Візуально перевірено | Поведінку перевірено |
|---|---|---|---|---|
| `:androidApp:assembleDebug` | Так | — | — | — |
| `:shared:testAndroidHostTest` | Так, успішно | — | — | Тести пройшли |
| `:shared:iosSimulatorArm64Test` | Так, успішно | — | — | Тести пройшли; це не UI-тест |
| Samsung SM-X135F — SignIn, Portrait/Light і Dark | Так | Так | Так | Вхід у деморежим перевірено раніше |
| Samsung SM-X135F — SignIn, Landscape/Light і Dark | Так | Так | Так | Основні елементи й демовхід доступні; повний тест великих шрифтів не виконано |
| Samsung SM-X135F — Map, усі три стани, Portrait/Light | Так | Так | Так | Перетягування, CTA та обертання перевірено |
| Samsung SM-X135F — Map, усі три стани, Landscape/Light | Так | Так | Так | Адреси, маршрут і рівні панелі збереглися; Collapsed має обрізаний вміст |
| Samsung SM-X135F — Map, Expanded/Dark | Так | Так | Так | Натискання старту показує демо-попередження |
| Android-телефон / телефонний емулятор | Ні | Ні | Ні | Не перевірено; доступного AVD телефона немає |
| iPhone 16 Pro Simulator — SignIn, Portrait/Light і Dark | Так, Xcode Debug | Так | Так | Не перевірено повністю |
| iPad Pro 13-inch Simulator — Map, Portrait/Light | Так, Xcode Debug | Так | Так, без маршруту | Стани Bottom Sheet не перевірено |
| iPad Pro Simulator — Dark Map | Так | Так | Ні | Не перевірено; під час зміни системної теми відображався SignIn |
| iOS — стандартний поворот у Landscape | Так | Ні | Ні | Не перевірено |
| Фізичний iPad mini | Ні для пристрою | Ні | Ні | Не перевірено: підписування блокує відсутня Xcode Development Team / provisioning profile |
| Платформний Splash на Android та iOS | Так | Застосунок запускався | Окремий кадр заставки не зафіксовано | Перехід і відсутність штучної затримки не перевірялися окремим тестом |
| Android пошук із клавіатурою | Так | Так | Так | Показ клавіатури та пошуковий сценарій перевірено |
| iOS клавіатура, VoiceOver/TalkBack, збільшений текст | Так | Ні | Ні | Не перевірено |

Усі зазначені Gradle/Xcode результати стосуються поточної Debug-збірки з попереднього циклу перевірки. У цьому оновленні додатково виконано ручний Android-поворот і зроблено свіжі знімки. Візуальне звіряння з Figma виконувалося вручну; автоматичне pixel-diff порівняння не запускалося.

## Скріншоти

### Android — вхід

| Portrait / Light | Portrait / Dark |
|---|---|
| ![Android SignIn Portrait Light](images/xrnavi-android-s01-light-2026-10-24.png) | ![Android SignIn Portrait Dark](images/xrnavi-android-s01-dark-2026-10-24.png) |

| Landscape / Light | Landscape / Dark |
|---|---|
| ![Android SignIn Landscape Light](images/xrnavi-android-s01-landscape-light-2026-10-24.png) | ![Android SignIn Landscape Dark](images/xrnavi-android-s01-landscape-dark-2026-10-24.png) |

### Android — демонстраційний маршрут, Light

| Bottom Sheet | Portrait | Landscape |
|---|---|---|
| Collapsed | ![Android route Collapsed Portrait](images/xrnavi-android-map-collapsed-2026-10-24.png) | ![Android route Collapsed Landscape](images/xrnavi-android-map-collapsed-landscape-2026-10-24.png) |
| Partial | ![Android route Partial Portrait](images/xrnavi-android-map-partial-2026-10-24.png) | ![Android route Partial Landscape](images/xrnavi-android-map-partial-landscape-2026-10-24.png) |
| Expanded | ![Android route Expanded Portrait](images/xrnavi-android-map-expanded-2026-10-24.png) | ![Android route Expanded Landscape](images/xrnavi-android-map-expanded-landscape-2026-10-24.png) |

### Android — додаткові стани

![Android route Expanded Dark](images/xrnavi-android-map-expanded-dark-2026-10-24.png)

Скріншот пошуку з відкритою клавіатурою: ![Android пошук і клавіатура](images/xrnavi-android-search-keyboard-2026-10-24.png)

### iOS — поточні підтверджені знімки

| iPhone 16 Pro — SignIn Portrait / Light | iPhone 16 Pro — SignIn Portrait / Dark |
|---|---|
| ![iOS iPhone SignIn Light](images/xrnavi-ios-s01-light-2026-10-24.png) | ![iOS iPhone SignIn Dark](images/xrnavi-ios-s01-dark-2026-10-24.png) |

![iPad Pro 13-inch — Map Portrait / Light, без вибраного маршруту](images/xrnavi-ios-ipad-map-portrait-light-2026-10-24.png)

![iPad Pro 13-inch — SignIn Portrait / Dark після зміни системної теми; це не знімок темної мапи](images/xrnavi-ios-ipad-signin-portrait-dark-2026-10-24.png)

Актуальні iOS-знімки стандартного Landscape та iOS Bottom Sheet відсутні. Старі Landscape-кадри, зроблені спеціальною Landscape-only збіркою, не використано як доказ звичайного повороту й не позначено як поточну перевірку.

## Залишкові проблеми

- Виправити обрізання короткого вмісту Collapsed Bottom Sheet у Landscape та підтвердити видимість атрибуції мапи в Expanded Landscape.
- Повторити повний сценарій на iOS: SignIn → деморежим → адреси → Preview → три рівні панелі; перевірити клавіатуру й збереження стану після звичайного повороту.
- Отримати iOS Landscape на стандартній конфігурації орієнтацій. GUI Simulator недоступний у цьому середовищі; фізичний iPad заблокований підписуванням.
- Перевірити Android-телефон, iOS фізичний пристрій, Splash як платформний launch, великі системні шрифти, доступність, геолокаційні відмови та вимкнену службу.
- Локальні Inter / Roboto Condensed / Space Grotesk і права на бренд/фото потребують окремого підтвердження для релізу.
