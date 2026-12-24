# Inglés con Lumi

<p align="center">
  <img src="docs/portada-lumi.png" alt="Inglés con Lumi" width="100%">
</p>

<p align="center">
  <a href="https://jossbi.github.io/ingles-con-lumi/"><img src="https://img.shields.io/badge/▶_Probar_la_app-5b2bd6?style=for-the-badge" alt="Probar la app"></a>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/PWA-instalable-ffd84d?style=for-the-badge" alt="PWA">
</p>

App web para aprender **inglés por niveles (A1 a C1)** y **programación paso a paso**, con un **modo niños** y práctica de **pronunciación con micrófono**. Funciona en el navegador del celular o de la computadora y se puede **instalar como app** en la pantalla de inicio.

👉 **Demo:** https://jossbi.github.io/ingles-con-lumi/

## ✨ Qué hace

- **Rutas de aprendizaje con niveles.** Cada curso tiene lecciones, ejercicios que se corrigen solos y una evaluación final; con 70 % o más se abre el siguiente nivel.
- **Inglés A1 → C1.** Explicaciones en español, frases para escuchar con su pronunciación, dictados, ordenar palabras, traducir y vocabulario para repasar.
- **Programación.** Lógica, Python, HTML y CSS, JavaScript, SQL, Java y C#; los ejercicios de Python, JavaScript y HTML se ejecutan en el mismo navegador.
- **Hablar.** La app dice una frase y la persona la repite con el micrófono; se califica la pronunciación y se avanza a la siguiente.
- **Modo niños.** Inglés y matemáticas más sencillos, juegos, colores y un personaje (Lumi) que acompaña.
- **Perfiles y avance.** Varias personas en el mismo equipo, cada una con sus cursos, racha diaria, puntos y repaso de palabras.
- **Abre sin conexión.** Un *service worker* guarda la app; la práctica de voz y Python necesitan internet.

## 📸 Capturas

| Inicio | Rutas por niveles |
|---|---|
| ![Inicio](docs/captura-inicio.jpg) | ![Rutas](docs/captura-rutas.jpg) |

**Práctica de pronunciación**

![Hablar](docs/captura-hablar.jpg)

## 🛠️ Cómo está hecha

| Parte | Tecnología |
|---|---|
| Interfaz | HTML, CSS y JavaScript sin frameworks, diseño adaptable al celular |
| Voz | Web Speech API: síntesis de voz para escuchar y reconocimiento de voz para calificar la pronunciación |
| Código de los alumnos | Python con Skulpt y JavaScript, ejecutados en el navegador |
| Datos | `localStorage`: el avance queda en cada dispositivo, sin servidor ni cuentas |
| App instalable | Web App Manifest y Service Worker (PWA) |
| Publicación | GitHub Pages ([demo](https://jossbi.github.io/ingles-con-lumi/)) y Netlify ([copia](https://silly-arithmetic-baf361.netlify.app)) |

## 📱 Instalarla en el celular

1. Abre la demo en **Chrome**.
2. Toca los tres puntos **⋮**.
3. Toca **«Instalar app»**. Si no aparece, toca **«Agregar a la pantalla principal»**.

En iPhone: abre la demo en **Safari**, toca **Compartir** y luego **«Agregar a inicio»**.

## 👩‍💻 Autora

**Jossbell Cruz** · Desarrolladora de software · [github.com/Jossbi](https://github.com/Jossbi)
