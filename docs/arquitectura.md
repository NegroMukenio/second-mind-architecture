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
| Exposición | Acceso de solo lectura para otros clientes de IA | Servidor MCP |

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

## Exposición a otros clientes de IA

Un servidor MCP propio expone el conocimiento del stack en modo solo lectura, dividido por dominios. Cada dominio corre aislado y tiene sus propias llaves, así un cliente que solo necesita un dominio no ve los demás. Un dominio público no puede arrancar si incluye una herramienta privada o tiene acceso a secretos: esa validación está en el arranque, no en la buena voluntad de quien lo configura.
