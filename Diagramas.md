# Diagrama de clases
## 🎯 Objetivos del diagrama:
1. Comprensión del diseño
- Muestra cómo están organizadas las clases del sistema (modelo, controlador, servicio).
- Permite ver rápidamente qué clases tienen dependencias entre sí.
- Ayuda a entender el flujo de datos (por ejemplo, cómo Pregunta llega a través del PreguntaService al CodigoController).

2. Comunicación con otros desarrolladores o evaluadores
- Es una forma estándar de documentar tu sistema.
- Otros programadores, profesores o evaluadores pueden ver tu arquitectura sin tener que leer todo el código.

3. Documentación del sistema
- Sirve como parte de la documentación técnica para entregas académicas o despliegues en producción.
- Facilita el mantenimiento a futuro: si tú u otra persona retoman el proyecto, entenderán rápidamente cómo está estructurado.

4. Facilita la detección de errores de diseño
- Puedes detectar acoplamientos innecesarios, responsabilidades duplicadas, o faltas de cohesión.

5. Base para diagramas complementarios
- Es la base para construir otros diagramas, como:
- Diagrama de secuencia (flujo de interacción entre clases en un escenario).
- Diagrama de componentes (relaciones de módulos).
- Diagrama de despliegue (como el que ya hiciste, mostrando React, backend, base de datos, etc.).  
![image](https://github.com/user-attachments/assets/4cc6e822-236a-43b3-861c-1f91912ead7d)

# Diagrama de componentes

## 🎯 Objetivo del diagrama:
Mostrar cómo se comunican los distintos componentes del sistema de Mente Maestra, incluyendo:
- Cliente (jugador o administrador)
- Frontend React
- Backend Spring Boot
- WebSocket (si usas)
- MongoDB Atlas
- Protocolos (HTTP, WS)
- Puertos utilizados  
<img width="1469" height="610" alt="image" src="https://github.com/user-attachments/assets/951702ae-1a6b-41fa-8d7e-5bf35f7ad2b2" />


# Diagrama de infraestructura

El siguiente diagrama representa la infraestructura del proyecto **Mente Maestra**, mostrando cómo se conectan los diferentes componentes del sistema y dónde se alojan.

## 🎯 Objetivos del diagrama:

- Visualizar la distribución de servicios: frontend, backend, base de datos.
- Identificar puntos críticos de seguridad y comunicación.
- Guiar el despliegue en entornos de desarrollo, prueba y producción.
- Mejorar la comunicación entre equipos técnicos y no técnicos.
- Planificar escalabilidad, disponibilidad y recuperación ante fallos.

![diagrama infraestructura](https://github.com/user-attachments/assets/745adbfd-aa6c-47ba-ab6d-f71e7c68e8df)


