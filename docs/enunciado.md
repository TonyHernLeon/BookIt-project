# Enunciado: BookIt, plataforma de reservas de servicios

Fuente: transcripción de `Doc_BookIT.pdf`, que es el enunciado inicial del proyecto. Se mantiene sin cambios de fondo; la planificación viva está en `docs/roadmap.md`.

## Contexto

Una empresa quiere una plataforma para que negocios (clínicas, peluquerías, pistas deportivas) publiquen su disponibilidad y los clientes reserven online. Debe construirse desde cero como si fuera un producto real, con arquitectura de microservicios, desplegable y mantenible.

## Arquitectura mínima

- Gateway de entrada (Spring Cloud Gateway).
- Servicio de usuarios y autenticación, con Keycloak.
- Servicio de catálogo, con negocios, servicios y horarios.
- Servicio de reservas, con control de concurrencia (evitar la doble reserva del mismo hueco).
- Servicio de notificaciones, que consume eventos y simula el envío de emails.
- Frontend web.

## Stack objetivo

| Área | Tecnología |
|---|---|
| Backend | Java 21 (records, virtual threads, pattern matching), Spring Boot 3.x |
| Persistencia | PostgreSQL, Flyway (migraciones), Redis (caché y bloqueos) |
| Mensajería | Kafka o RabbitMQ (eventos ReservaCreada, ReservaCancelada) |
| Seguridad | Spring Security, OAuth2/OIDC, JWT, roles |
| API | OpenAPI contract-first; opcionalmente GraphQL en catálogo |
| Frontend | Angular moderno (standalone components, signals), o React si se quiere ampliar |
| Testing | JUnit 5, Mockito, Testcontainers, tests de contrato, Playwright o Cypress |
| DevOps | Docker, Docker Compose, GitHub Actions, SonarQube |
| Despliegue | Kubernetes (minikube o kind) y un despliegue real en AWS o Azure (capa gratuita) |
| Observabilidad | Actuator, Micrometer, Prometheus, Grafana, OpenTelemetry |

## Fases y entregables

### Fase 1: Base del backend (1 a 2 semanas)

- Servicios de catálogo y reservas con arquitectura hexagonal.
- Migraciones con Flyway y documentación OpenAPI.
- Cobertura de tests unitarios de al menos el 70 % en el dominio.

### Fase 2: Seguridad y mensajería (1 a 2 semanas)

- Login con Keycloak, endpoints protegidos por rol (CLIENTE, NEGOCIO, ADMIN).
- Publicación y consumo de eventos entre reservas y notificaciones.
- Gestión de reintentos y dead letter queue.

### Fase 3: Concurrencia y rendimiento (1 semana)

- Prueba que demuestre que 100 peticiones simultáneas por el mismo hueco generan una sola reserva (bloqueo optimista o Redis).
- Caché de consultas de catálogo con invalidación.
- Prueba de carga básica con k6 o Gatling.

### Fase 4: Frontend (2 semanas)

- Búsqueda de negocios, calendario de disponibilidad, flujo de reserva y panel del negocio.
- Integración con OAuth2 y tests end-to-end.

### Fase 5: DevOps y despliegue (1 a 2 semanas)

- Dockerfile multietapa por servicio y docker-compose para el entorno local.
- Pipeline CI que compile, pase los tests con Testcontainers, ejecute el análisis de calidad y publique imágenes.
- Manifiestos de Kubernetes y despliegue en la nube.

### Fase 6: Observabilidad y extras (1 semana)

- Dashboard de Grafana con métricas de negocio (reservas por minuto, errores) y trazas distribuidas entre servicios.
- Opcional: asistente con IA que sugiera huecos usando Spring AI.

## Criterios de aceptación

- `docker compose up` levanta todo el sistema con un solo comando.
- Cada PR dispara el pipeline y no se puede fusionar si falla.
- README con diagrama de arquitectura, decisiones técnicas (ADRs) y guía de arranque.
- Repositorio público en GitHub, con commits limpios y ramas por funcionalidad.

## Cómo sacarle partido

- El proyecto funciona como portfolio. El README debe explicar el porqué de cada decisión, porque en entrevistas de senior pesa más eso que el código.
- Para cubrir las ofertas de LinkedIn e InfoJobs, usar en el README y en el perfil las palabras clave exactas (Kafka, Docker, Kubernetes, CI/CD, Keycloak, Testcontainers).
- Si algo se hace grande, reducir a las Fases 1, 2 y 5, que ya dan un perfil muy competitivo.
