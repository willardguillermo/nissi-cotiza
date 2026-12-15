# Demanda de tecnologías en ofertas de desarrollo — Perú, diciembre 2026

Investigación hecha el 15-dic-2026 para decidir el stack de Nissi Cotiza.

## Muestra 1 — Computrabajo (70 ofertas, Lima)

Búsquedas: desarrollador java, desarrollador backend, desarrollador full stack, analista programador java, desarrollador spring boot (2 páginas cada una). Se contó en cuántas ofertas aparece cada término.

| Tecnología | Ofertas | % |
|---|---|---|
| REST / APIs | 38 | 54 % |
| SQL | 33 | 47 % |
| Git (GitHub/GitLab/Bitbucket) | 24 | 34 % |
| CI/CD | 17 | 24 % |
| Python | 16 | 23 % |
| Docker | 14 | 20 % |
| React | 14 | 20 % |
| Angular | 14 | 20 % |
| Java | 13 | 19 % |
| Microservicios | 12 | 17 % |
| PostgreSQL | 12 | 17 % |
| Scrum / ágil | 12 | 17 % |
| .NET / C# | 12 | 17 % |
| AWS | 11 | 16 % |
| TypeScript | 11 | 16 % |
| Linux | 9 | 13 % |
| Azure | 8 | 11 % |
| Oracle | 8 | 11 % |
| SQL Server | 8 | 11 % |
| Kubernetes / OpenShift | 5 | 7 % |
| Azure DevOps | 5 | 7 % |

Computrabajo refleja sobre todo empresas medianas: piden fundamentos (APIs, SQL, Git) y mezclan stacks.

## Muestra 2 — Banca y consultoras grandes (búsqueda web)

Ofertas de Indra, NTT, Neoris, Stefanini, Inetum, TCS y similares para banca en Lima. Patrón que se repite:

- Java 17/21 + Spring Boot con **microservicios**.
- **Arquitectura orientada a eventos con Kafka** y **Circuit Breaker (Resilience4j)**.
- **Docker + Kubernetes** (en banca suele ser Azure Kubernetes Service u OpenShift).
- Nube **Azure** (API Management, Key Vault) o **AWS**.
- CI/CD con **Jenkins, Azure DevOps, GitLab CI o GitHub Actions**.
- APIs documentadas con **OpenAPI / Swagger**.
- Bases relacionales y NoSQL (PostgreSQL, SQL Server, Oracle, MongoDB).
- **Observabilidad** y **Scrum**.
- Deseable: WebFlux (reactivo), Quarkus.

LinkedIn limitó las consultas automáticas (error 429) y no se usó en esta muestra.

## Conclusión para el proyecto

1. Los fundamentos (APIs REST, SQL, Git, tests) son lo más pedido en todo el mercado: el proyecto los trabaja en cada sprint.
2. Lo que separa a un candidato para empresas grandes: microservicios con eventos (Kafka), contenedores y Kubernetes, CI/CD, nube (Azure o AWS), seguridad con OAuth2 y observabilidad.
3. Angular aparece tanto como React. Guillermo ya demuestra React/Next.js con Continental Hydraulic, así que Angular en este proyecto amplía su perfil.
