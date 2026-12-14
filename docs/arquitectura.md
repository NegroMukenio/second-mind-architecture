# Arquitectura

## Capas

| Capa | Rol | Ejemplo de tecnología |
|---|---|---|
| Interfaz | Donde el dueño habla con el sistema y aprueba acciones | Mensajería con bots, voz desde una app de IA |
| Coordinación | Recibe pedidos, decide quién los resuelve, entrega la respuesta final | Agente coordinador |
| Especialistas | Resuelven un dominio acotado | Agentes por dominio |
| Runtime | Corre los agentes, sus skills y sus tareas programadas | Plataforma de agentes en un servidor propio |
| Orquestación | Flujos de varios pasos que no conviene meter en un agente | Plataforma de automatización low-code |
| Conocimiento | Memoria compartida con búsqueda semántica | Postgres con pgvector |
| Documentación | Fuente de verdad estructural del proyecto | Wiki tipo Notion |
| Doctrina | Instrucciones de los agentes, versionadas | Repo git privado |
| Modelos | El razonamiento de cada agente | Intercambiable según la tarea |
| Exposición | Acceso de solo lectura desde cualquier herramienta de IA | Servidor MCP |

## Cómo fluye un pedido

```mermaid
sequenceDiagram
    participant U as Dueño
    participant D as Coordinador
    participant E as Especialista
    participant M as Memoria
    U->>D: Pedido
    D->>M: Recupera contexto del tema
    D->>E: Delega con contexto acotado
    E->>M: Consulta lo que necesita
    E-->>D: Resultado
    D-->>U: Respuesta final
    D->>M: Guarda lo que vale la pena recordar
```

Puntos clave:

1. **Un solo punto de entrada.** El dueño habla con el coordinador. Los especialistas no le hablan directo salvo en canales propios de su dominio.
2. **Recuperar, no recordar.** Ningún agente arranca con toda la memoria cargada. Al empezar, trae las reglas canónicas y lo relacionado con el tema del pedido.
3. **Acciones sensibles con aprobación.** Lo que gasta, publica o no se puede deshacer pasa por una aprobación explícita del dueño en el canal de control.

## Skill, misión y cron

Para no mezclar conceptos:

- **Skill:** la capacidad reutilizable (el qué).
- **Misión:** una instancia con parámetros concretos (el para qué).
- **Cron:** el schedule que la dispara (el cuándo).

Para entender una capacidad se entra por el catálogo de skills. Para auditar qué corre solo, se entra por el catálogo de crons. Cada uno linkea al otro.

## Orquestador y agentes: quién hace qué

- El agente accede directo a sus propias bases para lecturas y escrituras frecuentes: sin latencia y sin costo por operación.
- El orquestador se usa para flujos largos y estructurados, por ejemplo convertir una transcripción en minuta, memoria e índice.

La regla: si es conversación o decisión, lo hace un agente. Si es un pipeline repetible, lo hace el orquestador.

## Exposición a cualquier herramienta de IA

El conocimiento de Secondmind no queda atado a una sola app. Se puede consultar desde Claude, ChatGPT o cualquier otra herramienta que hable MCP, un protocolo abierto. Para el dueño eso significa trabajar con la herramienta que prefiera en cada momento y encontrar siempre el mismo contexto.

Un servidor MCP propio expone el conocimiento del stack en modo solo lectura, dividido por dominios. Cada dominio corre aislado y tiene sus propias llaves, así un cliente que solo necesita un dominio no ve los demás. Un dominio público no puede arrancar si incluye una herramienta privada o tiene acceso a secretos: esa validación está en el arranque, no en la buena voluntad de quien lo configura.

Por qué es escalable y robusto:

1. **Escala por agregado.** Un dominio nuevo es un servidor más; una herramienta nueva es un cliente más. Ninguno de los dos cambios toca lo que ya funciona.
2. **Falla aislada.** Si un dominio se cae o se revoca su llave, los otros siguen respondiendo.
3. **Solo lectura.** Las herramientas externas consultan; no escriben en la memoria ni en la doctrina.

## Independencia del modelo

El modelo de lenguaje es una pieza intercambiable, no el centro del sistema. Lo que define a cada agente (su doctrina) y lo que sabe el sistema (la memoria) viven fuera del modelo, en git y en la base compartida.

Eso permite:

1. **Elegir el modelo según la necesidad:** uno más capaz para razonar o planificar, uno más rápido y barato para tareas repetitivas.
2. **Cambiar de modelo sin migraciones:** al cambiarlo no se pierde contexto ni hay que reescribir instrucciones.
3. **No depender de un solo proveedor:** si aparece un modelo mejor, se adopta sin rehacer el stack.
