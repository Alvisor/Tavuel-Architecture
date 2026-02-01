# Tavuel — Arquitectura y Documentación

Tavuel es una plataforma que conecta clientes con proveedores de servicios del hogar (toderos, electricistas, plomeros, pintores, personal de aseo) en Colombia. MVP enfocado en Bogotá.

## Repos del proyecto

| Repo | Descripción | Tecnología |
|------|-------------|------------|
| [Tavuel-App](https://github.com/Alvisor/Tavuel-App) | App móvil (cliente + proveedor) | Flutter / Dart |
| [Tavuel-Back](https://github.com/Alvisor/Tavuel-Back) | API backend | NestJS + Fastify / TypeScript |
| [Tavuel-Front](https://github.com/Alvisor/Tavuel-Front) | Panel administrativo | Next.js 15 + shadcn/ui |
| **Tavuel-Architecture** | Este repo — documentación | Markdown + Mermaid |

## Stack tecnológico

- **App móvil:** Flutter (Dart) con Riverpod
- **Backend:** NestJS + Fastify, PostgreSQL, Redis, Prisma ORM
- **Admin:** Next.js 15, shadcn/ui, Tailwind CSS
- **Pagos:** MercadoPago (tarjeta, PSE, Nequi futuro)
- **Storage:** AWS S3 (MinIO en desarrollo local)
- **Auth:** JWT + Passport (access/refresh tokens)
- **Real-time:** Socket.io vía NestJS
- **Push:** Firebase Cloud Messaging

## Estructura de documentación

```
├── adr/                    → Architecture Decision Records
├── diagrams/source/        → Diagramas Mermaid
├── features/               → Flujos de negocio detallados
├── database/               → Schema y modelo de datos
├── api/                    → Guías de diseño API y códigos de error
├── mvp/                    → Alcance MVP e historias de usuario
├── legal/                  → Protección de datos (Ley 1581)
└── guides/                 → Setup local, flujo git
```

## MVP Bogotá — Categorías iniciales

1. Plomería
2. Electricidad
3. Todero (reparaciones generales)
4. Pintura
5. Aseo del hogar

## Cómo empezar

1. Lee [MVP Scope](mvp/mvp-scope.md) para entender qué se construye primero
2. Revisa las [User Stories](mvp/user-stories.md) para los flujos de usuario
3. Consulta [Local Dev Setup](guides/local-dev-setup.md) para levantar el entorno
4. Lee [Git Workflow](guides/git-workflow.md) para la estrategia de branches
