# ROADMAP — Nissi Cotiza

Método: **Scrum adaptado a una persona**, basado en el plan de BotiCompara (Tecsup, 2026). Sprints de 2 semanas, contrato antes del código, todo por PR, nada terminado sin evidencia.

---

## Roles

| Rol | Quién | Qué hace |
|---|---|---|
| Product Owner | Guillermo | Prioriza el backlog y acepta las historias en la revisión del sprint |
| Scrum Master | Guillermo, con ayuda del chat de planificación | Plan del sprint, avance diario, burndown, retrospectiva |
| Desarrollador | Guillermo | Dirige a Claude Code, revisa cada diff y debe poder explicar cada parte; escribe a mano el reto del sprint |
| Tech lead / revisor | Chat de planificación (Claude, en el Project) | Explica conceptos, redacta el prompt de Claude Code de cada hito, revisa la carpeta o el PR (diff y pruebas) antes del merge |
| Asistente en el repo | Claude Code | Escribe el código de cada hito según el prompt del chat, corre las pruebas y hace el commit en la rama de la historia |

GitHub no deja aprobar tu propio PR, así que `main` se protege exigiendo **CI en verde**, y la revisión del chat queda como comentario en el PR.

---

## Capacidad

| Fase | Fechas | Dedicación | Capacidad por sprint | Comprometer (85 %) |
|---|---|---|---|---|
| 1 · Vacaciones | 16-dic-2026 → 21-mar-2027 | 2 h/día × 6 días | 18–24 h (menos en semanas con feriados) | ~85 % de la capacidad |
| 2 · Con clases (V ciclo) | 22-mar → 27-jun-2027 | ~1 h/día × 6 días | ~12 h | ~10 h |

Si consigues prácticas, la capacidad se recalcula en el siguiente planning y se recorta alcance **por escrito** (qué sale y por qué).

---

## Fase 1 — Núcleo del sistema (v1.0)

| Sprint | Fechas | Objetivo del sprint (una frase) | Tecnologías nuevas | Qué aprendes para una entrevista |
|---|---|---|---|---|
| **0** | 16 – 27 dic | Tener el repo, el entorno y el esqueleto hexagonal listos para que cualquier historia se pueda empezar el día 1 del Sprint 1. | Docker y Compose, monorepo, protección de ramas, Spring Modulith, ADR | Git flow con PR, qué es una imagen y un contenedor, arquitectura hexagonal |
| **1** | 28 dic – 10 ene | Una empresa puede gestionar su catálogo por API, con contrato, migraciones y pruebas reales. | GitHub Actions, OpenAPI contract-first, Flyway, Testcontainers, JaCoCo, SonarCloud | Contrato primero, pirámide de pruebas, quality gate |
| **2** | 11 – 24 ene | Solo usuarios autenticados entran, y una empresa nunca ve los datos de otra. | Keycloak (OIDC), Spring Security Resource Server, ArchUnit, gitleaks, Trivy | OAuth2 vs JWT casero, multi-tenancy, seguridad en el pipeline |
| **3** | 25 ene – 7 feb | Un vendedor arma una cotización con stock, IGV y estados, y el catálogo responde rápido. | DDD táctico (agregados, eventos de dominio), transacciones, Redis | Agregados, consistencia, caché |
| **4** | 8 – 21 feb | El vendedor hace todo el flujo desde el navegador. | Angular, OIDC en el frontend, Playwright | SPA con login OIDC, pruebas e2e |
| **5** | 22 feb – 7 mar | Al emitir una cotización se genera su PDF de forma asíncrona y confiable. | Kafka, patrón Outbox, Resilience4j, FastAPI, MinIO, pytest | Arquitectura orientada a eventos, idempotencia, reintentos y DLQ |
| **6** | 8 – 21 mar | El sistema se observa de punta a punta y está listo para mostrarse como portafolio. | OpenTelemetry, Prometheus, Grafana, Loki, k6 | Métricas, trazas y logs; prueba de carga |

El V ciclo empieza a mediados de marzo: el Sprint 6 puede coincidir con la primera semana de clases. Si pasa, en su planning se compromete menos (k6 y Loki son los primeros en salir).

**Congelamiento de Fase 1:** 18-mar · **Release v1.0.0:** 21-mar · después: README de portafolio, video demo y post en LinkedIn.

## Fase 2 — Producción y nube (v2.0)

| Sprint | Fechas | Objetivo | Tecnologías nuevas |
|---|---|---|---|
| **7** | 22 mar – 4 abr | El sistema corre en Kubernetes local con un comando. | Kubernetes (k3d), Helm, probes, ConfigMaps/Secrets |
| **8** | 5 – 18 abr | Entrada única al sistema y notificaciones por correo desacopladas. | Spring Cloud Gateway, rate limiting, servicio de notificaciones (Java + Kafka), Mailpit |
| **9** | 19 abr – 2 may | La infraestructura de AWS se crea y destruye con código. | Terraform, AWS (ECR, RDS PostgreSQL, S3, Secrets Manager, IAM), AWS Budgets |
| **10** | 3 – 16 may | Cada merge a `main` llega a un entorno en la nube sin pasos manuales. | Entrega continua, entornos staging/prod, rollback, GitLab CI (espejo) |
| **11** | 17 – 30 may | El sistema aguanta carga y fallas sin caerse. | Optimización SQL (índices, N+1), caché avanzada, pruebas de caos (matar pods) |
| **12** | 31 may – 13 jun | Cierre: seguridad endurecida y v2.0 publicada. | Checklist OWASP ASVS nivel 1, documentación final |

Reserva: 14 – 27 jun para deuda técnica o atrasos.

**Después (opcional, según el mercado):** Azure (para conocer la otra nube grande de la banca), Azure DevOps Pipelines, programación reactiva (WebFlux), Quarkus, MongoDB.

---

## Ciclo de cada sprint (igual que BotiCompara)

1. **Día 1 · Plan del sprint** en `docs/sprints/sprint-NN/plan.md` (plantilla en `docs/plantillas/`): fechas, objetivo, historias con puntos y horas, deuda técnica, decisiones, orden de trabajo y lo que queda fuera.
2. **Día 1 · Cambios de BD** del sprint en sus migraciones Flyway, probadas en local primero.
3. **Contrato antes del código:** cada endpoint o evento nuevo se escribe en `contracts/` y entra por su propio PR.
4. **Desarrollo:** una rama y un PR por historia, abierto en cuanto termina.
5. **Avance diario:** al final de cada sesión, una sección "Avance al dd/mm" en el plan: hecho, decisiones, alertas, pendientes y burndown (horas restantes vs planeadas).
6. **Escaneo de seguridad** al cierre: gitleaks, Trivy, Dependabot e informe en `docs/seguridad/sprint-NN.md`.
7. **Revisión:** demo propia grabada (2-3 min) del incremento.
8. **Retrospectiva:** qué funcionó, qué cambiar, deuda para el siguiente sprint, y **cuestionario HTML** de repaso del sprint.

## Cómo trabajamos cada historia (Claude Code construye, tú diriges y revisas)

Decisión del 15-dic-2026: en la industria se valora saber qué pedir, juzgar lo que genera la IA y resolver problemas, no tipear. Por eso el código lo escribe Claude Code y el aprendizaje está en entender, dirigir y revisar.

1. El chat explica el concepto con una analogía y muestra dónde encaja en el diagrama.
2. Un hito a la vez: el chat redacta un prompt completo para Claude Code (qué hacer, qué no romper, cómo probar, mensaje exacto del commit y si se abre PR).
3. Claude Code escribe el código y corre las pruebas. Tú lees el diff y debes poder explicar cada parte; si no puedes, se explica antes de seguir.
4. El chat revisa tu carpeta o tu PR antes del merge.
5. **Un reto por sprint:** una pieza la escribes tú a mano, sin Claude Code, con apoyo del chat (pistas y revisión, no la solución). Es el entrenamiento para entrevistas con código en vivo.
6. Al cerrar la historia: 1-2 líneas de "qué aprender" y 2 preguntas tipo entrevista en `docs/aprendizaje/`.
