# XRNavi: адреси, транспорт, причина чорного launch-кадру та передача залишкових робіт

Дата: **27 жовтня 2026 року**.

> **Усі незавершені перевірки й доопрацювання заплановано виконати пізніше,
> після отримання наявним Apple Account правильного доступу до Team
> X9VB8434PD та development profiles для app і UI-test runner.**
> Це відкладені роботи, а не закриті дефекти чи підтвердження готовності релізу.
> Не всі залишкові питання технічно залежать від Apple Team: TalkBack і частина
> візуальної доступності відкладені до того самого наступного циклу організаційно.

Попереднє джерело:
[iOS Map — Remaining Gaps, 26.10.2026](iOS-Map-Verification-Remaining-Gaps-2026-10-26).
Цей звіт уточнює попередній відкритий висновок щодо чорного кадру.

## Підсумок

| Напрям | Підтверджений результат | Статус |
|---|---|---|
| Origin / Destination | Спільний збережуваний стан; результат записується в активне поле, очищення запиту не стирає підтверджені адреси | Реалізовано й перевірено |
| Транспорт / Preview | Єдиний легковий демопрофіль Mustang; вантажний/спеціальний профілі явно недоступні; зміна параметрів скидає Preview; справжня навігація не запускається | Реалізовано й перевірено |
| Чорний кадр Simulator | SplashBoard відхиляв неповністю підписаний launch-ресурс; повне ad-hoc підписування усуває системний fallback без зміни Splash | Причину встановлено; нові 4 cold-записи без відтворення |
| Фізичний iPad за X9 | Повторна спроба: `No Account for Team "X9VB8434PD"` для app і runner; потрібних development profiles немає | Заблоковано до доступу правильної Team |
| Реальне озвучення | TalkBack audio захоплено, але надійної оцінки оголошень немає; VoiceOver на X9 app не перевірений | Відкладено, не зараховано як pass |

## Що змінено в адресах і транспорті

`AddressSearchState` зберігає Origin, Destination, активну ціль і пошуковий
запит. Відкриття пошуку встановлює ціль до переходу; перемикання очищує лише
чернетку запиту. Вибір змінює тільки активну підтверджену адресу, скасування
не стирає іншу адресу. Додано common-state регресії та UI-прохід зі
скасуванням, перемиканням і поворотом під час пошуку.

Історичну аномалію «Origin CTA заповнила Destination» на актуальному source
не відтворено: базовий HEAD уже явно передавав Origin. Причину саме старого
спостереження не встановлено; не приписуємо її типовому Destination без доказу.

У реалізації немає гаражного списку чи реального маршрутизатора. Категорія
стосується демо-профілю, а не непомітного вибору іншої машини. Є лише Ford
Mustang GT, «Легкове», 1,4 м / 1,8 т. Інші категорії показують відсутність
сумісного профілю замість легкової картки з вантажною позначкою.

Зміна категорії чи підтвердженої адреси скидає актуальність Preview. Повернення
до «Легкове» вимагає нового явного Preview. Легкова CTA показує чесне
демо-попередження; вантажна категорія не отримує працюючої навігації.
Скасування пошуку без зміни підтверджених параметрів може зберегти попередній
Preview — це перевірена, а не випадкова поведінка.

## A — незалежно виконано

| Перевірка | Умови | Очікуваний / фактичний результат |
|---|---|---|
| Common Android | Host tests, UI-умови N/A | 12/12, 0 failures/errors/skipped |
| Common iOS | iosSimulatorArm64Test, UI-умови N/A | 12/12, 0 failures/errors/skipped |
| Android Debug | App 1.0, versionCode 1 | APK успішно зібрано |
| Фізичний Android touch | Samsung SM-X135F, Android 16/API36; font_scale 1.0; Light → внутрішня Dark; Portrait/Landscape; Search/IME та стани панелі | 11 checkpoints: адреси, Preview, недоступний вантажний профіль, поворот/тема/фон, новий Preview, чесна демо-CTA. Погоджене тимчасове вимкнення TalkBack завершено відновленням |
| iPhone Light UI | iPhone 16 Pro Simulator, iOS 18.6/22G86; Light, Large; Portrait/Landscape; клавіатура, Collapsed/Partial/Expanded | 3/3: адресний контракт, пошук/клавіатура, транспорт/Preview/фон/тема |
| iPad Light UI | iPad Pro 13-inch M4 Simulator, iOS 18.6/22G86; Light, Large; обидві орієнтації; Search і Collapsed Preview/Map | 1/1: Origin CTA, перемикання, скасування, поворот, зміна адрес |
| iPhone Dark/max UI | iPhone 16 Pro Simulator, iOS 18.6/22G86; Dark, accessibility-extra-extra-extra-large; обидві орієнтації, клавіатура, рівні панелі | 2/2; фактичне збільшення шрифтів видно на PNG, але весь layout не оголошено бездефектним |
| Нові cold-записи | iPhone 16 Pro та iPad Pro M4 Simulator, iOS 18.6/22G86; окремо Light/Dark; Portrait, Large; панель N/A | Усі 4: SpringBoard → штатний LaunchScreen → SignIn; попередній суцільний чорний fallback не відтворився |

У Dark/max залишилися візуальні застереження: тісний верхній рядок і скорочені
нижні підписи. Один keyboard/landscape attachment є перехідним повернутим
кадром і не доводить усталений layout. Ці питання не приховано успіхом XCTest.

## Причина чорного launch-кадру

Початкові cold-записи виконувалися зі збіркою `CODE_SIGNING_ALLOWED=NO`.
Її Mach-O мав linker ad-hoc signature, але bundle не мав повного resource seal.
Наявність compiled storyboard і правильних кольорів сама по собі не
гарантувала, що системний SplashBoard міг їх використати.

Журнали **часу початкових записів** iPhone та iPad містять:

1. `Resource validation error: Security error -67056` при читанні
   `LaunchScreen.storyboardc/launch-vc-view-launch-view.nib`.
2. `Snapshot generation resulted in an error with code: 11`.
3. `bad launch image until it is updated`.
4. Відмову наступних snapshot requests через `denylisted`.

Контроль без змін вихідного коду:

| Контроль | Факт |
|---|---|
| Linker-signed bundle, новий ID, перший і повторний cold запуск | Чорний fallback і та сама помилка SplashBoard |
| Ті самі ресурси з повним ad-hoc resource seal | Штатна заставка в обох cold запусках |
| Linker-signed bundle, процес зупинено на `_dyld_start` | Чорний екран уже до виконання коду app |
| **Той самий bundle ID**, оновлено лише повним ad-hoc підписом | На `_dyld_start` правильна заставка; dylib, assets, Info.plist і storyboard не змінено |

`codesign --verify --deep --strict` для несправної copy повертає
`code has no resources but signature indicates they must be present`;
повністю підписані copies проходять перевірку.

Це локалізує причину до системної генерації launch snapshot із відхиленого
ресурсу, а не до першого Compose-кадру чи неправильного Light/Dark кольору.
Кеш/denylist зберігав наслідок до оновлення app; саме початкове відхилення
ресурсу встановлено журналами й контрольним порівнянням.

**Продуктовий Splash не змінювали.** Не додано кольорових обходів, таймерів,
другої Compose-заставки чи утримання LaunchScreen. Для наступних доказів слід
використовувати штатне Simulator ad-hoc signing і перевіряти resource seal,
а не вимикати signing. Фізичний X9 launch ще не підтверджений.

### Опубліковані медіадокази

Це посилання на файли, опубліковані разом із цією wiki-сторінкою, не локальні
шляхи. У кожному записі recorder був готовий на SpringBoard до старту процесу.
Кеши не скидали; теми Simulator після перевірок повернуто.

| Умови | Запис | Контактний аркуш |
|---|---|---|
| iPhone Light, Portrait, Large | [Відео](https://raw.githubusercontent.com/wiki/vsvictor/XRNavi/images/verification-2026-10-27/retry-iphone-light-cold.mp4) | [Кадри](https://raw.githubusercontent.com/wiki/vsvictor/XRNavi/images/verification-2026-10-27/retry-iphone-light-cold-contact.png) |
| iPhone Dark, Portrait, Large | [Відео](https://raw.githubusercontent.com/wiki/vsvictor/XRNavi/images/verification-2026-10-27/retry-iphone-dark-cold.mp4) | [Кадри](https://raw.githubusercontent.com/wiki/vsvictor/XRNavi/images/verification-2026-10-27/retry-iphone-dark-cold-contact.png) |
| iPad Light, Portrait, Large | [Відео](https://raw.githubusercontent.com/wiki/vsvictor/XRNavi/images/verification-2026-10-27/retry-ipad-light-cold.mp4) | [Кадри](https://raw.githubusercontent.com/wiki/vsvictor/XRNavi/images/verification-2026-10-27/retry-ipad-light-cold-contact.png) |
| iPad Dark, Portrait, Large | [Відео](https://raw.githubusercontent.com/wiki/vsvictor/XRNavi/images/verification-2026-10-27/retry-ipad-dark-cold.mp4) | [Кадри](https://raw.githubusercontent.com/wiki/vsvictor/XRNavi/images/verification-2026-10-27/retry-ipad-dark-cold-contact.png) |
| Контроль linker-signed, iPhone Light | [Відео](https://raw.githubusercontent.com/wiki/vsvictor/XRNavi/images/verification-2026-10-27/retry-paired-linkersigned-first.mp4) | [Кадри](https://raw.githubusercontent.com/wiki/vsvictor/XRNavi/images/verification-2026-10-27/retry-paired-linkersigned-first-contact.png) |
| Контроль sealed ad-hoc, iPhone Light | [Відео](https://raw.githubusercontent.com/wiki/vsvictor/XRNavi/images/verification-2026-10-27/retry-paired-sealed-first.mp4) | [Кадри](https://raw.githubusercontent.com/wiki/vsvictor/XRNavi/images/verification-2026-10-27/retry-paired-sealed-first-contact.png) |

Додатково: [чорний екран на dyld_start](https://raw.githubusercontent.com/wiki/vsvictor/XRNavi/images/verification-2026-10-27/retry-linkersigned-precode.png)
та [заставка після оновлення підпису того самого ID](https://raw.githubusercontent.com/wiki/vsvictor/XRNavi/images/verification-2026-10-27/retry-same-id-sealed-precode.png).
Ці два screenshots інструментовані; вони доводять фазу, не природну тривалість.
[Публічний маніфест](https://raw.githubusercontent.com/wiki/vsvictor/XRNavi/images/verification-2026-10-27/published-artifacts.json)
містить повні SHA-256 опублікованих файлів і умови збірок.
Повні XCTest bundles, акустичні probes та сирі системні логи залишилися локально;
їх публікація цим звітом не заявляється.

## Account Team: точний блокер

Одна повторна фізична `build-for-testing -allowProvisioningUpdates` спроба з
явним `DEVELOPMENT_TEAM=X9VB8434PD` знову завершилася:

- `No Account for Team "X9VB8434PD"` для app і UI-test runner;
- немає development profile для `com.mobilespace.xrnavi.XRNaviX9VB8434PD`;
- немає development profile для `com.mobilespace.xrnavi.iosAppUITests.xctrunner`.

Фізичний iPad mini A17 Pro підключений і paired, iOS 27.0.1/24A446,
Developer Mode увімкнений. Наявний Xcode Account показує лише Personal Team YP.
Нових X9 app/runner немає, тому їх TeamIdentifier, application-identifier
і підписи не можуть бути підтверджені. Старий YP app не зараховується як X9.

Власник має забезпечити **наявному Account** членство й provisioning permissions
X9, прийняте запрошення, профілі app/runner і реєстрацію iPad за потреби.
Після оновлення доступу слід звірити target-level DEVELOPMENT_TEAM: на початку
повторного циклу він знову розв'язувався в YP; ці сторонні зміни не перезаписані.
Повторного додавання Account або заміни X9 на Personal Team не виконували.

## B — результати користувача

Нових підтверджених результатів фактичного проходження чи прослуховування
від користувача немає. Дозволи на перевірки не є доказами її успіху.

## C — історичні результати

Попередні спостереження з wiki 26.10 і старі YP фізичні запуски залишаються
історичними. Початкові чотири чорні записи існують; їхню причину уточнено
новою діагностикою, а не приховано заміною відео.
22 історичні медіапосилання джерела окремо повертали HTTP 200 у попередньому
циклі. Це не автоматичний доказ доступності нових медіа.

## D — відкладено до наступного циклу після правильної Team

| Залишкова робота | Критерій завершення |
|---|---|
| X9 app і runner на фізичному iPad | Обидва готові artifacts мають правильні TeamIdentifier/application-identifier та development signing; не YP |
| Фізичний Map прохід | Origin/Destination, перемикання/скасування, поворот, тема, клавіатура, background/foreground, Preview invalidation |
| Фізичний cold launch | Запис до запуску процесу; Light/Dark; збірка та SHA-256; відокремлення від Simulator результатів |
| VoiceOver | Фактичні оголошення, порядок фокусу, результати адрес, транспорт, CTA/повернення, панель без точного drag, прихований контент |
| TalkBack | Такі самі акустичні й навігаційні критерії на Android; увімкнений сервіс і дерево не є заміною |
| Dark/max Dynamic Type | Усталений landscape/keyboard layout; верхній рядок і нижні підписи; не перевідкривати вже закриті картки без нової регресії |
| Історична Origin аномалія | Відтворити на ідентифікованому артефакті, якщо з'явиться знову; не приписувати стару причину без доказу |

TalkBack був enabled/bound до й після автономних probes. Отримано реальний
цифровий output audio із відео без мікрофона та зовнішнього speech API.
Offline Whisper не дав надійної транскрипції, тому якість оголошень не
зарахована. Системний Samsung TTS default locale en_US — контекст можливої
мовної невідповідності, не доведена причина. Налаштування читачів не змінювали.
VoiceOver на iPad залишається enabled, X9 acoustic прохід не виконано.

## Передача для Figma — запит наступного пакета завдань

> **Повідомлення для Figma / дизайн-команди**
>
> Поточний цикл XRNavi завершено в доступному середовищі. Усі незавершені
> перевірки та доопрацювання відкладено до отримання правильного доступу
> Apple Account до Team X9VB8434PD і профілів app/runner.
>
> Щойно доступ буде надано й підтверджено наступною перевіркою, потрібно
> одразу повідомити Figma та запросити завдання для всіх незакритих пунктів
> таблиці D. Просимо сформувати пріоритетний пакет із конкретними
> сценаріями, умовами пристрою/теми/тексту та критеріями приймання.
>
> Окремо включити фізичний iPad Map/cold launch, реальне VoiceOver/TalkBack
> озвучення та фокус, non-drag дії панелі й залишковий Dark/max layout.
> Не включати нові продуктові екрани, SDK або справжню навігацію без окремого
> погодження. Причина чорного Simulator fallback уже встановлена; не
> призначати випадкове перефарбування Splash чи таймер як виправлення.

**Статус доставки:** handoff опубліковано на wiki для передачі Figma.
Прямого каналу повідомлень або запиту завдань до Figma в поточному
інструментарії немає; отримання цього повідомлення Figma не підтверджене.
Фонового спостереження за Apple Account немає: тригером є повідомлення про
наданий доступ і наступна перевірка, а не обіцянка автономного моніторингу.

## Ідентифікація та межі публікації

Source HEAD: `65c92efe2b726d204eae66d69a2d3ed3978a6a6b`.
Код перевірявся з **брудного дерева**; лише commit SHA недостатньо.
Кодові зміни основного репозиторію не закомічені й не pushed у цьому циклі.
Wiki має окремий publication commit, який не є build commit.

| Перевірений артефакт | SHA-256 |
|---|---|
| Android APK | `4df0b88c330d30cd7681c86ed83484560da09598c5c173cc59435feacf42ab8c` |
| Фінальний Simulator executable | `0d0fae9837cdde5840b626c27a374ebfd3e3e12d4c8c9fd360cfe69f93bda8f5` |
| Фінальний Simulator code dylib | `5676f669bb1e3438836425a9088da140ef3d353f95f97c8c1e624d13407929ab` |
| Фінальний Simulator Assets.car | `09e9dd940b87a3454e83102540dab4929a6dd9bbe370bbf32516e89b3b10359f` |
| UI-test binary | `47627666ea6904d21d801e448a89ecae11e37282f79cea2df2b05c72c36a38b4` |

Повні хеші опублікованих медіа — у linked publication manifest.
Секрети, credentials, профілі та матеріали підписування не публікуються.
Локальний детальний звіт: `docs/verification-2026-10-27.md`; він містить
додаткові журнали невдалих probes та первинну хронологію, але до публічної
сторінки не приписано доступність локальних session paths.
