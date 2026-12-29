# PixelForge

Editor profesional de pixel art para Android, pensado para crear recursos 2D y trabajar sin conexión.

## Objetivo del proyecto

PixelForge reúne en una sola aplicación móvil herramientas para dibujar pixel art, editar imágenes, crear animaciones, tilesets y hojas de sprites, y exportar recursos listos para usar en proyectos como los de Godot.

## Diseño de interfaz

- Diseño adaptable a orientación vertical y horizontal.
- Tema oscuro carbón con acentos verde lima.
- Paleta de colores, navegación de capas y paneles flotantes.
- Controles táctiles de dirección y zoom.
- Dock principal compacto con exactamente siete herramientas: **Lápiz, Goma, Relleno, Cuentagotas, Formas, Selección y Capas**.
- Las herramientas avanzadas se agrupan en un único botón **Forja**, que abre una hoja inferior (bottom sheet) compacta con cuatro pestañas: **Limpieza**, **Luz/Color**, **Animación** y **Probar en juego**.
- La hoja Forja debe adaptarse a pantallas pequeñas y a ambas orientaciones, sin ocultar innecesariamente el lienzo.

## Herramienta Selección — comportamiento táctil

La herramienta **Selección** debe ofrecer una interacción clara y directa sobre el lienzo:

- Mientras el usuario dibuja una selección rectangular, mostrar en tiempo real el contorno del recuadro y destacar visualmente todos los píxeles incluidos en la selección. El usuario debe poder distinguir con claridad qué zona está seleccionada.
- Una vez creada la selección, arrastrar desde cualquier punto del interior del recuadro debe mover el contenido seleccionado junto con su área de selección, siguiendo el dedo y ajustándose a la cuadrícula de píxeles.
- Arrastrar desde el borde o las esquinas (si se habilita el redimensionado) debe ajustar los límites de la selección sin mover accidentalmente su contenido.
- Al tocar cualquier zona del lienzo que esté fuera del recuadro activo, se debe cancelar la selección y quitar su resaltado.
- Los toques dentro de la selección no deben deseleccionarla: deben permitir iniciar el movimiento.
- Mostrar una previsualización durante el movimiento y confirmar la nueva posición al soltar el dedo.
- Respetar transparencia y capas: mover solo los píxeles pertenecientes a la capa activa o al alcance configurado, sin alterar otras capas.
- Integrarse con deshacer/rehacer. Cancelar una operación en curso debe restaurar la posición anterior.
- El movimiento debe ser preciso en zooms distintos y en orientación vertical u horizontal.

## Herramientas principales previstas

- Lienzos de 16×16, 32×32, 64×64 y 128×128.
- Dibujo y edición píxel por píxel.
- Organización y edición de capas.
- Conversión de imágenes a pixel art en el propio dispositivo.
- Eliminación de fondos con selección tipo varita mágica.
- Creación y edición de tilesets.
- Importación de vídeos locales y extracción de fotogramas.
- Selección, recorte, redimensionado y ordenación de fotogramas.
- Exportación de PNG, GIF, spritesheets y tilesets.
- Flujo de trabajo offline para las herramientas principales.

## Forja — ocho herramientas avanzadas

Forja es el centro de herramientas especializadas. Todas las operaciones deben ofrecer vista previa, permitir cancelar antes de aplicar y respetar el lienzo, la selección activa, la transparencia y las capas. Cuando corresponda, los cambios deben ser reversibles mediante deshacer/rehacer y mantener intacto el original.

### Pestaña Limpieza

#### 1. Stair-Fixer — corrección de escaleras
- Detectar bordes con patrones de píxeles irregulares (jaggies) y escalones visualmente accidentales.
- Señalar los segmentos sospechosos y mostrar una propuesta de corrección.
- Permitir corregir con un toque o revisar cada sugerencia individualmente.
- No modificar automáticamente contornos intencionales, detalles pequeños ni píxeles protegidos por la selección o capa bloqueada.

#### 2. Cleanup Radar — radar de limpieza
- Analizar el sprite y resaltar posibles píxeles aislados de 1×1, banding y colores casi idénticos.
- Presentar cada hallazgo como sugerencia, con zoom y opción de aceptar, ignorar o proteger.
- Evitar borrar detalles intencionales: ningún hallazgo se elimina sin confirmación del usuario.
- Permitir recorrer los hallazgos uno por uno y limitar el análisis a la capa o selección actual.

### Pestaña Luz/Color

#### 3. Rim-Light Forge — luz de contorno
- Añadir luz de borde a las zonas del sprite expuestas según un ángulo de iluminación configurable.
- Permitir elegir colores de luz y sombra, intensidad y dirección.
- Respetar la paleta existente mediante colores disponibles o una opción de cuantización controlada.
- Mostrar la vista previa antes de aplicar y permitir trabajar sobre una capa separada.

#### 4. Pressure/Tilt Ramp — rampa de presión/inclinación
- Permitir mapear la velocidad del trazo o un control deslizante lateral a tonos oscuros, medios y claros.
- Cambiar el tono del trazo de forma gradual sin tener que abrir continuamente la paleta.
- Incluir ajuste de sensibilidad, inversión de la rampa y selección de los tres tonos.
- Si el dispositivo no proporciona datos de presión o inclinación, ofrecer el control deslizante táctil como alternativa.

#### 5. Multiverso — variaciones de paleta
- Generar cuatro miniaturas alternativas del mismo sprite sin alterar la silueta ni la distribución del sombreado.
- Incluir armonías predefinidas: noche, veneno, hielo, Game Boy y sepia.
- Permitir comparar las variantes en paralelo, elegir una y aplicarla a una capa duplicada o exportarla.
- Mantener el sprite original sin cambios hasta que el usuario confirme.

### Pestaña Animación

#### 6. Squash & Stretch Grid — deformación por cuadrícula
- Aplicar deformaciones discretas ajustadas a la cuadrícula de píxeles (snap-to-grid).
- Facilitar poses de impacto, rebote y respiración para animación frame-by-frame.
- Evitar interpolación borrosa y conservar bordes pixelados nítidos.
- Permitir previsualizar y confirmar la deformación en el fotograma actual o en fotogramas seleccionados.

#### 7. Receta de Sprite — modificadores no destructivos
- Crear una pila ordenable de modificadores editables.
- Incluir contorno, grano, dithering, halftone y sombra proyectada.
- Permitir activar/desactivar, reordenar, ajustar y eliminar cada modificador.
- Conservar el original y permitir aplicar la receta a una copia, a una capa nueva o exportar el resultado.

### Pestaña Probar en juego

#### 8. Mini-Playtest Overlay — prueba rápida en escena
- Abrir una vista de prueba superpuesta al editor, sin abandonar el proyecto.
- Mostrar un mini escenario interactivo con un personaje de prueba y controles táctiles básicos.
- Permitir comprobar colisiones y repetición de tiles en cuadrícula 3×3 o en modo infinito.
- Incluir previsualización CRT/LCD y desplazamiento de cámara (scroll).
- Usar los recursos del proyecto en una vista aislada de prueba, sin modificar los originales.

## Requisitos comunes de Forja

- Funcionamiento local/offline, sin depender de servicios remotos para procesar imágenes.
- Integración con capas, selección, transparencia, paleta, zoom y deshacer/rehacer.
- Previsualización antes de aplicar cambios destructivos.
- Protección de detalles intencionales y opción de excluir capas o zonas.
- Rendimiento adecuado para dispositivos Android modestos; evitar copias de imagen innecesarias.
- Interfaz táctil usable en vertical y horizontal.
- Pruebas para sprites pequeños, transparencias, capas bloqueadas, selecciones parciales y documentos grandes.

## Estado de implementación

Este README describe la visión y los requisitos del proyecto. Una función solo debe marcarse como implementada cuando exista código funcional y haya sido probada en Android. La inclusión de una herramienta en esta lista no significa que ya esté disponible en la APK.

## Hoja de ruta

1. Revisar e integrar el código fuente base y documentar la compilación.
2. Consolidar el lienzo, zoom, herramientas de dibujo, selección interactiva y capas.
3. Implementar y probar las ocho herramientas de Forja, comenzando por Limpieza y Luz/Color.
4. Integrar Animación y Mini-Playtest Overlay.
5. Añadir conversión de imágenes, eliminación de fondo, tilesets y extracción de vídeo a spritesheet.
6. Probar rendimiento, memoria, compatibilidad y exportaciones en Android.
7. Generar una APK nueva y verificar el artefacto de compilación antes de anunciarla como lista.

## Contribuciones

Cada cambio debe explicar qué archivos modifica, qué comportamiento añade y qué pruebas se realizaron. No se deben presentar funciones planificadas como si ya estuvieran terminadas.


## Sistema visual — Taller táctil de precisión

El rediseño visual debe aplicarse a toda la interfaz de PixelForge sin alterar la lógica del lienzo, los datos de imagen, las herramientas ni los flujos de edición existentes.

### Identidad visual y tokens

- Estilo: taller táctil plano de precisión, inspirado en instrumentación técnica. No usar apariencia genérica de Material oscuro ni estética neón.
- Fondo principal: carbón cálido `#12100E`.
- Superficies, paneles y modales: `#191613`.
- Bordes finos de 1 px: `#2D2722`.
- Único color de acento: cobre/ámbar mate `#C87D4B`, reservado para estados activos y acciones principales.
- Texto principal: hueso `#D8CFC4`; texto secundario e iconos: `#9E9387`.
- Iconografía monocroma, consistente y de un solo grosor de trazo.
- No usar emojis en etiquetas, textos, botones ni menús.
- Prohibidos los resplandores, brillos, degradados decorativos, iluminación artificial y sombras pesadas.
- El lienzo conserva siempre los colores originales RGBA. El tema de la interfaz nunca debe teñir, desaturar ni convertir a gris la imagen del usuario.
- Miniaturas, previsualizaciones y escalados de pixel art deben usar interpolación de vecino más cercano / `FilterQuality.none`.

### Correcciones obligatorias de interfaz

- Corregir cualquier `RIGHT OVERFLOWED` en Inicio. La fila de filtros debe desplazarse horizontalmente mediante `SingleChildScrollView` o `ListView.separated`, sin comprimir ni desbordar controles.
- Eliminar acciones duplicadas de Nuevo e Importar. Las acciones principales estarán únicamente en la barra inferior fija o flotante: `+ Nuevo lienzo` e `Importar`.
- Evitar etiquetas truncadas como nombres parciales de PixelForge, fotogramas o capas. Usar restricciones flexibles, anchos mínimos adecuados, icono con etiqueta adaptable o desplazamiento horizontal cuando sea necesario.
- Las tarjetas de proyectos deben mostrar miniaturas reales, nítidas, con `FilterQuality.none` y fondo de damero oscuro sutil para transparencia.
- Usar avisos discretos y no repetitivos; no mostrar mensajes redundantes al reabrir un proyecto.

### Pantalla Inicio — Proyectos

- Encabezado con marca PixelForge, subtítulo `Estudio de pixel art` y búsqueda.
- Filtros desplazables: `Todos`, `Sprites`, `Tilesets`, `Forja`, `Animado`.
- Cuadrícula adaptable de dos columnas con tarjetas planas, borde fino, miniatura real, dimensiones (por ejemplo, `48 × 48 px`) y menú contextual.
- Barra inferior con `+ Nuevo lienzo` como acción principal en cobre sólido y texto oscuro de alto contraste; `Importar` como acción secundaria con borde fino.

### Pantalla Editor

- Barra superior compacta: volver, nombre del proyecto y dimensiones, deshacer, rehacer, guardar y exportar.
- Lienzo centrado con reglas discretas de coordenadas de 0 a N en los bordes superior e izquierdo.
- Controles simples para mostrar/ocultar cuadrícula y ajustar el lienzo a pantalla.
- Tira horizontal de colores recientes con selección marcada mediante corchetes o borde de 1 px y botón para añadir color.
- Cinta compacta de animación con reproducir, velocidad, fotograma/tiempo, piel de cebolla y añadir fotograma.
- Dock inferior con lápiz, goma, relleno, cuentagotas, selección, capas y acceso a Forja. Las herramientas avanzadas permanecen agrupadas dentro del panel Forja para evitar saturar el dock.
- La selección debe mantener el comportamiento táctil especificado en la sección «Herramienta Selección».

### Modal Nuevo lienzo

- Presentación como hoja inferior plana, con borde fino y superficie carbón.
- Presets: 16×16, 32×32, 64×64 y 128×128.
- Controles de incremento/decremento para ancho y alto.
- Vista previa que respete la proporción elegida.
- Selector de fondo `Transparente` o `Sólido`.
- Acción principal `+ Crear lienzo`.

### Componentes Flutter reutilizables requeridos

Crear o adaptar componentes para:
- Tema global `ThemeData` y tokens centralizados de color, tipografía, espaciado, radios y bordes.
- Chips planos de filtro con desplazamiento horizontal.
- Tarjetas de proyecto con miniaturas nítidas y damero de transparencia.
- Tira de colores recientes.
- Dock compacto del editor y hoja inferior de Forja.
- Reglas de coordenadas del lienzo.
- Hoja inferior de creación de lienzo con presets, steppers y vista previa.

### Requisitos de rendimiento y preservación del editor

- Mantener intacta la lógica existente del lienzo y el procesamiento de píxeles.
- El `CustomPainter` debe pintar los valores RGBA originales; los colores del tema solo afectan a controles y superficies de interfaz.
- Evitar reconstruir el lienzo completo por cambios de estado que solo afectan a botones, filtros o paneles.
- Separar widgets y estados de interfaz para limitar repintados; usar `RepaintBoundary` donde resulte apropiado.
- Evitar conversiones de imagen y copias de buffers durante el desplazamiento de paneles o la interacción con controles.
- Mantener gestos de dibujo, selección, zoom y desplazamiento sin conflictos con los nuevos paneles.
- Objetivo de fluidez: 60 fps como mínimo en dispositivos compatibles y hasta 120 fps cuando la pantalla y el dispositivo lo permitan. No prometer esa tasa sin medirla en dispositivos reales.

### Criterios de aceptación visual

- Ninguna pantalla presenta desbordamientos horizontales ni etiquetas cortadas.
- Todos los controles usan la paleta cálida y el acento cobre de forma consistente.
- No aparecen degradados, glow, emojis ni iconos multicolor.
- Los píxeles del lienzo conservan exactamente sus colores y transparencia.
- Las miniaturas mantienen bordes nítidos al escalarse.
- Inicio, Editor, Forja y Nuevo lienzo funcionan en orientación vertical y horizontal.
- El rediseño no rompe herramientas, archivos, proyectos ni operaciones de deshacer/rehacer.
