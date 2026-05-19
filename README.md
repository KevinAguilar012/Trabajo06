# Proyectos de Diseño Web - Parque Nacional Huascarán

Este repositorio contiene dos propuestas de diseño e interfaces web desarrolladas como parte del curso **Diseño de Páginas Web**. Ambos proyectos están enfocados en la difusión turística y cultural del **Parque Nacional Huascarán** (Ancash, Perú), aplicando maquetación limpia, estructuración semántica y estilos avanzados con CSS.

---

## 👥 Información del Estudiante y Curso

* **Estudiante:** Kevin Aguilar Garcia
* **Docente:** Tec. Dávila Apaza Braulio
* **Curso:** Diseño de Páginas Web
* **Tema Central:** Parque Nacional Huascarán (Perú)

---

## 📂 Estructura de los Proyectos

El repositorio se divide en dos trabajos prácticos con enfoques de diseño y distribución completamente distintos:

### 📑 Trabajo 1: Interfaz en Bloques (Estilo Bento Box)
Una interfaz compacta inspirada en un panel modular oscuro, donde los elementos se organizan de forma asimétrica optimizando el uso del espacio de la pantalla mediante dimensiones fijas calculadas matemáticamente.

* **Características Técnicas:**
    * Maquetación construida mediante contenedores y subcolumnas con Flexbox (`display: flex`).
    * Uso de `calc()` para restar los márgenes de separación (`gap`) de manera exacta y evitar desbordamientos.
    * Efecto de "marco" oscuro uniforme alrededor de cada cuadro.
    * Esquinas suavizadas (`border-radius: 16px`) en imágenes y bloques de texto.
* **Secciones Incluidas:**
    * Bloque principal con imagen de cabecera y título dinámico sobrepuesto.
    * Caja de introducción con botón de acción estilizado (`EXPLORAR MÁS`).
    * Sección de control de diapositivas simulada con botones de navegación (`ANTERIOR` / `SIGUIENTE`).
    * Bloques informativos independientes para las secciones de *Explora*, *Estadía* y *Gastronomía ancashina*.

### 📑 Trabajo 2: Portal Informativo Moderno (Estilo Minimalista)
Un diseño de sitio web completo, limpio y espacioso que emula la interfaz de una plataforma moderna de artículos y blogs de viajes (*SaaS Style*), estructurado en secciones verticales sobre un fondo claro.

* **Características Técnicas:**
    * Estructura semántica limpia utilizando etiquetas de HTML5 (`<header>`, `<main>`, `<section>`, `<article>`, `<aside>`).
    * Efecto de desenfoque de fondo glassmorphism (`backdrop-filter: blur`) en el texto de la publicación principal.
    * Diseño adaptable basado en columnas flexibles con brechas de aire anchas (`gap: 30px`).
* **Secciones Incluidas:**
    * **Barra de Navegación (Navbar):** Logotipo, enlaces a rutas y conservación, botones de inicio de sesión y llamada a la acción (`PLANEAR VIAJE`).
    * **Sección Superior (Latest Post):** Un bloque principal destacado a la izquierda para el artículo de portada y una lista lateral derecha (`<aside>`) de cuatro miniaturas para publicaciones secundarias.
    * **Sección Inferior (Rincón del Explorador):** Fila horizontal con flechas de control deslizante que aloja tres tarjetas (`cards`) informativas sobre la aventura, la flora/fauna y la cultura local del parque.

---

## 🛠️ Tecnologías Utilizadas

* **HTML5:** Estructuración semántica de las secciones de contenido.
* **CSS3:** Flexbox, posicionamiento absoluto/relativo, degradados lineales, propiedades de adaptación de imágenes (`object-fit: cover`), y normalización de cajas con `box-sizing: border-box`.

---

## ⚙️ Instrucciones de Uso

1. Clona este repositorio o descarga los archivos locales.
2. Asegúrate de contar con la carpeta de imágenes vinculada en la ruta relativa de tus estilos (ej. `../images/`).
3. Abre el archivo `index.html` de cualquiera de los dos trabajos en tu navegador web de preferencia para visualizar el diseño.