# Agentes

## Modelo: coordinadora + especialistas

El sistema tiene un agente coordinador y un conjunto de especialistas.

**El coordinador conserva:**

1. La relación con el dueño.
2. La interpretación de prioridades.
3. La resolución de ambigüedades.
4. La autorización de acciones sensibles.
5. La entrega de la respuesta final.

**Los especialistas** resuelven un dominio y nada más. No hay capas intermedias de coordinación: el coordinador delega directo al especialista que corresponde.

## Tipos de agente

| Tipo | Qué hace | Ejemplos de dominio |
|---|---|---|
| Infraestructura | Vigila la salud y la seguridad del propio stack | Monitoreo, alertas, auditorías |
| Dominio personal | Resuelve un área de la vida cotidiana | Finanzas, viajes, compras, gastronomía |
| Dominio profesional | Apoya el trabajo con una base de conocimiento propia | Preparación de reuniones, búsqueda de capacidades de producto |
| Experimental | Opera en un entorno sin riesgo real | Trading sobre una cuenta demo |
| De grupo | Vive en un chat compartido con otras personas, con alcance limitado a ese grupo | Planificación de un viaje grupal |

## Cómo se define un agente

Cada agente tiene su propia carpeta de doctrina con archivos separados por función:

| Archivo | Contenido | Se carga siempre |
|---|---|---|
| SOUL | Personalidad y valores | Sí |
| AGENTS | Comportamiento: ejecución, triggers, protocolos, límites, índice de skills | Sí |
| IDENTITY / USER | Quién es y para quién trabaja | Sí |
| REFERENCE | Lo consultable: catálogos, configuraciones, invocaciones | No, se lee bajo demanda |
| MEMORY | Lo que el agente aprendió | Sí, la escribe el agente |

La partición caliente/frío importa: lo que se carga siempre cuesta contexto en cada turno. Lo consultable va a un archivo que se lee solo cuando hace falta.

## Presupuestos de contexto

Hay tres líneas distintas y ninguna se disfraza de otra:

1. **Truncado real:** el límite donde el runtime corta el archivo. Ahí el sistema aborta antes de desplegar.
2. **Piso de plataforma:** el default sin configuración. Pasarlo no corta nada, pero hace que la doctrina dependa de que la configuración sobreviva a upgrades.
3. **Presupuesto del proyecto:** una disciplina propia que avisa antes de llegar al piso.

Lección aprendida: bajar un umbral sin mirar dónde caen los valores actuales fabrica fatiga de alarma. Cuando un aviso salta todas las noches sobre un sistema sano, deja de servir.

## Alta de un agente nuevo

1. Se crea desde una plantilla con su doctrina mínima.
2. Nace en modo incubadora: su doctrina viva es la fuente mientras se estabiliza.
3. Cuando está estable, se pasa a git y desde ahí sigue el flujo normal de despliegue.
4. Se registra en un registro canónico de agentes con su presupuesto, sus límites y sus controles.
