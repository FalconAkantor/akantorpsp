# Akantor PC, el agente de Windows

[← Volver al inicio](../README.md)

Para que la PSP sepa qué pasa dentro de un ordenador, en cada Windows corre un programa mío: **Akantor PC**. Mide el equipo, se lo cuenta al servidor de casa y, si yo le doy permiso, deja que la consola lo maneje.

| | |
|---|---|
| **Sistemas** | Windows en **AMD64** y en **ARM64**, cada uno con su versión nativa |
| **Hecho en** | C, sin instalador |
| **Tamaño** | 174 KB en AMD64 y 107 KB en ARM64 |
| **Dónde vive** | En un icono junto al reloj |
| **Cada cuánto mide** | Cada 2 segundos |
| **Con quién habla** | Solo con mi servidor. No abre ningún puerto |

## Qué mide

| Página en la PSP | Qué cuenta |
|---|---|
| **Procesador** | Uso de cada núcleo, velocidad, temperatura y vatios |
| **Gráfica** | Uso, memoria de vídeo, grados, vatios y ventilador |
| **Memoria** | RAM en uso, caché y memoria virtual |
| **Red** | Bajada, subida, velocidad del enlace y conexiones |
| **Programas** | Los que más procesador y más memoria usan |
| **Discos** | Espacio libre, grados y vida que les queda |
| **Seguridad** | Una nota del 0 al 100 con lo que falta por mejorar |

| Todos los PC | La seguridad, con nota |
|---|---|
| <img src="../assets/capturas/pcs.png" width="400"> | <img src="../assets/capturas/pc_seguridad.png" width="400"> |

Cuando un ordenador se enciende, aparece en la consola. Cuando se apaga, desaparece.

**Lo que no manda:** lo que escribo, mis archivos, los títulos de las ventanas ni mi nombre de usuario. En su menú hay una opción, «Ver qué se envía», que lo enseña todo.

## El Setup: la PSP al lado de la pantalla

Con los datos de los agentes, la PSP se convierte en el panel de mi mesa mientras juego o trabajo.

| Todos los PC a la vez | Uno en grande |
|---|---|
| <img src="../assets/capturas/setup.png" width="400"> | <img src="../assets/capturas/setup_grande.png" width="400"> |

- **Todos a la vez,** de uno a ocho ordenadores.
- **Uno en grande,** cambiando solo cada diez segundos.
- **Uno fijo,** con X. Si se apaga, la consola lo espera.

Se entra desde Mis PC con la flecha de abajo, o diciendo «llévame al setup».

## Manejar el PC desde la PSP

La pantalla del ordenador aparece en la consola y la palanca es el ratón.

| La pantalla del PC, en la PSP | Con zoom, para leer bien |
|---|---|
| <img src="../assets/capturas/mando_pc.png" width="400"> | <img src="../assets/capturas/mando_zoom.png" width="400"> |
| **Los botones** salen al entrar | **Más teclas,** con Select |
| <img src="../assets/capturas/mando_botones.png" width="400"> | <img src="../assets/capturas/mando_teclas.png" width="400"> |

| Botón | Qué hace |
|---|---|
| **Palanca** | Mover el ratón |
| **X** | Pulsar y arrastrar |
| **Círculo** | Botón derecho |
| **L y R** | Alejar y acercar |
| **Triángulo** | Mantener para dictar |
| **Cuadrado** | Teclado en pantalla |
| **Flechas** | Rueda, borrar e intro |
| **Select** | Más teclas: copiar, pegar, volumen, cambiar de ventana… |

El **dictado** se escribe donde esté el cursor. La voz se pasa a texto en mi servidor, sin IA externa, y no se guarda.

Para que se vea fluido con la WiFi de una PSP, el agente solo manda **el trozo de pantalla que cambia**. Si hay mucho movimiento, baja la nitidez, y la recupera al parar.

### Solo si yo lo permito

- Viene **apagado**. Se activa en cada PC, desde su icono.
- Mientras la PSP lo maneja, el ordenador **lo avisa en su pantalla**. Pulsando el aviso o Ctrl + Alt + F12 se corta.
- Todo viaja **cifrado y firmado**, con una clave nueva en cada conexión.
- Solo acepta ratón, texto y una lista cerrada de teclas.

### Equipos sin pantalla o bloqueados

Un programa normal no puede entrar en un Windows bloqueado. Para esos casos, el servidor usa el **Escritorio remoto** del propio Windows y me lo enseña en la PSP igual que los demás. Cada equipo se autoriza una sola vez.

## Se actualiza solo

Nadie quiere ir ordenador por ordenador instalando versiones.

1. Publico una versión nueva en mi servidor.
2. Los PC encendidos se enteran **en segundos**.
3. Cada uno comprueba la firma, el tamaño y la huella SHA-256 del archivo.
4. Se cambia por el nuevo, mientras el viejo se queda vigilando.
5. Si el nuevo falla o no consigue hablar con el servidor, **vuelve el anterior**.

Prueba tres veces como mucho, y nunca se actualiza mientras lo estoy manejando. También se puede desactivar.

## Sus límites

- **Los grados del procesador** en AMD64 no los da Windows: hace falta tener abierto otro programa de medición.
- **Algunos chips ARM no dicen cuántos vatios gasta su procesador.** En esos equipos se calculan, y lo cuento en [Cómo funciona](como-funciona.md#la-luz).
- **No mide los FPS** de los juegos.
