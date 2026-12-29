# Lambda23 Aqua

[English](README.md) | [简体中文](README.zh.md) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md) | Español

Echaba de menos el aspecto del viejo Mac OS X: la interfaz Aqua de la era Tiger, todo rayas finas y botones de cristal. Así que la reconstruí para Obsidian. CSS puro, sin nada incluido: ni gráficos, ni fuentes, ni imágenes, solo degradados y sombras haciendo el trabajo como en 2005.

![Aqua en modo claro](screenshots/main.png)

Esto no es Tahoe ni Liquid Glass, ni tampoco el amarillo de Apple Notes: es 2005, Tiger, la era del cristal.

La idea que tuve presente mientras lo hacía: un tema debe sentirse nativo y no estorbar. Si notas el tema mientras escribes, probablemente algo está mal. Así que el exterior es inconfundiblemente Aqua, pero la nota en sí se queda tranquila: una página blanca sobre un escritorio gris, tipografía estilo Lucida y nada compitiendo con tu texto.

## Qué incluye

- **Exterior de ventana con rayas finas** en barras de título, barras de herramientas, huecos de pestañas, la cinta, la barra de estado, los modales y la paleta de comandos
- **Botones de cristal** — cápsulas brillantes, con el botón predeterminado azul y luminoso para las acciones principales, y interruptores y controles deslizantes de gelatina
- **Semáforos** (rojo / amarillo / verde, en orden Mac, con símbolos al pasar el cursor) donde Obsidian dibuja su propio marco; con el marco nativo de macOS tienes los de verdad
- **Barras de desplazamiento azules de gelatina** sobre pistas con rayas, botones de flecha incluidos
- **Barra lateral como la lista de fuentes del Finder** — gris azulado pálido, barra de selección azul brillante, iconos de carpeta Aqua en el explorador de archivos y una lista jerárquica sencilla en el panel de etiquetas, con etiquetas anidadas sangradas con línea guía y los conteos tranquilos a la derecha
- **Campos de búsqueda en cápsula** y huecos de entrada hundidos, como siempre fueron los campos de Aqua
- **Apariencia Graphite**, la misma elección Blue o Graphite que Mac OS X ofrecía en Preferencias del Sistema: tiñe todo, selección, barras de desplazamiento, etiquetas y demás, no solo el color de acento
- **Un modo oscuro** que el Aqua clásico nunca tuvo: ventanas de grafito, controles de cristal legibles. Es una interpretación, e intenté que se sintiera como la que Apple habría lanzado. Mantengo las capas bien separadas —página, barra lateral, bordes— para que se lea bien, y los bloques de código (huecos fríos) nunca se confunden con las citas (papel cálido); en las tablas anchas, una sombra en el borde avisa de que hay más para desplazar

Cada superficie está cuidada, no solo el editor: encabezados, enlaces, etiquetas, tareas, callouts de todo tipo, citas, tablas con rayas como la vista de lista del Finder, bloques de código y colores de sintaxis, propiedades en un hueco tranquilo, Canvas, Bases, grafo, ajustes, menús, avisos — y la interfaz móvil, con controles de cristal de tamaño táctil y cajones tipo lista de fuentes.

![Aqua en modo oscuro](screenshots/aqua-desktop-dark-reading.png)

![Graphite, la otra apariencia](screenshots/aqua-desktop-graphite-light.png)

![Móvil, el mismo cristal](screenshots/aqua-mobile-light.png)

## Opciones

Instala el plugin [Style Settings](https://github.com/mgmeyers/obsidian-style-settings) si quieres ajustar cosas:

- **Apariencia** — Blue (predeterminada) o Graphite. El ajuste de color de acento de Obsidian no tiene efecto aquí; estas dos son toda la elección, exactamente como en Preferencias del Sistema
- **Página del documento** — Sheet (predeterminada; página blanca sobre escritorio gris, como Vista Previa en Tiger) o Flat (de borde a borde)
- **Intensidad de las rayas** — Normal (predeterminada), Sutil o Desactivada
- **Tipografía** — estilo Lucida Grande (predeterminada) o la predeterminada de tu sistema. Lucida Grande viene con macOS; en Windows/Android la pila recurre a fuentes del sistema, así que se verá un poco distinto de las capturas
- **Tamaño de fuente de la interfaz** — 11–16px (predeterminado 13)

Sin Style Settings los valores predeterminados están completos; no lo necesitas.

## Instalación

Ya está en el directorio de la comunidad: **Ajustes → Apariencia → Temas → Gestionar**, busca **Lambda23 Aqua**, instálalo y úsalo. Ficha: https://community.obsidian.md/themes/lambda23-aqua

La instalación manual también funciona: copia `manifest.json` y `theme.css` en
`<tu-vault>/.obsidian/themes/Lambda23 Aqua/` y luego selecciona **Lambda23 Aqua** en **Ajustes → Apariencia → Temas**.

Requiere Obsidian 1.9.0 o posterior. Funciona en escritorio y móvil.

## Limitaciones conocidas

- Las citas en modo edición tienen el borde derecho recto mientras que en modo lectura es redondeado. El DOM por líneas del editor de Obsidian no tiene marcas de primera/última línea, y redondear cada línea se ve peor, así que lo dejé.
- El texto blanco sobre el botón de cristal predeterminado no alcanza el contraste WCAG AA. Es fiel al original; todo lo demás lo mantuve legible.
- Los semáforos solo aparecen donde Obsidian dibuja su propio marco de ventana. En macOS con el marco nativo son los botones reales de Apple.

## Licencia y aviso

GPL-3.0. Copyright (C) 2026 lambda23kimi.

Lambda23 Aqua es un tema de homenaje independiente, inspirado en la interfaz clásica Mac OS X Aqua. No contiene gráficos, fuentes ni recursos de Apple: cada efecto está dibujado con CSS. No está afiliado ni respaldado por Apple Inc. Mac OS X y Aqua son marcas comerciales de Apple Inc.
