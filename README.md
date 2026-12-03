Generador de Códigos QR (HTML, CSS y JS)

En este proyecto construimos un generador de códigos QR que convierte texto o URLs en códigos escaneables. 
Aprendi a integrar librerías externas, trabajar con canvas, y descargar imágenes generadas dinámicamente.

Estructura de Archivos
Crearemos una carpeta llamada generador_qr con los siguientes 3 archivos:

index.html: La interfaz con entrada de texto y área de visualización.
style.css: El diseño con fondo blanco para el código QR.
script.js: La lógica de generación y descarga de códigos QR.

El HTML incluye un textarea para ingresar texto, un selector de tamaño, botones para generar y descargar,
y un contenedor para mostrar el código QR.

Importante: Este proyecto usa la librería externa QRCode.js que se incluye desde un CDN.

-CDN de QRCode.js: Incluimos la librería externa que hace todo el trabajo pesado de generar códigos QR.
-textarea: Permite entrada de múltiples líneas.
-select: Opciones de tamaño predefinidas (128, 256, 512 píxeles).
-Librerías externas (CDN): Uso de código de terceros sin instalación.
-QRCode.js: Librería especializada en generar códigos QR.
-Canvas API: Permite dibujar gráficos y exportarlos como imágenes.
-toDataURL(): Convierte un canvas a imagen base64.
-Descarga programática: Simular clics para descargar archivos.
