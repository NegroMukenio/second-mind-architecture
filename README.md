# Second Mind: arquitectura de un stack personal de agentes

> **English summary.** Second Mind is a personal, always-on multi-agent system: one coordinator agent that talks to its owner and delegates to specialist agents, a shared memory that every surface can read, and a doctrine (the agents' instructions) versioned in git and deployed through gated checks. This repository documents the architecture, the design decisions and the patterns behind it, so others can build something similar. It contains no code from the running system and no credentials, hosts or personal data.

Second Mind es un sistema personal de agentes autónomos que corre 24/7. Lo armo y lo opero yo, y este repo explica cómo está pensado: qué piezas tiene, cómo se hablan, y por qué se tomó cada decisión.

No es el código del sistema en producción. Es la arquitectura y los patrones, contados para que cualquiera pueda replicarlos o discutirlos.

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
    X[Clientes externos de IA] -->|servidor MCP de solo lectura| M
```

## Piezas principales

1. **Runtime de agentes:** un servidor propio que corre los agentes de forma continua.
2. **Agente coordinador:** el único punto de entrada para el dueño. Interpreta, prioriza y delega.
3. **Especialistas:** agentes acotados a un dominio, cada uno con su propia doctrina y sus propios permisos.
4. **Hub documental:** la fuente de verdad estructural (configuración documentada, roadmap, diario de implementación).
5. **Memoria compartida:** una base con búsqueda híbrida (vectorial + texto completo) que leen todas las superficies.
6. **Orquestador de flujos:** procesa entradas pesadas (por ejemplo, minutas de reuniones) y las deja estructuradas.
7. **Servidor MCP:** expone el conocimiento del stack en modo solo lectura a otros clientes de IA.
8. **Repo de doctrina:** las instrucciones de cada agente, con historial y despliegue controlado.

## Estado

Proyecto vivo, en evolución constante. La documentación de este repo se actualiza cuando cambia una decisión de arquitectura, no con cada ajuste menor.

## Licencia

[MIT](LICENSE)
