<div align="center">

<img src="assets/portada.png" alt="AkantorPSP — todo mi homelab en una PSP" width="100%">

### Una consola de 2008 al mando de mi casa en 2027.

<img src="https://img.shields.io/badge/Sony_PSP-3004-0b1b4d?style=for-the-badge" alt="PSP-3004">
<img src="https://img.shields.io/badge/App-nativa_en_C-0b1b4d?style=for-the-badge&logo=c&logoColor=7fb2ff" alt="App nativa en C">
<img src="https://img.shields.io/badge/Servidor-Python-0b1b4d?style=for-the-badge&logo=python&logoColor=ffc24b" alt="Servidor en Python">
<img src="https://img.shields.io/badge/Proxmox-en_directo-0b1b4d?style=for-the-badge&logo=proxmox&logoColor=E57000" alt="Proxmox en directo">
<img src="https://img.shields.io/badge/WiFi-WPA2_(AES)-0b1b4d?style=for-the-badge" alt="WiFi WPA2 con AES">
<img src="https://img.shields.io/badge/Estado-en_uso_en_mi_casa-ffc24b?style=for-the-badge" alt="En uso en mi casa">

**[🎙️ AkantorIA](#️-akantoria-háblale-a-la-psp)** &nbsp;·&nbsp; **[🎮 Cómo se ve](#-cómo-se-ve)** &nbsp;·&nbsp; **[🪟 Agentes de Windows](#-akantor-pc-el-agente-de-windows)** &nbsp;·&nbsp; **[🔐 WiFi segura](#-sin-bajar-la-seguridad-de-la-wifi)** &nbsp;·&nbsp; **[🛠️ Por dentro](#️-por-dentro)** &nbsp;·&nbsp; **[📚 Documentación](#-documentación-completa)**

</div>

<div align="center">

<a href="assets/akantorpsp.mp4"><img src="assets/video.jpg" alt="Ver el vídeo: AkantorIA enseña la app en una PSP de verdad" width="860"></a>

<sub>▶️ <b><a href="assets/akantorpsp.mp4">Ver el vídeo</a></b> (2 min 29 s, con sonido). Grabado en la PSP de verdad: la propia consola enseña la casa y lo cuenta con su voz.</sub>

</div>

<div align="center">

<img src="assets/capturas/ciudad.png" alt="La ciudad 3D de AkantorPSP: cada servidor y cada máquina virtual es un edificio" width="860">

<sub>La ciudad: cada edificio es una máquina de casa, dibujada en 3D por la propia PSP.</sub>

</div>

<div align="center">

| 🖥️ | 💻 | 🖱️ | 💬 | ⚡ | 🎙️ | 📹 | 🏙️ | 🎛️ |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **Homelab**<br><sub>servidores, discos y red en directo</sub> | **Mis PC**<br><sub>Windows por dentro, AMD64 y ARM64</sub> | **Manejar un PC**<br><sub>su pantalla en la PSP y la palanca de ratón</sub> | **Discord**<br><sub>mi servidor entero, en directo</sub> | **Luz**<br><sub>qué gasta más y cuánto cuesta</sub> | **AkantorIA**<br><sub>le hablas y te contesta con voz</sub> | **Cámaras**<br><sub>las de casa, con imagen y sonido</sub> | **Ciudad 3D**<br><sub>tus máquinas son edificios</sub> | **Mando**<br><sub>enciende, apaga y reinicia</sub> |

</div>

---

## 💡 Qué es

AkantorPSP es una **app hecha a medida para mi homelab** que corre en una **PSP de verdad**, por WiFi. No es una web abierta en el navegador de la consola ni un vídeo que le llega ya hecho: es una app nativa, con sus gráficos 3D, su música, su asistente de voz y su teclado en pantalla.

La saco del cajón, la enciendo y tengo la casa en la mano:

- cómo están los servidores y las máquinas virtuales;
- las cámaras, con imagen y sonido;
- el NAS, los discos y las copias de seguridad;
- quién está conectado a la red;
- cómo van mis ordenadores, por dentro, y un panel para tenerlos a la vista mientras juego;
- la pantalla de esos ordenadores, para manejarlos con la palanca y los botones;
- todo mi servidor de Discord, actualizado en directo;
- cuánta luz gasta cada equipo y cuál gasta más;
- qué se está viendo en Plex;
- y un asistente al que le hablo y me contesta.

> [!NOTE]
> **Por qué existe.** Es una app **para mí y para mi casa**. No la vendo ni es un producto. La tengo dentro de mi homelab y me ayuda con las gestiones del día a día, pero me hacía ilusión enseñarla.
>
> Una PSP tiene 64 MB de memoria, una WiFi de otra época y lleva años guardada en miles de cajones. Quería ver hasta dónde podía llegar hoy. Y ha llegado muy lejos.

## 📑 Índice

- [Qué es](#-qué-es)
- [Cómo se ve](#-cómo-se-ve)
- [Akantor PC: el agente de Windows](#-akantor-pc-el-agente-de-windows)
- [AkantorIA: háblale a la PSP](#️-akantoria-háblale-a-la-psp)
- [Qué hace](#-qué-hace)
- [Sin bajar la seguridad de la WiFi](#-sin-bajar-la-seguridad-de-la-wifi)
- [Lo próximo: el mando de toda la casa](#-lo-próximo-el-mando-de-toda-la-casa)
- [Por dentro](#️-por-dentro)
- [La anécdota: funcionaba en todas partes menos en la PSP](#-la-anécdota-funcionaba-en-todas-partes-menos-en-la-psp)
- [Estado actual](#-estado-actual)
- [Privacidad](#-privacidad)
- [Preguntas frecuentes](#-preguntas-frecuentes)
- [Autor y derechos](#️-autor-y-derechos)
- [Documentación completa](#-documentación-completa)

---

## 🎮 Cómo se ve

### Tu casa, de un vistazo

| Inicio: todo en una pantalla | Los servidores Proxmox, como reactores |
|---|---|
| <img src="assets/capturas/inicio.png" width="400"> | <img src="assets/capturas/proxmox.png" width="400"> |
| **Dentro de un servidor:** máquinas virtuales, discos y gráficas | **El NAS,** disco a disco |
| <img src="assets/capturas/nodo.png" width="400"> | <img src="assets/capturas/nas.png" width="400"> |
| **Historial:** 24 horas, 7 días y 30 días | **Copias de seguridad:** la que está en marcha y las últimas |
| <img src="assets/capturas/historial.png" width="400"> | <img src="assets/capturas/copias.png" width="400"> |

### Mis PC, por dentro

Cada ordenador encendido es un chip en 3D con una columna viva por núcleo. Al entrar hay páginas de procesador, gráfica, memoria, red, programas y seguridad.

| Todos los ordenadores de la casa | Los núcleos, uno a uno |
|---|---|
| <img src="assets/capturas/pcs.png" width="400"> | <img src="assets/capturas/pc_procesador.png" width="400"> |
| **La gráfica,** con sus vatios y su memoria | **Qué programas trabajan más** |
| <img src="assets/capturas/pc_grafica.png" width="400"> | <img src="assets/capturas/pc_programas.png" width="400"> |

### El Setup: la PSP al lado de la pantalla

Mientras juego, la PSP se queda en la mesa enseñándome cómo van los ordenadores. Todos a la vez, uno en grande que va cambiando, o uno fijo.

| Todos a la vez, hasta ocho | Uno en grande |
|---|---|
| <img src="assets/capturas/setup.png" width="400"> | <img src="assets/capturas/setup_grande.png" width="400"> |

### Modo dock: la PSP, boca abajo en la mesa

La tapa de los juegos abierta hace de pie. Le digo «modo dock», la pantalla se gira, le doy la vuelta a la consola y se queda apoyada como un monitor en miniatura.

| Girando la pantalla | Ya girada, antes de darle la vuelta a la PSP |
|---|---|
| <img src="assets/capturas/giro.png" width="400"> | <img src="assets/capturas/dock.png" width="400"> |

La PSP no tiene giroscopio, así que no sabe cómo está puesta: se lo digo por voz, manteniendo Select o desde Ajustes. Las flechas y la palanca se dan la vuelta con la imagen, y la app se acuerda la próxima vez.

### Manejar un ordenador desde la PSP

La pantalla del PC aparece en la consola. La palanca mueve el ratón, X pulsa, L y R hacen zoom y con triángulo **le dicto** y lo escribe.

| El escritorio del PC, en la PSP | Con zoom, para leer bien |
|---|---|
| <img src="assets/capturas/mando_pc.png" width="400"> | <img src="assets/capturas/mando_zoom.png" width="400"> |
| **Los botones,** al entrar | **Más teclas,** con Select |
| <img src="assets/capturas/mando_botones.png" width="400"> | <img src="assets/capturas/mando_teclas.png" width="400"> |

Funciona también con equipos sin monitor o bloqueados, a través del Escritorio remoto de Windows.

### Mi Discord, entero y en directo

Mi servidor de Discord es el tablón de la casa: ahí escriben mis bots los avisos, los paneles y las gráficas. Ahora está dentro de la PSP. Si creo un canal nuevo, aparece solo en la consola.

| Lo último, con lo que está sin leer | Los estados de cada categoría, como tarjetas |
|---|---|
| <img src="assets/capturas/discord.png" width="400"> | <img src="assets/capturas/discord_estados.png" width="400"> |
| **Los mensajes,** con sus colores, columnas y emojis | **Las imágenes,** a pantalla completa con X |
| <img src="assets/capturas/discord_panel.png" width="400"> | <img src="assets/capturas/discord_grafica.png" width="400"> |

> [!NOTE]
> **Solo lee.** Desde la PSP no se escribe ni se toca nada en Discord, y el contenido de los mensajes no se envía a la IA.

### Qué es lo que más gasta

El servidor anota el consumo de cada equipo a todas horas, también con la consola apagada. Yo elijo cuáles cuentan en la suma.

| Lo que se gasta hoy, en directo | El ranking: hoy, 7 días y 30 días |
|---|---|
| <img src="assets/capturas/energia.png" width="400"> | <img src="assets/capturas/luz_ranking.png" width="400"> |
| **Hora a hora,** con un color por equipo | **Quién cuenta** lo decido yo |
| <img src="assets/capturas/luz_horas.png" width="400"> | <img src="assets/capturas/luz_cuenta.png" width="400"> |

<sub>No es un medidor de enchufe: parte de lo que miden los propios chips y lleva una estimación de la placa y la fuente. Las cifras con ~ son estimadas.</sub>

### Siempre a la vista: el Monitor

<div align="center"><img src="assets/capturas/monitor.png" alt="El Monitor de AkantorPSP: hora, servidores, NAS, luz, copias y red en una pantalla fija" width="640"></div>

Enchufada en una esquina del escritorio, la PSP se convierte en el **panel de mando de la casa**. La hora, los servidores, los equipos, la luz y la red están siempre en el mismo sitio. Solo un recuadro va pasando los detalles él solo, y si salta un aviso, lo enseña el primero.

Yo decido cuándo se pone: con un botón, o solo al rato de no tocar nada.

### 14 temas, siete de ellos futuristas

| Agujero negro | Neón 2099 |
|---|---|
| <img src="assets/capturas/tema_hoyo.png" width="400"> | <img src="assets/capturas/tema_neon.png" width="400"> |
| **Aurora** | **Hiperespacio** |
| <img src="assets/capturas/tema_aurora.png" width="400"> | <img src="assets/capturas/tema_hiper.png" width="400"> |

No son fondos de pantalla: se dibujan en directo y se aceleran cuando la red de casa trabaja más.

### Lo que no esperas ver en una PSP

| Ciudad 3D: cada máquina es un edificio | Las cámaras de casa, en directo |
|---|---|
| <img src="assets/capturas/ciudad.png" width="400"> | <img src="assets/capturas/camara.png" width="400"> |
| **Mapa 3D de la red** | **Radar: quién está conectado** |
| <img src="assets/capturas/mapa.png" width="400"> | <img src="assets/capturas/radar.png" width="400"> |
| **Bit, la mascota:** su salud es la del homelab | **Un minijuego,** porque es una PSP |
| <img src="assets/capturas/mascota.png" width="400"> | <img src="assets/capturas/jugando.png" width="400"> |
| **Un teclado,** para dar de alta cámaras desde la consola | **Cuando algo se cae,** te enteras |
| <img src="assets/capturas/teclado.png" width="400"> | <img src="assets/capturas/alarma.png" width="400"> |

<sub>Las capturas salen de la app de verdad, ejecutada en un emulador (PPSSPP) al doble de resolución y con **una casa inventada**: los nombres, los datos, las cámaras y los carteles de películas no son reales. En la consola se ve a 480×272.</sub>

Hay 28 secciones. Están todas, con su captura, en **[docs/funciones.md](docs/funciones.md)**.

---

## 🪟 Akantor PC: el agente de Windows

Todo lo de los ordenadores es posible porque en cada uno corre un agente hecho por mí. Es un solo archivo de **menos de 200 KB**, sin instalador, con versión nativa para **AMD64** y para **ARM64**.

| | |
|---|---|
| 📊 **Mide** | Procesador núcleo a núcleo, gráfica, memoria, red, discos, programas, vatios y seguridad, cada 2 segundos |
| 🔄 **Se actualiza solo** | Publico una versión y los PC encendidos la instalan en segundos. Si algo sale mal, **vuelve la anterior** |
| 🖱️ **Se deja manejar** | Solo si yo lo activo en ese PC. Lo avisa en pantalla y se corta con una tecla |
| 🔒 **No abre puertos** | Siempre llama él al servidor de casa, y comprueba que es el de verdad antes de mandar nada |
| 👀 **No tiene secretos** | «Ver qué se envía» enseña cada dato. No manda lo que escribo, mis archivos ni los títulos de las ventanas |

Cómo funciona, con todos sus límites: **[docs/akantor-pc.md](docs/akantor-pc.md)**.

---

## 🎙️ AkantorIA: háblale a la PSP

La PSP-3004 lleva micrófono, y casi nadie lo aprovechó. Aquí mantienes pulsado **triángulo**, hablas y sueltas. **AkantorIA** te contesta con voz, mueve la boca al hablar y, si hace falta, te propone una acción.

| Le preguntas y te responde | Le pides algo y tú decides |
|---|---|
| <img src="assets/capturas/ia0.png" width="400"> | <img src="assets/capturas/ia1.png" width="400"> |
| **Le pides un sitio y te lleva** | **Le preguntas el porqué** |
| <img src="assets/capturas/ia_llevame.png" width="400"> | <img src="assets/capturas/ia_luz.png" width="400"> |

1. **Entiende y habla sin salir de casa.** Pasar tu voz a texto y crear la suya se hace en mi servidor. El audio no va a ninguna nube.
2. **Lo habitual lo contesta sola.** Temperaturas, copias, discos o qué hay en Plex, sin usar ninguna IA externa.
3. **Para lo demás, pregunta a Claude.** Y si hace falta, busca en internet.
4. **Nunca actúa por su cuenta.** Propone la orden y **yo la confirmo con X**.
5. **Te lleva a cualquier pantalla.** «Llévame donde se cambian los nombres»: abre el teclado con ese equipo ya elegido. Funciona desde toda la app.
6. **Sabe qué estás mirando.** Si preguntas «¿y esto por qué?», responde sobre esa pantalla.
7. **Te avisa de lo importante.** Una caída, un disco enfermo o demasiado calor, en voz alta. Son reglas fijas, sin IA.

> [!TIP]
> «¿Cómo están los servidores?» · «¿Qué ha pasado mientras no estaba?» · «¿Cuál ha sido la temperatura máxima de hoy?» · «Enséñame la entrada» · «¿Qué es lo que más gasta y por qué?» · «Llévame a la seguridad de mi PC» · «Llévame al setup» · «Maneja el portátil» · «Buenos días»

Cómo funciona de principio a fin: **[docs/akantoria.md](docs/akantoria.md)**.

---

## ✨ Qué hace

**Vigila**
- Servidores Proxmox y máquinas virtuales: procesador, memoria, temperatura, consumo y red.
- NAS: volumen, discos, temperatura y salud.
- Ordenadores con Windows: procesador, gráfica, memoria, red, programas y seguridad.
- Consumo de cada equipo, en vatios y en euros.
- El servidor de Discord: canales, foros, hilos, estados, mensajes e imágenes.
- Servicios, discos, copias de seguridad y VPN.
- Guarda un historial continuo, también con la consola apagada.
- Si algo se cae, pantalla roja y sirena.

**Controla**
- Enciende equipos por la red.
- Arranca y apaga máquinas virtuales, y reinicia servicios.
- Maneja los ordenadores con Windows: ratón, teclado, dictado y zoom.
- Cambia el nombre de los ordenadores, las máquinas y los equipos de la red.
- Cada orden va firmada, solo vale una vez y hay que mantener pulsada la X.

**Enseña la casa**
- Hasta ocho cámaras por RTSP, con imagen y sonido.
- Se añaden desde la propia PSP, con un teclado en pantalla.
- Radar de equipos conectados y aviso si aparece uno nuevo.
- Nota de seguridad de la red, con lo que conviene mejorar.

**Acompaña**
- Un Monitor para dejarla en la mesa, el Setup para tener los PC a la vista, el modo dock, 14 temas y reloj.
- Informe de la mañana y avisos hablados.
- Lo que se está viendo en Plex y los últimos estrenos, con su cartel.
- El progreso del gimnasio.
- Una mascota, logros, un minijuego y música que se acelera cuando los servidores trabajan más.

---

## 🔐 Sin bajar la seguridad de la WiFi

Es el gran problema de conectar una PSP hoy: de fábrica **no entiende WPA2**. La solución de siempre era poner la WiFi de casa en un modo antiguo e inseguro, y eso **debilita la red para todos los demás aparatos**.

Yo no quería pagar ese precio, y no ha hecho falta:

- **[wpa2psp](https://github.com/Kethen/wpa2psp)**, un plugin de la comunidad, le enseña a la consola a conectarse con **WPA2 y cifrado AES**.
- La PSP tiene **su propia red**, separada en el router y con su propia contraseña.
- El resto de la casa **no tiene que bajar nada**.

Una consola de 2008, conectada con WPA2 en 2027. El mérito del plugin es de **Moment**, del equipo de **ARK** y de **Kethen**: sin ellos esto no sería posible.

Los pasos, por si tienes una PSP en un cajón: **[docs/wifi-wpa2.md](docs/wifi-wpa2.md)**.

---

## 🏠 Lo próximo: el mando de toda la casa

Hoy la PSP manda sobre los servidores. El siguiente paso es que mande sobre **la casa**: usarla como mando de domótica para encender y apagar dispositivos IoT, como luces y enchufes.

Tiene lo que un mando necesita: pantalla, botones de verdad, batería y voz. Y me hace mucha más ilusión que otra app en el móvil.

> [!IMPORTANT]
> La domótica **todavía no está hecha**. Está en la **[hoja de ruta](docs/hoja-de-ruta.md)**.

---

## 🛠️ Por dentro

```mermaid
flowchart LR
  PSP["PSP-3004<br>app nativa en C"] <-->|"WiFi WPA2"| S["Servidor de casa<br>Python"]
  S --> P["Proxmox y<br>máquinas virtuales"]
  S --> N["NAS"]
  W["Mis PC<br>Akantor PC"] <-->|"datos y, con permiso,<br>pantalla y ratón"| S
  S --> C["Cámaras RTSP"]
  S --> R["Servicios y red"]
  D["Discord"] -->|"solo lectura"| S
  S <--> V["Voz de AkantorIA<br>en el propio servidor"]
```

El servidor de casa hace el trabajo pesado y le da a la consola los datos ya masticados. La PSP dibuja, suena y escucha.

| Reto | Cómo está resuelto |
|---|---|
| La WiFi de la PSP da **65-85 KB/s** | Datos en texto muy compacto; las cámaras se convierten al tamaño exacto de la pantalla |
| No hay forma directa de ver una cámara moderna | El servidor la traduce y la PSP usa un **decodificador JPEG propio** |
| Cámaras fluidas con tan poca red | Tres calidades: unas **8, 6 y 4 imágenes por segundo** |
| Actualizar sin cable | La app se descarga la versión nueva, **comprueba que ha llegado entera** y se sustituye |
| Órdenes seguras en una consola antigua | Firma **HMAC-SHA256** y un código distinto para cada orden |
| Ver el escritorio de un PC con tan poca red | Solo viaja **el trozo que cambia**, y la PSP pide cada imagen para no acumular retraso |
| Poner al día los agentes de todos los PC | Se actualizan solos: comprueban **firma y huella**, y vuelven atrás si algo falla |
| Poca memoria | Toda la app ocupa **alrededor de 1 MB** |
| La PSP no entiende Discord ni sus emojis | El servidor escucha con mi bot y le manda cada mensaje ya preparado, con **una lámina de emojis en color** |
| Saber qué gasta cada equipo sin un medidor en cada enchufe | Se suman las medidas de los chips y se estima el resto, **marcado con ~** |

La explicación completa está en **[docs/como-funciona.md](docs/como-funciona.md)**.

---

## 💥 La anécdota: funcionaba en todas partes menos en la PSP

En el emulador, la app iba perfecta. En la consola de verdad se quedaba congelada al conectar… **y se apagaba**.

El culpable era una sola operación: **una división entre cero al empezar la música**. El emulador la perdonaba. La PSP, no: para el programa en seco.

Desde entonces, cada versión pasa por un **banco de pruebas** que imita ese mal carácter: dibuja miles de fotogramas y, si aparece una sola operación prohibida, esa versión no sale.

Esta y otras batallas, en **[docs/historia.md](docs/historia.md)**.

---

## 📊 Estado actual

| Parte | Estado |
|---|---|
| App en una PSP-3004 real | ✅ En uso |
| Conexión por WPA2 | ✅ En uso |
| Actualización por WiFi | ✅ En uso |
| Vigilancia de servidores, NAS y red | ✅ En uso |
| AkantorIA, la asistente de voz | ✅ En uso |
| Mis PC, con Akantor PC en Windows | ✅ En uso |
| Agentes que se actualizan solos | ✅ En uso |
| Setup: los PC a la vista mientras juego | ✅ En uso |
| Modo dock: la pantalla girada, con la PSP apoyada en su tapa | ✅ En uso |
| Manejar un PC desde la consola | ✅ En uso |
| Dictar al PC desde la consola | 🧪 En pruebas |
| Nombres a tu gusto desde la consola | ✅ En uso |
| Luz de todos los equipos, con ranking y gráficas | ✅ En uso |
| «Llévame a…»: AkantorIA abre cualquier pantalla | ✅ En uso |
| Discord entero, en directo | ✅ En uso |
| Cámaras en directo | ✅ En uso |
| Órdenes sobre servidores y servicios | ✅ En uso |
| Mando de domótica (IoT) | 🧭 Planeado |
| Código fuente público | ❓ Sin decidir |

**Leyenda:** ✅ hecho y en uso · 🧪 en pruebas · 🧭 planeado · ❓ por decidir

---

## 🔒 Privacidad

- **La PSP solo habla con mi servidor**, y ese servicio solo acepta conexiones de la red de casa.
- **La voz se procesa en mi servidor.** Si la pregunta necesita a Claude, viajan el texto y un resumen de los datos necesarios, nunca el audio.
- **Akantor PC solo habla con mi servidor.** El detalle de un ordenador solo se entrega a la consola emparejada, y manejarlo exige haberlo permitido antes en ese PC.
- **Lo que dicto no se guarda.** Se pasa a texto en mi servidor, sin IA externa.
- **Las cámaras solo se ven desde la consola emparejada.** Sus contraseñas viajan cifradas y no vuelven a salir del servidor.
- **Discord solo se lee.** Los mensajes se entregan solo a la consola emparejada, y la clave del bot no sale del servidor.
- **Este repositorio no enseña mi casa.** Ni las capturas ni los textos llevan direcciones, claves o imágenes reales.

Más detalle, con sus límites, en **[docs/seguridad-y-privacidad.md](docs/seguridad-y-privacidad.md)**.

---

## ❓ Preguntas frecuentes

<details>
<summary><b>¿Es una PSP de verdad?</b></summary>

Sí, una PSP-3004 con custom firmware 6.61. Las capturas están hechas en un emulador para que se vean limpias, pero la app se usa en la consola.
</details>

<details>
<summary><b>¿Puedo instalarla?</b></summary>

No hay descarga. Está hecha a medida de mi casa: conoce mis máquinas y necesita mi servidor al otro lado. Este repositorio es para enseñarla.
</details>

<details>
<summary><b>¿Por qué una PSP y no una tablet?</b></summary>

Porque una tablet la tiene cualquiera. Y porque una PSP tiene botones, cabe en el bolsillo y sigue siendo preciosa.
</details>

<details>
<summary><b>¿Puede alguien manejar mis ordenadores con esto?</b></summary>

Viene apagado. Hay que activarlo en cada PC, tener la consola emparejada y estar en la red de casa. Mientras se usa, el ordenador lo avisa en pantalla, y se corta con Ctrl + Alt + F12. [Aquí está explicado](docs/akantor-pc.md).
</details>

<details>
<summary><b>¿La IA corre dentro de la PSP?</b></summary>

No. La consola graba, reproduce y dibuja. La voz se procesa en mi servidor y, para las preguntas abiertas, se consulta a Claude.
</details>

<details>
<summary><b>¿Has tenido que bajar la seguridad de la WiFi?</b></summary>

No. La consola se conecta con WPA2 (AES) gracias a un plugin, en una red propia. [Aquí está explicado](docs/wifi-wpa2.md).
</details>

<details>
<summary><b>¿Vas a publicar el código?</b></summary>

No lo sé todavía. Este repositorio es, de momento, **solo de presentación**.
</details>

---

## ✍️ Autor y derechos

**AkantorPSP es un proyecto personal de [FalconAkantor](https://github.com/FalconAkantor)**: la idea, las decisiones, el uso diario y las pruebas en la consola son míos.

- El código de la app **no se publica** en este repositorio.
- Los textos, las capturas y el diseño **no se pueden copiar ni reutilizar** sin permiso. Detalle en [LICENSE](LICENSE).
- Las piezas de otras personas que lo hacen posible están en [docs/creditos.md](docs/creditos.md).

---

## 📚 Documentación completa

| Documento | Qué contiene |
|---|---|
| [docs/funciones.md](docs/funciones.md) | Todas las secciones, una a una, con su captura |
| [docs/akantor-pc.md](docs/akantor-pc.md) | El agente de Windows, el Setup y el manejo a distancia |
| [docs/akantoria.md](docs/akantoria.md) | La asistente de voz, de principio a fin |
| [docs/como-funciona.md](docs/como-funciona.md) | Cómo se reparten el trabajo la PSP y el servidor |
| [docs/wifi-wpa2.md](docs/wifi-wpa2.md) | Cómo conectar una PSP a una WiFi WPA2 |
| [docs/seguridad-y-privacidad.md](docs/seguridad-y-privacidad.md) | Firmas, emparejado, cámaras y límites conocidos |
| [docs/historia.md](docs/historia.md) | Las batallas con la consola real |
| [docs/hoja-de-ruta.md](docs/hoja-de-ruta.md) | Lo que falta y lo que viene |
| [docs/creditos.md](docs/creditos.md) | Proyectos y personas que lo hacen posible |

---

<div align="center">
<sub>
AkantorPSP es un proyecto personal, sin relación con Sony, Proxmox, Plex ni Anthropic.<br>
PSP y PlayStation son marcas de Sony Interactive Entertainment.<br>
© 2026 FalconAkantor — Todos los derechos reservados. Ver <a href="LICENSE">LICENSE</a>.
</sub>
</div>
