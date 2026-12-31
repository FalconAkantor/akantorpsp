# AkantorIA, la asistente de voz

[← Volver al inicio](../README.md)

La PSP-3004 trae micrófono de serie. AkantorIA lo convierte en una asistente de voz para la casa: mantienes **triángulo**, hablas y sueltas.

| Te escucha | Te contesta | Te propone |
|---|---|---|
| <img src="../assets/capturas/ia_oye.png" width="270"> | <img src="../assets/capturas/ia0.png" width="270"> | <img src="../assets/capturas/ia1.png" width="270"> |

## Qué pasa cuando le hablas

```mermaid
sequenceDiagram
  participant Tú
  participant PSP
  participant Casa as Servidor de casa
  participant Claude
  Tú->>PSP: Triángulo y hablas
  PSP->>Casa: Audio firmado
  Casa->>Casa: Pasa la voz a texto
  alt Pregunta habitual
    Casa->>Casa: Responde sin IA externa
  else Pregunta abierta
    Casa->>Claude: Texto y resumen de datos
    Claude-->>Casa: Respuesta
  end
  Casa->>Casa: Crea la voz
  Casa-->>PSP: Texto y audio
  PSP-->>Tú: Habla y mueve la boca
```

1. La PSP graba y manda el audio firmado a mi servidor.
2. El servidor lo pasa a texto **sin sacarlo de casa**.
3. Si es una pregunta habitual, la contesta él mismo al momento.
4. Si no, pregunta a Claude. Si hace falta mirar internet, se hace en una consulta aparte, sin datos de mi casa.
5. La voz de la respuesta también se crea en casa, y empieza a sonar mientras termina de llegar.

## Qué se le puede preguntar

| Tema | Ejemplo |
|---|---|
| Estado general | «¿Cómo están los servidores?» |
| Historial | «¿Cuál ha sido la temperatura máxima de hoy?» |
| Ausencias | «¿Qué ha pasado mientras no estaba?» |
| Plex | «¿Qué series nuevas hay?» |
| Cámaras | «Enséñame la entrada» |
| Órdenes | «Reinicia la web» |
| La mañana | «Buenos días» |
| Cualquier otra cosa | Lo que se te ocurra: para eso está Claude |

## Lo que nunca hace

- **No actúa sola.** Solo propone órdenes de una lista cerrada, y hay que confirmarlas con X.
- **No puede apagar lo esencial.** El servidor de casa y el DNS están protegidos.
- **Lo que lee en internet no puede dar órdenes.** Una página web no puede proponer nada que afecte a la casa.
- **No gasta IA por su cuenta.** Los avisos hablados y los buenos días son reglas fijas. Claude solo entra cuando le pregunto algo.

## Los avisos

Con la app abierta, avisa en voz alta de una caída, un disco enfermo, una copia fallida o demasiado calor. No repite lo mismo cada poco y de noche solo habla si es grave.
