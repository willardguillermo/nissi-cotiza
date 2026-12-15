# Product Backlog — Nissi Cotiza

Formato de BotiCompara: épicas con prioridad, historias con ID correlativo (`H1`, `H2`…) que se mantiene en ramas, commits y PR, criterios de aceptación verificables y puntos con Planning Poker (1, 2, 3, 5, 8, 13).

Las historias de Sprint 0 y 1 están detalladas. Las demás se refinan en el planning de su sprint (se agregan criterios y tareas por capa).

---

## Problema

Las PYMEs peruanas que venden repuestos, insumos o equipos cotizan por WhatsApp y Excel: pierden cotizaciones, no saben qué stock tienen al cotizar y cada vendedor arma el precio a su manera. Nissi Cotiza les da un catálogo, un cotizador con IGV y stock en línea, y un PDF profesional para enviar al cliente.

## Actores

| Actor | Qué hace | Aplicación |
|---|---|---|
| Administrador de la empresa | Configura la empresa, usuarios y catálogo | Panel web |
| Vendedor | Arma y envía cotizaciones | Panel web |
| Cliente final | Recibe la cotización (PDF / correo) | Correo |
| Operador de la plataforma (tú) | Da de alta empresas, observa el sistema | Keycloak + Grafana |

## Épicas

| ID | Épica | Prioridad | Sprint |
|---|---|---|---|
| E0 | Fundaciones del proyecto | Alta | 0 |
| E1 | Catálogo | Alta | 1 |
| E2 | Identidad y multi-empresa | Alta | 2 |
| E3 | Clientes y cotizaciones | Alta | 3 |
| E4 | Inventario | Media | 3 |
| E5 | Panel web | Alta | 4 |
| E6 | Documentos asíncronos (PDF / Excel) | Media | 5 |
| E7 | Observabilidad | Media | 6 |
| E8 | Plataforma (Kubernetes, gateway, nube, CD) | Media | 7–10 |
| E9 | Notificaciones | Baja | 8 |
| E10 | Rendimiento, resiliencia y endurecimiento | Baja | 11–12 |

---

## Sprint 0 — E0 Fundaciones

**H1 · Entorno de desarrollo** · 3 pts · 3 h
*Como desarrollador, quiero tener instaladas y verificadas las herramientas del proyecto, para empezar cualquier historia sin bloqueos.*
- Dado una terminal, `java -version` muestra 21, `docker compose version` responde, `node -v` muestra una LTS y `python3.14 --version` responde (Python de Homebrew; el `python3` de macOS no se usa).
- Docker Desktop tiene asignada memoria suficiente y `docker run hello-world` funciona.
- Queda anotado en `CONTEXTO.md` qué versión exacta de cada herramienta se usa.

**H2 · Repositorio con reglas** · 3 pts · 3 h
*Como desarrollador, quiero un repositorio público con reglas de trabajo, para que todo cambio entre ordenado y revisado.*
- Repo `nissi-cotiza` en GitHub con la estructura de carpetas de la SPEC, `.gitignore` (Java, Node, Python, `.env`) y README inicial.
- `main` protegida: no acepta push directo y exige el check de CI en verde.
- Plantilla de PR en `.github/pull_request_template.md` con secciones Historia, Qué cambia, Evidencia, Qué aprendí.
- Tablero en GitHub Projects con columnas Backlog, Sprint, En curso, En revisión, Hecho.

**H3 · Infraestructura local con Docker Compose** · 5 pts · 4 h
*Como desarrollador, quiero levantar PostgreSQL y las herramientas base con un comando, para no instalar nada a mano.*
- `docker compose up -d` levanta PostgreSQL 16 con volumen persistente y healthcheck.
- Las credenciales vienen de `.env` (no versionado) y hay un `.env.example` versionado.
- `docker compose down` y otra vez `up` conserva los datos.

**H4 · Esqueleto hexagonal del core-api** · 5 pts · 5 h
*Como desarrollador, quiero el core-api creado con la estructura modular hexagonal, para que cada módulo nuevo siga el mismo molde.*
- Proyecto Spring Boot 3 + Java 21 + Maven en `core-api/` que arranca y responde `GET /actuator/health` → `UP`.
- Paquete `catalogo` con `domain/`, `application/`, `infrastructure/` vacíos y un test de Spring Modulith que verifica la estructura.
- `./mvnw verify` pasa.

**H5 · ADR de arquitectura** · 1 pt · 1 h
*Como tech lead, quiero registrar por qué elegimos monolito modular hexagonal, para poder defender la decisión.*
- `docs/decisions/0001-monolito-modular-hexagonal.md` con contexto, decisión, alternativas y consecuencias.

**Total Sprint 0:** 17 pts · 16 h (capacidad 18 h)

---

## Sprint 1 — E1 Catálogo

**H6 · CI inicial** · 3 pts · 3 h
*Como desarrollador, quiero que cada PR compile y pruebe automáticamente, para no romper `main`.*
- Workflow `.github/workflows/core-api.yml` que corre `./mvnw verify` en cada PR que toque `core-api/`.
- El check aparece como obligatorio en la protección de `main`.
- Badge del workflow en el README.

**H7 · Contrato OpenAPI del catálogo** · 3 pts · 3 h
*Como integrador, quiero el contrato del catálogo publicado antes del código, para que el frontend pueda avanzar en paralelo.*
- `contracts/catalogo.yaml` con CRUD de categorías y productos (listar paginado, obtener, crear, actualizar, desactivar), esquemas, ejemplos y errores 400/404/409 con `ProblemDetail`.
- El contrato pasa un linter (Spectral o Redocly) en CI.
- Las interfaces Java se generan con openapi-generator en el build.

**H8 · Migraciones del catálogo** · 2 pts · 2 h
*Como desarrollador, quiero el esquema del catálogo versionado, para reproducir la BD en cualquier entorno.*
- `V1__catalogo.sql` crea `categoria` y `producto` con `empresa_id`, claves, índices y restricciones.
- La app aplica la migración al arrancar sobre la BD de Compose.

**H9 · Gestionar categorías** · 3 pts · 3 h
*Como administrador, quiero crear y listar categorías, para organizar mi catálogo.*
- `POST /categorias` crea y devuelve 201 con `Location`; nombre duplicado en la misma empresa devuelve 409.
- `GET /categorias` lista paginado y ordenado por nombre.
- El dominio valida que el nombre no esté vacío ni pase de 80 caracteres.

**H10 · Gestionar productos** · 5 pts · 6 h
*Como administrador, quiero registrar productos con código, precio y categoría, para cotizarlos después.*
- Crear, obtener, actualizar y desactivar producto; precio en soles con 2 decimales y mayor que 0.
- Código (SKU) único por empresa → 409 si se repite.
- Producto desactivado no aparece en el listado por defecto.

**H12 · Pruebas y quality gate** · 3 pts · 3 h
*Como tech lead, quiero medir la calidad en cada PR, para que la deuda no crezca en silencio.*
- Tests unitarios del dominio y de los casos de uso; tests de integración con Testcontainers para repositorio y controladores.
- JaCoCo + SonarCloud en CI; el PR falla si el quality gate falla.

**Total Sprint 1:** 19 pts · 20 h (capacidad 22 h: 11 días sin domingos ni el 1-ene)

---

## Historias candidatas (se refinan en su planning)

**E1 · Catálogo (pasa al Sprint 2)**
- H11 Búsqueda del catálogo por texto, categoría y rango de precio, paginada e insensible a mayúsculas y tildes.

**E2 · Identidad y multi-empresa (Sprint 2)**
- H13 Levantar Keycloak en Compose con realm, clientes y roles `ADMIN` y `VENDEDOR` exportados como código.
- H14 Proteger el core-api como Resource Server (token obligatorio, permisos por rol).
- H15 Resolver el tenant desde el token y filtrar toda consulta por `empresa_id`.
- H16 Test de aislamiento: un usuario de la empresa A recibe 404 al pedir un producto de la empresa B.
- H17 Reglas ArchUnit: el dominio no importa Spring; los módulos no se saltan sus puertos.
- H18 gitleaks y Trivy en CI + primer informe de seguridad.

**E3 · Clientes y cotizaciones (Sprint 3)**
- H19 Gestionar clientes (RUC/DNI validados).
- H20 Crear cotización con ítems; subtotal, IGV 18 % y total calculados en el dominio.
- H21 Estados de la cotización (BORRADOR → EMITIDA → ACEPTADA / RECHAZADA / VENCIDA) con transiciones válidas.
- H22 Numeración correlativa por empresa (COT-2027-0001) sin duplicados bajo concurrencia.

**E4 · Inventario (Sprint 3)**
- H23 Registrar entradas y salidas de stock con historial.
- H24 Al aceptar una cotización se reserva stock; si no alcanza, error de negocio claro.
- H25 Caché del catálogo en Redis con invalidación al editar.

**E5 · Panel web (Sprint 4)**
- H26 Proyecto Angular con login OIDC contra Keycloak.
- H27 Pantallas de catálogo (listar, buscar, crear, editar).
- H28 Cotizador: elegir cliente, agregar productos, ver totales, emitir.
- H29 Prueba e2e con Playwright del flujo completo.

**E6 · Documentos asíncronos (Sprint 5)**
- H30 Contrato del evento `CotizacionEmitida` en AsyncAPI.
- H31 Kafka en Compose + publicación con patrón Outbox desde el core-api.
- H32 reportes-service (FastAPI) consume el evento y genera el PDF en MinIO, con pytest.
- H33 Idempotencia, reintentos con backoff y cola de errores (DLQ).
- H34 Endpoint para descargar el PDF de una cotización.

**E7 · Observabilidad (Sprint 6)**
- H35 Trazas con OpenTelemetry desde el gateway/API hasta el servicio Python.
- H36 Métricas en Prometheus y dashboard en Grafana (latencia, errores, cotizaciones por hora).
- H37 Logs JSON con id de correlación en Loki.
- H38 Prueba de carga con k6 y su informe.
- H39 README de portafolio, diagrama C4 y release v1.0.0.

**E8–E10 (Fase 2)** se escriben en el planning del Sprint 7 a partir del ROADMAP.
