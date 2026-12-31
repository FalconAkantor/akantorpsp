# Las batallas con la consola real

[← Volver al inicio](../README.md)

Un emulador te dice que todo va bien. La PSP te dice la verdad.

## La división entre cero que apagaba la consola

**Lo que pasaba:** en el emulador, perfecto. En la PSP, la app conectaba a la WiFi, se congelaba y la consola se apagaba.

**La causa:** al empezar la música, una operación dividía entre cero. En un ordenador, eso da un resultado raro y se sigue adelante. En la PSP, cada hilo de un programa nace con una norma muy estricta: si haces eso, se para todo.

**La solución:** corregir la operación, relajar esa norma en cada hilo y construir un banco de pruebas que se comporta igual de mal que la consola.

## La versión que se quedó sin WiFi

**Lo que pasaba:** al llegar las cámaras, la PSP decía «sin conexión» todo el rato. En el emulador, ni rastro del problema.

**La causa más probable:** la app reservaba casi toda la memoria para ella y dejaba menos de medio mega para el resto. La WiFi de una PSP de verdad también necesita su hueco. El emulador no lo gasta, así que no se notaba.

**La solución:** pedir solo la memoria necesaria. Ahora sobran más de 40 MB, y la app apunta su memoria libre cada vez que conecta.

## La asistente que no encontraba Jumanji

Le pedí la última de *Jumanji* y me propuso *La casa de la pradera*. Buscaba la frase tal cual, palabra por palabra.

Ahora entiende «la última de», los años y hasta los nombres mal oídos: si escucha «Humanji», sabe lo que quieres decir. Y si nada se parece lo suficiente, lo dice en vez de inventárselo.

## El volumen

En la consola, todo sonaba demasiado bajo. La música se subió unas cuatro veces y la voz casi al doble, con un limitador para que esos altavoces tan pequeños no chasquen.

## Lo que me llevo

- **Que funcione en el emulador no significa que funcione.**
- Un mensaje de error con un código vale más que diez suposiciones.
- Una consola de 2008 da muchísimo más de sí de lo que parece.
