
# 🧠 Historias de Usuario – Mente Maestra


## 🧩 Historia 1: Crear una sesión de juego
**Como** administrador,  
**Quiero** crear una nueva sesión de juego con un código único,  
**Para que** los jugadores puedan unirse a esa sesión.

✅ **Criterios de aceptación:**
- El sistema debe generar un código único de 6 caracteres.
- El código debe estar disponible durante toda la partida.
- Los jugadores no pueden unirse a la sesión si ya ha comenzado la primera pregunta.
- El código debe caducar si no se usa en los siguientes 5 minutos.

---

## 🧩 Historia 2: Unirse a una sesión como jugador
**Como** jugador,  
**Quiero** ingresar un código para unirme a una sesión activa,  
**Para que** pueda participar en la trivia.

✅ **Criterios de aceptación:**
- El jugador ingresa un nombre visible y el código de sesión.
- Si el código no existe o expiró, se muestra un mensaje de error.
- Si el jugador se une exitosamente, debe ver cuántos jugadores están en la sesión.
- No se requiere autenticación (registro/correo).

---

## 🧩 Historia 3: Ver cuántos jugadores han respondido
**Como** jugador,  
**Quiero** ver en tiempo real cuántos jugadores han respondido una pregunta,  
**Para que** pueda saber cuándo se va a revelar la respuesta correcta.

✅ **Criterios de aceptación:**
- El contador de respuestas se actualiza en tiempo real.
- No se muestran los nombres de quienes respondieron, solo el total.
- El contador se bloquea cuando todos han respondido o el tiempo se agota.

---

## 🧩 Historia 4: Enviar preguntas desde el administrador
**Como** administrador,  
**Quiero** controlar cuándo se lanza cada pregunta,  
**Para que** todos los jugadores reciban la pregunta al mismo tiempo.

✅ **Criterios de aceptación:**
- El administrador debe tener botones de "Enviar pregunta" y "Mostrar resultados".
- La pregunta se debe mostrar a todos los jugadores al mismo tiempo.
- Los jugadores deben tener un límite de tiempo visible para responder.
- El administrador puede ver el total de respuestas recibidas en tiempo real.

---

## 🧩 Historia 5: Responder preguntas de selección múltiple
**Como** jugador,  
**Quiero** seleccionar una opción como respuesta a una pregunta,  
**Para que** se registre mi elección antes del tiempo límite.

✅ **Criterios de aceptación:**
- Solo se puede enviar una respuesta por pregunta.
- El sistema debe confirmar que la respuesta fue recibida.
- Si el jugador no responde a tiempo, la respuesta se marca como "sin respuesta".
- Después de responder, no debe poder cambiar su opción.

---

## 🧩 Historia 6: Ver resultados de cada pregunta
**Como** jugador,  
**Quiero** ver cuál era la respuesta correcta y cómo respondió el grupo,  
**Para que** pueda aprender del resultado.

✅ **Criterios de aceptación:**
- Se muestra la opción correcta con un color o indicador visual.
- Se muestra un gráfico con el porcentaje de respuestas por opción.
- El jugador puede ver si su respuesta fue correcta o no.

---

## 🧩 Historia 7: Finalizar partida y mostrar ganadores
**Como** sistema,  
**Quiero** mostrar los resultados finales al finalizar la última pregunta,  
**Para que** los jugadores vean su posición y puntaje.

✅ **Criterios de aceptación:**
- Se muestra una lista de jugadores ordenada por puntaje.
- Se destaca al primer, segundo y tercer lugar con medallas.
- El botón "Volver al inicio" reinicia la experiencia.

---

## 🧩 Historia 8: Evitar nombres duplicados
**Como** sistema,  
**Quiero** evitar que dos jugadores usen el mismo nombre,  
**Para que** no haya confusión durante la partida.

✅ **Criterios de aceptación:**
- El sistema verifica si el nombre ya existe al intentar ingresar.
- Si el nombre ya está en uso, se muestra un mensaje de error.
- El jugador debe ingresar un nombre diferente.

---

## 🧩 Historia 9: Mostrar error si la partida ya comenzó
**Como** jugador,  
**Quiero** recibir una advertencia si intento ingresar a una partida ya iniciada,  
**Para que** no me quede fuera del flujo del juego.

✅ **Criterios de aceptación:**
- Si una partida ya está en curso, no se permite ingresar nuevos jugadores.
- Se muestra un mensaje claro explicando el motivo.

---

## 🧩 Historia 10: Mostrar mensaje de carga al generar código
**Como** administrador,  
**Quiero** ver un mensaje mientras se genera el código,  
**Para que** sepa que el sistema está trabajando.

✅ **Criterios de aceptación:**
- Se muestra un mensaje como "Generando..." mientras se procesa la petición.
- El botón queda deshabilitado durante el proceso.

---

## 🧩 Historia 11: Ver puntaje acumulado
**Como** jugador,  
**Quiero** ver mi puntaje total durante la partida,  
**Para que** sepa cómo voy frente a los demás.

✅ **Criterios de aceptación:**
- El puntaje se actualiza después de cada pregunta.
- Se muestra en pantalla junto con el nombre y código de partida.

---

## 🧩 Historia 12: Calcular puntaje por respuesta correcta
**Como** sistema,  
**Quiero** sumar puntos a los jugadores que respondan correctamente,  
**Para que** puedan competir por el mejor puntaje.

✅ **Criterios de aceptación:**
- Cada respuesta correcta suma 5 puntos.
- Las respuestas incorrectas o vacías no suman puntos.

---

## 🧩 Historia 13: Redirigir al jugador a la pantalla final
**Como** sistema,  
**Quiero** redirigir automáticamente a los jugadores cuando termina la última pregunta,  
**Para que** vean los resultados finales.

✅ **Criterios de aceptación:**
- La redirección ocurre solo cuando no hay más preguntas.
- Se conserva el código de partida para mostrar el ranking.

---

## 🧩 Historia 14: Mostrar confeti en la pantalla de resultados
**Como** jugador,  
**Quiero** ver una animación de celebración al terminar,  
**Para que** la experiencia sea más divertida.

✅ **Criterios de aceptación:**
- Se muestra confeti al iniciar la pantalla de resultados.
- La animación cubre toda la pantalla.

---

## 🧩 Historia 15: Proteger rutas privadas del juego
**Como** desarrollador,  
**Quiero** asegurar que solo los jugadores que ingresaron correctamente puedan acceder a las rutas del juego,  
**Para que** no se salten pasos importantes como el lobby.

✅ **Criterios de aceptación:**
- Las rutas como `/lobby`, `/partida`, `/fin` requieren información previa del usuario.
- Si se accede sin datos, se redirige al inicio.

---

## 🧩 Historia 16: Ver lista de jugadores en el lobby
**Como** jugador,  
**Quiero** ver quiénes están conectados en el lobby,  
**Para saber** con quién voy a competir.

✅ **Criterios de aceptación:**
- Se muestra una lista de nombres en tiempo real.
- La lista se actualiza automáticamente cada pocos segundos.

---

## 🧩 Historia 17: Asignar rol de administrador al ingresar
**Como** administrador,  
**Quiero** ingresar con un rol especial al generar la partida,  
**Para tener** control sobre la gestión del juego.

✅ **Criterios de aceptación:**
- El parámetro `rol: admin` identifica al administrador.
- Solo el administrador puede iniciar la partida.

---

## 🧩 Historia 18: Validar duplicidad de códigos
**Como** sistema,  
**Quiero** evitar generar códigos duplicados,  
**Para que** cada partida sea única.

✅ **Criterios de aceptación:**
- El sistema verifica que el código no exista antes de usarlo.
- Si está repetido, genera uno nuevo automáticamente.

---

## 🧩 Historia 19: Avanzar automáticamente a la siguiente pregunta
**Como** sistema,  
**Quiero** avanzar a la siguiente pregunta cuando se acabe el tiempo,  
**Para que** el juego fluya sin intervención manual.

✅ **Criterios de aceptación:**
- Cada pregunta tiene un temporizador de 15 segundos.
- Al llegar a 0, se muestra la siguiente pregunta.
- Si no hay más preguntas, se termina la partida.

---

## 🧩 Historia 20: Ver tiempo restante en cada pregunta
**Como** jugador,  
**Quiero** ver cuánto tiempo queda para responder,  
**Para poder** decidir rápidamente.

✅ **Criterios de aceptación:**
- El contador se muestra en segundos.
- Se actualiza en tiempo real.

---

## 🧩 Historia 21: Mezclar aleatoriamente las opciones
**Como** jugador,  
**Quiero** que las opciones estén en orden aleatorio,  
**Para que** sea más justo.

✅ **Criterios de aceptación:**
- Las opciones se mezclan antes de mostrarse.
- El orden es consistente durante la pregunta.

---

## 🧩 Historia 22: Ver retroalimentación después de responder
**Como** jugador,  
**Quiero** saber si respondí bien o mal,  
**Para aprender** y mejorar.

✅ **Criterios de aceptación:**
- Se muestra un mensaje visual con ✅ o ❌.
- El feedback aparece justo después de responder.

---

## 🧩 Historia 23: Almacenar puntajes en memoria
**Como** sistema,  
**Quiero** guardar los puntajes en memoria,  
**Para calcular** los resultados al final.

✅ **Criterios de aceptación:**
- Se guarda el puntaje por jugador y código de partida.
- Se elimina al finalizar la sesión.

---

## 🧩 Historia 24: Eliminar jugador si se desconecta antes del inicio
**Como** sistema,  
**Quiero** quitar al jugador del lobby si se va antes de iniciar,  
**Para tener** una lista actualizada.

✅ **Criterios de aceptación:**
- Al hacer clic en “Salir”, se elimina el nombre del jugador.
- La lista se actualiza para los demás.

---

## 🧩 Historia 25: Mostrar mensaje si el código no existe
**Como** jugador,  
**Quiero** recibir un aviso si el código no es válido,  
**Para no** quedarme esperando.

✅ **Criterios de aceptación:**
- Se muestra un error si el código ingresado no está activo.
- El sistema no permite avanzar si el código es inválido.
