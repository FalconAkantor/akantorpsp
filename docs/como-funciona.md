# Cómo funciona por dentro

[← Volver al inicio](../README.md)

La idea es repartir el trabajo: **el servidor piensa y la PSP disfruta**.

## Las dos mitades

| | En la PSP | En el servidor de casa |
|---|---|---|
| Lenguaje | C, sin motor gráfico ajeno | Python |
| Qué hace | Dibuja, suena, escucha y firma las órdenes | Consulta las máquinas, guarda el historial, traduce las cámaras y procesa la voz |
| Tamaño | Unos 900 KB, con letras, iconos y pantallas | Un servicio ligero, siempre encendido |

## De dónde salen los datos

**De las propias máquinas**, sin intermediarios:

- Los servidores Proxmox se leen por SSH, con una pequeña sonda que vive en memoria. No se instala nada en ellos.
- El NAS se lee por SNMP, en modo de solo lectura.
- Los ordenadores con Windows los envía **Akantor PC**, un programa propio para AMD64 y ARM64.
- Discord lo escucha un programa aparte, con mi propio bot y solo para leer.
- La red se explora para saber qué equipos hay conectados.
- Los servicios y Plex se consultan directamente.

El historial se guarda **aunque la PSP esté apagada**: por minuto durante ocho días y por hora durante dos años.

## Los ordenadores

Akantor PC arranca con Windows, se empareja con el servidor y manda sus datos cada pocos segundos. **Solo envía:** no abre puertos ni acepta órdenes. Cuando el equipo se apaga, deja de verse en la consola.

## Discord

Una PSP no puede conectarse a Discord ni dibujar sus emojis. Lo hace el servidor: está siempre escuchando, así que se entera al momento de un mensaje o un canal nuevo.

- Cada mensaje viaja ya troceado en títulos, columnas, barras e imágenes, listo para dibujar.
- Los emojis van juntos en una sola lámina en color.
- Las imágenes se encogen a la pantalla de la consola.
- Si no ha cambiado nada, la respuesta es de un solo carácter, para no gastar WiFi.

## La luz

Cada diez segundos el servidor suma lo que gasta cada equipo y lo guarda por horas y por días.

| Equipo | De dónde sale el dato |
|---|---|
| Ordenador | Vatios del procesador y la gráfica, más una estimación de placa y fuente |
| Portátil sin enchufar | Lo que sale de la batería |
| Chip que no dice sus vatios | Estimado por modelo y uso, marcado con ~ |
| NAS | Estimado, marcado con ~ |
| Máquina virtual | No suma: ya va en su servidor |

Para tener el dato exacto haría falta un enchufe medidor.

## Las cámaras

Una PSP no puede con el vídeo de una cámara moderna. El servidor lo recibe, lo encoge a la pantalla de la consola y se lo manda como una serie de imágenes JPEG, con el sonido al lado.

La consola usa un **decodificador JPEG escrito para esta app**. Lo he atacado con 30.000 imágenes rotas a propósito para comprobar que una mala conexión no puede colgarla.

| Calidad | Tamaño | Imágenes por segundo* |
|---|---|---|
| Fluida | 320×176 | 8 |
| Equilibrada | 480×272 | 6 |
| Nítida | 480×272 | 4 |

<sub>* Medido en el emulador con la red limitada a 70 KB/s, lo que da de sí la WiFi de la consola. El servidor solo trabaja mientras alguien está mirando.</sub>

## Las actualizaciones

1. La PSP ve que hay una versión nueva y me lo dice.
2. Pulso **cuadrado** y la descarga por WiFi.
3. Comprueba que ha llegado entera, con el tamaño y una suma de control.
4. Guarda la versión anterior y coloca la nueva.

Si algo falla por el camino, la que estaba funcionando no se toca.

## Las pruebas

Antes de publicar una versión pasa por tres sitios:

1. **Pruebas automáticas** del servidor.
2. **Un emulador**, para ver que todo se dibuja bien.
3. **Un banco propio** que ejecuta el dibujo y el sonido con las normas estrictas de la consola real.

El motivo del tercero está en [la historia](historia.md).
