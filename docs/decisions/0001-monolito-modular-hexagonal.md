# ADR-0001 · Monolito modular con arquitectura hexagonal

**Estado:** propuesto · **Fecha:** 15-dic-2026 · **Historia:** H5

## Contexto
Nissi Cotiza tiene que enseñar el stack de empresas grandes, donde se habla de microservicios. Pero el equipo es una persona con 2 h al día, el dominio todavía no está maduro y repartir el sistema en muchos servicios desde el día 1 multiplica el trabajo de infraestructura (despliegues, redes, datos distribuidos) antes de tener una sola funcionalidad.

## Decisión
1. El núcleo (`core-api`) es **un monolito modular**: un solo despliegue, dividido en módulos de negocio (`empresa`, `catalogo`, `inventario`, `cliente`, `cotizacion`) con límites verificados por Spring Modulith y ArchUnit.
2. Cada módulo sigue **arquitectura hexagonal**: `domain/` sin dependencias de frameworks, `application/` con casos de uso y puertos, `infrastructure/` con adaptadores (REST, JPA, Kafka).
3. Se extraen servicios separados **solo cuando hay una razón concreta**: otro lenguaje (reportes en Python, Sprint 5), otro ritmo de despliegue o escalado (notificaciones, Sprint 8).

## Alternativas consideradas
| Alternativa | Por qué no |
|---|---|
| Microservicios desde el inicio | Mucho costo de infraestructura antes de tener valor; los límites entre servicios se adivinarían mal |
| Monolito en capas clásico (controller/service/repository) | Funciona, pero los módulos se acoplan y no enseña a separar dominio de infraestructura |

## Consecuencias
- **A favor:** se avanza rápido en funcionalidad; los módulos ya tienen fronteras claras para extraerlos después; el dominio se prueba sin Spring (tests rápidos).
- **En contra:** más carpetas y mapeos (entidad de dominio ↔ entidad JPA ↔ DTO) que en un CRUD simple.
- **Para la entrevista:** "Empecé con un monolito modular porque los microservicios se justifican, no se asumen; cuando un módulo necesitó otro lenguaje o escalar distinto, lo extraje y lo comuniqué por eventos con Kafka."
