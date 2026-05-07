MOVISTAR KOI - WEB OFICIAL
Proyecto Interfaz Web

Autor: Guillermo Sierra Cordero — IES La Marisma
Módulo: Diseño de Interfaces Web
Fecha de inicio: 1 de abril de 2026
Fechas de entrega: 28 de abril de 2026
Curso: 2025-2026

Gestión del proyecto: Trello - Movistar KOI
Repositorio: github.com/Guillesect11/koi-web

Índice de Contenidos
Índice de Contenidos........................................................................................................ 2
Parte 1: Planificación........................................................................................................ 4
1.1 Descripción del Proyecto........................................................................................ 4
1.2 Planificación con Trello........................................................................................... 4
1.3 Control de Versiones con GitHub........................................................................... 4
1.4 Estructura de Carpetas........................................................................................... 4
1.5 Guía de Estilos........................................................................................................ 4
1.6 Incidencias y Conclusiones — Parte 1................................................................... 5
Incidencias................................................................................................................. 5
Conclusiones............................................................................................................. 5
1.7 Webgrafía — Parte 1............................................................................................... 5
Parte 2: Creación con Bootstrap....................................................................................... 6
2.1 Descripción de la Web............................................................................................ 6
2.2 Componentes de Bootstrap Utilizados................................................................... 6
2.3 Rejilla Responsive................................................................................................... 6
2.4 Archivo CSS Personalizado (custom.css).............................................................. 6
2.5 Incidencias y Conclusiones — Parte 2................................................................... 7
Incidencias................................................................................................................. 7
Conclusiones............................................................................................................. 7
2.7 Webgrafía — Parte 2............................................................................................... 7
Partes 3 y 4: Multimedia e Interactividad......................................................................... 8
3.1 Contenido Multimedia Añadido............................................................................... 8
Imágenes................................................................................................................... 8
3.2 Justificación de la Importancia de Optimizar el Multimedia.................................... 8
3.3 Justificación del Uso de Formatos.......................................................................... 9
3.4 Procesos de Optimización Aplicados..................................................................... 9
4.1 Componentes Interactivos Implementados............................................................ 9
4.2 Incidencias y Conclusiones — Partes 3 y 4......................................................... 10
Parte 5: Accesibilidad y Usabilidad................................................................................ 11
5.1 Principios de Accesibilidad Aplicados................................................................... 11
5.6 Conclusiones Finales del Proyecto....................................................................... 13

Parte 1: Planificación

1.1 Descripción del Proyecto
El proyecto Movistar KOI consiste en el diseño y desarrollo de un sitio web oficial para el equipo de League of Legends (LEC 2026). La web centraliza la información sobre el roster oficial, noticias de actualidad del equipo y contenido multimedia para los fans.
La temática ha sido elegida por la relevancia de los esports en la actualidad, permitiendo implementar un diseño dinámico, tarjetas de jugadores detalladas y un sistema de noticias interactivo.

1.2 Planificación con Trello
El proyecto se ha organizado mediante un tablero en Trello dividido en:
• Pendiente: Tareas de estructura y assets.
• En progreso: Desarrollo de secciones y estilos CSS.
• Revisión: Ajustes de responsive y optimización de imágenes.
• Completado: Versión final verificada.

1.3 Control de Versiones con GitHub
Se ha utilizado GitHub para el control de versiones, siguiendo prácticas de commits descriptivos y gestión de archivos mediante .gitignore para mantener el repositorio limpio.

1.4 Estructura de Carpetas
El proyecto sigue esta estructura:
ProyectoPracticas/
├── index.html
├── custom.css
└── multimedia/
    ├── logoKoi.png
    ├── Myrwn.webp, Elyoya.webp, jojopyum.webp, supa.webp, alvaro.webp, melzhet.webp
    └── noticia1.webp, noticia2.webp, noticia3.webp

1.5 Guía de Estilos
• Paleta de colores: Azul corporativo (#2E3192), fondos oscuros (bg-dark) y blanco para legibilidad.
• Tipografía: Montserrat (encabezados) y Roboto (cuerpo de texto) vía Google Fonts.
• Componentes UI: Cards personalizadas para el roster y noticias, botones con hover animado.
• Iconografía: Integrada mediante Bootstrap.

Parte 2: Creación con Bootstrap

2.1 Descripción de la Web
Movistar KOI es una web single-page con navegación fluida. Utiliza un diseño moderno y oscuro acorde a la estética gaming.
Secciones: Hero (Bienvenida), Equipo (Roster LEC), Noticias (Actualidad), Multimedia (Carrusel) y Contacto (Formulario).

2.2 Componentes de Bootstrap Utilizados
• Navbar: Fija (sticky-top) con colapso responsivo.
• Cards: Utilizadas para presentar a los jugadores y las noticias con imágenes optimizadas.
• Carousel: Carrusel de imágenes en la sección multimedia con controles de navegación.
• Form: Formulario de contacto validado.
• Grid System: Rejilla de 12 columnas para asegurar la adaptabilidad total.

2.3 Rejilla Responsive
Se aplica una configuración flexible:
• Equipo/Noticias: 1 columna en móvil (col-12), 3 columnas en escritorio (col-md-4).
• Hero: Contenido centrado y adaptado a diferentes anchos de pantalla.

2.4 Archivo CSS Personalizado (custom.css)
Complementa a Bootstrap con:
• scroll-margin-top para que el navbar no tape los títulos al navegar.
• Personalización del carrusel: max-width de 600px y object-fit: contain para mantener la calidad de las imágenes.
• Estilos específicos para las tarjetas (.card img) con alturas fijas y recortes suaves.

Partes 3 y 4: Multimedia e Interactividad

3.1 Contenido Multimedia Añadido
• Imágenes: Uso intensivo del formato .webp para fotografías de jugadores y noticias para reducir el peso sin perder calidad.
• Logotipos: SVG y PNG de alta resolución.
• Carrusel: Implementación de un carrusel optimizado para visualización de noticias destacadas.

3.2 Justificación de la Importancia de Optimizar el Multimedia
La optimización es crítica para evitar que las imágenes pierdan calidad al escalarse (especialmente en el carrusel) y para garantizar una carga rápida en dispositivos móviles, esencial en el sector de los esports.

3.3 Justificación del Uso de Formatos
• WebP: Utilizado en todas las fotos de jugadores y noticias por su excelente relación calidad/peso.
• PNG: Para el logo principal con transparencia.

3.4 Procesos de Optimización Aplicados
Se ha ajustado el carrusel multimedia a un tamaño máximo controlado (600px) y se ha aplicado object-fit: contain con fondo negro para evitar el pixelado de las imágenes originales al estirarse en pantallas grandes.

4.1 Componentes Interactivos Implementados
• Menú de navegación interactivo.
• Carrusel con controles táctiles y de ratón.
• Efectos hover en tarjetas de jugadores que mejoran la experiencia de usuario.

Parte 5: Accesibilidad y Usabilidad

5.1 Principios de Accesibilidad Aplicados
El sitio Movistar KOI se ha desarrollado siguiendo las pautas WCAG 2.1 nivel AA. Los principios fundamentales (POUR) se aplican de la siguiente manera:
Perceptible
• Todas las imágenes informativas tienen atributo alt descriptivo (ej. "Elyoya - Jungla").
• Las imágenes decorativas y fondos no requieren alt o se gestionan por CSS.
• Los iconos de navegación y redes sociales tienen etiquetas descriptivas.
• Contraste de color mínimo 4.5:1 para texto normal (#fff sobre #2E3192 = 4.6:1; #fff sobre #212529 = 15.9:1).
Operable
• Todos los elementos interactivos (navbar, carrusel, botones) son accesibles por teclado.
• Los menús desplegables y botones tienen estados focus claros.
• No hay contenido que parpadee de forma peligrosa para usuarios con epilepsia.
• La navegación por secciones mediante anclas es fluida y no pierde el foco.
Comprensible
• El idioma del documento está correctamente declarado: <html lang="es">.
• El formulario de contacto incluye labels claros y asociados a sus inputs.
• La estructura de navegación es consistente en toda la página (Single Page Application style).
Robusto
• El HTML es semánticamente correcto: uso de <header>, <nav>, <section>, <article>, <footer> y jerarquía de h1-h6.
• Los componentes de Bootstrap incluyen atributos ARIA necesarios (aria-expanded, aria-label).

5.2 Desafíos de Accesibilidad
Se han abordado los siguientes retos:
• Carrusel Multimedia: Añadidos aria-labels en los botones de control y gestión del estado activo.
• Contraste en modo oscuro: Asegurar que el azul corporativo sea legible sobre fondos muy oscuros.
• Formulario: Asegurar que los campos requeridos sean identificables por lectores de pantalla.

5.3 Análisis de Usabilidad
Análisis según los 10 heurísticos de Nielsen aplicados a Movistar KOI:
Heurístico | Implementación en el proyecto | Valoración
--- | --- | ---
Visibilidad del estado | Navbar cambia al hacer scroll. Indicadores activos en carrusel. | Excelente
Correspondencia real | Uso de terminología de Esports (Roster, LEC, Coach). Logos oficiales. | Excelente
Control del usuario | Control total sobre el carrusel y navegación por anclas. | Bueno
Consistencia | Identidad visual de KOI unificada en toda la web. | Excelente
Prevención de errores | Formulario con campos requeridos (required) y tipos de input adecuados. | Bueno
Reconocer vs recordar | Navegación sticky siempre presente. Secciones bien diferenciadas. | Excelente
Flexibilidad y eficiencia | Acceso rápido a secciones clave desde el inicio. | Bueno
Diseño minimalista | Estética limpia, centrada en el contenido de los jugadores y noticias. | Excelente
Ayuda ante errores | Mensajes de validación nativos del navegador en el formulario. | Adecuado
Ayuda y documentación | Información clara sobre la trayectoria de los jugadores mediante enlaces externos. | Bueno

5.4 Herramientas de Verificación
• WAVE Web Accessibility Evaluation Tool: Análisis de la estructura y accesibilidad.
• Lighthouse (Chrome DevTools): Auditoría de rendimiento, accesibilidad y SEO.
• Keyboard-only navigation: Verificación manual de que toda la web es navegable sin ratón.

5.5 Verificación en Diferentes Navegadores
• Google Chrome: Funcionamiento perfecto (entorno principal de desarrollo).
• Mozilla Firefox: Verificado y corregido el comportamiento del carrusel.
• Microsoft Edge: Compatibilidad total.
• Dispositivos Móviles: Diseño responsive verificado en Android e iOS.

5.6 Conclusiones Finales del Proyecto
El desarrollo de Movistar KOI ha permitido integrar conocimientos técnicos de diseño de interfaces con las necesidades reales de una marca de Esports. Los puntos clave han sido:
• La potencia de Bootstrap 5 para crear bases sólidas y responsivas rápidamente.
• La importancia crítica de la optimización multimedia: el ajuste del carrusel a un tamaño controlado fue vital para mantener la nitidez de las imágenes.
• El diseño "Mobile First": asegurar que el roster de jugadores sea legible y estético en pantallas pequeñas.
• La accesibilidad como pilar: el uso de HTML semántico y contrastes adecuados mejora la experiencia para todos los usuarios.

5.7 Webgrafía — Parte 5
• Eniun — Diseño y desarrollo de webs accesibles
• Bootstrap 5.3 — Accesibilidad oficial
• Nielsen Norman Group — 10 Heurísticos de Usabilidad
• W3C — WCAG 2.1 Quick Reference

Webgrafía General
• MDN Web Docs — Referencia de HTML5, CSS3 y JS
• Google Fonts — Montserrat y Roboto
• Movistar KOI / LEC — Información oficial del equipo y liga
• Squoosh.app — Optimización de imágenes .webp
• Bootstrap Icons — Iconografía del sitio
