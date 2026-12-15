# Nissi Cotiza

SaaS multi-empresa de catálogo, cotizaciones e inventario para PYMEs peruanas, construido con el stack y las prácticas de empresas grandes.

> Proyecto de portafolio de Guillermo Willard (NissiDev). En construcción: **Sprint 0**.

## Qué resuelve
Muchas PYMEs que venden repuestos, insumos o equipos cotizan por WhatsApp y Excel: pierden cotizaciones, no saben su stock al cotizar y cada vendedor calcula precios a su manera. Nissi Cotiza les da un catálogo, un cotizador con IGV y stock en línea, y un PDF profesional para el cliente.

## Stack
Java 21 · Spring Boot · arquitectura hexagonal + Spring Modulith · PostgreSQL + Flyway · Redis · Keycloak (OIDC) · Kafka · Python FastAPI · Angular · Docker · Kubernetes · Terraform (AWS) · GitHub Actions

## Documentación
| Documento | Contenido |
|---|---|
| [SPEC.md](SPEC.md) | Qué se construye, arquitectura y stack |
| [ROADMAP.md](ROADMAP.md) | Fases, sprints y forma de trabajo |
| [BACKLOG.md](BACKLOG.md) | Épicas e historias con criterios de aceptación |
| [CONTEXTO.md](CONTEXTO.md) | Estado actual del proyecto |
| [docs/decisions/](docs/decisions/) | Decisiones de arquitectura (ADR) |

## Cómo levantarlo
Se completa en la H3 (Docker Compose) y la H4 (core-api).

## Forma de trabajo
Scrum con sprints de 2 semanas. Cada historia entra por un PR con evidencia de pruebas. Commits con el formato `tipo(área): descripción (Hxx)`.
