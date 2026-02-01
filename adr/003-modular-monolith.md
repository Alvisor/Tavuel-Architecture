# ADR-003: Monolito Modular en Backend

**Estado:** Aceptado
**Fecha:** 2026-02-01
**Autores:** Equipo Tavuel

## Contexto

El backend de Tavuel tiene múltiples dominios: auth, usuarios, proveedores, bookings, pagos, reviews, PQRS, notificaciones, chat y media. Se necesita definir la arquitectura interna del backend.

## Decisión

Usar un **monolito modular** con NestJS, donde cada dominio es un módulo independiente pero se despliega como una sola aplicación.

```
src/
├── modules/
│   ├── auth/          → Autenticación y autorización
│   ├── users/         → Gestión de usuarios (clientes)
│   ├── providers/     → Gestión de proveedores
│   ├── verification/  → Verificación de documentos y antecedentes
│   ├── services/      → Catálogo de categorías y servicios
│   ├── bookings/      → Ciclo de vida de reservas
│   ├── payments/      → Integración MercadoPago
│   ├── reviews/       → Sistema de calificaciones
│   ├── pqrs/          → Peticiones, quejas, reclamos, sugerencias
│   ├── notifications/ → Push, email, SMS
│   ├── media/         → Upload/download de archivos (S3)
│   ├── chat/          → Mensajería en tiempo real
│   └── admin/         → Endpoints administrativos
```

Cada módulo tiene:
```
module-name/
├── module-name.module.ts      → NestJS module definition
├── module-name.controller.ts  → HTTP endpoints
├── module-name.service.ts     → Business logic
├── dto/                       → Data Transfer Objects
├── entities/                  → Prisma-mapped types
└── guards/                    → Module-specific guards (opcional)
```

## Opciones consideradas

### Monolito modular (elegido)
- **Pros:**
  - Un solo deploy simplifica operaciones
  - Comunicación entre módulos es local (llamadas a funciones, no HTTP)
  - NestJS modules enforzan boundaries entre dominios
  - Fácil de extraer módulos a microservicios si se necesita escalar
  - Un equipo de 2 personas no necesita la complejidad de microservicios
  - Un solo proceso para debugging
- **Contras:**
  - Si un módulo falla, puede afectar a toda la aplicación
  - Scaling vertical (mitigado con Fastify + clustering)

### Microservicios desde el inicio
- **Pros:**
  - Escalamiento independiente por servicio
  - Aislamiento de fallos
- **Contras:**
  - Complejidad de infraestructura (service discovery, message broker, API gateway)
  - Overhead operacional enorme para equipo de 2
  - Latencia de comunicación entre servicios
  - Debugging distribuido es difícil
  - Premature optimization — no hay carga que lo justifique

## Consecuencias

### Positivas
- Un solo `docker-compose up` levanta todo el backend
- Un solo pipeline de CI/CD
- Refactoring entre módulos es sencillo (misma base de código)
- Los módulos de NestJS ya proveen encapsulación
- Si en el futuro se necesita escalar (ej. el módulo de notificaciones tiene mucha carga), se puede extraer como microservicio usando NestJS transports (Redis, RabbitMQ, etc.)

### Negativas
- Hay que ser disciplinado con las boundaries entre módulos
- Un módulo pesado (ej. procesamiento de imágenes) puede bloquear el event loop (mitigado con Bull queues para tareas async)

## Reglas de comunicación entre módulos

1. **Módulo A necesita datos de Módulo B:** Importar el módulo B y usar su servicio (NestJS dependency injection)
2. **Eventos asíncronos:** Usar EventEmitter2 de NestJS para eventos desacoplados (ej. "booking completado" dispara notificación y review request)
3. **Tareas pesadas:** Bull queues con Redis para procesamiento de imágenes, envío de emails en lote, etc.
