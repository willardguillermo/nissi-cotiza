# SPEC — Nissi Cotiza (v2)

> Plataforma SaaS de catálogo, cotizaciones e inventario para PYMEs peruanas, construida con el stack y las prácticas de empresas grandes.
> Proyecto de portafolio de Guillermo Willard (NissiDev).

Estado: **borrador para aprobación** · v2.1 · 15-dic-2026 (nube: AWS; panel: Angular) · reemplaza a la v1 (stack simple)

---

## 1. Objetivo

Construir, probar y desplegar un sistema donde **varias empresas** (tenants) gestionan su catálogo, emiten cotizaciones a sus clientes y controlan su stock.

El proyecto persigue dos cosas:

1. **Aprender el stack real de empresas grandes** (banca, consultoras, retail) para llegar a un trabajo y solo tener que adaptarme, no aprender desde cero.
2. **Demostrarlo** con un repo público que tenga lo que un líder técnico revisa: arquitectura documentada, contratos de API, pruebas, pipelines, seguridad, observabilidad y despliegue en la nube.

### Fuera de alcance
- Pagos reales y facturación electrónica SUNAT.
- Datos reales de clientes (Continental Hydraulic u otros).

---

## 2. De dónde sale el stack

Ver `docs/investigacion/demanda-stack-2026-12.md`. Resumen:

- **En todo el mercado** (70 ofertas de Computrabajo): APIs REST (54 %), SQL (47 %), Git (34 %) y CI/CD (24 %) son la base.
- **En banca y consultoras grandes**: Java 17/21 + Spring Boot, microservicios con **Kafka** y **Resilience4j**, **Docker + Kubernetes**, **Azure o AWS**, CI/CD (Jenkins, Azure DevOps, GitLab, GitHub Actions), OpenAPI y observabilidad.
- **Angular aparece tanto como React**. React ya está demostrado en Continental Hydraulic, así que aquí el panel va en Angular.

---

## 3. Arquitectura

Se empieza como **monolito modular con arquitectura hexagonal** y se extraen servicios cuando hay una razón. Es como lo hacen las empresas serias: los microservicios se ganan, no se empiezan (ver ADR-0001).

El diagrama muestra el **estado final (v2.0)**. Cada pieza llega en su sprint según `ROADMAP.md`: por ejemplo, el gateway y el servicio de notificaciones aparecen recién en el Sprint 8.

```
                         ┌──────────────────────┐
                         │  Panel web (Angular) │
                         └──────────┬───────────┘
                                    │ HTTPS + token OIDC
┌──────────────┐          ┌─────────▼──────────┐
│   Keycloak   │◀────────▶│ API Gateway (Spring│  rate limiting, CORS, ruteo
│ (identidad)  │          │   Cloud Gateway)   │
└──────────────┘          └─────────┬──────────┘
                                    │
                 ┌──────────────────▼──────────────────┐
                 │ core-api (Java 21 + Spring Boot)     │
                 │ monolito modular, hexagonal          │
                 │ empresa · catalogo · inventario ·    │
                 │ cotizacion · cliente                 │
                 └───┬──────────────┬──────────────┬────┘
                     │              │              │ outbox → evento
               ┌─────▼────┐   ┌─────▼────┐   ┌─────▼─────┐
               │PostgreSQL│   │  Redis   │   │   Kafka   │
               └──────────┘   └──────────┘   └──┬─────┬──┘
                                                │     │
                              ┌─────────────────▼┐   ┌▼──────────────────┐
                              │ reportes-service │   │ notificaciones-   │
                              │ (Python FastAPI) │   │ service (Java)    │
                              │ PDF / Excel →    │   │ correo al cliente │
                              │ MinIO (S3)       │   │                   │
                              └──────────────────┘   └───────────────────┘

   Transversal: OpenTelemetry → Prometheus + Grafana + Loki · SonarCloud · Trivy · gitleaks
```

### Módulos del core-api

Cada módulo tiene `domain/` (reglas puras, sin Spring), `application/` (casos de uso y puertos) e `infrastructure/` (adaptadores: REST, JPA, Kafka). Spring Modulith verifica que no haya dependencias prohibidas entre módulos.

| Módulo | Responsabilidad | Depende de |
|---|---|---|
| `empresa` | Tenants, plan, configuración | — |
| `catalogo` | Categorías, marcas, productos, precios | empresa |
| `inventario` | Stock y movimientos | catalogo |
| `cliente` | Clientes de cada empresa | empresa |
| `cotizacion` | Cotizaciones, ítems, estados, IGV 18 %, vencimiento | catalogo, inventario, cliente |

---

## 4. Stack

| Área | Tecnología | Por qué |
|---|---|---|
| Lenguaje y framework | Java 21, Spring Boot 3, Maven | Base de la banca y consultoras en Perú |
| Arquitectura | Hexagonal + Spring Modulith, DDD táctico | Lo piden en roles semi-senior; ordena el código |
| API | OpenAPI 3 **contract-first** (openapi-generator) | "Contrato antes del código", igual que en BotiCompara |
| Persistencia | PostgreSQL 16, Spring Data JPA, Flyway | Relacional estándar + migraciones versionadas |
| Caché | Redis | Catálogo y sesiones de consulta frecuente |
| Identidad | Keycloak (OAuth2 / OpenID Connect), Spring Security Resource Server | Estándar empresarial en vez de JWT casero |
| Mensajería | Apache Kafka (modo KRaft), patrón Outbox | Arquitectura orientada a eventos |
| Resiliencia | Resilience4j (retry, circuit breaker, rate limiter) | Aparece junto a Kafka en ofertas de banca |
| Gateway | Spring Cloud Gateway | Punto único de entrada |
| Servicio Python | FastAPI, aiokafka, ReportLab / openpyxl, pytest | Python intermedio en un caso real |
| Almacenamiento de archivos | MinIO en local (compatible con S3) → Amazon S3 en la nube | El mismo código sirve en los dos |
| Frontend | Angular (standalone components, signals), Angular Material | Igual de pedido que React en Perú |
| Calidad | JUnit 5, Mockito, Testcontainers, ArchUnit, JaCoCo, SonarCloud, Playwright, k6 | Pirámide de pruebas completa + carga |
| Seguridad del pipeline | gitleaks, Trivy, Dependabot | Escaneo en cada PR |
| Contenedores | Docker (multi-stage), Docker Compose | Entorno local idéntico para todos |
| Orquestación | Kubernetes local (k3d) + Helm | Lo que se usa en producción |
| Nube | AWS (ECR, ECS Fargate o EKS, RDS PostgreSQL, S3, Secrets Manager, CloudWatch) | En la muestra de Computrabajo aparece más que Azure (16 % vs 11 %); también común en banca y consultoras |
| Infraestructura como código | Terraform | Crear la nube con código, no con clics |
| CI/CD | GitHub Actions (principal) · GitLab CI (espejo) | Los dos más usados fuera de Azure DevOps |
| Observabilidad | Spring Actuator, OpenTelemetry, Prometheus, Grafana, Loki | Métricas, trazas y logs correlacionados |
| Gestión | Scrum (sprints de 2 semanas), GitHub Projects (tablero) | Igual al método de BotiCompara |

---

## 5. Comandos

```
docker compose up -d
cd core-api && ./mvnw spring-boot:run
cd core-api && ./mvnw verify
cd reportes-service && pytest
cd web && npm start
docker compose --profile full up -d
k3d cluster create nissi && helm install nissi ./infra/helm/nissi
```

## 6. Estructura del monorepo

```
nissi-cotiza/
├── contracts/            OpenAPI (*.yaml) y esquemas de eventos (AsyncAPI)
├── core-api/             Java 21, Spring Boot, monolito modular
├── gateway/              Spring Cloud Gateway (Sprint 8)
├── notificaciones-service/  Java (Sprint 8)
├── reportes-service/     Python FastAPI (Sprint 5)
├── web/                  Angular
├── infra/
│   ├── compose/          configuración de Keycloak, Grafana, etc.
│   ├── helm/             charts de Kubernetes
│   └── terraform/        AWS
├── docs/
│   ├── decisions/        ADRs
│   ├── sprints/          plan, avance diario y cierre de cada sprint
│   ├── pruebas/          evidencias por sprint
│   ├── seguridad/        informe de escaneo por sprint
│   ├── aprendizaje/      notas "qué aprendí" (van también a Obsidian)
│   └── investigacion/
├── .github/              workflows, plantilla de PR, CODEOWNERS
├── docker-compose.yml
├── SPEC.md · ROADMAP.md · BACKLOG.md · CONTEXTO.md
├── AGENTS.md · CLAUDE.md
└── README.md
```

## 7. Convenciones

- Código en inglés; documentación, commits y PR en español.
- Commits: `tipo(área): descripción (Hxx)` + segunda línea con el porqué. Tipos: feat, fix, refactor, test, docs, style, build, ci, perf. **Nunca `chore`. Sin marcas de IA.**
- Ramas: `feature/<area>-<tema>`, `fix/<tema>`, `docs/<tema>`, `build/<tema>`, `ci/<tema>`. Siempre desde `main` actualizado.
- Todo entra por PR con evidencia (salida de pruebas + qué se probó a mano). `main` protegida: no se fusiona con CI en rojo.
- El dominio nunca importa Spring ni JPA. Los controladores nunca devuelven entidades: siempre DTOs generados desde el contrato.
- Errores con `ProblemDetail` (RFC 7807) y códigos de error propios del negocio.
- Toda consulta filtra por tenant. Un test de aislamiento por módulo.

## 8. Calidad: definición de terminado

Una historia está terminada cuando:

- [ ] Cumple sus criterios de aceptación.
- [ ] Tiene pruebas automáticas de lo nuevo y toda la suite pasa.
- [ ] Quality gate de SonarCloud en verde (cobertura de código nuevo ≥ 80 %, sin bugs ni vulnerabilidades nuevas).
- [ ] Build, lint y escaneos (gitleaks, Trivy) sin errores.
- [ ] PR revisado (ver roles en ROADMAP.md) con la salida de pruebas como comentario.
- [ ] Evidencia de prueba manual en `docs/pruebas/sprintNN/`.
- [ ] Fusionada en `main` y el contrato OpenAPI actualizado si cambió la API.

## 9. Límites

| Siempre | Preguntar antes | Nunca |
|---|---|---|
| Contrato OpenAPI antes del código | Cambiar una tecnología de la tabla 4 | Subir secretos (`.env`, claves, tokens) |
| Cambios de BD en una migración Flyway nueva | Crear recursos en AWS (cuestan crédito o dinero) | Editar una migración ya aplicada |
| Una rama y un PR por historia | Agregar una dependencia | `chore` o marcas de IA en commits |
| Escaneo de seguridad al cierre de cada sprint | Borrar datos o recursos | Fusionar con CI en rojo |
| Filtrar por tenant | Saltarse una historia del plan del sprint | Copiar código que no sé explicar |

## 10. Criterios de éxito

**Fase 1 (mediados de marzo de 2027)**
- [ ] `docker compose --profile full up` levanta todo el sistema en menos de 5 minutos en una máquina limpia.
- [ ] Flujo completo: login con Keycloak → catálogo → cotización → evento en Kafka → PDF generado por el servicio Python.
- [ ] Quality gate verde en SonarCloud y cobertura total ≥ 75 % en core-api.
- [ ] Test automático que demuestra que una empresa no puede ver datos de otra.
- [ ] Dashboard de Grafana con latencia, errores y trazas de una cotización de punta a punta.
- [ ] Release `v1.0.0` con README de portafolio, diagrama C4 y video demo.

**Fase 2 (junio de 2027)**
- [ ] El sistema corre en Kubernetes con Helm en local, y en AWS con la opción que se decida en el Sprint 9 (EKS o ECS Fargate, según costo).
- [ ] Infraestructura de AWS creada con Terraform y destruible con un comando, con alerta de presupuesto (AWS Budgets).
- [ ] Pipeline de entrega continua: PR → pruebas → escaneo → imagen → despliegue.
- [ ] Prueba de carga con k6 documentada (antes y después de optimizar).
- [ ] Release `v2.0.0`.

**Personal**
- [ ] Puedo explicar sin mirar cada caja del diagrama y por qué está ahí.

## 11. Preguntas abiertas

1. ~~Nombre~~ → **decidido: Nissi Cotiza** (15-dic-2026).
2. ~~Angular vs Next.js~~ → **decidido: Angular** (15-dic-2026).
3. ~~Azure for Students~~ → **decidido: AWS** (15-dic-2026). Azure for Students no reconoció a Tecsup como universidad. Pendiente para el planning del Sprint 9: confirmar qué tipo de cuenta AWS hay (cuenta propia con Free Tier o AWS Academy de Tecsup) y sus límites de crédito y servicios.

## 12. Supuestos

1. Repo **público** en GitHub (`willardguillermo/nissi-cotiza`), sin datos personales ni de clientes.
2. La Mac tiene RAM suficiente para Kafka + Keycloak + Postgres en Docker (se verifica en Sprint 0; si no alcanza, se usan perfiles de Compose para levantar solo lo necesario).
3. Si consigues prácticas, el plan baja de ritmo y se recorta alcance de forma explícita, como en BotiCompara.
