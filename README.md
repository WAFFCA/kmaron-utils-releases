<p align="center">
  <img src="capturas/portada.png" alt="KmaronUtils: graba la pantalla, edita videos, convierte archivos y crea miniaturas" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/WAFFCA/kmaron-utils-releases/releases/download/v1.1.0/KmaronUtils-v1.1.0-Windows-setup.exe"><img alt="Descargar para Windows" src="https://img.shields.io/badge/Descargar-Windows-7c5cd6?style=for-the-badge" /></a>
  <img alt="Versión 1.1.0" src="https://img.shields.io/badge/versi%C3%B3n-1.1.0-26322d?style=for-the-badge" />
</p>

<p align="center">
  <a href="GUIA.md">Guía de uso</a> ·
  <a href="https://github.com/WAFFCA/kmaron-utils-releases/releases">Todas las versiones</a> ·
  <a href="https://github.com/WAFFCA/kmaron-releases">Kmaron</a>
</p>

Todo ocurre en tu equipo: tus videos no se suben a ningún sitio. Para Windows 10 y 11 (x64), 112 MB.

## Qué hace

- **Grabar:** pantalla, ventana, una zona o solo tu voz, con el sonido del equipo, el micrófono y tu cámara en una burbuja. También guarda solo los últimos segundos.
- **Capturas:** flechas, recuadros, texto, zonas tapadas y recorte.
- **Editar:** cortes, transiciones, acercamientos, textos, música, fondo verde, subtítulos automáticos, quitar silencios y tapar zonas que se mueven.
- **Convertir:** video, sonido e imágenes.
- **Útiles:** unir y partir sin perder calidad, marca de agua en muchos archivos, video con ondas, formato vertical y voz más limpia.
- **Lienzos:** miniaturas y carteles.
- **Comandos e IA:** convertir, cortar, unir, subtitular y más con órdenes cortas, como `ku convertir video.mov mp4`, o desde una IA por MCP. Está en la [guía](GUIA.md).

En español, inglés y portugués.

| Grabar | Útiles |
| :---: | :---: |
| ![Grabar](capturas/grabar.png) | ![Útiles](capturas/utiles.png) |

## Instalar y actualizar

Abre el instalador y pulsa **Instalar**; no pide permisos de administrador. Windows puede mostrar «Windows protegió su PC» porque el instalador no tiene firma de pago: pulsa **Más información** y **Ejecutar de todas formas**.

Cuando hay una versión nueva, la aplicación te avisa y se actualiza sola. Comprueba el SHA-256 de lo que baja antes de instalarlo.

Los subtítulos automáticos bajan una vez un modelo de voz de 148 MB. Después funcionan sin internet.

Atajos mientras está abierta: `Ctrl+Mayús+F7` captura, `F8` pausa, `F9` graba o termina y `F10` guarda los últimos segundos.

## Comprobar la descarga

```powershell
Get-FileHash .\KmaronUtils-v1.1.0-Windows-setup.exe
```

El resultado tiene que ser el de [`checksums/v1.1.0.txt`](checksums/v1.1.0.txt).

## Software de terceros

Incluye [FFmpeg](https://ffmpeg.org) 8.1.1 ([compilación de gyan.dev](https://www.gyan.dev/ffmpeg/builds/)) como programa aparte y sin cambios, con licencia [GPL v3](https://www.gnu.org/licenses/gpl-3.0.html). [Código fuente](https://ffmpeg.org/releases/ffmpeg-8.1.1.tar.xz). Los subtítulos usan un modelo de [whisper.cpp](https://github.com/ggml-org/whisper.cpp) (MIT).
