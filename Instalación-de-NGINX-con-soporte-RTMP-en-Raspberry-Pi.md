He creado un "fork" del repositorio real de nginx-rtmp-module y generado en su interior los paquetes Debian necesarios para poner en marcha un servidor NGINX con soporte RTMP en Raspberry Pi de manera sencilla:

 https://github.com/Streamlab-Repo/nginx-rtmp-module/tree/Raspberry-1.1.7/raspberry

La documentación original que detalla el proceso de generación de los paquetes se encuentra en la siguiente URL:

 https://github.com/arut/nginx-rtmp-module/wiki/Installing-on-Ubuntu-using-PPAs

El proceso de compilación puede durar horas (más aún si la tarjeta microSD no tiene una buena velocidad de escritura aleatoria de archivos pequeños), por eso he preferido subir los paquetes ya creados y ahorrar así tiempo (y quizá quebraderos de cabeza instalando las dependencias y el entorno de desarrollo).

Para realizar el proceso de instalación automatizado que hemos preparado, basta con ejecutar la siguiente línea:

    curl "https://raw.githubusercontent.com/Streamlab-Repo/nginx-rtmp-module/Raspberry-1.1.7/raspberry/install.sh" | bash

¡Suerte!

Este documento es un boceto, en cuanto pueda seguiré ampliándolo para detallar el proceso de descarga, instalación, configuración y posterior explotación del servicio :)