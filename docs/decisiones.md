# Decisiones de arquitectura

Registro liviano de decisiones (ADR). Una decisión entra acá solo si cumple las tres:

1. **Difícil de revertir:** cambiar de idea después cuesta caro.
2. **Sorprendente sin contexto:** alguien que mire el stack en seis meses se preguntaría por qué está hecho así.
3. **Fruto de un trade-off real:** había alternativas genuinas y se eligió una por razones concretas.

Si le falta cualquiera de las tres, no se registra.

## Doctrina git-first con espejo en la wiki

**Contexto:** la fuente de las instrucciones de los agentes dependía del agente, sin historial. **Decisión:** git es la fuente única y la wiki es espejo. **Por qué:** una sola regla, historial, revert y un gate de secretos en cada despliegue. Detalle en [doctrina-git-first.md](doctrina-git-first.md).

## Bot separado para el feedback

**Contexto:** el canal de mensajería entrega cada actualización a un solo consumidor. **Decisión:** un segundo bot para el feedback. **Por qué:** compartir el mismo bot le robaría mensajes al agente coordinador.

## Acceso directo del agente a sus bases + orquestador para flujos largos

**Contexto:** se evaluaron cuatro formas de que el agente lea y escriba en la wiki. **Decisión:** acceso directo para sus propias bases y orquestador para pipelines. **Por qué:** sin latencia ni costo en lo frecuente, y flujos complejos donde se pueden ver y depurar.

## Memorias que se cierran en vez de borrarse

**Contexto:** las memorias viejas contradecían a las nuevas y la búsqueda devolvía las dos. **Decisión:** cerrar con fecha de fin de vigencia y enlazar al reemplazo. **Por qué:** se conserva el historial y la búsqueda puede filtrar solo lo vigente. Detalle en [memoria.md](memoria.md).

## Servidor MCP dividido por dominios

**Contexto:** distintos clientes de IA necesitan distintas partes del conocimiento. **Decisión:** un contenedor y un juego de llaves por dominio, con validación en el arranque. **Por qué:** revocar o exponer un dominio no toca a los demás, y un dominio público no puede arrancar con herramientas privadas.
