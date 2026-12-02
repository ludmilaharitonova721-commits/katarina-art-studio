# ---## 🎨 How It Works

### 🖼️ Canvas Architecture
The workspace consists of three stacked `<canvas>` layers:
* **Bottom layer** — textured paper or canvas background.
* **Middle layer** — the actual artwork.
* **Top layer** — cursor preview showing the exact size and position of the upcoming stroke.

### 🖌️ Brushes & Materials
Each tool mimics the physics and texture of real-world art supplies:
* **Pencil (HB / 2B / 6B)** — the softer the lead, the darker and grainier the stroke.
* **Charcoal** — crumbles as you draw, leaving coarse dust particles.
* **Chalk** — applies a dense, matte finish.
* **Watercolor** — semi-transparent; overlapping strokes build up color and darken naturally.
* **Soft Brush** — creates smooth, blended strokes.

### ✍️ Pressure Sensitivity & Input
* **Stylus (Apple Pencil, etc.)** — line thickness and opacity dynamically respond to pen pressure.
* **Mouse / Trackpad** — works seamlessly with a consistent, pre-selected brush size.

### ↶ History & Export
* **Undo** — stores up to 30 recent steps (supports the `Ctrl + Z` shortcut).
* **Save** — the **Save** button merges the canvas texture and artwork into a single `.png` file.


## 🎨 Как это работает

### 🖼️ Холст
Рабочая область состоит из трёх слоёв `<canvas>`, наложенных друг на друга:
* **Нижний слой** — текстурированная бумага или холст.
* **Средний слой** — непосредственно сам рисунок.
* **Верхний слой** — курсор-подсказка, показывающий размер и место будущего мазка.

### 🖌️ Материалы
Каждый инструмент имитирует поведение реального художественного материала:
* **Карандаш (HB / 2B / 6B)** — чем мягче грифель, тем темнее и зернистее получается штрих.
* **Уголь** — крошится при рисовании и оставляет характерную крупную пыль.
* **Мел** — ложится плотным, матовым слоем.
* **Акварель** — полупрозрачная; при наложении мазков друг на друга цвет становится насыщеннее и темнее.
* **Мягкая кисть** — создаёт плавные, растушёванные мазки.

### ✍️ Поддержка стилуса и мыши
* **Стилус (Apple Pencil и др.)** — толщина и насыщенность линии динамически меняются в зависимости от силы нажатия.
* **Мышь / трекпад** — рисование работает с постоянной, заранее выбранной толщиной.

### ↶ История действий и сохранение
* **Отмена действия** — история хранит до 30 последних шагов (поддерживается горячая клавиша `Ctrl + Z`).
* **Экспорт** — кнопка **«Сохранить»** объединяет текстуру холста и рисунок в единый файл формата `.png`.

Digital art studio application for sketching, painting, and layer-based illustration.
