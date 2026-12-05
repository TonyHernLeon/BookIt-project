# Hoja de ruta de BookIt

Fuente: enunciado inicial del proyecto, en [`docs/enunciado.md`](enunciado.md) (transcrito de `Doc_BookIT.pdf`). Los tickets de la Fase 1 están definidos; los de las Fases 2 a 6 son una propuesta pendiente de validar. Se actualiza al cerrar cada ticket.

## Criterios de aceptación globales

- `docker compose up` levanta todo el sistema con un solo comando.
- Cada PR dispara el pipeline y no se puede fusionar si falla.
- README con diagrama de arquitectura, ADRs y guía de arranque.
- Repositorio público, commits limpios y ramas por funcionalidad.

## Arquitectura mínima

Gateway (Spring Cloud Gateway), usuarios/autenticación (Keycloak), catálogo, reservas (control de concurrencia), notificaciones (consume eventos) y frontend web.

## Fases y tickets

| Fase | Objetivo | Tickets | Estado |
|---|---|---|---|
| 1. Backend base | Catálogo y reservas con hexagonal, Flyway, OpenAPI, 70 % de cobertura en dominio | BOOK-001, 002, 003 (cerrados). BOOK-004 OpenAPI + adaptadores REST y JPA (en curso: S1 y S2 hechas, S3 en curso, S4 a S8 pendientes). BOOK-005 Testcontainers. BOOK-006/007 booking-service | En curso |
| 2. Seguridad y mensajería | Keycloak, roles CLIENTE/NEGOCIO/ADMIN, eventos ReservaCreada y ReservaCancelada, reintentos y DLQ | Por definir | Pendiente |
| 3. Concurrencia y rendimiento | 100 peticiones al mismo hueco generan una sola reserva, caché con invalidación, prueba de carga con k6 | Por definir | Pendiente |
| 4. Frontend | Búsqueda, calendario, reserva, panel del negocio, OAuth2 y e2e | Por definir | Pendiente |
| 5. DevOps y despliegue | Dockerfile multietapa, CI con Testcontainers y calidad, Kubernetes y nube | Por definir | Pendiente |
| 6. Observabilidad y extras | Grafana, trazas distribuidas, opcional Spring AI | Por definir | Pendiente |

## Recorte si el tiempo aprieta

Fases 1, 2 y 5 ya dan un perfil competitivo.

## Stack objetivo

Java 21, Spring Boot 3.x, PostgreSQL, Flyway, Redis, Kafka o RabbitMQ, Spring Security con OAuth2/OIDC y JWT, OpenAPI contract-first, Angular, JUnit 5, Mockito, Testcontainers, Playwright o Cypress, Docker, GitHub Actions, SonarQube, Kubernetes, AWS o Azure, Actuator, Micrometer, Prometheus, Grafana y OpenTelemetry.
