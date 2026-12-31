# Seguridad y privacidad

[← Volver al inicio](../README.md)

Una consola que puede apagar servidores tiene que tomárselo en serio, aunque sea de 2008.

## Las órdenes

- **Emparejado.** La consola se empareja una vez con un código de ocho cifras que caduca a los cinco minutos.
- **Firma.** Cada orden va firmada con HMAC-SHA256.
- **Un solo uso.** Cada firma lleva un código distinto, así que copiar una orden y repetirla no sirve.
- **Lista cerrada.** Solo se aceptan las órdenes previstas. Lo esencial no se puede apagar.
- **Confirmación.** Hay que mantener pulsada la X, para que no se escape nada en el bolsillo.

## Las cámaras

- Usuario y contraseña se escriben en la PSP y viajan **cifrados**.
- Se guardan solo en el servidor y **no vuelven nunca** a la consola.
- El vídeo solo se entrega a la consola emparejada.
- Si una contraseña es incorrecta, no se insiste, para no bloquear la cámara.

## Los ordenadores

- Akantor PC **solo manda datos** y va firmado con una clave propia de cada equipo.
- No recibe órdenes: desde la consola no se puede tocar nada de esos ordenadores.
- El detalle (programas, puertos y seguridad) solo se entrega a la consola emparejada.
- Las direcciones a las que se conecta cada programa no se envían a la IA.

## Discord

- El servidor **solo lee**: no escribe, no reacciona y no pulsa botones.
- Los mensajes se entregan solo a la consola emparejada, con una firma que vale una vez.
- La clave del bot no sale del servidor.
- El contenido de los mensajes no se envía a la IA.

## La voz

- El audio se convierte en texto dentro de mi servidor.
- A Claude solo llegan el texto de la pregunta y un resumen de los datos, y únicamente cuando hace falta.
- Las búsquedas en internet van aparte, sin datos de la casa.

## Los límites, sin adornos

- **Los datos de las pantallas, los mensajes de Discord y el vídeo no van cifrados** entre la PSP y el servidor. Los protege la propia WiFi, y por eso importa tanto usar [WPA2](wifi-wpa2.md).
- Dentro de la red de casa, otro equipo podría leer los datos generales. **Las órdenes, las cámaras y Discord, no:** exigen la consola emparejada.
- Solo puede haber una consola emparejada a la vez.
- Es un proyecto personal. No ha pasado ninguna auditoría externa.

## Este repositorio

Las capturas usan una casa inventada. Aquí no hay direcciones, claves, nombres de equipos ni imágenes reales de mi casa.
