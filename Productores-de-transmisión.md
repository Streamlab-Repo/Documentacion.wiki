En este apartado querría que quedaran reflejadas aquellas aplicaciones que sirven para producir contenido y enviarlo a un equipo remoto. Principalmente usarán el protocolo RTMP para llevar a cabo esa tarea.


# Sólo fuentes de vídeo
En esta sección estarán las aplicaciones con capacidades de procesamiento de imagen o mezcla de distintas fuentes limitados.
* VLC: Cliente/servidor multiplataforma gratuito y de código abierto. Funciona en Windows, Linux, Mac, etc y permite emitir en MMSH, RSTP, RTP, UDP y hacia un servidor Icecast.
* Flash Media Live Encoder: Cliente disponible en Windows y Mac gratuito de código cerrado. Permite emitir en RTMP.
* Avconv/ffmpeg: Cliente multiplataforma gratuito de código abierto. Permite emitir en todos los protocolos más comunes (hls, Icecast, mmst, mmsh, rtmp, rtmp(e/s/t/te/ts), rtp, rtsp, udp, etc).
* Gstreamer: Cliente multiplataforma de código abierto. Permite emitir también en todos los protocolos más comunes y, además, reutiliza el soporte de aceleración existente en la plataforma sobre la que trabaja (OpenMAX para dispositivos como Raspberry Pi, DirectShow bajo Windows y QuickTime en Mac).
* OBE Community Edition: Cliente multiplataforma basado en ffmpeg gratuito y de código abierto. Especializado en la difusión de vídeo digital (DVB).

# Vídeo, pantalla y composición
En esta sección están las aplicaciones que soportan la composición de la imagen de salida a partir de una o diversas fuentes, de las cuales una de ellas es la captura de la imagen que se ve en pantalla.
* OBS (Open Broadcaster Software): Cliente multiplataforma gratuito y de código abierto.
* FFSplit: Cliente para Windows gratuito de código cerrado.
* XSplit: Cliente para Windows gratuito de código cerrado.
* LiVES: Cliente multiplataforma gratuito de código abierto. Permite edición lineal proveniente de diferentes fuentes (incluidos otros clientes LiVES) y ofrece controles de mezcla gradual, transiciones, etc.

