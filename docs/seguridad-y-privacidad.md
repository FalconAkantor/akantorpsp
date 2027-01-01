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

- Lo que envía Akantor PC va firmado con una clave propia de cada equipo, y antes comprueba que el servidor es el de casa.
- No abre puertos.
- El detalle (programas, puertos y seguridad) solo se entrega a la consola emparejada.
- Las direcciones a las que se conecta cada programa no se envían a la IA.

## Manejar un ordenador

- **Apagado de serie.** Hay que permitirlo en cada PC, desde el icono del programa.
- **Siempre se nota.** El PC muestra un aviso mientras dura, y se corta pulsándolo o con Ctrl + Alt + F12.
- **Cifrado.** La pantalla, el ratón y el texto van cifrados y con sello. Un mensaje alterado o repetido corta la conexión.
- **Lista cerrada.** Ratón, rueda, texto y unas teclas concretas. No hay envío de archivos ni órdenes de consola.
- **Escritorio remoto.** Para equipos sin pantalla o bloqueados. La contraseña la escribo una vez en el servidor y no pasa por la consola. Si Windows la rechaza, no se insiste.

## Las actualizaciones de los agentes

- Cada PC pide la versión con su propia clave y con un código de un solo uso.
- Solo instala versiones más nuevas, y solo si coinciden el tamaño y la huella SHA-256.
- Si la nueva falla, vuelve la anterior.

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
- Quien maneja el ratón y el teclado de un PC puede abrir lo que quiera en él. Por eso hay que permitirlo antes.
- Los PC confían en las versiones que publica mi servidor, así que proteger ese servidor es lo más importante.
- Es un proyecto personal. No ha pasado ninguna auditoría externa.

## Este repositorio

Las capturas usan una casa inventada. Aquí no hay direcciones, claves, nombres de equipos ni imágenes reales de mi casa.
