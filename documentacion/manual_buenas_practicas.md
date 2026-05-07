# MANUAL DE BUENAS PRÁCTICAS - CONTENIDO MULTIMEDIA

## 1. Licencias y Atribución
- Todas las imágenes utilizadas (WebP) provienen de fuentes oficiales de KOI o bancos de recursos con licencia libre.
- Se mantiene un registro de activos en la carpeta `multimedia/`.
- El logotipo es propiedad de KOI Esports.

## 2. Optimización de Imágenes
- **Formato Principal**: WebP (sustituye a JPG/PNG para reducir peso en un 30-50%).
- **Compresión**: Todas las imágenes han sido redimensionadas a un máximo de 800px de ancho y comprimidas sin pérdida visual.
- **Lazy Loading**: Se recomienda el uso del atributo `loading="lazy"` para imágenes fuera de la vista inicial (implementado en el core).

## 3. Uso de Vídeo
- **Formato**: Se utiliza el formato MP4 (H.264) por su alta compatibilidad y excelente relación calidad-peso.
- **Optimización**: El vídeo ha sido comprimido y redimensionado para web, reduciendo el bitrate innecesario sin sacrificar la experiencia visual.
- **Atributos**: Se incluye un atributo `poster` (imagen de pre-carga) para evitar un espacio vacío mientras el vídeo carga.
- **Accesibilidad**: Se recomienda el uso de subtítulos en formato VTT si el contenido tuviera diálogos importantes.

## 4. Rendimiento y SEO
- Uso de etiquetas `alt` descriptivas en todas las imágenes.
- Empleo de formatos modernos (WebP, SVG para iconos).
- Estructura de archivos organizada por categorías.
