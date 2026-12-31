# Una PSP en una WiFi WPA2

[← Volver al inicio](../README.md)

De fábrica, una PSP no entiende WPA2. Durante años la salida fue poner el router en un modo antiguo, y eso debilita la red para todos. Con un plugin de la comunidad ya no hace falta.

> [!WARNING]
> Necesitas una PSP con **custom firmware**. Así lo hice yo, en una **PSP-3004 con 6.61 PRO-C**. No lo he probado en otros modelos ni en otros firmwares.

## 1. El plugin

1. Descarga [wpa2psp](https://github.com/Kethen/wpa2psp/releases) y descomprímelo.
2. Copia `wpa2psp.prx` en la carpeta `seplugins` de la tarjeta.
3. Añade esta línea a `vsh.txt` y a `game.txt`, en esa misma carpeta, sin borrar lo que ya tengan:

   ```
   ms0:/seplugins/wpa2psp.prx 1
   ```

4. En el menú de la PSP, pulsa **SELECT** y elige **RESET VSH**.

Si usas **ARK-4** no necesitas copiar nada: ya lo trae y se activa en *Custom Firmware Settings*.

## 2. Prueba con el móvil

Antes de tocar el router, comparte internet desde el móvil con **WPA2** en **2,4 GHz** y conecta la PSP. Al crear la conexión, elige **WPA-PSK (AES)**: aunque ponga WPA, es la correcta.

## 3. Una red solo para la PSP

En el router, crea una red aparte:

| Opción | Valor |
|---|---|
| Banda | 2,4 GHz |
| Cifrado | WPA2-PSK con AES, sin modos mixtos |
| Contraseña | Larga y distinta de la principal |

La red principal no tiene que cambiar: puede seguir en WPA3 si tu router lo ofrece.

## Lo que conviene saber

- La PSP **no admite WPA3** ni redes de **5 GHz**.
- Con el plugin activo **dejan de funcionar las redes WPA y WEP** antiguas.
- Si apagas la consola del todo, quizá tengas que volver a activar el custom firmware para que cargue el plugin.
- Una red aparte no aísla la consola por sí sola: si puede llegar a tu casa, su contraseña tiene que ser buena.

## Gracias

A **Moment**, que lo consiguió; al equipo de **ARK**, que lo integró; y a **Kethen**, que lo publicó como plugin.
