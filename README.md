# 🖼️ 3D Интерактивный Движок Компьютерной Графики (OpenGL 3.3 Core)

<div align="center">

![C++17](https://img.shields.io/badge/C%2B%2B-17-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![OpenGL](https://img.shields.io/badge/OpenGL-3.3%20Core-5586A4?style=for-the-badge&logo=opengl&logoColor=white)
![GLSL](https://img.shields.io/badge/GLSL-Shaders-990000?style=for-the-badge)
![BSU](https://img.shields.io/badge/ВГУ-ПММ-0055A5?style=for-the-badge)

*Разработка полнофункционального 3D-приложения рендеринга на современном конвейере **OpenGL 3.3 Core Profile** с загрузкой текстур, освещением Фонга и интерактивной камерой.*

</div>

---

## 📌 Основные возможности движка

- **Кастомный 3D Конвейер (`Lab3D_Final.cpp`):** Полноценный цикл рендеринга с использованием библиотеки **GLAD** и **GLFW** для управления окном и событиями.
- **Шейдерная система (`Shader.h/cpp`):** Парсинг, компиляция и связывание GLSL вершинных и фрагментных шейдеров.
- **Интерактивная FPS-Камера (`Camera3D.h/cpp`):** Управление 3D-видом с помощью мыши и клавиш WASD (рассчитываются матрицы `View` и `Projection`).
- **Модели Освещения (`shaders/`):** Реализация модели освещения Фонга (Phong / Blinn-Phong Lighting Model) с расчетом фонового (Ambient), рассеянного (Diffuse) и бликового (Specular) света.
- **Текстурирование (`Texture.h/cpp`):** Загрузка и наложение 2D-текстурных карт через библиотеку `stb_image`.
- **3D Трансформации (`Transform.h/cpp`):** Аффинные преобразования объемов в пространстве (Model Matrix: Поворот, Масштабирование, Перенос).

---

## 🛠️ Стек технологий и Библиотеки

- **Язык:** `C++17` (Visual Studio 2022)
- **Графический API:** `OpenGL 3.3 Core Profile`
- **Загрузчик функций:** `GLAD`
- **Контекст окна и ввод:** `GLFW3`
- **Математика графики:** `GLM` (OpenGL Mathematics)
- **Загрузка изображений:** `stb_image.h`

---

## 📁 Структура исходного кода

```text
Lab3D_Final/
├── Lab3D_Final.cpp     # Главный цикл приложения и рендеринг сцены
├── Camera3D.h/cpp      # Реализация 3D-камеры с расчетом углов Эйлера (Yaw/Pitch)
├── Shader.h/cpp        # Класс загрузки и компиляции GLSL шейдеров
├── Texture.h/cpp       # Загрузчик и юнит текстур
├── Transform.h/cpp     # Класс пространственных матричных трансформаций
├── glad.c              # Инициализация расширений OpenGL
├── shaders/            # Файлы GLSL шейдеров (vertex & fragment)
└── textures/           # Текстурные карты и материалы
```

---

<div align="center">
  <sub>Разработано в рамках курса "Компьютерная графика" на факультете ПММ ВГУ.</sub>
</div>
