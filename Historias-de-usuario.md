### Historias de usuario

🧩 Historia 1: Crear una sesión de juego  
**Como** administrador,  
**Quiero** crear una nueva sesión de juego con un código único,  
**Para** que los jugadores puedan unirse a esa sesión.  
✅ Criterios de aceptación:
- El sistema debe generar un código único de 6 caracteres.
- El código debe estar disponible durante toda la partida.
- Los jugadores no pueden unirse a la sesión si ya ha comenzado la primera pregunta.
- El código debe caducar si no se usa en los siguientes 5 minutos.

🧩 Historia 2: Unirse a una sesión como jugador  
**Como** jugador,  
**Quiero** ingresar un código para unirme a una sesión activa,  
**Para** que pueda participar en la trivia.  
✅ Criterios de aceptación:  
- El jugador ingresa un nombre visible y el código de sesión.
- Si el código no existe o expiró, se muestra un mensaje de error.
- Si el jugador se une exitosamente, debe ver cuántos jugadores están en la sesión.
- No se requiere autenticación (registro/correo).

🧩 Historia 3: Ver cuántos jugadores han respondido  
**Como** jugador,  
**Quiero** ver en tiempo real cuántos jugadores han respondido una pregunta,  
**Para** que pueda saber cuándo se va a revelar la respuesta correcta.  
✅ Criterios de aceptación:  
- El contador de respuestas se actualiza en tiempo real.
- No se muestran los nombres de quienes respondieron, solo el total.
- El contador se bloquea cuando todos los jugadores han respondido o el tiempo se agota.

🧩 Historia 4: Enviar preguntas desde el administrador  
**Como** administrador,  
**Quiero** controlar cuándo se lanza cada pregunta,  
**Para** que todos los jugadores reciban la pregunta al mismo tiempo.  
✅ Criterios de aceptación:  
- El administrador debe tener botones de "Enviar pregunta" y "Mostrar resultados".
- La pregunta se debe mostrar a todos los jugadores al mismo tiempo.
- Los jugadores deben tener un límite de tiempo visible para responder.
- El administrador puede ver el total de respuestas recibidas en tiempo real.

🧩 Historia 5: Responder preguntas de selección múltiple  
**Como** jugador,  
**Quiero** seleccionar una opción como respuesta a una pregunta,  
**Para** que se registre mi elección antes del tiempo límite.  
✅ Criterios de aceptación:  
- Solo se puede enviar una respuesta por pregunta.
- El sistema debe confirmar que la respuesta fue recibida.
- Si el jugador no responde a tiempo, la respuesta se marca como "sin respuesta".
- Después de responder, no debe poder cambiar su opción.

🧩 Historia 6: Ver resultados de cada pregunta  
**Como** jugador,  
**Quiero** ver cuál era la respuesta correcta y cómo respondió el grupo,  
**Para** que pueda aprender del resultado.  
✅ Criterios de aceptación:  
- Se muestra la opción correcta con un color o indicador visual.
- Se muestra un gráfico con el porcentaje de respuestas por opción.
- El jugador puede ver si su respuesta fue correcta o no.