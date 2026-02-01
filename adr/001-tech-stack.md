# ADR-001: Stack Tecnológico

**Estado:** Aceptado
**Fecha:** 2026-02-01
**Autores:** Equipo Tavuel

## Contexto

Tavuel necesita una plataforma completa que soporte: app móvil para clientes y proveedores, backend con lógica de negocio compleja (bookings, pagos, verificaciones), panel administrativo y comunicación en tiempo real. El equipo es de 2 personas, por lo que la productividad y la reutilización de conocimiento son críticas.

## Decisión

| Componente | Tecnología | Versión |
|------------|-----------|---------|
| App móvil | Flutter (Dart) | 3.x |
| Backend | NestJS + Fastify | NestJS 10.x |
| Base de datos | PostgreSQL | 16.x |
| Cache | Redis | 7.x |
| ORM | Prisma | 5.x |
| Admin frontend | Next.js + shadcn/ui | Next.js 15 |
| Pagos | MercadoPago SDK | Node.js SDK |
| Storage | AWS S3 (MinIO local) | — |
| Auth | JWT + Passport | — |
| Real-time | Socket.io vía NestJS | — |
| Push | Firebase Cloud Messaging | — |

## Opciones consideradas

### App móvil

**Flutter (elegido)**
- Pros: Un solo codebase para Android e iOS, rendimiento nativo, equipo ya tiene experiencia, Hot Reload acelera desarrollo, ecosistema maduro de paquetes
- Contras: Tamaño de APK mayor que nativo, algunas APIs nativas requieren plugins

**React Native**
- Pros: Ecosistema JavaScript amplio, comunidad grande
- Contras: Equipo no tiene experiencia, bridge nativo puede ser cuello de botella, menor rendimiento en animaciones complejas

### Backend

**NestJS + Fastify (elegido)**
- Pros: Arquitectura modular por diseño (módulos = dominios), decoradores para auth/validación/docs, soporte nativo de WebSockets y microservicios, TypeScript-first, Fastify 2x más rápido que Express, inyección de dependencias facilita testing
- Contras: Curva de aprendizaje inicial con decoradores, overhead de abstracción vs Express puro

**Express.js puro**
- Pros: Simple, flexible, conocido
- Contras: Sin estructura definida (se vuelve espagueti), sin inyección de dependencias, hay que configurar todo manualmente

**Django REST Framework**
- Pros: Admin gratis, ORM maduro, baterías incluidas
- Contras: Python vs TypeScript (no comparte tipos con frontend), equipo prefiere TypeScript

### Base de datos

**PostgreSQL (elegido)**
- Pros: PostGIS para geolocalización (buscar proveedores cercanos), ACID para transacciones de pago, JSONB para datos flexibles, tipos de dato ricos (enum, array, UUID), escalabilidad probada
- Contras: Más complejo que SQLite para desarrollo local (resuelto con Docker)

**MongoDB**
- Pros: Flexible, JSON nativo
- Contras: Sin ACID multi-documento confiable para pagos, geoqueries menos maduras que PostGIS, relaciones complejas son difíciles

### ORM

**Prisma (elegido)**
- Pros: Type-safe (genera tipos TypeScript automáticamente), migraciones declarativas, Prisma Studio para inspección visual, schema como documentación, compatible con PostgreSQL features avanzadas
- Contras: Algunas queries complejas requieren raw SQL, cold start del query engine

**TypeORM**
- Pros: Decoradores similares a NestJS, Active Record y Data Mapper
- Contras: Tipos menos confiables, bugs conocidos, mantenimiento irregular

### Admin frontend

**Next.js 15 + shadcn/ui (elegido)**
- Pros: shadcn/ui tiene componentes de data table perfectos para admin, Tailwind para estilos rápidos, SSR para SEO no importa pero el routing es excelente, React ecosystem compatible con el equipo, App Router con layouts para dashboard
- Contras: Overhead de SSR innecesario para un admin (mitigado con `'use client'`)

**Retool / AdminJS**
- Pros: Más rápido para un admin básico
- Contras: Limitado cuando se necesitan vistas custom, dependencia de terceros, costos de licencia

### Pagos

**MercadoPago (elegido)**
- Pros: Líder en pagos online en Colombia, soporta PSE (transferencia bancaria), tarjetas de crédito/débito, Nequi (futuro), SDK Node.js oficial, split payments para marketplace, cumple regulación colombiana
- Contras: Comisiones (3.49% + IVA tarjeta, ~$3,000 COP PSE), documentación a veces desactualizada

**Stripe**
- Pros: Mejor API del mercado, documentación excelente
- Contras: No soporta PSE, adopción limitada en Colombia, no tiene Nequi

## Consecuencias

### Positivas
- TypeScript compartido entre backend y admin frontend reduce errores
- Flutter permite lanzar en Android e iOS simultáneamente con un equipo de 2
- PostgreSQL + PostGIS resuelve geolocalización sin servicios externos
- NestJS modules mapean 1:1 con dominios de negocio
- Prisma genera tipos que se pueden compartir con el frontend admin

### Negativas
- Múltiples tecnologías requieren conocimiento diverso (Dart, TypeScript, SQL)
- Prisma tiene limitaciones en queries muy complejas (mitigado con `$queryRaw`)
- MercadoPago tiene comisiones que reducen margen (inevitable en Colombia)

## Referencias

- [NestJS Documentation](https://docs.nestjs.com)
- [Flutter Documentation](https://docs.flutter.dev)
- [Prisma Documentation](https://www.prisma.io/docs)
- [MercadoPago Colombia](https://www.mercadopago.com.co/developers)
- [PostGIS](https://postgis.net)
