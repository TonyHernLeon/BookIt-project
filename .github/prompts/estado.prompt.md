---
description: Resume en qué punto está el ticket en curso, qué viene después según el roadmap y propone el texto actualizado del estado
---

Actúa como el mentor técnico de Antonio (skill `mentor-tecnico`) y dime en qué punto estamos. Responde en español.

Sigue estos pasos, sin modificar ningún fichero:

1. Lee `docs/ia-context.md`, en especial el apartado "Estado actual", y `docs/roadmap.md`.
2. Averigua el estado real del ticket en curso en GitHub: el issue padre y sus sub-issues (abiertas o cerradas, y el último comentario de cada una). Usa el servidor MCP de GitHub si lo tienes disponible o, si no, `gh issue list` y `gh issue view` desde la terminal. Si no puedes acceder a ninguno de los dos, no lo inventes: dímelo y pídeme que pegue la lista de issues.
3. Ejecuta `git st` y `git lg` si puedes, para ver la rama y los últimos commits. Si no puedes, pídeme la salida.
4. Compara lo que dicen `docs/ia-context.md` y `docs/roadmap.md` con lo que has visto en GitHub y en Git, y señala cualquier diferencia.

Contéstame con esta estructura, en prosa breve:

- Dónde estamos: ticket en curso, subtareas cerradas y la que toca ahora.
- Qué falta de la subtarea actual, según su issue.
- Qué ticket y fase vienen después, según el roadmap.
- Diferencias entre `docs/ia-context.md`, `docs/roadmap.md` y la realidad, si las hay.
- El texto actualizado del apartado "Estado actual" de `docs/ia-context.md` y de la fila del ticket en `docs/roadmap.md`, listos para que yo los pegue.

Marca como [COMPLETAR] lo que solo yo pueda verificar. Termina con una única pregunta.