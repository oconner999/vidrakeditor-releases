# Guía de uso de VidrakEditor

VidrakEditor es un editor de video gratuito para Windows, sin anuncios y sin marca de agua. Está en versión beta: puede tener errores, así que guarda copias de tus archivos importantes.

## En cinco pasos

1. Crea un proyecto y elige el formato: horizontal, vertical o cuadrado.
2. Arrastra tus videos a la timeline, la franja de abajo.
3. Corta lo que sobra y borra esas partes.
4. Agrega textos, una intro y un cierre.
5. Pulsa **Exportar** y elige la resolución.

## Instalar

1. Descarga el instalador desde la página oficial: https://github.com/oconner999/vidrakeditor-releases/releases/latest
2. Abre el archivo `VidrakEditor-<versión>-setup.exe`.
3. Si sale el aviso azul "Windows protegió su PC", pulsa **Más información** y después **Ejecutar de todas formas**. Sale porque la app no tiene un certificado de pago de Windows.
4. Sigue los pasos. No pide permisos de administrador.

Descárgalo solo desde esa página. Las versiones nuevas se descargan solas y se instalan cuando tú aceptas, con el botón que aparece arriba.

### Requisitos

- Windows 10 u 11 de 64 bits.
- Procesador Intel Core de 6.ª generación o más nuevo, o AMD Ryzen.
- 8 GB de memoria RAM; 16 GB si vas a trabajar en 4K.
- Tarjeta de video opcional: una NVIDIA, Intel o AMD puede acelerar la exportación.

## Primer inicio

La primera vez se abre un asistente corto. Te pide el idioma y, si quieres, tu nombre; pregunta qué tipo de videos vas a hacer, propone dónde guardar todo y prueba tu PC.

![Paso "Tus videos" del asistente de primer inicio](img/es-asistente.webp)

- Lo que elijas en **Tus videos** solo sirve para sugerirte un formato.
- En **Carpetas** se propone el disco con más espacio libre.
- En **Rendimiento** la app mide tu PC para exportar más rápido. Puedes pulsar **Saltar** y se medirá sola más adelante.

Todo se cambia después en **Herramientas > Ajustes**. Si prefieres mirar primero, abre el **Proyecto de ejemplo** desde Inicio.

![Pantalla de inicio](img/es-inicio.webp)

## Crear un proyecto

1. En Inicio, elige un formato o pulsa **Nuevo proyecto**.
2. Escribe un nombre.
3. Elige los FPS (cuadros por segundo): 60 se ve más fluido, 30 pesa menos.

![Ventana para crear un proyecto](img/es-nuevo.webp)

Formatos disponibles:

- 16:9, horizontal: YouTube y pantallas.
- 9:16, vertical: TikTok, Shorts y Reels.
- 1:1, cuadrado: publicaciones.
- 4:5, 4:3 y 21:9: otros tamaños.

Si no estás seguro, no importa: el formato se cambia en cualquier momento. Si el proyecto está vacío, al importar tu primer video toma sus cuadros por segundo (30 o 60).

La app guarda una copia automática cada pocos segundos, pero el archivo del proyecto se guarda con **Ctrl+S**. Si la app se cierra de golpe, al volver a abrir el proyecto te ofrece **Recuperar** los cambios.

## Conocer el editor

![El editor con un proyecto abierto](img/es-editor.webp)

- **Recursos**, a la izquierda: tus archivos, los textos y las plantillas.
- Vista previa, en el centro: así va a quedar el video.
- **Detalles**, a la derecha: las opciones de lo que tengas seleccionado.
- La timeline, abajo: el video armado por pistas, de izquierda a derecha.

## Importar videos, audio e imágenes

Hay tres maneras:

- En **Medios**, pulsa **Importar**.
- Arrastra archivos desde el Explorador de Windows al panel Medios.
- Arrástralos directo a la timeline: se importan y quedan donde los sueltas.

Se aceptan estos formatos:

- Video: MP4, MOV (también el de iPhone), MKV, WebM, AVI y M4V.
- Audio: MP3, WAV, FLAC, M4A, AAC y OGG.
- Imagen: PNG, JPG y WebP (sin animación).

Los videos e imágenes quedan en **Medios** y las canciones, en **Audio**. Para llevar un archivo a la timeline, arrástralo o hazle doble clic.

Tus archivos originales nunca se modifican. El proyecto solo recuerda dónde están: si los mueves de carpeta, usa **Relocalizar** en Medios.

### Copias livianas

Algunos videos son pesados para editar: los de más de 1080p, más de 60 fps, HDR, casi todos los WebM y AVI, o los que tu PC no puede reproducir. Para esos, la app prepara una copia liviana en segundo plano. Mientras tanto puedes editar con el original, y al exportar siempre se usa el original.

### Videos HDR de celular

Muchos celulares graban en HDR. La app los convierte a colores normales (SDR), y se ven igual en la vista previa y en el video exportado. Exportar en HDR no está disponible.

## Editar en la timeline

- **Mover:** arrastra un clip.
- **Recortar:** arrastra uno de sus bordes. Lo recortado no se pierde: estira el borde y vuelve.
- **Dividir:** pon el cabezal (la línea roja) donde quieras y pulsa **S**.
- **Borrar:** selecciona el clip y pulsa **Supr**. El hueco no se cierra solo: arrastra los clips siguientes.
- **Seleccionar varios:** haz clic en cada uno con **Ctrl** apretado.
- **Deshacer** con **Ctrl+Z** y **Rehacer** con **Ctrl+Y**.

### Pistas

Cada tipo de contenido tiene su pista: plantillas, video, zoom, texto y audio. Con los botones **Video** y **Audio** de la barra de la timeline agregas más. A la izquierda de cada pista puedes bloquearla, ocultarla, silenciarla o quitarla, y con doble clic en el nombre se lo cambias.

### Regla, acercar y alejar

La regla de arriba muestra el tiempo: `20:00` son minutos, `1:00:00` es una hora y `15f` son cuadros. En el reproductor y en Detalles se lee como horas:minutos:segundos:cuadros.

Usa **Ctrl** con la rueda del ratón para acercar o alejar, y **Shift+Z** para ver todo. Para trabajar con un bloque corto en un video largo, acércate primero.

### Imán y marcadores

- Con el imán, los clips se pegan entre sí y a los marcadores. Se activa o desactiva con **N**.
- **M** pone un marcador en el cabezal. Haz clic en él para cambiarle el nombre o el color.

### Volumen y encuadre

Selecciona un clip y mira **Detalles**. Ahí están el **Volumen**, la posición, la escala y la rotación. Si el video trae varias pistas de audio, como muchas grabaciones de OBS, puedes ajustar cada una por separado.

## Vista previa, formato y fondo

- **Espacio** reproduce y pausa. **←** y **→** avanzan cuadro por cuadro.
- El volumen del reproductor solo cambia lo que oyes al editar, no el video exportado.
- El botón del formato, debajo del video, cambia el proyecto al instante.

![Un video horizontal en formato vertical con fondo desenfocado](img/es-vertical.webp)

Cuando el video no llena la pantalla, se ve un fondo. Haz clic en un lugar vacío de la timeline y en Detalles elige **Desenfocado**, **Negro**, **Color** o **Llenar (recorta el video)**.

En 9:16 y 4:5 puedes activar la **Vista de plataforma**. Muestra qué partes tapan los botones de TikTok, Shorts o Reels. Es solo una guía y no sale en el video.

Para hacer otra versión del mismo video, por ejemplo una vertical, usa **Archivo > Duplicar como**.

## Textos

1. Pon el cabezal donde quieres el texto.
2. Abre **Texto** en el panel izquierdo.
3. Haz doble clic en **Texto vacío** o en uno de los **Textos destacados**.
4. Escribe en Detalles y elige fuente, tamaño, color, borde, sombra y animación.

![Un texto destacado y sus opciones en Detalles](img/es-textos.webp)

Para que dure más o menos, arrastra sus bordes en la timeline. Si te gusta cómo quedó, **Guardar como preset** lo deja listo para otros videos.

## Intros y cierres

### Crear y poner

1. Abre **Plantillas** y pulsa **Crear intro** o **Crear cierre**.
2. Escribe el nombre de tu canal, agrega tu logo si quieres y elige el estilo y la duración.
3. Pulsa **Guardar e insertar**. La intro va al principio y el cierre, al final.

![Último paso del asistente para crear una intro](img/es-intro-asistente.webp)

También hay ejemplos listos: haz doble clic en uno para ponerlo. La intro va en su propia pista, encima del video. Si no quieres que lo tape, corre los clips hacia la derecha.

### Cambiar una intro ya puesta

Selecciónala en la timeline. En Detalles cambias sus textos, el logo, el fondo y la duración, y los cambios valen solo para ese video.

![Una intro seleccionada, con sus textos en Detalles](img/es-intro-editar.webp)

- **Duración:** de 1 a 30 segundos, arrastrando los bordes o escribiéndola. La entrada y la salida mantienen su velocidad; solo se alarga el medio.
- **Guardar como plantilla nueva** la agrega a tu biblioteca.
- **Actualizar la plantilla** reemplaza la original. Los videos donde ya la usaste no cambian.

## Zoom

1. Pon el cabezal donde quieres acercar la imagen.
2. Pulsa **Zoom** en la barra de la timeline.
3. En Detalles pulsa **Elegir enfoque en la vista previa** y haz clic en el punto que quieres acercar.
4. Ajusta la escala y lo que tarda en entrar y salir.

## Portada

El botón **Portada** crea la miniatura del video. Usa un cuadro del video o una imagen tuya, agrega textos y pulsa **Guardar y exportar JPG**.

![Ventana de la portada](img/es-portada.webp)

## Exportar

![Ventana Exportar](img/es-exportar.webp)

- **Resolución:** 1080p es la recomendada. Elegir una mayor que la de tu video lo agranda, pero no lo hace más nítido.
- **Cuadros por segundo:** 60 solo se puede elegir si tu proyecto y tu video lo aprovechan.
- **Formato de archivo:** MP4 se ve en todas partes. MOV es para Mac e iPhone, y MKV, para guardar archivos largos. El video y el audio son los mismos.
- **Formato de video:** H.264 se ve en todas partes. HEVC comprime mejor, pero algunos reproductores de Windows necesitan una extensión para verlo.
- **Exportar con:** la app usa tu tarjeta de video si sirve; si no, el procesador. La calidad máxima usa el procesador y tarda más.
- **Render rápido:** déjalo activado. Las partes sin nada encima se procesan directo de tu video.

El tiempo estimado se basa en tus exportaciones anteriores, así que la primera vez puede no aparecer. Es aproximado, sobre todo en videos cortos.

Mientras exporta puedes seguir editando. En **Exportaciones** ves cuánto falta, y puedes cancelar o abrir la carpeta. Si se interrumpe, **Reanudar** sigue desde donde quedó.

## Atajos de teclado

También están en **Ayuda > Atajos de teclado**.

### Programa

- **Ctrl+N**: nuevo proyecto
- **Ctrl+O**: abrir proyecto
- **Ctrl+S**: guardar
- **Ctrl+Shift+S**: duplicar como
- **Ctrl+E**: exportar
- **Ctrl+,**: ajustes
- **F1**: atajos de teclado
- **F11**: pantalla completa
- **Alt+F4**: salir

### Edición

- **Ctrl+Z**: deshacer
- **Ctrl+Y** o **Ctrl+Shift+Z**: rehacer
- **Ctrl+A**: seleccionar todos los clips
- **Supr** o **Retroceso**: borrar los clips seleccionados
- **Esc**: quitar la selección

### Reproducción

- **Espacio**: reproducir o pausar
- **Shift+Espacio**: detener y volver a donde empezó
- **←** y **→**: un cuadro atrás o adelante
- **Shift+←** y **Shift+→**: un segundo atrás o adelante
- **Inicio** y **Fin**: ir al principio o al final
- **L**: repetir en bucle
- **Shift+M**: silenciar la vista previa
- **F**: pantalla completa del video

### Timeline

- **S**: dividir en el cabezal
- **M**: agregar un marcador
- **N**: activar o desactivar el imán
- **+** y **−**: acercar o alejar
- **Ctrl+rueda**: acercar o alejar con el ratón
- **Shift+Z**: ver toda la timeline

## Reportar un problema o sugerir algo

- **Reportar** (el salvavidas de la barra superior): cuéntanos qué falló.
- **Sugerir** (el foco): cuéntanos qué te gustaría que hiciera la app.

![Ventana para enviar una sugerencia](img/es-sugerir.webp)

Puedes agregar capturas y tapar lo que no quieras mostrar. Antes de enviar ves exactamente qué se manda. En **Ayuda > Mis envíos** está lo que mandaste, y ahí te avisamos si se corrigió o se agregó.

## Donaciones

VidrakEditor es gratis y todo funciona igual, dones o no. Si quieres ayudar, usa el botón **Donaciones** de la barra superior. Los datos oficiales son los que muestra la app. Si ves otros en alguna página, no envíes dinero y avísanos.

## Privacidad

Tus videos y proyectos se quedan en tu PC. Los reportes y las sugerencias se envían solo cuando tú lo decides, sin tus videos ni los nombres de tus archivos. La app se conecta a internet para buscar versiones nuevas y los datos de donación. El detalle está en **Ayuda > Privacidad**.

## Qué todavía no está

Esto llega en próximas versiones:

- Efectos de video y cámara lenta.
- Transiciones entre clips.
- Subtítulos automáticos.
- Separar el audio de un video.
- Elementos gráficos.
- Mover textos y logos con el ratón en la vista previa. Hoy se hace con la posición, en Detalles.
- Las funciones de los módulos **Dota** y **Música**.

## Preguntas frecuentes

### ¿Es gratis? ¿Pone marca de agua?

Es gratis, sin anuncios y sin marca de agua. Puedes usar tus videos también con fines comerciales.

### ¿Funciona sin tarjeta de video?

Sí. Exporta con el procesador y tarda más.

### ¿Qué archivos puedo importar?

Video MP4, MOV, MKV, WebM, AVI y M4V; audio MP3, WAV, FLAC, M4A, AAC y OGG; e imágenes PNG, JPG y WebP. Los videos de iPhone se importan tal como salen del teléfono.

### ¿Dónde quedan mis videos exportados?

En la carpeta de exportaciones. La ventana Exportar te muestra cuál es y ahí mismo puedes cambiarla. Cuando el video termina, abre **Exportaciones** y pulsa **Abrir carpeta**.

### ¿Cómo actualizo la app?

Se descarga sola cuando hay una versión nueva. Cuando está lista aparece un botón arriba: púlsalo y elige **Reiniciar e instalar**. Tus proyectos no se tocan.

### ¿Por qué no puedo exportar a 60 fps?

Porque tu proyecto o tu video es de 30. Los cuadros se repetirían y el archivo pesaría más sin verse más fluido.

### Falta un archivo en mi proyecto

Se movió o se borró. En Medios usa **Relocalizar**, o **Buscar en carpeta** si faltan varios.

### ¿Cómo hago para que un clip no se mueva por error?

Bloquea su pista con el candado que está a la izquierda.

### El disco se está llenando

En **Herramientas > Ajustes** puedes usar **Limpiar caché**. Borra las copias livianas y las miniaturas, no tus videos, y se vuelven a crear cuando hacen falta.

### ¿Hay versión para Mac o Linux?

Por ahora, solo Windows.
