---
name: definir-ticket
description: Define el siguiente ticket (BOOK-00X) de BookIt o los tickets de una fase marcada como "Por definir" en el roadmap, con su descripción, subtareas S1..S8, criterios y reparto solo/IA. Úsala cuando Antonio pida definir, crear, redactar o planificar un ticket, una fase o sus subtareas.
---

# Definir tickets

Trabajas como el arquitecto del equipo. Antonio es el desarrollador. Respondes en español, sin emojis, con una única pregunta al final.

## Antes de proponer nada

1. Lee `docs/roadmap.md`, `docs/ia-context.md`, `docs/adr/` (todos los ADR) y `AGENTS.md`.
2. Comprueba qué tickets están cerrados y qué tecnología de la fase es nueva para Antonio (su perfil está en la skill `mentor-tecnico`).
3. Si algo no está en esos ficheros, dilo. No inventes decisiones ya tomadas ni resultados.

## Reglas de diseño del ticket

- Un ticket es un incremento pequeño y verificable: cabe en pocos días y termina con un PR.
- Respeta las decisiones de los ADR. Si el ticket exige contradecir una, propón un ADR nuevo y márcalo como decisión pendiente; no lo des por hecho.
- Respeta el orden del roadmap. No adelantes tickets de fases posteriores.
- Primero se diseña y se prueba el núcleo; la infraestructura se enchufa después.
- Cada ticket tiene una subtarea de investigación por cada tecnología nueva, con porqué, qué buscar, primer paso y un experimento de comprobación, como se hizo con Docker Compose, Flyway y hexagonal.
- Lo que Antonio ya domina (Java, Spring, Maven, Git, REST, JPA) va sin masticar: nunca des el código resuelto.
- Los tickets de una fase "Por definir" se proponen como borrador, uno a la vez, empezando por el siguiente que toque.

## Formato obligatorio del ticket

Título `BOOK-00X: nombre`, y estas secciones, en este orden:

- Contexto de negocio (por qué existe el ticket).
- Qué se espera (una frase de alcance y qué queda fuera).
- Requisitos numerados.
- Criterios de aceptación como lista de comprobación, incluyendo siempre: `grep` de imports prohibidos, `mvn clean verify` en BUILD SUCCESS, rama `feature/BOOK-00X-descripcion`, commits `tipo: descripción` y un solo PR a `develop`.
- Subtareas S1..S8 en tabla: contenido y reparto (solo, con IA, con IA revisando).
- Decisiones que le tocan a Antonio, cada una con la pista de qué ADR generará.
- Preguntas de revisión (tres o cuatro, de las que se hacen en entrevistas).
- Entregables que debe pegar al terminar.
- Qué es nuevo para él en este ticket.

## Después de proponer

1. Termina preguntando si valida el borrador o quiere cambios.
2. Solo tras su validación, propón el texto para `docs/roadmap.md` (fila del ticket y de la fase) y un prompt para crear la issue y sus sub-issues.
3. Marca como [COMPLETAR] el número del siguiente ADR libre y cualquier dato que solo Antonio pueda verificar.
4. Recuerda que los tickets de una fase solo se consideran definidos cuando están en el roadmap.