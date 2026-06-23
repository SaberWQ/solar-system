# 🌌 Solar System 3D Simulator / 3D Симулятор Сонячної Системи

<div align="center">

![Three.js](https://img.shields.io/badge/Three.js-r180-000000?style=for-the-badge&logo=threedotjs&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-7.x-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![jQuery](https://img.shields.io/badge/jQuery-3.7-0769AD?style=for-the-badge&logo=jquery&logoColor=white)
![WebGL](https://img.shields.io/badge/WebGL-Powered-990000?style=for-the-badge&logo=webgl&logoColor=white)

</div>

---

## 🌐 Language / Мова

- [🇬🇧 English](#-english)
- [🇺🇦 Українська](#-українська)

---

# 🇬🇧 English

## 📋 Table of Contents

1. [Project Purpose](#-project-purpose)
2. [Team](#-team)
3. [Technologies & Modules](#-technologies--modules)
4. [Project Architecture](#-project-architecture)
5. [How to Run](#-how-to-run)
6. [Project Structure & Components](#-project-structure--components)
7. [Conclusion](#-conclusion)

---

## 🎯 Project Purpose

**Solar System 3D Simulator** is an interactive browser-based 3D visualization of our Solar System built with **Three.js** and **Vite**. It renders all 8 planets with real textures orbiting the Sun in real time, and allows the user to click on any planet to follow its orbit with the camera and view detailed astronomical data.

**What a beginner will learn from this project:**

- Setting up a modern JavaScript project with **Vite** (bundler / dev server)
- Working with **Three.js** — the most popular 3D library for the web (WebGL abstraction)
- Creating and animating 3D geometries: spheres, rings, particle systems
- Loading and applying **textures** to 3D objects (`TextureLoader`)
- Implementing a **perspective camera** and dynamic camera tracking
- Using **requestAnimationFrame** / `setAnimationLoop` for smooth 60fps animation
- Building interactive UI with **jQuery** that communicates with a 3D scene
- Structuring a front-end project into separate ES6 modules
- Working with **sprite effects** and additive blending for glows
- Implementing scroll-to-zoom using the mouse wheel

---

## 👥 Team

| Name | Role | GitHub |
|------|------|--------|
| *(Team Member 1)* | 3D Scene & Animation | [@username](https://github.com/username) |
| *(Team Member 2)* | UI / Textures / Data | [@username](https://github.com/username) |
| *(Team Member 3)* | Setup & Docs | [@username](https://github.com/username) |

> ⚠️ **Note:** Replace the placeholder names and GitHub links with your real team members.

---

## 🛠️ Technologies & Modules

### Core Stack

| Technology | Version | Purpose |
|------------|---------|---------|
| JavaScript | ES6+ | Main language (ES Modules) |
| [Three.js](https://threejs.org/) | r180 | 3D rendering via WebGL |
| [Vite](https://vitejs.dev/) | 7.x | Dev server & module bundler |
| [jQuery](https://jquery.com/) | 3.7.1 | DOM manipulation & UI events |

### Three.js Features Used

| Feature | Purpose |
|---------|---------|
| `WebGLRenderer` | Renders the 3D scene into a `<canvas>` |
| `PerspectiveCamera` | Player's viewpoint with FOV 75° |
| `SphereGeometry` | Base geometry for Sun & all planets |
| `RingGeometry` | Orbital path rings |
| `BufferGeometry` + `PointsMaterial` | Starfield (80 000 points) & solar particles |
| `TextureLoader` | Loads 2K planet texture images (.jpg/.png) |
| `MeshBasicMaterial` | Unlit material (textures without shadows) |
| `Sprite` + `SpriteMaterial` | Sun glow billboard effect |
| `AdditiveBlending` | Glow & particle blending |
| `Object3D` | Grouping planets for orbital rotation |

---

## 🏗️ Project Architecture

```
solarSystem-main/
│
├── index.html              # Single HTML page + info panel
├── package.json            # Project metadata & npm scripts
├── package-lock.json       # Locked dependency versions
│
└── src/
    ├── main.js             # 🎬 Entry point: UI, animation loop, event handlers
    ├── settings.js         # ⚙️  Renderer, Scene, Camera, TextureLoader setup
    ├── baseObjects.js      # 🔵 Shared sphere geometry + solarSystem Object3D
    ├── planets.js          # 🪐 Planet factory, orbit rings, planet info data
    ├── sun.js              # ☀️  Sun mesh, glow sprite, solar particles
    ├── stars.js            # ✨ Background starfield (80 000 random points)
    │
    ├── style/
    │   └── style.css       # Minimal UI styling (buttons, info panel)
    │
    └── textures/           # 2K planet & sun texture images
        ├── 2k_mercury.jpg
        ├── venusmapthumb.jpg
        ├── earth_atmos_2048.jpg
        ├── 2k_mars.jpg
        ├── 2k_jupiter.jpg
        ├── 2k_saturn.jpg
        ├── 2k_uranus.jpg
        ├── 2k_neptune.jpg
        ├── 2k_sun.jpg / 2k_sun.jpeg
        └── sunGlow.png
```

> 📸 **Screenshot** — *Add a screenshot of the running simulator here*

![Solar System Screenshot](./docs/screenshot.png)

---

## 🚀 How to Run

### Prerequisites

- [Node.js](https://nodejs.org/) v18+ and npm installed

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/solar-system.git
cd solar-system
```

### 2. Install dependencies

```bash
npm install
```

### 3. Start the development server

```bash
npm start
# or
npx vite
```

### 4. Open in browser

```
http://localhost:5173
```

### Controls

| Action | Control |
|--------|---------|
| Zoom in / out | Mouse wheel scroll |
| Follow a planet | Click a planet button (top-left) |
| Return to overview | Click **Sun** button |
| View planet info | Click any planet button → info panel (top-right) |

---

## 📦 Project Structure & Components

### `settings.js` — Global Three.js Setup

Initializes and exports the three core objects that every other module needs:

- **`renderer`** — `WebGLRenderer` with antialiasing, fills the full browser window, respects device pixel ratio for sharp rendering on HiDPI screens
- **`scene`** — the root `Scene` container
- **`camera`** — `PerspectiveCamera` (FOV: 75°, near: 0.1, far: 1000), initially positioned at `(0, 20, 50)`
- **`textureLoader`** — shared `TextureLoader` instance reused across all modules

---

### `baseObjects.js` — Shared Geometry & Scene Root

Exports two shared objects to avoid redundant instantiation:

- **`sphereGeometry`** — a single high-resolution `SphereGeometry` (radius: 1, 128×128 segments) reused by the Sun and all 8 planets via `scale`
- **`solarSystem`** — a root `Object3D` added to the scene; all planets, the Sun, orbits, and particles are children of this node

---

### `planets.js` — Planet Factory & Data

**`createPlanet(name, distance, size, speed, textureFile)`** — factory function that:
1. Loads the planet texture
2. Creates a `planetGroup` (`Object3D`) added to `solarSystem` — rotating this group around Y-axis creates the orbital motion
3. Creates the planet `Mesh` offset by `distance` on the X-axis inside the group
4. Returns `{ planet, speed, planetGroup, name, distance }`

**`createOrbit(radius)`** — creates a thin `RingGeometry` ring (semi-transparent grey) to visualize the orbital path.

**`planetInfo`** — plain JavaScript object with astronomical data for all 8 planets:

| Planet | Type | Diameter | Orbital Period |
|--------|------|----------|---------------|
| Mercury | Rocky | 4,879 km | 88 days |
| Venus | Rocky | 12,104 km | 225 days |
| Earth | Rocky | 12,742 km | 365 days |
| Mars | Rocky | 6,779 km | 687 days |
| Jupiter | Gas giant | 142,984 km | 11.86 years |
| Saturn | Gas giant | 120,536 km | 29.5 years |
| Uranus | Ice giant | 50,724 km | 84 years |
| Neptune | Ice giant | 49,244 km | 165 years |

---

### `sun.js` — Sun & Solar Effects

- **`sun`** — yellow `MeshBasicMaterial` sphere scaled ×5, with a pulsing scale animation in the main loop (`1 + sin(time) * 0.05`)
- **`glow`** — `Sprite` using `sunGlow.png` with `AdditiveBlending` for a bloom-like corona effect; opacity also pulses in sync with the scale
- **`createParticles()`** — 2 000 random particles around the Sun using `PointsMaterial` with additive blending; particles continuously expand outward and reset when they exceed radius 20 — simulating solar wind

---

### `stars.js` — Background Starfield

`createStar()` generates **80 000 random points** distributed in a 1000×1000×1000 cube around the scene. In the animation loop, all star Z-positions drift forward by `+0.5` per frame and wrap back to `-500` when they exceed `+500`, creating a **hyperspace / flying-through-space** effect.

---

### `main.js` — Animation Loop & UI

The central module that wires everything together:

**UI (jQuery):**
- Dynamically generates one `<button>` per planet + a "Sun" button
- Clicking a planet button: sets `chosenPlanet` and populates the info `#panel` with `fadeIn`
- Clicking "Sun": clears `chosenPlanet` and hides the panel with `fadeOut`
- Mouse wheel: adjusts `initialPositionZ` (zoom level, clamped 10–200)

**Animation loop (`setAnimationLoop`):**
- **Camera tracking:** if `chosenPlanet` is selected, the camera orbits around the planet using `cos/sin(time)` at radius 20; otherwise smoothly lerps back to the overview position
- **Sun pulsing:** `sun.scale` and `glow.scale` oscillate with a sine wave
- **Planet rotation:** `planetGroup.rotation.y += speed` (orbital motion), `planet.rotation.y += speed * π` (self-rotation)
- **Stars drift:** Z-positions scroll forward each frame
- **Solar particles:** expand outward from the Sun and respawn randomly

> 📸 **Demo GIF placeholder** — *Add an animated GIF showing the camera tracking a planet here*

![Planet Tracking Demo](./docs/demo.gif)

---

## 🏁 Conclusion

### What we achieved

- Built a **fully interactive 3D Solar System** running in any modern browser with no plugins
- Rendered all **8 planets with real 2K textures**, orbital rings, a pulsing Sun with glow, solar particle effects, and an 80 000-point starfield
- Implemented **dynamic camera tracking**: click any planet and the camera smoothly orbits it
- Built a **scroll-to-zoom** overview mode with smooth interpolation
- Showed how to structure a frontend project into **clean ES6 modules** with Vite

### What we learned

- Core **Three.js** concepts: scene graph, geometry, materials, textures, lights, camera
- **ES6 modules** — separating concerns into small focused files (`settings`, `baseObjects`, `planets`, `sun`, `stars`)
- **Animation loop** patterns and how to manage per-frame state
- **Particle systems** with `BufferGeometry` and `PointsMaterial`
- **Sprite effects** and additive blending for glow without post-processing
- Combining **jQuery DOM manipulation** with a Three.js 3D scene

### How to develop this project further

- 🪐 Add **Saturn's rings** using `RingGeometry` with a texture
- 🌕 Add **moons** (Earth's Moon, Jupiter's 4 Galilean moons) as nested `Object3D` groups
- 🌞 Add **point lighting** from the Sun using `PointLight` for realistic shadow shading (`MeshStandardMaterial` instead of `MeshBasicMaterial`)
- 🖱️ Add **raycasting** so clicking directly on a planet in the 3D scene selects it (instead of buttons)
- 🎛️ Add a **speed control slider** to speed up / slow down orbital motion
- 📡 Fetch **live data** from NASA APIs (current planet positions, distances)
- 📱 Make the UI **mobile-friendly** with touch support (pinch-to-zoom, tap-to-select)
- 🔭 Add an **asteroid belt** between Mars and Jupiter with a particle ring

---

---

# 🇺🇦 Українська

## 📋 Зміст файлу

1. [Мета створення проєкту](#-мета-створення-проєкту)
2. [Склад команди](#-склад-команди-1)
3. [Перелік модулів та технологій](#-перелік-модулів-та-технологій-1)
4. [Архітектура проєкту](#-архітектура-проєкту-1)
5. [Як запустити проєкт](#-як-запустити-проєкт-1)
6. [Зміст проєкту](#-зміст-проєкту-1)
7. [Висновок](#-висновок-1)

---

## 🎯 Мета створення проєкту

**3D Симулятор Сонячної Системи** — це інтерактивна браузерна 3D-візуалізація нашої Сонячної системи, побудована на **Three.js** і **Vite**. Проєкт рендерить усі 8 планет з реальними текстурами, що обертаються навколо Сонця в реальному часі. Користувач може натиснути на будь-яку планету, і камера почне відстежувати її орбіту, відображаючи детальні астрономічні дані.

**Що отримає початківець від цього проєкту:**

- Налаштування сучасного JavaScript-проєкту з **Vite** (збирач / dev-сервер)
- Робота з **Three.js** — найпопулярнішою 3D-бібліотекою для веб (абстракція над WebGL)
- Створення та анімація 3D-геометрій: сфери, кільця, системи частинок
- Завантаження та накладання **текстур** на 3D-об'єкти (`TextureLoader`)
- Реалізація **перспективної камери** та динамічного відстеження камерою
- Використання `setAnimationLoop` для плавної анімації 60fps
- Побудова інтерактивного UI з **jQuery**, що взаємодіє з 3D-сценою
- Структурування frontend-проєкту у відокремлені ES6-модулі
- Робота з **sprite-ефектами** та адитивним змішуванням для свічення
- Реалізація масштабування колесом миші

---

## 👥 Склад команди

| Ім'я | Роль | GitHub |
|------|------|--------|
| *(Учасник 1)* | 3D-сцена та анімація | [@username](https://github.com/username) |
| *(Учасник 2)* | UI / Текстури / Дані | [@username](https://github.com/username) |
| *(Учасник 3)* | Налаштування та документація | [@username](https://github.com/username) |

> ⚠️ **Примітка:** Замініть placeholder-імена та GitHub-посилання на реальних учасників команди.

---

## 🛠️ Перелік модулів та технологій

### Основний стек

| Технологія | Версія | Призначення |
|------------|--------|-------------|
| JavaScript | ES6+ | Основна мова (ES Modules) |
| [Three.js](https://threejs.org/) | r180 | 3D-рендеринг через WebGL |
| [Vite](https://vitejs.dev/) | 7.x | Dev-сервер і збирач модулів |
| [jQuery](https://jquery.com/) | 3.7.1 | Маніпуляція DOM та UI-події |

### Використані можливості Three.js

| Функція | Призначення |
|---------|-------------|
| `WebGLRenderer` | Рендерить 3D-сцену в `<canvas>` |
| `PerspectiveCamera` | Точка зору гравця, FOV 75° |
| `SphereGeometry` | Базова геометрія Сонця і всіх планет |
| `RingGeometry` | Кільця орбітальних шляхів |
| `BufferGeometry` + `PointsMaterial` | Зоряне поле (80 000 точок) і сонячні частинки |
| `TextureLoader` | Завантажує 2K текстури планет (.jpg/.png) |
| `MeshBasicMaterial` | Матеріал без освітлення (текстури без тіней) |
| `Sprite` + `SpriteMaterial` | Billboard-ефект свічення Сонця |
| `AdditiveBlending` | Змішування свічення і частинок |
| `Object3D` | Групування планет для орбітального обертання |

---

## 🏗️ Архітектура проєкту

```
solarSystem-main/
│
├── index.html              # Єдина HTML-сторінка + інфо-панель
├── package.json            # Метадані проєкту та npm-скрипти
├── package-lock.json       # Зафіксовані версії залежностей
│
└── src/
    ├── main.js             # 🎬 Точка входу: UI, цикл анімації, обробники подій
    ├── settings.js         # ⚙️  Налаштування Renderer, Scene, Camera, TextureLoader
    ├── baseObjects.js      # 🔵 Спільна геометрія сфери + кореневий Object3D
    ├── planets.js          # 🪐 Фабрика планет, орбітальні кільця, дані про планети
    ├── sun.js              # ☀️  Меш Сонця, sprite свічення, сонячні частинки
    ├── stars.js            # ✨ Зоряне тло (80 000 випадкових точок)
    │
    ├── style/
    │   └── style.css       # Мінімальне UI (кнопки, інфо-панель)
    │
    └── textures/           # 2K текстури планет і Сонця
        ├── 2k_mercury.jpg
        ├── venusmapthumb.jpg
        ├── earth_atmos_2048.jpg
        ├── 2k_mars.jpg
        ├── 2k_jupiter.jpg
        ├── 2k_saturn.jpg
        ├── 2k_uranus.jpg
        ├── 2k_neptune.jpg
        ├── 2k_sun.jpg / 2k_sun.jpeg
        └── sunGlow.png
```

> 📸 **Скріншот** — *Додайте сюди скріншот запущеного симулятора*

![Скріншот Сонячної Системи](./docs/screenshot.png)

---

## 🚀 Як запустити проєкт

### Передумови

- Встановлений [Node.js](https://nodejs.org/) v18+ та npm

### 1. Клонуйте репозиторій

```bash
git clone https://github.com/YOUR_USERNAME/solar-system.git
cd solar-system
```

### 2. Встановіть залежності

```bash
npm install
```

### 3. Запустіть dev-сервер

```bash
npm start
# або
npx vite
```

### 4. Відкрийте у браузері

```
http://localhost:5173
```

### Керування

| Дія | Управління |
|-----|------------|
| Наближення / віддалення | Прокрутка колеса миші |
| Відстежити планету | Натиснути кнопку планети (ліворуч вгорі) |
| Повернутись до огляду | Натиснути кнопку **Sun** |
| Переглянути інфо про планету | Натиснути кнопку планети → інфо-панель (праворуч вгорі) |

---

## 📦 Зміст проєкту

### `settings.js` — Глобальне налаштування Three.js

Ініціалізує та експортує три ключові об'єкти, які використовують всі інші модулі:

- **`renderer`** — `WebGLRenderer` з антиаліасингом, заповнює повне вікно браузера, враховує `devicePixelRatio` для чіткості на HiDPI-екранах
- **`scene`** — кореневий контейнер `Scene`
- **`camera`** — `PerspectiveCamera` (FOV: 75°, near: 0.1, far: 1000), початкова позиція `(0, 20, 50)`
- **`textureLoader`** — спільний екземпляр `TextureLoader`, що переиспользується у всіх модулях

---

### `baseObjects.js` — Спільна геометрія та корінь сцени

Експортує два спільні об'єкти для уникнення дублювання:

- **`sphereGeometry`** — єдина висококонсольна `SphereGeometry` (радіус: 1, 128×128 сегментів), яку через `scale` переиспользують Сонце і всі 8 планет
- **`solarSystem`** — кореневий `Object3D`, доданий до сцени; всі планети, Сонце, орбіти та частинки є дочірніми елементами цього вузла

---

### `planets.js` — Фабрика планет та дані

**`createPlanet(name, distance, size, speed, textureFile)`** — фабрична функція, яка:
1. Завантажує текстуру планети
2. Створює `planetGroup` (`Object3D`), доданий до `solarSystem` — обертання цієї групи по осі Y створює орбітальний рух
3. Створює меш планети зі зміщенням `distance` по осі X всередині групи
4. Повертає `{ planet, speed, planetGroup, name, distance }`

**`createOrbit(radius)`** — створює тонке кільце `RingGeometry` (напівпрозоре сіре) для відображення орбітального шляху.

**`planetInfo`** — об'єкт з астрономічними даними для всіх 8 планет:

| Планета | Тип | Діаметр | Орбітальний період |
|---------|-----|---------|-------------------|
| Меркурій | Кам'яна | 4 879 км | 88 днів |
| Венера | Кам'яна | 12 104 км | 225 днів |
| Земля | Кам'яна | 12 742 км | 365 днів |
| Марс | Кам'яна | 6 779 км | 687 днів |
| Юпітер | Газовий гігант | 142 984 км | 11,86 років |
| Сатурн | Газовий гігант | 120 536 км | 29,5 років |
| Уран | Крижаний гігант | 50 724 км | 84 роки |
| Нептун | Крижаний гігант | 49 244 км | 165 років |

---

### `sun.js` — Сонце та сонячні ефекти

- **`sun`** — жовта сфера з `MeshBasicMaterial`, масштаб ×5, з пульсуючою анімацією (`1 + sin(time) * 0.05`)
- **`glow`** — `Sprite` з `sunGlow.png` та `AdditiveBlending` для ефекту корони; opacity пульсує синхронно з масштабом
- **`createParticles()`** — 2 000 випадкових частинок навколо Сонця з `PointsMaterial` та адитивним змішуванням; частинки безперервно розширюються і перезапускаються при досягненні радіусу 20 — симулює сонячний вітер

---

### `stars.js` — Зоряне тло

`createStar()` генерує **80 000 випадкових точок** у кубі 1000×1000×1000 навколо сцени. В циклі анімації Z-позиції всіх зірок зміщуються на `+0.5` за кадр і повертаються до `-500` при перевищенні `+500` — створює ефект **польоту крізь космос**.

---

### `main.js` — Цикл анімації та UI

Центральний модуль, що об'єднує всі частини:

**UI (jQuery):**
- Динамічно генерує одну кнопку `<button>` на кожну планету + кнопку "Sun"
- Клік по планеті: встановлює `chosenPlanet` і заповнює інфо-панель `#panel` з `fadeIn`
- Клік "Sun": очищає `chosenPlanet` і ховає панель з `fadeOut`
- Колесо миші: змінює `initialPositionZ` (рівень зуму, обмежений 10–200)

**Цикл анімації (`setAnimationLoop`):**
- **Відстеження камерою:** якщо `chosenPlanet` обрана — камера облітає планету по колу `cos/sin(time)` з радіусом 20; інакше плавно повертається в оглядову позицію
- **Пульсація Сонця:** `sun.scale` та `glow.scale` коливаються синусоїдою
- **Обертання планет:** `planetGroup.rotation.y += speed` (орбіта), `planet.rotation.y += speed * π` (власне обертання)
- **Дрейф зірок:** Z-позиції прокручуються вперед кожен кадр
- **Сонячні частинки:** розширюються від Сонця і перезапускаються випадково

> 📸 **Місце для GIF** — *Додайте сюди анімований GIF з відстеженням планети камерою*

![Демо відстеження планети](./docs/demo.gif)

---

## 🏁 Висновок

### Що ми зробили

- Побудували **повноцінний інтерактивний 3D-симулятор Сонячної системи** у браузері без плагінів
- Відрендерили всі **8 планет з реальними 2K-текстурами**, орбітальними кільцями, пульсуючим Сонцем зі свіченням, частинками сонячного вітру та 80 000-точковим зоряним полем
- Реалізували **динамічне відстеження камерою**: клік на планету — камера плавно облітає її
- Побудували режим огляду з **масштабуванням колесом миші** та плавною інтерполяцією
- Показали, як структурувати frontend-проєкт у **чисті ES6-модулі** з Vite

### Чому навчились

- Основні концепції **Three.js**: граф сцени, геометрії, матеріали, текстури, камера
- **ES6-модулі** — розподіл відповідальності між файлами (`settings`, `baseObjects`, `planets`, `sun`, `stars`)
- Патерни **циклу анімації** та управління станом на кожен кадр
- **Системи частинок** з `BufferGeometry` та `PointsMaterial`
- **Sprite-ефекти** та адитивне змішування для свічення без постобробки
- Поєднання **jQuery DOM-маніпуляцій** з 3D-сценою Three.js

### Як далі розвивати проєкт

- 🪐 Додати **кільця Сатурна** через `RingGeometry` з текстурою
- 🌕 Додати **супутники** (Місяць Землі, 4 галілеєвих супутники Юпітера) як вкладені `Object3D`
- 🌞 Додати **точкове освітлення** від Сонця через `PointLight` для реалістичних тіней (`MeshStandardMaterial`)
- 🖱️ Додати **raycasting** для вибору планети прямим кліком на 3D-об'єкт замість кнопок
- 🎛️ Додати **повзунок швидкості** для прискорення / уповільнення орбітального руху
- 📡 Отримувати **реальні дані** з NASA APIs (поточні позиції планет, відстані)
- 📱 Зробити UI **адаптивним** з підтримкою дотику (pinch-to-zoom, tap-to-select)
- 🔭 Додати **пояс астероїдів** між Марсом і Юпітером у вигляді кільця частинок

---

<div align="center">

**Зроблено з ❤️ командою WorldIT**

*Дніпро, Україна · 2025–2026*

</div>