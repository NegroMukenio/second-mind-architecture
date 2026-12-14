# Secondmind: arquitectura de un stack personal de agentes

> **English summary.** Secondmind is a personal, always-on multi-agent system: one coordinator agent that talks to its owner and delegates to specialist agents, a shared memory that every surface can read, and a doctrine (the agents' instructions) versioned in git and deployed through gated checks. This repository documents the architecture, the design decisions and the patterns behind it, so others can build something similar. Two traits stand out: the knowledge is reachable from any AI tool (Claude, ChatGPT or whichever the owner prefers) through an open protocol, and the model is a swappable part, chosen and changed as the need requires, because memory and doctrine live outside it. It contains no code from the running system and no credentials, hosts or personal data.

Secondmind es un sistema personal de agentes autónomos que corre 24/7. Lo armo y lo opero yo, y este repo explica cómo está pensado: qué piezas tiene, cómo se hablan, y por qué se tomó cada decisión.

No es el código del sistema en producción. Es la arquitectura y los patrones, contados para que cualquiera pueda replicarlos o discutirlos.

## Lo que lo hace distinto

1. **El conocimiento se usa desde cualquier herramienta de IA.** Puedo consultar la memoria y la documentación del stack desde Claude, ChatGPT o la herramienta que prefiera, sin copiar nada de un lado a otro. El acceso es por MCP, un protocolo abierto, así que sumar una herramienta nueva no obliga a tocar el sistema.
2. **Escalable y robusto.** El conocimiento está dividido por dominios y cada uno corre aislado, con sus propias llaves y en modo solo lectura. Sumar un dominio o un cliente nuevo no afecta a los demás, y si uno falla o se revoca, el resto sigue funcionando.
3. **El modelo es intercambiable.** La memoria y la doctrina de los agentes viven fuera del modelo. Por eso puedo elegir el modelo según la necesidad (uno más capaz para razonar, uno más rápido y barato para tareas repetitivas) y cambiarlo sin perder contexto ni reescribir instrucciones.

## Qué vas a encontrar

| Documento | De qué trata |
|---|---|
| [docs/arquitectura.md](docs/arquitectura.md) | Las capas del stack y cómo fluye un pedido |
| [docs/agentes.md](docs/agentes.md) | El modelo de coordinadora + especialistas y cómo se delega |
| [docs/doctrina-git-first.md](docs/doctrina-git-first.md) | Por qué las instrucciones de los agentes viven en git y cómo se despliegan |
| [docs/memoria.md](docs/memoria.md) | La memoria compartida: qué se guarda, cómo se cierra lo viejo y cómo se recupera |
| [docs/principios.md](docs/principios.md) | Las reglas de diseño que sostienen todo |
| [docs/decisiones.md](docs/decisiones.md) | Registro liviano de decisiones de arquitectura (ADR) |

## El stack en una imagen

```mermaid
flowchart LR
    U[Dueño] -->|chat y voz| C[Canal de control]
    C --> D[Agente coordinador]
    D -->|delega| E1[Especialista A]
    D -->|delega| E2[Especialista B]
    D -->|delega| E3[Especialista N]
    D <--> M[(Memoria compartida)]
    E1 <--> M
    O[Orquestador de flujos] --> M
    O --> K[(Hub documental)]
    K <--> D
    G[(Repo git de doctrina)] -->|despliegue con controles| D
    G -->|despliegue con controles| E1
    X["Claude, ChatGPT u otra herramienta de IA"] -->|MCP de solo lectura| M
```

## Piezas principales

1. **Runtime de agentes:** un servidor propio que corre los agentes de forma continua.
2. **Agente coordinador:** el único punto de entrada para el dueño. Interpreta, prioriza y delega.
3. **Especialistas:** agentes acotados a un dominio, cada uno con su propia doctrina y sus propios permisos.
4. **Hub documental:** la fuente de verdad estructural (configuración documentada, roadmap, diario de implementación).
5. **Memoria compartida:** una base con búsqueda híbrida (vectorial + texto completo) que leen todas las superficies.
6. **Orquestador de flujos:** procesa entradas pesadas (por ejemplo, minutas de reuniones) y las deja estructuradas.
7. **Servidor MCP:** expone el conocimiento del stack en modo solo lectura a cualquier herramienta de IA compatible.
8. **Repo de doctrina:** las instrucciones de cada agente, con historial y despliegue controlado.
9. **Modelos:** el razonamiento de cada agente, elegido según la tarea y reemplazable sin tocar memoria ni doctrina.

## Estado

Proyecto vivo, en evolución constante. La documentación de este repo se actualiza cuando cambia una decisión de arquitectura, no con cada ajuste menor.

## Licencia

[MIT](LICENSE)
