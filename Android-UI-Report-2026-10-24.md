# Android та iOS UI — звіт перевірки

**Дата:** 24 жовтня 2026 року · **Android:** Samsung SM-X135F, Android 16 · **iOS:** iPhone 16 Pro Simulator, iOS 18.6
**Перевірений сценарій:** екран входу S01 на Android та iOS; демонстраційна мапа й три стани Bottom Sheet — на Android

## Зміни та результат

- Виправлено аварійне завершення Android під час відображення Figma SVG: 77 локальних SVG-ресурсів конвертовано у PNG з масштабом 3× для сумісності з Compose Resources. Фотографії Mustang залишаються окремими локальними JPEG-ресурсами.
- Увімкнено контрастні системні індикатори Android для світлої та темної тем.
- Застосунок запущено на Android-пристрої; після старту crash у `AndroidRuntime` не виявлено.
- iOS-застосунок зібрано через Xcode, встановлено й запущено в iPhone 16 Pro Simulator. Отримано окремі свіжі скриншоти S01 у світлій і темній темах.
- Для повторної публікації додано справжні скриншоти S01 в Landscape на Android та iOS у світлій і темній темах. Усі чотири файли мають ландшафтне співвідношення сторін.
- Щоб отримати iOS Landscape, використано окрему Simulator-збірку з тимчасовим Xcode build-setting, що дозволяє лише Landscape-орієнтації; Compose UI та вихідні файли застосунку не змінювалися. CoreSimulator не надав керування фізичним поворотом пристрою.
- Світлий S01 візуально оглянуто у viewport, наближеному до еталона Figma. Поля входу порожні, тоді як на еталоні показаний приклад заповнення; вбудовані шрифти Inter / Roboto Condensed / Space Grotesk не підключені.
- Мапа є статичною демонстрацією, а не інтеграцією Map SDK чи навігацією. Атрибуція прямо позначає відсутність SDK.
- Стан Expanded наразі не показує основну кнопку дії; це відома невідповідність вимозі видимості дії та залишається невирішеним дефектом.
- Скриншоти iOS для мапи та станів Bottom Sheet у цьому звіті відсутні; наведені стани мапи підтверджені лише на Android. Права на використання бренду та фотографій окремо не підтверджувалися.

## Збірка й тести

| Перевірка | Результат |
|---|---|
| Повна збірка проєкту через Android Studio | Успішно |
| `:shared:testAndroidHostTest` | Успішно |
| `:shared:iosSimulatorArm64Test` | Успішно; це тестова ціль, не візуальна перевірка застосунку на iOS |
| Запуск на Samsung SM-X135F | Успішно; видимих помилок аварійного завершення немає |
| Xcode Debug build для iOS Simulator | Успішно (`xcodebuild`, iPhone 16 Pro Simulator) |
| iOS-запуск і скриншоти S01 Light/Dark | Успішно; застосунок встановлено й запущено, отримано два окремі скриншоти |

## Скриншоти

Для перевірки S01 розмір дисплея Android тимчасово задавався як 536 × 1164 px при щільності 213 dpi (приблизно 403 × 875 dp), щоб наблизити ширину до Figma portrait frame. Це планшетний пристрій із тестовим viewport, не телефон. Скриншоти мапи зроблено в тому самому viewport.

### Android — S01 Portrait, світла тема

![S01 Android — Light](images/xrnavi-android-s01-light-2026-10-24.png)

### Android — S01 Portrait, темна тема

![S01 Android — Dark](images/xrnavi-android-s01-dark-2026-10-24.png)

### Android — S01 Landscape, світла тема

![S01 Android Landscape — Light](images/xrnavi-android-s01-landscape-light-2026-10-24.png)

### Android — S01 Landscape, темна тема

![S01 Android Landscape — Dark](images/xrnavi-android-s01-landscape-dark-2026-10-24.png)

### iOS — S01 Portrait, світла тема

![S01 iOS — Light](images/xrnavi-ios-s01-light-2026-10-24.png)

### iOS — S01 Portrait, темна тема

![S01 iOS — Dark](images/xrnavi-ios-s01-dark-2026-10-24.png)

### iOS — S01 Landscape, світла тема

![S01 iOS Landscape — Light](images/xrnavi-ios-s01-landscape-light-2026-10-24.png)

### iOS — S01 Landscape, темна тема

![S01 iOS Landscape — Dark](images/xrnavi-ios-s01-landscape-dark-2026-10-24.png)

### Android — демонстраційна мапа, Collapsed

![Map Bottom Sheet — Collapsed](images/xrnavi-android-map-collapsed-2026-10-24.png)

### Android — демонстраційна мапа, Partial

![Map Bottom Sheet — Partial](images/xrnavi-android-map-partial-2026-10-24.png)

### Android — демонстраційна мапа, Expanded

![Map Bottom Sheet — Expanded](images/xrnavi-android-map-expanded-2026-10-24.png)

**Примітки:** iOS-скриншоти в цьому звіті підтверджують лише S01 у двох темах та орієнтаціях; мапа й стани Bottom Sheet підтверджені лише на Android. iOS Landscape отримано на iPhone 16 Pro Simulator з окремою збіркою, якій тимчасово дозволені лише Landscape-орієнтації. Це фактичний рендер застосунку, але не перевірка фізичного повороту чи стандартної конфігурації орієнтацій. Для підтвердження всіх екранів і станів на обох платформах потрібні окремі iOS-скриншоти мапи та Bottom Sheet.
