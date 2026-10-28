# S07/S08: точні ресурси та візуальна перевірка — 2026-10-28

Попередня сторінка: [S07-S08 Figma Final Geometry](S07-S08-Figma-Final-Geometry-2026-10-28).
Продуктовий код і ресурси в цьому пакеті **не змінювалися**.

## Ідентифікація збірки
- HEAD `65c92efe2b726d204eae66d69a2d3ed3978a6a6b`, робоче дерево **брудне** (34 локальні записи, не закомічені). Одного SHA недостатньо.
- iOS Debug-simulator, `XRNavi` SHA-256 `b753e38fef07fd7f591e225276036eb6f6ffaf82e09391cf4d67be3a0934a411`.
- Android debug APK SHA-256 `c2c6229bf6a6fe7cfa18949216a781cc7aacf612622031e7c686912075f98a50`.
- Локальні /tmp-артефакти (xcresult, вкладення) **не є публічними посиланнями**; медіа до wiki не додавалися.

## A — виконано в цьому циклі
- iOS UI (`testFigmaVariantMatrix`, `testLandscapeProfileGarageScrolling`): iPhone 16 Pro і iPad Pro 11" M4, iOS 18.6, застосунок Light/Dark при системній Light, VoiceOver вимкнено, content size L. По 2 тести на пристрій: 2 passed, 0 failed, 0 skipped.
- Спільні тести Android host: 52 tests, 0 failures, 0 errors, 0 skipped.
- Android `assembleDebug` та компіляція iOS simulator Kotlin — успішно.
- **QoS/priority-inversion warning відтворюється** на обох симуляторах (`com.apple.runtime-issues`, Hang Risk, `dispatch_semaphore_wait`, User-interactive QoS чекає потік без QoS). Символікований стек: main-thread Compose draw → `TextStringSimpleNode#draw` → Skia `ParagraphImpl::paint` → `SkStrikeCache::findOrCreateStrike`. Джерело — внутрішнє малювання тексту Skia/Compose; причину в коді XRNavi не встановлено, виправлення не робилося. Не можна стверджувати «нуль warnings» ні для цього, ні для попереднього прогону. Release-поведінка не перевірялась.

## B — повідомлено користувачем
Нових результатів немає.

## C — історичні
Android перевірявся лише в Portrait (Samsung SM-X135F, Pixel 7 AVD P/L раніше); попередні iOS-матриці тем при системній Light. Ці результати не доводять інші конфігурації.

## D — не виконано / заблоковано
- **Точне hero-фото S08 і точні векторні іконки S07/S08 не отримано.** Локальний Figma MCP: `get_screenshot`/metadata/variables працюють, `get_design_context` і `tools/list` дають timeout; прямий виклик повертає лише знімок усього екрана, що не є ресурсом. Потрібно надати: оригінальне фото S08 (Light/Dark варіанти) та експорт SVG/PDF іконок відповідних блоків S07/S08. Поточні іконки — власні ImageVector-наближення, не точний експорт; ліцензія ресурсів не підтверджена.
- Числовий/overlay pixel-diff **не виконано**: viewport не збігаються (Figma tablet 1120×768 проти iPad 834×1210/1210×834; iPhone native safe area ≈62 проти 48 у Figma). Порівняння лишається ручним, без заяв про pixel-perfect.
- Відкладено: P0–P4, фізичні X9, VoiceOver/TalkBack, Dark/max, права на фото/шрифти, готовність релізу.
