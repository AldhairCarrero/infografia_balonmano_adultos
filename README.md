🤾 Infografía Interactiva: Dinámica y Táctica del Balonmano
Estado del proyectoHTML5CSS3JavaScriptOrejaPWA

Recurso educativo interactivo tipo PWA (Progressive Web App) que explora los fundamentos tácticos, técnicos y estratégicos del balonmano. Diseñado con una estética premium de modo oscuro, estructura modular tipo tablero (Bento UI) y pensado para el aprendizaje profundo de un público adulto (30-50 años).

🎯 Propósito Pedagógico
La aplicación no es solo una pieza visual atractiva, sino un recurso pedagógico real que:

Favorece la comprensión mediante clasificación tipográfica y segmentación del contenido.
Organice la información en bloques modulares para exploración autónoma y no lineal.
Conecta los contenidos con situaciones reales de juego y toma de decisiones tácticas.
Aplicación de principios de diseño instructivo y educación para adultos (andragogía).
✨ Características principales
Estética Dark Mode Premium: Interfaz sofisticada tipo análisis deportivo con acentos en cian, ámbar y coral.
Arquitectura Bento UI / Dashboard: Grilla modular que permite la navegación no lineal por módulos de conocimiento.
Cancha Interactiva (SVG): Diagrama oficial (40x20m) con zonas clickeables que despliegan información táctica.
Efectos Visuales Avanzados:
Tarjetas de posiciones con efecto Flip 3D (doble cara).
Tarjetas de técnicas con Glassmorphism Glowing y animación flotante.
Partículas dinámicas y gradientes luminosos en el Hero.
Autoevaluación: Quiz de opción múltiple con retroalimentación inmediata, progreso visual y resumen final.
Accesibilidad (WCAG y DUA):
Alternar Modo de Alto Contraste.
Navegación por teclado y estados de foco visibles.
Etiquetas ARIA y enlace para saltar al contenido.
Respeto por prefers-reduced-motion.
PWA Instalable: Service Worker embebido y Manifest vía Data URI para funcionamiento offline básico e instalación en dispositivos móviles y de escritorio.
📚 Módulos de Contenido
La aplicación está dividida en las siguientes secciones interactivas:

Reglas Básicas: Fundamentos normativos, duración, sanciones y regla de pasos.
La Cancha: Dimensiones oficiales, áreas de 6m, líneas de 7m y 9m con análisis táctico por zona.
Posiciones de juego: Portero, Extremos, Laterales, Central y Pivote (función, atributos y rol en el sistema).
Técnicas de Lanzamiento: Suspensión, Apoyo y Cadera (cuándo usarlas, ventajas y lectura táctica).
El Portero: Análisis del jugador clave (reflejos, contraataque, defensa de 7m).
Dinámica Táctica: Cruce, Bloqueo del pivote, Transición ofensiva, Circulación rápida y Fijación defensiva.
Datos Rápidos: Referencia visual inmediata de las métricas más importantes del deporte.
Autoevaluación: Test de 5 preguntas con retroalimentación adaptativa.
🛠️ Tecnologías Utilizadas
Frontend: HTML5 semántico, CSS3 avanzado (Variables, Grid, Flexbox, Keyframes), JavaScript Vanilla (ES6+).
Estilos: Bootstrap 5 (Reboot, Utilidades, Acordeones, Navbar).
Iconos y fuentes: Font Awesome 6, Google Fonts (Rajdhani, DM Sans).
Gráficos: SVG en línea para el diagrama de la cancha.
PWA: Manifest embebido (Data URI) y Service Worker básico (Blob).
🚀 Cómo Ejecutar el Proyecto
Al ser un archivo único y autónomo, el despliegue es inmediato:

Descarga o clona el repositorio.
Abra el archivo index.htmlen cualquier navegador moderno (Chrome, Edge, Firefox, Safari).
Para funcionalidad PWA completa (Instalación / Offline)
Los Service Workers requieren un entorno servidor para funcionar correctamente según las políticas de seguridad de los navegadores.

Instale una extensión de servidor local en su editor (ej. Live Server en VS Code) o use Python/Node.js.
# Con Python 3python -m http.server 8000
Abre en tu navegador.http://localhost:8000
Verás el icono de instalación de PWA en la barra de direcciones.
🎨 Diseño y Accesibilidad
El diseño sigue los lineamientos del Diseño Universal para el Aprendizaje (DUA) :

Múltiples formas de representación: Textos claros, iconos distintivos, diagramas SVG interactivos y tarjetas con profundidad progresiva (superficie -> detalle en flip/glown).
Múltiples formas de compromiso: Quiz interactivo con retroalimentación inmediata, exploración libre a través de Bento UI.
Múltiples formas de acción y expresión: Navegación por teclado, soporte para lectores de pantalla (ARIA), y modo de alto contraste para personas con baja visión.
👨‍🏫 Créditos
Diseño Instructivo y Desarrollo: Aldhair Carrero
Herramienta interactiva bajo lineamientos desarrollados DUA y estándares de accesibilidad WCAG.
📄 Licencia
Este proyecto se distribuye bajo la licencia MIT. Siéntete libre de usar, modificarlo y distribuirlo con fines educativos. ```