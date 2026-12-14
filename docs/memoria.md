# Memoria compartida

La memoria es lo que permite que distintas superficies (el agente coordinador, los especialistas, y los asistentes de IA que el dueño usa en otras apps) trabajen sobre el mismo contexto.

## Qué hay adentro

1. **Memorias:** decisiones, hitos y datos validados.
2. **Páginas de documentación** indexadas.
3. **Minutas y transcripciones** de reuniones, procesadas por el orquestador.

Todo se indexa en una base con búsqueda híbrida: vectores y texto completo, fusionados por ranking recíproco.

## Recuperar, no recordar

Ningún agente carga toda la memoria al arrancar. Al empezar trae:

1. Las **anclas canónicas:** un puñado de reglas doctrinales vigentes que aplican a todas las superficies.
2. Las memorias **relacionadas con el tema** de la sesión, por búsqueda híbrida.

Antes había una regla del tipo "cargá todo lo que tenga relevancia alta". Se retiró porque el corte era arbitrario: con cientos de memorias en el mismo nivel, el cupo se llenaba con un subconjunto al azar.

## Cerrar y enlazar

Una memoria que dejó de ser cierta no se borra ni se sobrescribe:

- Se **cierra** con una fecha de fin de vigencia.
- La nueva la **enlaza** como reemplazo.
- La vieja sigue activa como registro: cerrada no es lo mismo que inactiva.

Solo se desactiva lo que nunca fue cierto: duplicados, pruebas o hipótesis escritas como hecho.

Origen de la regla: se probó un extractor automático de memorias y se midió que ninguno infiere bien la vigencia. Lo sabe quien escribe, en el momento en que escribe.

## Qué no se guarda

- Debugging, hipótesis ni intentos fallidos.
- Valores de secretos.
- Información sensible de terceros.

## Ruteo de preguntas

No todas las preguntas se responden igual. Usar búsqueda semántica para todo da respuestas que suenan bien y están mal.

| Tipo de pregunta | Herramienta |
|---|---|
| Contenido: "qué sabemos de X" | Búsqueda híbrida |
| Temporal: "qué pasó tal semana" | Consulta SQL por fecha, nunca semántica |
| Estado de tareas | Consulta del estado vivo, nunca semántica (una tarea cerrada matchea para siempre) |
| Doctrina de un agente | Lo desplegado, no la memoria |

Sobre el score de similitud: la relevancia la decide el orden del ranking. El score coseno sirve solo como piso de cobertura: si el primer resultado está muy bajo, lo honesto es decir que el corpus no tiene la respuesta.
