# ADR-002: Estrategia Multi-Repo

**Estado:** Aceptado
**Fecha:** 2026-02-01
**Autores:** Equipo Tavuel

## Contexto

El proyecto Tavuel tiene tres componentes independientes: app móvil (Flutter), backend API (NestJS) y panel administrativo (Next.js). Se necesita definir si se usa un monorepo o repos separados.

## Decisión

Usar **multi-repo** con repos separados por proyecto:

- `Tavuel-App` — Flutter
- `Tavuel-Back` — NestJS
- `Tavuel-Front` — Next.js
- `Tavuel-Architecture` — Documentación

## Opciones consideradas

### Multi-repo (elegido)
- **Pros:**
  - CI/CD independiente por proyecto (deploy del backend no dispara build de la app)
  - Cada repo tiene su propio `package.json` / `pubspec.yaml` sin conflictos
  - Permisos granulares si se suman colaboradores
  - Issues y PRs organizados por componente
  - No requiere herramientas extra (Turborepo, Nx, Lerna)
  - Clone más rápido — solo descargas lo que necesitas
- **Contras:**
  - No hay garantía de compatibilidad entre versiones
  - Cambios cross-repo requieren PRs separados
  - No se comparten tipos automáticamente

### Monorepo (descartado)
- **Pros:**
  - Un solo `git clone`, cambios atómicos cross-proyecto
  - Herramientas como Turborepo optimizan builds
- **Contras:**
  - Flutter y Node.js en un mismo repo es inusual y complica el tooling
  - CI/CD más complejo (hay que detectar qué cambió)
  - Con equipo de 2 personas, la complejidad del monorepo no se justifica
  - Build times más largos

## Consecuencias

### Positivas
- Cada proyecto es autocontenido y fácil de entender
- CI/CD simple (GitHub Actions por repo)
- Onboarding rápido — un nuevo dev solo clona el repo que necesita

### Negativas
- Los contratos de API se documentan manualmente (mitigado con OpenAPI/Swagger generado por NestJS)
- Hay que coordinar releases manualmente cuando hay breaking changes en la API
- No se comparten tipos TypeScript entre back y front (mitigado con generación de tipos desde OpenAPI)

## Mitigación

1. **Contratos de API:** NestJS genera OpenAPI spec automáticamente con `@nestjs/swagger`. El frontend admin puede generar tipos con `openapi-typescript`.
2. **Versionado:** Semantic versioning en la API. Breaking changes requieren bump de versión major.
3. **Documentación centralizada:** `Tavuel-Architecture` es la fuente de verdad para decisiones cross-proyecto.
