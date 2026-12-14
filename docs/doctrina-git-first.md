# Doctrina git-first

La doctrina son las instrucciones que definen a cada agente. Es la pieza más sensible del sistema: un cambio ahí cambia cómo se comporta un agente de inmediato.

## El problema

Al principio la fuente de la doctrina dependía del agente: algunos se editaban en la wiki y otros en el servidor. Eso dejaba dos reglas distintas, ningún historial de cambios, y un error silencioso: editar del lado equivocado se perdía en el próximo despliegue sin que nadie se enterara.

## La decisión

La fuente de la doctrina de todos los agentes es un repo git. La wiki queda como espejo legible y el servidor como destino.

```mermaid
flowchart LR
    A[Edición en git] --> B[Commit y push]
    B --> C[Trigger de despliegue desde el canal de control]
    C --> D[Pull por el host]
    D --> E{Escaneo de secretos y hashes}
    E -->|falla| F[No escribe nada y avisa]
    E -->|ok| G{Controles de tamaño y estructura}
    G -->|falla| F
    G -->|ok| H[Escribe en el workspace del agente]
    H --> I[Espeja a la wiki]
```

## Controles del despliegue

1. **Pull verificado:** el host trae el repo, escanea secretos en todo el árbol y guarda un hash por archivo. Sin un pull válido no se escribe nada.
2. **Gates de contenido:** tamaño contra límites duros, marcadores obligatorios y validaciones del router del coordinador.
3. **Espejo no bloqueante:** si el espejo a la wiki falla, el despliegue queda hecho y avisa que el espejo está pendiente.
4. **Guardia de drift:** un control nocturno compara lo que corre con lo que dice git y avisa si difieren o si no pudo medir.

## Alternativas evaluadas

| Opción | Por qué no |
|---|---|
| Fuente por agente | Dos reglas y sin historial |
| Wiki como fuente única | Sin historial ni revert, y los agentes de grupo se generan en el servidor |
| **Git como fuente única, wiki espejo** | **Elegida:** una sola regla, historial, vuelta atrás con revert y un gate de secretos en cada pull |

## Consecuencias no obvias

- Editar el espejo o el archivo vivo en el servidor es trabajo perdido en el próximo despliegue. Por eso cada página espejo abre con un aviso visible.
- La vuelta atrás es siempre la misma: revert en git y desplegar.
- Un agente nuevo puede nacer con su doctrina en el servidor mientras se incuba y pasarse a git después.
