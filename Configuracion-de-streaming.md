
#
1. Configuración [OBS](https://obsproject.com/)/[VMix](https://www.vmix.com/)

[OBS](https://obsproject.com/)/[VMix](https://www.vmix.com/): [OBS](https://obsproject.com/) (Open Broadcaster Software) y [VMix](https://www.vmix.com/) son aplicaciones de producción de video en vivo. Pueden capturar video y audio de diversas fuentes, aplicar efectos y transiciones, y luego enviar la salida Configuración, incluido un servidor [RTMP](https://restream.io/blog/rtmp-streaming/#:~:text=What%20is%20RTMP%3F,television%20and%20internet%20phone%20services.).

    Para configurar OBS/VMix, debes seleccionar las fuentes de entrada de video y audio, ajustar la calidad de la transmisión y establecer la dirección de tu servidor [RTMP](https://restream.io/blog/rtmp-streaming/#:~:text=What%20is%20RTMP%3F,television%20and%20internet%20phone%20services.) como destino de la transmisión.
#
2. Configuración del servidor [Nginx](https://www.nginx.com/) con módulo [RTMP](https://restream.io/blog/rtmp-streaming/#:~:text=What%20is%20RTMP%3F,television%20and%20internet%20phone%20services.): Nginx es un servidor web popular que puede ser extendido con un módulo RTMP para recibir y manejar transmisiones de video en vivo. [RTMP](https://restream.io/blog/rtmp-streaming/#:~:text=What%20is%20RTMP%3F,television%20and%20internet%20phone%20services.) (Real-Time Messaging Protocol) es un protocolo diseñado para la transmisión de video y audio en tiempo real.

 
    httpsRTMP
    Para utilizar [Nginx](https://www.nginx.com/) con RTMP, primero debes instalar el módulo [RTMP](https://restream.io/blog/rtmp-streaming/#:~:text=What%20is%20RTMP%3F,television%20and%20internet%20phone%20services.) y luego configurar Nginx para aceptar conexiones [RTMP](https://restream.io/blog/rtmp-streaming/#:~:text=What%20is%20RTMP%3F,television%20and%20internet%20phone%20services.). Esto generalmente implica agregar una sección "rtmp" en tu archivo de configuración de [Nginx](https://www.nginx.com/).
#
3. Transmisión RTMP: Una vez que OBS/VMix y Nginx están configurados correctamente, puedes comenzar a transmitir. OBS/VMix codificará el video y audio en tiempo real y enviará la transmisión a [Nginx](https://www.nginx.com/) usando [RTMP](https://restream.io/blog/rtmp-streaming/#:~:text=What%20is%20RTMP%3F,television%20and%20internet%20phone%20services.).
#
4. Transmisión [HLS](https://developer.apple.com/streaming/) desde Nginx: [HLS](https://developer.apple.com/streaming/) (HTTP Live Streaming) es un protocolo de transmisión de video basado en [HTTP](https://en.wikipedia.org/wiki/HTTP). Es ampliamente compatible con una variedad de dispositivos y navegadores. El módulo [RTMP](https://restream.io/blog/rtmp-streaming/#:~:text=What%20is%20RTMP%3F,television%20and%20internet%20phone%20services.) de Nginx puede convertir la transmisión [RTMP](https://restream.io/blog/rtmp-streaming/#:~:text=What%20is%20RTMP%3F,television%20and%20internet%20phone%20services.) en [HLS](https://developer.apple.com/streaming/).

    Para hacer esto, debes configurar una aplicación en tu bloque de configuración [RTMP](https://restream.io/blog/rtmp-streaming/#:~:text=What%20is%20RTMP%3F,television%20and%20internet%20phone%20services.) para grabar y segmentar el video en un formato compatible con [HLS](https://developer.apple.com/streaming/). Estos segmentos, junto con un archivo de lista de reproducción (m3u8), se pueden servir a través de Nginx como una transmisión en vivo en formato [HLS](https://developer.apple.com/streaming/).

#

5. Visualización de la transmisión en vivo: Los clientes (por ejemplo, navegadores web) pueden ver la transmisión en vivo solicitando el archivo [m3u8](https://docs.fileformat.com/audio/m3u8/) y los segmentos de video asociados desde Nginx a través de [HTTP](https://en.wikipedia.org/wiki/HTTP). La mayoría de los navegadores modernos pueden reproducir transmisiones HLS directamente, pero en algunos casos, puedes necesitar un reproductor de video compatible con HLS, como video.js o hls.js.