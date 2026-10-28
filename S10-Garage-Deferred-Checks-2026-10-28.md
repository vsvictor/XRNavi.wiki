# S10 Garage — повторна перевірка та відкладені задачі

Дата: 28.10.2026. Цей звіт доповнює реалізацію локального гаража S10 та
повторну перевірку попередніх D-пунктів. **P0–P4, фізичні X9-перевірки й
реальні VoiceOver/TalkBack залишаються відкладеними.** Це не оцінка
готовності релізу.

## Результат

Гараж використовує один спільний демопрофіль Ford Mustang GT. Фільтр
«Вантажне» показує порожній стан і не видає Mustang за сумісне авто.
Гараж відкривається з основної навігації та профілю. UI-регресії
підтвердили збереження Map addresses і preview при навігації до гаража;
сам гараж не змінює транспорт без явного вибору профілю.

## A — незалежно виконано цього циклу

| Перевірка | Умови | Результат |
|---|---|---|
| Повний UI-клас iOS | iPhone 16 Pro Simulator, iOS 18.6 build 22G86, Large, VoiceOver вимкнений | 7 пройшли, 0 failures, 0 errors, 0 skipped |
| Варіантна матриця iPad | iPad Pro 11-inch (M4) Simulator, iOS 18.6 build 22G86, Large, VoiceOver вимкнений | 1 пройшов, 0 failures, 0 skipped; S07/S08 light/dark, portrait/landscape |
| Фізичний Android runtime | Samsung SM-X135F, Android 16/API 36, build `BP4A.251205.006.X135FXXS5BZI3`; 800×1340 px portrait / 1340×800 landscape; density 213 dpi; font scale 1.0; TalkBack вимкнений | Гараж перевірено у Light і Dark в обох орієнтаціях; підтверджено порожню вантажну категорію та вхід із профілю |
| Робоче дерево | HEAD `30be278edb7538f219f95400c8513d109ad931bc`, є локальні зміни | Під час цього циклу код не редагувався; `git diff --check` успішний |

Повний iPhone UI-клас містив `testFigmaVariantMatrix`,
`testGarageFilterSelectionAndMapPreviewAreIndependent`,
`testGarageNavigationEmptyCategoriesAndHonestUnavailableActions`,
`testLandscapeProfileGarageScrolling`,
`testMapPreviewAndPanelSurviveProfileSettings`,
`testProfileSettingsThemesRotationAndPersistence` та
`testSearchKeyboardAndAuthReturnPaths`. Усі сім завершилися успішно.

Android-прохід на фізичному планшеті підтвердив видимі labels, Mustang у
категорії легкових, відсутність сумісного профілю для вантажної категорії,
перехід до Garage з профілю, теми й компонування в Portrait/Landscape.
Скріншоти — незмінені captures без resize/crop:

| Умова | Доказ |
|---|---|
| Light, Portrait | ![Android garage light portrait](images/s10-garage-verification-2026-10-28/android-sm-x135f-light-portrait.png) |
| Dark, Portrait | ![Android garage dark portrait](images/s10-garage-verification-2026-10-28/android-sm-x135f-dark-portrait.png) |
| Light, Landscape | ![Android garage light landscape](images/s10-garage-verification-2026-10-28/android-sm-x135f-light-landscape.png) |
| Dark, Landscape | ![Android garage dark landscape](images/s10-garage-verification-2026-10-28/android-sm-x135f-dark-landscape.png) |
| «Вантажне»: порожній стан | ![Android empty truck category](images/s10-garage-verification-2026-10-28/android-sm-x135f-empty-truck-filter.png) |
| Garage з профілю | ![Android profile to garage](images/s10-garage-verification-2026-10-28/android-sm-x135f-profile-to-garage.png) |

SHA-256 цих шести PNG наведені нижче; це публічні докази в цій wiki після
публікації сторінки та медіафайлів.

## Збірка й ідентифікація

- Тестований iOS app executable у iPhone та iPad Simulator:
  SHA-256 `8c4a05677b6541ec82b07d508adb80dbff690bc1a456850bc4a1e6a94c1f365d`.
- Android Debug APK, встановлений для runtime-проходу:
  SHA-256 `ae738975bba24d676da0cd1f1c227a4f437f3ceeb5dfc9ffd7cc396c42761ea0`.
- Перед runtime-перевіркою на SM-X135F було встановлено APK з цією
  ідентичністю. Після проходу відновлено попередній APK, SHA-256
  `7c444cd1666c5d47a9bbbbd3d59c05a9657f57c60e4d435c953ac32e4b853aee`.
  Перед відновленням дані застосунку не очищалися; завершальний стан
  повернено до SignIn. Відновлено системні rotation/accessibility settings
  та тему застосунку «Як у системі».
- Перевірений runtime не ідентифікується лише HEAD: робоче дерево було
  брудним із незакоміченими S10-змінами та іншими попередніми локальними
  матеріалами. Секрети, їхній вміст і підписувальні матеріали до звіту
  не включено.
- XCTest bundles збережені локально:
  `/tmp/xrnavi-s10-D-full-20261028.xcresult` та
  `/tmp/xrnavi-s10-D-ipad-matrix-20261028.xcresult`. Вони не є публічними
  доказами; таблиця та PNG вище — опубліковані докази.

## Runtime warnings

Повний iPhone UI-прогін повідомив 0 runtime warnings. У iPad matrix є одне
QoS попередження: потік із `User-interactive` QoS очікував через
`dispatch_semaphore_wait` на потік без визначеного QoS. Воно відтворилося
в цьому iPad-прогоні, але коренева причина в XRNavi не встановлена.
Жодних threading-змін не робилося; попередження лишається відкритою
діагностичною задачею.

У симуляторах зафіксовано VoiceOver вимкненим і content size Large. Це
звичайні touch/UI automation прогони, а не аудіювання VoiceOver. Android
TalkBack був встановлений, але вимкнений; реальні accessibility-фокуси та
озвучення не перевірялися. Знімки accessibility tree не замінюють такої
перевірки.

## B — повідомлено користувачем

Нових ручних результатів від користувача в цьому циклі немає.

## C — попередні результати

У попередньому циклі спільні тести й Android Debug build дали 112 target
executions без failures/errors/skips; APK мав SHA-256
`ae738975bba24d676da0cd1f1c227a4f437f3ceeb5dfc9ffd7cc396c42761ea0`.
Ці спільні тести й Android build цього циклу повторно не запускалися.
Поточні свіжі результати — дві таблиці симуляторів та фізичний Android
runtime-прохід вище.

## D — відкладено / не перевірено

- Реальна окрема перевірка VoiceOver і TalkBack: порядок фокусу, фактичні
  оголошення, Origin/Destination, результати пошуку, транспорт, доступне
  розгортання/згортання панелі, CTA, попередження, повернення та відсутність
  фокусу на прихованому вмісті.
- Фізична X9-перевірка на iPad mini: потрібні доступ команди `X9VB8434PD`
  та коректні development profiles для app і UI-test runner. Не змінювати
  Team і не повторювати provisioning, доки власник команди не надасть
  доступ/профілі.
- Ліцензійні права та повне походження фото/шрифтів, а також походження
  navigation PNG — окремо від перевіреного збігу байтів ресурсів.
- Root cause повторного QoS/`dispatch_semaphore_wait` warning.
- P0–P4, інші раніше відкладені сценарії та оцінка release readiness.
- iOS фізичний runtime, максимальний Dynamic Type для S10 та повна
  комбінаційна матриця системної/внутрішньої тем, пристроїв, розмірів тексту
  й орієнтацій поза явно вказаними вище.

Цей статус не означає, що решта сценаріїв тестів провалилися; вони
просто не виконувалися в цьому циклі.

## Передання Figma / backlog

**Дія для власника Figma/backlog:** усі перелічені в секції D пункти мають
бути заведені або збережені як окремі задачі зі статусом **«Відкладено»**.
Не позначати їх завершеними за результатами цього звіту. P0–P4 і release
readiness також залишаються відкладеними. Цей звіт є явним переданням
запиту; у доступному середовищі немає інструмента для створення задач або
коментаря безпосередньо у Figma, тому факт зміни Figma backlog тут не
заявляється.

Питань до Figma щодо ресурсів або геометрії в цьому S10/D пакеті немає.

## SHA-256 опублікованих скриншотів

| PNG | SHA-256 |
|---|---|
| `android-sm-x135f-light-portrait.png` | `0c0481d4d6fba51c850c22c90d8510d43da878eb6efd2b390a8963ce9b5c433f` |
| `android-sm-x135f-dark-portrait.png` | `6513e4c85d05cd43d9716f7b92af02f1081d5d8378ea4674e9e3fb3d622862e6` |
| `android-sm-x135f-light-landscape.png` | `23abdbfc0430fed385f294052b6bcbcbe6dfecbc15edabfd31970eda730ca19e` |
| `android-sm-x135f-dark-landscape.png` | `d5314b47ce7ab135e369fcbc55581a2f67b47086fe93c4d15dc97de144bcf586` |
| `android-sm-x135f-empty-truck-filter.png` | `8099142e039d56e1751264fe297f9f6669423d9e5c8b3213372d801fb40c29d7` |
| `android-sm-x135f-profile-to-garage.png` | `b399e3bc87ea200268b1bc34ffde5165470c721065817bf01b5591845deadc7c` |

Коміт цього wiki-звіту фіксує лише звіт і його скриншоти; він не комітить
зміни коду в основному репозиторії XRNavi.
