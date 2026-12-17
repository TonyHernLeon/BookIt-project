# Migas de pan

Última actualización: 2026-12-17

## Instrucciones para continuar

Cuando Antonio pida continuar con S4, leer este fichero junto con
`docs/ia-context.md`, `docs/roadmap.md`, los ADR de `docs/adr/` y la issue #30.
Actualizar este fichero al terminar cada jornada de trabajo con la fecha, el
progreso, las decisiones y el siguiente paso exacto. Mantenerlo breve y no
duplicar decisiones que ya estén formalizadas en un ADR.

## Trabajo actual

- Ticket: BOOK-004 S4 (#30), `Implementar controlador REST`.
- Rama: `feature/BOOK-004-openapi-rest-jpa`.
- Estado de la base: S1, S2 y S3 cerradas.
- Configuración OpenAPI verificada en S3.
- `@RestControllerAdvice` queda fuera de S4 y pertenece a S5 (#31).

## Decisiones acordadas

- `NegociosApiController` implementará `NegociosApi`.
- El controlador dependerá únicamente de `RegistrarNegocioUseCase`,
  `ConsultarNegocioUseCase` y `BuscarNegociosUseCase`.
- No recibirá `NegocioService`, `NegocioRepository` ni `Clock`.
- Se creará `NegocioWebMapper` bajo `infrastructure.web`.
- El mapper centralizará las conversiones entre DTOs HTTP, comandos y dominio.
- `fechaCreacion` se convertirá de `Instant` a `OffsetDateTime` en la frontera
  web.
- En la búsqueda, el controlador construirá `Ciudad` y `Categoria`.
- Las conversiones de errores HTTP corresponden a S5.

## Mapeos conceptuales

- Consultar: `UUID` -> caso de uso -> `Negocio` -> DTO HTTP -> `200 OK`.
- Registrar: request HTTP -> `RegistrarNegocioCommand` -> caso de uso ->
  `Negocio` -> DTO HTTP -> `201 Created` con `Location`.
- Buscar: `String` -> `Ciudad/Categoria` -> caso de uso -> lista -> DTOs HTTP ->
  `200 OK`; sin resultados, lista vacía.

## Pendiente

- Comparar mapper estático frente a mapper como instancia.
- Decidir la forma final del mapper y actualizar el borrador de ADR 0017.
- Revisar las firmas exactas generadas de `NegociosApi`.
- Definir responsabilidades precisas del controlador y del mapper.
- Implementar S4 siguiendo el reparto Solo/IA de #30.
- Validar compilación y ausencia de dependencias web en dominio/aplicación.

## Siguiente paso exacto

Comparar mapper estático e inyectado, elegir uno con justificación y continuar el
borrador de `0017-adaptador-rest-del-catalogo.md`.
