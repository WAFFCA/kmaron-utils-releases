# Guía de KmaronUtils

- [Empezar](#empezar)
- [Cada sección](#cada-sección)
- [Atajos](#atajos)
- [Si algo no va](#si-algo-no-va)
- [Con comandos o con una IA](#con-comandos-o-con-una-ia) (desde la versión 1.1.0)

## Empezar

1. [Descarga el instalador](https://github.com/WAFFCA/kmaron-utils-releases/releases/latest) y pulsa **Instalar**.
2. Abre KmaronUtils y elige una sección a la izquierda.
3. Arrastra tus archivos a la ventana.

Tus archivos originales no se tocan. Todo lo nuevo queda en `Videos\KmaronUtils`: las grabaciones en `Grabaciones` y lo demás en `Exportados`.

## Cada sección

| Sección | Qué haces |
| :--- | :--- |
| **Grabar** | Elige pantalla, ventana o solo voz, decide si quieres sonido, micrófono y cámara, y pulsa el botón rojo. Para que se oiga el equipo, activa «Compartir con audio del sistema» al elegir la pantalla. |
| **Capturas** | Captura la pantalla o abre una imagen. Añade flechas, recuadros y texto, tapa lo privado y recorta. |
| **Editar** | Suelta tus videos, corta con `S` y une trozos. Añade textos, música, transiciones y subtítulos, y pulsa **Exportar**. |
| **Convertir** | Suelta los archivos y elige para qué son o qué formato quieres. |
| **Útiles** | Une, parte, pon tu logo, limpia la voz o pasa a vertical, con varios archivos a la vez. |
| **Lienzos** | Elige una plantilla, cambia el texto y guarda la imagen: miniaturas, títulos e historias. |

![Editor de video](capturas/editar.png)

## Atajos

En cualquier sitio, con KmaronUtils abierta:

| Teclas | Qué hacen |
| :--- | :--- |
| `Ctrl+Mayús+F9` | Empieza o termina de grabar |
| `Ctrl+Mayús+F8` | Pausa la grabación |
| `Ctrl+Mayús+F10` | Guarda los últimos segundos |
| `Ctrl+Mayús+F7` | Captura la pantalla |

En el editor:

| Teclas | Qué hacen |
| :--- | :--- |
| `Espacio` | Reproduce o para |
| `S` | Corta donde está la línea |
| `Supr` | Borra lo elegido |
| `Ctrl+Z` · `Ctrl+Y` | Deshace · rehace |
| `Ctrl+D` | Duplica |
| `←` · `→` | Un fotograma; con `Mayús`, un segundo |

## Si algo no va

- **«Windows protegió su PC»:** el instalador no tiene firma de pago. Pulsa **Más información** y **Ejecutar de todas formas**.
- **La grabación no tiene sonido:** vuelve a grabar y activa «Compartir con audio del sistema» al elegir la pantalla.
- **Los subtítulos tardan la primera vez:** se baja un modelo de voz de 148 MB. Después funcionan sin internet.

## Con comandos o con una IA

> Esta parte necesita la versión **1.1.0** o posterior, que todavía no está publicada. Con la 1.0.0 usa la ventana.

`ku` hace lo mismo que la ventana con una línea. Sirve para personas, para scripts y para IAs, y no hace falta tener la ventana abierta. Desde la 1.1.0 esta guía está también en **Ajustes**, con botones para copiar.

- Los archivos originales **nunca se tocan** y nunca se reemplaza uno que ya exista.
- Si no dices dónde, el resultado queda en `Videos\KmaronUtils\Exportados` (o la carpeta elegida en Ajustes). Las capturas y grabaciones, en `Videos\KmaronUtils\Grabaciones`.
- La orden espera a terminar y escribe la ruta del resultado. Código de salida: `0` bien, `1` si algo falló.
- Con `--json` la respuesta es una lista: cada elemento trae `ruta`, `dur` (segundos), `tam` (bytes), `ancho` y `alto`, o `error` y `archivo`.
- Con varios archivos, si uno falla los demás siguen.
- Rutas con espacios, entre comillas.

### Lo más usado

    ku convertir video.mov mp4                          para que se abra en todo
    ku convertir video.mp4 mp4 --peso 16                que quepa en WhatsApp
    ku convertir cancion.wav mp3
    ku cortar video.mp4 --desde 0:10 --hasta 0:25
    ku unir parte1.mp4 parte2.mp4
    ku silencios charla.mp4
    ku vertical juego.mp4
    ku subtitular charla.mp4 --idioma es
    ku lienzo --titulo "Mi video" --acento "#ff8800"

### Todas las órdenes

| Orden | Qué hace | Opciones |
|---|---|---|
| `ku info <archivos>` | Dice qué es: duración, tamaño, códecs | |
| `ku convertir <archivos> <formato>` | Cambia el formato o el peso | `--formato` (o suelto al final), `--calidad` alta/media/ligera, `--alto` 1080/720/480, `--peso` MB como máximo, `--salida` |
| `ku cortar <archivo>` | Se queda con un trozo | `--desde`, `--hasta` (75, 1:15 o 0:01:15.5), `--salida` |
| `ku unir <archivos>` | Pega varios en uno, en ese orden | `--salida` |
| `ku partir <archivo>` | Lo divide sin perder calidad | `--partes` 3 **o** `--minutos` 5 |
| `ku silencios <archivos>` | Quita los ratos callados | `--minimo` segundos (0.5), `--salida` |
| `ku limpiar <archivos>` | Quita el ruido y empareja la voz | `--salida` |
| `ku vertical <archivos>` | De ancho a vertical, siguiendo el movimiento | `--salida` |
| `ku marca <archivos> --logo logo.png` | Pone tu logo | `--logo`, `--esquina` ai/ad/bi/bd/c, `--tam` 0.15, `--opacidad` 0.8, `--salida` |
| `ku subtitular <archivos>` | Escucha y escribe un `.srt`. La primera vez baja 148 MB | `--idioma` es/en/pt…, `--salida` |
| `ku capturar` | Foto de la pantalla | `--nombre`, `--salida` |
| `ku grabar` | Graba la pantalla, sin sonido | `--segundos` 10, `--nombre`, `--salida` |
| `ku lienzo` | Imagen con texto: miniatura, título o historia | `--titulo`, `--arriba`, `--abajo`, `--plantilla` miniatura/titulo/historia, `--fondo`, `--letra`, `--acento`, `--imagen`, `--nombre`, `--salida` |
| `ku carpeta` | Dónde se guarda todo | |
| `ku version` | La versión y si hay una nueva | |
| `ku abrir` | Abre la ventana | |
| `ku ayuda <orden>` | Todo sobre una orden | |
| `ku guia` | Esta guía | |
| `ku mcp` | Servidor MCP para una IA | |

Formatos: `mp4` (sirve en todo), `hevc`, `av1`, `webm`, `mkv`, `mov`, `avi`, `wmv`, `mpg`, `gif`, `mp3`, `m4a`, `wav`, `flac`, `ogg`, `opus`, `png`, `jpg`, `webp`.

Esquinas: `ai` arriba a la izquierda, `ad` arriba a la derecha, `bi` abajo a la izquierda, `bd` abajo a la derecha, `c` centro.

Los colores llevan almohadilla y comillas: `"#ff8800"`.

### Recetas (PowerShell)

Todos los videos de una carpeta a MP4:

    ku convertir (Get-ChildItem *.mov).FullName mp4

Un clip para TikTok: cortar, hacerlo vertical y quitar silencios:

    $a = ku cortar partida.mp4 --desde 2:10 --hasta 2:55
    $b = ku vertical $a
    ku silencios $b --salida .

Leer el resultado desde un script:

    $r = ku convertir video.mp4 mp4 --peso 10 --json | ConvertFrom-Json
    $r[0].ruta

### Para una IA

Conéctala por MCP (en Ajustes hay un botón que copia esto ya con la ruta):

    { "mcpServers": { "kmaron-utils": { "command": "ku", "args": ["mcp"] } } }

Cada orden de la tabla es una herramienta con el mismo nombre y las mismas opciones, sin `--`. Los archivos van en `archivos`, con rutas completas. Los números van como texto: `"peso": "16"`.

Cómo trabajar bien:

1. Empieza por `info` para saber qué tienes: duración, tamaño y si hay sonido.
2. Encadena: la `ruta` que devuelve una orden es la entrada de la siguiente.
3. Mira el resultado antes de darlo por bueno. `lienzo` y `capturar` devuelven también la imagen.
4. `capturar` y `grabar` toman la pantalla de la persona: úsalas solo si lo pidió.
5. Si algo falla, el mensaje dice qué hacer. No repitas la misma orden sin cambiar nada.

Lo que solo se hace en la ventana: grabar con sonido o cámara, editar con línea de tiempo (textos, transiciones, fondo verde, tapar zonas), video con ondas y cambiar los ajustes.
