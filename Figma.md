Welcome to the XRNavi wiki!

## Етап 2.1 — S01: звіт перевірки

**Дата:** 21 жовтня 2026 року

**Пристрій Android:** Samsung SM-X135F, Android 16

**Пристрій iOS:** iPad mini (A17 Pro), iPadOS 27.0.1

### Що змінено

- Додано оригінальні темні й світлі JPEG Mustang як локальні ресурси Compose Multiplatform. Вони не завантажуються мережею під час роботи застосунку; зображення кадруються без розтягування.
- Додано точний знак Orbit для обох тем як спільний Compose `ImageVector`, перенесений з оригінальних SVG зі збереженням `viewBox`, кольорів, контурів і товщини штрихів.
- Текстова підкладка залишена окремим шаром: світла для світлої теми й темна для темної.
- Текстові символи пошти та видимості пароля замінені на векторні іконки.
- Android системні індикатори налаштовані під тему; безпечні відступи й клавіатурні insets застосовуються до вмісту екрана.
- Збережено раніше реалізовані межі пароля: він лишається лише у ViewModel в оперативній пам’яті; серверна авторизація та суміжні сценарії не підключалися.
- Для iOS явно задано фабрику `XrnaviLoginViewModel`: стандартна фабрика lifecycle на iOS завершувала Compose-запуск помилкою `Factory.create(String, CreationExtras) is not implemented`.

### Результати перевірки

| Платформа / конфігурація | Результат |
|---|---|
| Android — Light, Portrait | Зібрано, встановлено й запущено на SM-X135F; скриншот отримано |
| Android — Light, Landscape | Зібрано, встановлено й запущено на SM-X135F; скриншот отримано |
| Android — Dark, Portrait | Зібрано, встановлено й запущено на SM-X135F; скриншот отримано |
| Android — Dark, Landscape | Зібрано, встановлено й запущено на SM-X135F; скриншот отримано |
| Android — клавіатура й прокручування | Перевірено на планшеті: клавіатура відкривається, форму можна прокрутити до кнопки входу |
| Android — телефон | Не перевірено на телефоні або емуляторі; результати планшета не вважаються перевіркою телефона |
| iOS — спільна збірка | `compileKotlinIosArm64` і `compileKotlinIosSimulatorArm64` успішні |
| iOS — застосунок на iPad | Debug-застосунок зібраний і підписаний; встановлений та запущений на iPad mini (A17 Pro). Перевірено відображення S01 у двох темах і двох орієнтаціях; отримано 4 скриншоти |
| Спільні тести | `:shared:allTests` успішні |

Збірка виконувалася з увімкненою Gradle-інтеграцією Xcode (`OVERRIDE_KOTLIN_BUILD_IDE_SUPPORTED=NO`) та підписуванням Apple Development. Після усунення нестачі місця підписаний застосунок успішно зібрався; запуск на iPad виявив і допоміг виправити несумісність фабрики ViewModel, після чого екран відкривався та залишався активним.

### Скриншоти Android-планшета

**Light**

![Android tablet — Light, Portrait](images/xrnavi-android-tablet-light-portrait.png)

![Android tablet — Light, Landscape](images/xrnavi-android-tablet-light-landscape.png)

**Dark**

![Android tablet — Dark, Portrait](images/xrnavi-android-tablet-dark-portrait.png)

![Android tablet — Dark, Landscape](images/xrnavi-android-tablet-dark-landscape.png)

### Скриншоти iPad mini (A17 Pro)

**Light**

![iPad — Light, Portrait](images/xrnavi-ipad-light-portrait.png)

![iPad — Light, Landscape](images/xrnavi-ipad-light-landscape.png)

**Dark**

![iPad — Dark, Portrait](images/xrnavi-ipad-dark-portrait.png)

![iPad — Dark, Landscape](images/xrnavi-ipad-dark-landscape.png)

### Що залишається неперевіреним

- Телефонні Portrait/Landscape-компонування на телефоні або емуляторі.
- Збереження введення після повороту й перестворення Activity у фінальному прогоні.
- Введення тексту та доступність кнопки входу з відкритою клавіатурою на iPad; клавіатурний сценарій перевірено лише на Android-планшеті.
- Фінальне піксельне порівняння всіх компонентів з відповідними фреймами Figma.

Етап 2.1 не позначено завершеним.
