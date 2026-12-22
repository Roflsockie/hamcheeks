# Библиотека решений Hamcheeks (для агентов, без импровизации)

Дата: 2026-12-22. Правило Ogi: каждый элемент игры делаем по готовому решению с источником, а не придумываем на ходу. Перед любой задачей агент читает нужный раздел и берёт код и приёмы оттуда.

## 1. Хомяк (вид сверху, вектор, анимация)

Основа: `docs/ART-HAMSTER.md` (коммит cf28810) и референс Ogi `files/Gemini_Generated_Image.jpeg` (пять хомяков). Стиль и расположение частей строго как на референсе.

Готовое решение для веба: inline SVG + JS-трансформации по частям. Это тот же принцип, что в скелетной анимации Spine/DragonBones/Rive, но без библиотек. Каждая часть `<g>` со своим id, трансформации через `setAttribute('transform', ...)` или `style.transform`.

Приёмы:
- Плавные кривые: Path2D/`<path d="M... C... Q...">` с Безье, не ломаные многоугольники.
- Пружина для отдачи и покачивания: `v += (target - x) * k * dt; v *= exp(-damping * dt); x += v * dt;` (k ~ 120-200, damping ~ 8-12).
- Инерция поворота: угол тела догоняет угол прицела с отставанием: `bodyAngle += (aimAngle - bodyAngle) * min(1, 10*dt)`.
- Шаги лапок: фаза `phase += speed * dt`, смещение `sin(phase)` и `sin(phase + PI)` для противоположных лапок.
- Дыхание: `scale = 1 + 0.025 * sin(t * PI)`.
- Моргание: раз в 3-6 с опускать веки на 0.12 с (ease), потом открыть.
- Глаза следят за целью: зрачок сдвигается к прицелу на 1-2 px внутри глаза.
- Усы и хвост: фаза с разной частотой: `rot = maxA * sin(t * freq + phase)`.
- Скины: CSS-переменные цветов на корне SVG.

## 2. Ядро Zuma: готовый MIT-шаблон

Источник: https://github.com/nexu-io/opengame/tree/main/templates/games/zuma-marble-blast (MIT, provenance.json). Файлы:
- `src/config.js` (41 строка): BOARD (размеры, launch, radius 13, spacing 27, projectileSpeed 1050, recoilSpeed 205), PALETTE из 5 цветов, LEVELS из 10 уровней: `speed`, `visible`, `sequence`, `route`.
- `src/game.js` (329 строк): вся логика цепочки, выстрела, совпадений, каскадов, победы и проигрыша. Готова к переносу.
- `src/renderer.js` (512 строк): отрисовка земли, тропы, шаров, черепа-финиша, заставки-пушки, частиц и цифр очков.
- `src/main.js` (207 строк): ввод мыши, тача, клавиатуры, HUD, игровой цикл.
- `src/audio.js`, `src/sdk.js`: звук и оболочка, нам не нужны.

Лицензия MIT: при переносе кода в `index.html` добавить в файл строку `Portions from nexu-io/opengame zuma-marble-blast, MIT License`.

### 2.1 Тропа (buildTrack, game.js)

Сплайн Catmull-Rom по точкам `route`, 24 отрезка на сегмент, длина накапливается в `s`. Функция `at(distance)` бинарным поиском находит точку и касательную `tx, ty` на расстоянии `s` вдоль тропы.

```js
const points = [{ x: route[0][0], y: route[0][1], s: 0 }];
for (let i = 0; i < route.length - 1; i++) {
  const a = route[Math.max(0, i - 1)], b = route[i], c = route[i + 1], d = route[Math.min(route.length - 1, i + 2)];
  for (let step = 1; step <= 24; step++) {
    const t = step / 24;
    const spline = (j) => b[j] + 0.5 * t * (c[j] - a[j] + t * (2 * a[j] - 5 * b[j] + 4 * c[j] - d[j] + t * (3 * (b[j] - c[j]) + d[j] - a[j])));
    const x = spline(0), y = spline(1), previous = points.at(-1);
    points.push({ x, y, s: previous.s + Math.hypot(x - previous.x, y - previous.y) });
  }
}
// at(distance) -> { x, y, tx, ty } бинарным поиском по s
```

### 2.2 Цепочка и движение (load, moveChain)

Каждый шар: `{ color, s }`. Начальные позиции: `s = (i + visible - all.length + 1) * spacing`. Движение: все шары едут вперёд на `speed * dt`, каждый не ближе `spacing` к предыдущему (`Math.max(target, ball.s - recoilSpeed * dt)`), поэтому при сдвиге цепочка сжимается мягко.

### 2.3 Выбор цвета (pickColor)

Сначала ищем среди видимых шаров пары одинакового цвета рядом (`s` разница <= spacing + 0.15). Если пары есть, новый цвет берём из пар, иначе из всех видимых. Игрок всегда получает полезный цвет.

### 2.4 Выстрел и попадание (fire, moveShot)

Снаряд: `{ x, y, dx, dy, color }`, скорость 1050, старт на `launch + dir * 54`. Попадание считается swept-коллизией: для каждого шара ищем точку входа луча в круг радиуса `radius * 1.8`, берём ближайшую в пределах хода за кадр. Сторону определяем по скалярному произведению относительно касательной тропы: `side = (hitX - point.x) * tx + (hitY - point.y) * ty`; вставка до или после шара. Потом соседям справа раздвигаем `s` не меньше spacing.

### 2.5 Совпадения и каскады (removeMatch)

Ищем непрерывную группу того же цвета рядом (разрыв > spacing + 0.15 не соединяет). Если >= 3, удаляем через `splice`, начисляем `100 * глубина`, ставим метку `link = depth + 1` соседу справа. В `moveChain` метка проверяется при сжатии: когда сосед подъехал, срабатывает каскад с глубиной +1. Если цвета игрока/следующего исчезли с поля, они заменяются через pickColor.

### 2.6 Победа и поражение

Победа: `chain.length === 0`. Поражение: `chain.at(-1).s >= track.length` (последний шар дошёл до конца).

## 3. Уровни

Готовый формат и 10 примеров маршрутов в `config.js` шаблона: массив `LEVELS` с `name`, `speed` (30..65), `visible` (22..31), `sequence` (строка цифр цветов) и `route` (точки сплайна). Для Hamcheeks наши уровни кладём в `levels/pack-01.js` с `Hamcheeks.registerPack([...])` по 10 штук, как описано в `docs/PLAN.md` и `docs/GAME-DESIGN.md`. Координаты пересчитать под нашу логическую сетку 1280x720 (canvas масштабируется под окно).

## 4. Отрисовка шаров-зёрнышек (renderer.js, marbleSprite)

Готовый спрайт-шарик 72x72: радиальный градиент от блика к основе и тёмному краю, тень, два блика, значок внутри (`diamond`, `sun`, `leaf`, `wave`, `ring`). Для Hamcheeks шары это зёрнышки или орешки, цвета и значки можно взять из шаблона как есть или перекрасить в тёплые: медовый, изумрудный, ореховый, ягодный, голубой.

```js
const glass = ctx.createRadialGradient(14, 12, 1, 19, 20, 15);
glass.addColorStop(0, light); glass.addColorStop(0.35, base); glass.addColorStop(0.73, base); glass.addColorStop(1, dark);
ellipse(ctx, 18, 21, 15, 13, "#0006");
ellipse(ctx, 18, 17, radius, radius, glass);
ellipse(ctx, 13.5, 10, 5.4, 2.3, "#fff9", -0.49);
ellipse(ctx, 10.7, 12, 1.45, 1.45, "#fffe");
```

## 5. Анимация выстрела, частицы и очки (renderer.js)

- Отдача пушки: `kick = 1`, каждый кадр `kick = max(0, kick - dt * 8)`, сдвиг на `-kick * 7`.
- След снаряда: 4 эллипса с alpha `(5-n)*0.09` позади по направлению `-dx*n*8`.
- Частицы при выстреле: 6 штук, разлёт `dx*95 - dy*spray`, жизнь 0.22-0.32 с.
- Кольцо при вставке: радиус растёт `13 + (duration - life) * 133`, alpha по остатку.
- Частицы при совпадении: 8 на каждый шар, скорость 40-235, гравитация `p.vy += 230 * dt`, ромбики со цветом шара.
- Всплывающие очки: `+amount` поднимается на 46 px/с, комбо `COMBO xN` при глубине > 1.
- Тряска экрана: `shake = min(7, 2 + depth * 1.5)`, затухает `shake -= dt * 33`, сдвиг `sin(time*103)*shake`.
- Готовность: шары покачиваются `s + sin(time*0.85)*48`, прицел качается на `sin(time*0.75)*0.28`.
- Опасность: когда последний шар прошёл больше 78% тропы, череп-финиш пульсирует ярче. Для нас это нора или кладовая.

## 6. Ввод и цикл (main.js)

- Мышь: `pointermove` -> aim; клик/pointerdown -> fire; правый клик или Space -> swap.
- Тач: pointer events, `touch-action: none`, без скролла и зума.
- Клавиатура: стрелки/пробел, пауза E, R рестарт.
- Цикл: `requestAnimationFrame`, dt с ограничением 1/30 с, фиксированный шаг симуляции 1/60 при необходимости.
- HUD: очки, уровень, комбо, оставшиеся шары.

## 7. Звук (audio.js)

Пока не нужен. Если понадобится, в шаблоне есть простой WebAudio-синтез без файлов: `audio.js` (3 КБ).

## 8. Порядок работы (чтобы не было импровизации)

1. Хомяк: `docs/ART-HAMSTER.md` (векторные детали и анимации).
2. Ядро: перенести `buildTrack`, `Game`, `moveChain`, `moveShot`, `removeMatch`, `pickColor` из `src/game.js` шаблона, адаптировать координаты под нашу сетку, добавить `levels/pack-01.js`.
3. Рендер: тропа, зёрнышки (по `renderer.js`), хомяк (SVG-риг), прицел, частицы, всплывающие очки.
4. Ввод: мышь/тач/клавиатура по `main.js`.
5. Проверки: юнит-тесты логики из `runSelfTests()` шаблона адаптировать к нашим уровням и запускать `node` перед каждым пушем.
6. Когда игра играется: звук, скины, сохранения (Firebase в конце, по `docs/PLAN.md`).

## 9. Ссылки

- Шаблон: https://github.com/nexu-io/opengame/tree/main/templates/games/zuma-marble-blast
- Логика: https://raw.githubusercontent.com/nexu-io/opengame/main/templates/games/zuma-marble-blast/src/game.js
- Конфиг и уровни: https://raw.githubusercontent.com/nexu-io/opengame/main/templates/games/zuma-marble-blast/src/config.js
- Рендер: https://raw.githubusercontent.com/nexu-io/opengame/main/templates/games/zuma-marble-blast/src/renderer.js
- Ввод: https://raw.githubusercontent.com/nexu-io/opengame/main/templates/games/zuma-marble-blast/src/main.js
- Top-down спрайты: https://www.sandromaglione.com/articles/pixel-art-top-down-game-sprite-design-and-animation
- Low top-down и поворот одного спрайта: https://gridwright.store/blog/high-top-down-vs-low-top-down-pixel-art
- Референс + ControlNet depth: https://github.com/mohabash/ai-game-asset-generator , https://docs.comfy.org/tutorials/controlnet/depth-controlnet
