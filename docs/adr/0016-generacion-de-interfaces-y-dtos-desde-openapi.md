# 0016. Generación de interfaces y DTOs HTTP desde el contrato OpenAPI

Fecha: 2026-12-07

Estado: Aceptada

## Contexto

El contrato `catalog-service/src/main/resources/openapi/catalog-api.yaml` (OpenAPI 3.0.3) define las operaciones `consultarNegocio`, `registrarNegocio` y `buscarNegocios` y los esquemas `Negocio`, `RegistrarNegocioRequest` y `ProblemDetail`. Se validó con `npx @redocly/cli lint --extends minimal` (0 errores, 5 avisos).

El servicio usa Java 21, Spring Boot 3.5.16 y Maven 3.9.16. El ADR 0013 exige que las firmas de `application.port.in` y `application.port.out` no mencionen infraestructura, y la asimetría de entrada (`String` en registrar, `Ciudad` y `Categoria` en buscar) se resuelve en la capa web. Los DTOs son `record` y no se usa Lombok.

Había que decidir si las interfaces de la API y los DTOs HTTP se generan desde el contrato o se escriben a mano y se validan contra él.

## Decisión

Lo generado no se versiona. La salida del plugin se configura con `openapi-generator-maven-plugin` 7.28.0, versión fijada, en la fase `generate-sources`, con el generador `spring`. Lo generado no se versiona: La salida del plugin se configura en `target/generated-sources/openapi`. Con el generador `spring`, los fuentes Java quedan realmente en `target/generated-sources/openapi/src/main/java`, que Maven añade automáticamente al classpath de compilación.

Entrada y paquetes (van como elementos de `<configuration>`):

- `inputSpec`: `${project.basedir}/src/main/resources/openapi/catalog-api.yaml`. Con `${project.basedir}` la ruta no depende del directorio desde el que se lance Maven.
- `generatorName`: `spring`, el nombre que figura en la tabla METADATA de la documentación del generador.
- `apiPackage`: `com.bookit.catalog.infrastructure.web.api`.
- `modelPackage`: `com.bookit.catalog.infrastructure.web.model`. Ambos paquetes quedan bajo `infrastructure.web`, de modo que `domain` y `application` no pueden importarlos.
- `generateSupportingFiles`: `false`. Con este valor el generador no crea `ApiUtil`, que las interfaces usaban en sus métodos `default`, y la compilación fallaba con 7 errores. Se resolvió con `skipDefaultInterface`.

Opciones del generador (van dentro de `<configOptions>`):

- `interfaceOnly`: `true`. Solo se generan las interfaces `...Api`. El controlador lo escribe el equipo en `infrastructure.web` (S4). El valor por defecto es `false`.
- `useSpringBoot3`: `true`. Usa `jakarta.*` en lugar de `javax.*`, como exige Spring Boot 3.5. Ya es el valor por defecto; se declara para dejar explícita la intención y protegerse de cambios de defecto.
- `useRecords`: `true`. Los tres modelos (`Negocio`, `RegistrarNegocioRequest` y `ProblemDetail`) se generan como `record` y el motivo se registra en el log. Valor por defecto: `false`.
- `useTags`: `true`. Una interfaz por tag del contrato, en lugar de una única interfaz. Valor por defecto: `false`. Con un único tag se genera una sola interfaz, `NegociosApi`, con las tres operaciones.
- `openApiNullable`: `false`. Evita añadir `jackson-databind-nullable`. Valor por defecto: `true`. El contrato no usa `nullable: true`.
- `useBeanValidation`: `true`. Los modelos se anotan con `jakarta.validation`, ya disponible mediante `spring-boot-starter-validation`. Es el valor por defecto.
- `documentationProvider`: `none` y `annotationLibrary`: `none`. Evitan que el código generado dependa de springdoc o de `swagger-annotations`. Aceptadas por la 7.28.0; el proyecto compila.
- `skipDefaultInterface`: `true`. No genera los métodos `default` de las interfaces, que llamaban a `ApiUtil`. Las interfaces quedan abstractas y el controlador de S4 las implementa. Valor por defecto: `false`.

Opciones que no se modifican: `dateLibrary` (por defecto `java8`; `date-time` se mapea a `OffsetDateTime`, y la conversión a `Instant` la absorbe el mapeo de S4) y `delegatePattern` (por defecto `false`).

Regla de uso: lo generado no se edita a mano y solo se importa desde `infrastructure.web`. Ningún tipo de `api` o `model` aparece en `domain` ni en `application`.

## Alternativas consideradas

- **Controladores y DTOs escritos a mano, validados contra el contrato**: se descarta porque contrato y código pasarían a ser dos fuentes que pueden divergir, y la divergencia solo se detectaría si el test de conformidad está bien montado. Además exige más trabajo repetitivo y resta valor al enfoque contract-first que recoge el roadmap.
- **Generar sin `interfaceOnly` (controladores y proyecto servidor completos)**: se descarta porque el controlador es un adaptador de entrada que debe escribirse en `infrastructure.web` y delegar en los puertos de entrada, y porque generaría ficheros que no se quieren.
- **Patrón delegado (`delegatePattern`)**: se descarta porque añade una capa de delegados generada sin aportar nada a esta arquitectura. El controlador que implementa la interfaz generada ya cumple ese papel.
- **Versionar el código generado en `src/`**: se descarta porque mezclaría código generado con el escrito a mano y permitiría que ambos divergieran. Con `target/generated-sources`, regenerar es reproducible y siempre refleja el contrato.
- **Dejar la versión del plugin flotante**: se descarta porque rompe la reproducibilidad del build.

## Consecuencias

### Positivas

El contrato es la única fuente de verdad: si cambia el YAML, el compilador señala el controlador que deja de cuadrar. Las interfaces y los DTOs son adaptadores de entrada puros y no contaminan el dominio ni la aplicación. Los modelos como `record` respetan la convención del proyecto y el código generado no arrastra dependencias de documentación.

### Negativas

El build incorpora un plugin con configuración propia y tiempo adicional de generación. El IDE debe reconocer `target/generated-sources` como fuente. `date-time` se genera como `OffsetDateTime`, lo que obliga a convertir en el mapeo. Los modelos generados importan clases sin usar (`URI`, `OffsetDateTime`), ruido inofensivo. `ProblemDetail` se genera como `record` en `infrastructure.web.model`, pero ninguna firma de `NegociosApi` lo usa. Qué hacer con él frente al de Spring se decide en S5. El generador emite dos avisos informativos, `generateJsonIncludeAnnotations` y `generateJsonSetterNullsAnnotations`, porque no están definidos. Su valor por defecto es `false` y se ha aceptado dejarlos sin silenciar.

### Obligaciones

Antes de aceptar este ADR se ejecutaron `mvn generate-sources` y `mvn clean compile` desde `catalog-service/` y comprobar que: la generación es reproducible (regenerar produce lo mismo), y un `grep` de los tipos generados en `domain` y `application` sale vacío. Evidencias verificadas: `mvn clean generate-sources` se ejecutó dos veces y terminó con `BUILD SUCCESS`; tras normalizar únicamente la fecha de `@Generated`, `diff -ru` no mostró diferencias. `mvn clean compile` terminó con `BUILD SUCCESS`. Se generaron 22 ficheros, incluida la interfaz `NegociosApi` con las tres operaciones y los modelos `Negocio`, `RegistrarNegocioRequest` y `ProblemDetail` como `record`. `fechaCreacion` se generó como `OffsetDateTime`, mientras que `ciudad` y `categoria` se generaron como `String` con `@Size`. La búsqueda de referencias a `infrastructure.web` en `domain` y `application` no produjo resultados. `target/` no aparece en `git status --short`.

S4 debe implementar las interfaces generadas en `infrastructure.web` y mapear entre los modelos HTTP, los comandos y `Negocio`. S5 debe resolver qué se hace con el `ProblemDetail` generado frente al de Spring. Los cambios del contrato obligan a regenerar y a ajustar los controladores. Al cerrar la subissue, el ADR se enlaza en el README y queda incorporado a las decisiones aceptadas.

