# CONTEXTO — Nissi Cotiza

> Documento para retomar el trabajo después de una pausa o para darle contexto a un chat nuevo. Se actualiza al cierre de cada sprint (y cuando cambie algo importante).

**Última actualización:** 15-dic-2026 · **Sprint actual:** 0 (en curso) · **Versión:** —

## Qué es
SaaS multi-empresa de catálogo, cotizaciones e inventario para PYMEs peruanas. Proyecto de portafolio para dominar el stack de empresas grandes. Detalle en `SPEC.md`.

## Quién hace qué
| Rol | Quién |
|---|---|
| Product Owner, Scrum Master, desarrollador | Guillermo Willard |
| Tech lead y revisor | Chat de planificación (Claude, en el Project "Nissi Cotiza") |
| Asistente en el repo | Claude Code (escribe el código de cada hito con el prompt del chat) |

## Dónde está todo
| Cosa | Ubicación |
|---|---|
| Repo | `github.com/willardguillermo/nissi-cotiza` (por crear en H2) |
| Carpeta local | `~/Proyectos Personales/nissi-cotiza` |
| Tablero | GitHub Projects del repo (por crear en H2) |
| Espejo GitLab | por crear en Sprint 10 |
| Notas de estudio | `docs/aprendizaje/` + vault de Obsidian |

## Estado por sprint
| Sprint | Objetivo | Estado | Puntos hechos / comprometidos |
|---|---|---|---|
| 0 | Repo, entorno y esqueleto hexagonal | En curso (H1 hecha) | 3 / 17 |

## Entorno
| Herramienta | Versión | Nota |
|---|---|---|
| Mac | MacBook Pro, Apple M5 (arm64), 24 GB RAM | macOS 27.0.1 · 735 GB libres |
| JDK | Temurin 21.0.12.1 LTS | `/Library/Java/JavaVirtualMachines/temurin-21.jdk` |
| Maven | wrapper del proyecto | no se instala aparte |
| Docker Desktop | 29.9.3 · Compose v5.7.1 | 8 GB de memoria (7,75 GiB útiles), 10 CPUs |
| Node | 26.15.0 LTS · npm 11.21.3 | Homebrew (`brew upgrade node`); compatible con Angular 22 |
| Python | 3.14.11 | Homebrew, se usa como `python3.14`; cada servicio con su venv. El `python3` de macOS (3.9.6) no se usa ni se toca |
| Git | 2.54.0 (Apple Git-157) | |
| GitHub CLI | 2.103.0 | |
| Homebrew | 7.0.18 | |
| IDE | IntelliJ IDEA (licencia de estudiante), VS Code | |

### Puertos locales (se completan según se agregan servicios)
| Servicio | Puerto |
|---|---|
| core-api | 8080 |
| PostgreSQL | 5432 |

## Decisiones tomadas
| # | Decisión | Dónde |
|---|---|---|
| 1 | Monolito modular hexagonal primero; se extraen servicios con razón | ADR-0001 |
| 2 | Contrato OpenAPI antes del código | SPEC §4 |
| 3 | Stack elegido por demanda real del mercado peruano | `docs/investigacion/demanda-stack-2026-12.md` |
| 4 | Panel web en Angular (React ya está demostrado en Continental Hydraulic) | SPEC §11 |
| 5 | Nube: AWS. Azure for Students no reconoció a Tecsup (15-dic-2026) | SPEC §11 |
| 6 | Nombre del proyecto: Nissi Cotiza (15-dic-2026) | SPEC §11 |
| 7 | Python 3.14 y no 3.15 (recién salida; las librerías tardan en soportarla). Se usa `python3.14` + venv por servicio | H1 |
| 8 | Claude Code escribe el código con prompts del chat; Guillermo dirige, revisa y explica cada diff; el reto del sprint se hace a mano (15-dic-2026) | ROADMAP |

## Pendientes y alertas
- **H4:** la SPEC dice Spring Boot 3, pero la 3.5 no recibe parches gratuitos desde el 30-jun-2026. Decidir la versión con su costo antes de crear el core-api.
- **Sprint 5:** Docker tiene 8 GB. Si Kafka + Keycloak + Postgres no alcanzan, subir a 10 GB (la Mac tiene 24 GB).
- **Sprint 9:** confirmar el tipo de cuenta AWS (propia o AWS Academy) y sus límites.
- Homebrew tiene 53 fórmulas desactualizadas: no hacer `brew upgrade` general sin revisar qué cambia.

## Datos de prueba
Se definen en Sprint 1 (`core-api/src/main/resources/db/seed/`). Nunca datos reales de clientes.
