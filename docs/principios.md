# Principios de diseño

1. **Un dato, un lugar.** Cada dato vive en una sola página canónica. El resto linkea, nunca copia.
2. **Si no está documentado, no existe.** Y si está documentado y no es real, es un bug con prioridad de bug de código. Todo cambio real obliga a actualizar su página canónica en la misma sesión.
3. **Separar lo que el agente opera de lo que el dueño controla.** El agente tiene un espacio acotado donde lee y escribe. La documentación de referencia y la configuración quedan afuera de su alcance de escritura.
4. **El diario es solo de agregado.** Nunca se editan entradas viejas. Se documenta solo lo validado y funcionando.
5. **Pendientes en un solo lugar.** El roadmap tiene lo que falta. El diario tiene lo que se hizo.
6. **Secretos fuera de la documentación.** En los documentos solo hay nombres de variables, nunca valores. Los valores viven en un gestor de contraseñas y en el entorno del servidor.
7. **Skill primero.** Si existe una skill o un comando documentado para la tarea, se usa directo. Nada de código improvisado embebido en el shell: rompe la trazabilidad.
8. **Las alarmas tienen que significar algo.** Un aviso que salta todos los días sobre un sistema sano se ignora. Antes de mover un umbral se mira dónde caen los valores actuales.
9. **Norma no es garantía.** Cuando una regla se sostiene por doctrina y no por un control técnico, la documentación lo dice así. Nunca se escribe "imposible" o "bloqueado" si no lo es.
10. **Aprobación humana para lo irreversible.** Lo que gasta, publica, borra o no se puede deshacer espera el OK explícito del dueño.
