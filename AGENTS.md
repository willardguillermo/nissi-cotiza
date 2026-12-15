# AGENTS.md — Nissi Cotiza

Instrucciones para cualquier asistente de IA (Claude Code u otro) que trabaje en este repositorio. Léelas en cada sesión.

## Proyecto
SaaS multi-empresa de catálogo, cotizaciones e inventario para PYMEs peruanas. Proyecto de **aprendizaje y portafolio** de Guillermo Willard: él debe entender y poder explicar cada línea. Detalle en `SPEC.md`; plan en `ROADMAP.md`; historias en `BACKLOG.md`; estado actual en `CONTEXTO.md`.

## Stack
Java 21 + Spring Boot 3 (Maven) · arquitectura hexagonal + Spring Modulith · PostgreSQL + Flyway · Redis · Keycloak (OIDC) · Kafka · Python FastAPI · Angular · Docker Compose · Kubernetes (k3d + Helm) · Terraform (AWS) · GitHub Actions.

## Comandos
```
docker compose up -d
cd core-api && ./mvnw verify
cd core-api && ./mvnw spring-boot:run
cd reportes-service && pytest
cd web && npm test
```

## Estructura
- `contracts/` contratos OpenAPI y AsyncAPI (fuente de verdad de la API).
- `core-api/src/main/java/.../<modulo>/{domain,application,infrastructure}`.
- `docs/` decisiones (ADR), sprints, pruebas, seguridad, aprendizaje.

## Reglas
1. **Contrato antes del código.** Si cambia un endpoint o evento, primero `contracts/`.
2. **El dominio no importa Spring, JPA ni nada de infraestructura.**
3. Los controladores devuelven DTOs generados desde el contrato, nunca entidades.
4. Toda consulta filtra por tenant (`empresa_id`).
5. Cambios de BD solo con una migración Flyway **nueva**; nunca editar una ya aplicada.
6. Toca solo lo que pide la historia. Lo demás va en "VI PERO NO TOQUÉ" al final.
7. Verifica con evidencia: corre `./mvnw verify` (o el comando de su parte) y muestra el resultado.
8. Supuestos explícitos antes de algo no trivial: `SUPUESTOS: … → corrígeme o sigo`.

## Git
- Ramas: `feature/<area>-<tema>`, `fix/…`, `docs/…`, `build/…`, `ci/…`.
- Commits: `tipo(área): descripción (Hxx)` + segunda línea con el porqué, usando `git commit -m "…" -m "…"`.
- Tipos permitidos: feat, fix, refactor, test, docs, style, build, ci, perf. **Nunca `chore`.**
- **Nunca** agregar `Co-Authored-By` de IA ni "Generated with…" en commits ni PR.
- Nunca push directo a `main`; todo por PR con la plantilla.

## Límites
- **No hagas:** subir secretos, editar migraciones aplicadas, fusionar PR, crear recursos en AWS, borrar datos, saltarte pruebas.
- **Pregunta antes de:** agregar dependencias, cambiar tecnologías de la SPEC, tocar archivos fuera de la historia.
- **Modo de trabajo:** escribe solo el hito que pide el prompt, sin adelantar hitos. Al terminar, explica en el reporte lo necesario para que Guillermo pueda explicar cada parte. Si el prompt dice que es el **reto del sprint**, no escribas código: solo revisa y da pistas.

## Comandos de terminal para Guillermo
Su terminal es zsh en macOS: los comandos que le des van **sin comentarios `#`** y separados en bloques.

## Al terminar una tarea
```
CAMBIOS:
NO TOQUÉ (a propósito):
VERIFICACIÓN: <comando> → <resultado>
QUÉ APRENDER: 1-2 líneas
```
