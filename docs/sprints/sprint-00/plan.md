# Sprint 0 — Plan

**Fechas:** 16 – 27 dic 2026 · **Capacidad:** 18 h (2 h × 9 días: sin domingos ni el 25-dic) · **Compromiso:** 16 h (89 %; el primer sprint va liviano en historias, pero el margen es corto por las fiestas)

## Objetivo
Tener el repo, el entorno y el esqueleto hexagonal listos para que cualquier historia se pueda empezar el día 1 del Sprint 1.

## Historias
| ID | Historia | Pts | Horas | Estado |
|---|---|---|---|---|
| H1 | Entorno de desarrollo | 3 | 3 | Hecha |
| H2 | Repositorio con reglas | 3 | 3 | Por hacer |
| H3 | Infraestructura local con Docker Compose | 5 | 4 | Por hacer |
| H4 | Esqueleto hexagonal del core-api | 5 | 5 | Por hacer |
| H5 | ADR de arquitectura | 1 | 1 | Por hacer |
| | **Total** | **17** | **16** | |

Criterios de aceptación en `BACKLOG.md`. La protección de `main` de H2 se completa con el check obligatorio cuando exista el CI (H6, Sprint 1).

## Orden de trabajo
H1 → H2 → H3 → H4 → H5.

## Decisiones técnicas del sprint
- Maven (no Gradle): es lo más común en las ofertas de banca y ya lo usaste en Tecsup.
- Spring Boot 3 en su última versión estable al crear el proyecto (se verifica en start.spring.io, no se copia una versión a ciegas).

## Fuera del sprint
CI (H6), contrato OpenAPI, base de datos del catálogo y SonarCloud → Sprint 1.

## Riesgos
- Navidad: si se pierde un día más, H5 pasa al Sprint 1 (es la más chica).
- RAM de la Mac para todos los contenedores: se mide en H1.

---

## Avance diario
(Al final de cada sesión, agrega una sección así.)

### Avance al dd/mm
- **Hecho:**
- **Decisiones:**
- **Alertas:**
- **Pendiente:**
- **Burndown:** horas restantes X / planeado Y

---

## Cierre (al terminar el sprint)
- Historias terminadas / pendientes:
- Burndown final:
- Escaneo de seguridad: `docs/seguridad/sprint-00.md`
- Retrospectiva — qué funcionó / qué cambiar / para el siguiente sprint:
