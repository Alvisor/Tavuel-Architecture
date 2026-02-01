# Guía de Diseño de API

## Convenciones generales

### Base URL
```
Producción: https://api.tavuel.com/v1
Staging:    https://api-staging.tavuel.com/v1
Local:      http://localhost:3000/v1
```

### Formato
- **Content-Type:** `application/json`
- **Encoding:** UTF-8
- **Fechas:** ISO 8601 en UTC (`2026-02-01T14:30:00.000Z`)
- **IDs:** UUID v4 (`550e8400-e29b-41d4-a716-446655440000`)
- **Montos:** Números decimales, sin formato (`150000.00`, no `$150.000`)
- **Paginación:** Cursor-based para listas grandes, offset para admin

### Naming
- **Endpoints:** `kebab-case` en plural (`/service-categories`, `/bookings`)
- **Query params:** `camelCase` (`?pageSize=20&sortBy=createdAt`)
- **Body fields:** `camelCase` (`firstName`, `phoneVerified`)
- **Enums:** `UPPER_SNAKE_CASE` (`CREDIT_CARD`, `IN_PROGRESS`)

### Verbos HTTP

| Método | Uso | Ejemplo |
|--------|-----|---------|
| GET | Obtener recurso(s) | `GET /bookings/:id` |
| POST | Crear recurso | `POST /bookings` |
| PATCH | Actualizar parcialmente | `PATCH /bookings/:id` |
| DELETE | Eliminar recurso | `DELETE /device-tokens/:id` |

No usar PUT (PATCH es suficiente para actualizaciones parciales).

### Códigos de respuesta

| Código | Significado | Uso |
|--------|-------------|-----|
| 200 | OK | GET exitoso, PATCH exitoso |
| 201 | Created | POST exitoso |
| 204 | No Content | DELETE exitoso |
| 400 | Bad Request | Validación fallida |
| 401 | Unauthorized | Token inválido o expirado |
| 403 | Forbidden | Sin permisos para esta acción |
| 404 | Not Found | Recurso no existe |
| 409 | Conflict | Estado inválido (ej. cancelar booking ya completado) |
| 422 | Unprocessable Entity | Datos válidos pero lógica de negocio falla |
| 429 | Too Many Requests | Rate limit excedido |
| 500 | Internal Server Error | Error del servidor |

## Estructura de respuestas

### Respuesta exitosa (un recurso)
```json
{
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "firstName": "Juan",
    "lastName": "Pérez",
    "email": "juan@example.com",
    "createdAt": "2026-02-01T14:30:00.000Z"
  }
}
```

### Respuesta exitosa (lista con paginación)
```json
{
  "data": [
    { "id": "...", "name": "..." },
    { "id": "...", "name": "..." }
  ],
  "pagination": {
    "total": 150,
    "page": 1,
    "pageSize": 20,
    "totalPages": 8
  }
}
```

### Respuesta de error
```json
{
  "error": {
    "code": "BOOKING_INVALID_STATUS_TRANSITION",
    "message": "No se puede cancelar un booking que ya está completado",
    "details": {
      "currentStatus": "COMPLETED",
      "attemptedStatus": "CANCELLED"
    }
  }
}
```

## Autenticación

### Headers
```
Authorization: Bearer <access_token>
```

### Tokens
- **Access token:** JWT, expira en 15 minutos
- **Refresh token:** Opaco (UUID), expira en 7 días, almacenado en DB
- **Refresh endpoint:** `POST /auth/refresh` con `{ refreshToken: "..." }`

### Endpoints públicos (sin auth)
- `POST /auth/register`
- `POST /auth/login`
- `POST /auth/google`
- `POST /auth/refresh`
- `POST /auth/forgot-password`
- `POST /auth/reset-password`
- `GET /service-categories` (catálogo público)
- `GET /services` (catálogo público)

## Endpoints principales

### Auth (`/auth`)
```
POST   /auth/register          → Registro con email
POST   /auth/login             → Login con email
POST   /auth/google            → Login/registro con Google
POST   /auth/refresh           → Refresh token
POST   /auth/forgot-password   → Enviar email de recuperación
POST   /auth/reset-password    → Cambiar contraseña con token
POST   /auth/verify-phone      → Verificar OTP de teléfono
POST   /auth/send-otp          → Enviar OTP al teléfono
```

### Users (`/users`)
```
GET    /users/me               → Perfil del usuario autenticado
PATCH  /users/me               → Actualizar perfil
PATCH  /users/me/avatar        → Subir foto de perfil
DELETE /users/me               → Desactivar cuenta
```

### Providers (`/providers`)
```
GET    /providers               → Buscar proveedores (con filtros geo)
GET    /providers/:id           → Ver perfil público del proveedor
GET    /providers/me            → Mi perfil de proveedor
PATCH  /providers/me            → Actualizar perfil de proveedor
POST   /providers/me/documents  → Subir documento de verificación
GET    /providers/me/earnings   → Ver ganancias
PATCH  /providers/me/availability → Actualizar disponibilidad
PATCH  /providers/me/services   → Actualizar servicios ofrecidos
```

### Service Categories (`/service-categories`)
```
GET    /service-categories      → Listar categorías activas
GET    /service-categories/:id/services → Servicios de una categoría
```

### Bookings (`/bookings`)
```
POST   /bookings                → Crear solicitud de servicio
GET    /bookings                → Mis bookings (cliente o proveedor)
GET    /bookings/:id            → Detalle de un booking
POST   /bookings/:id/quote      → Enviar cotización (proveedor)
POST   /bookings/:id/accept     → Aceptar cotización (cliente)
POST   /bookings/:id/reject     → Rechazar cotización (cliente)
POST   /bookings/:id/en-route   → Marcar en camino (proveedor)
POST   /bookings/:id/start      → Iniciar trabajo (proveedor)
POST   /bookings/:id/evidence   → Subir evidencias (proveedor)
POST   /bookings/:id/complete   → Confirmar completación (cliente)
POST   /bookings/:id/cancel     → Cancelar booking
```

### Payments (`/payments`)
```
POST   /payments/create         → Crear intención de pago
GET    /payments/:id            → Ver estado del pago
POST   /payments/webhook        → Webhook de MercadoPago (IPN)
```

### Reviews (`/reviews`)
```
POST   /reviews                 → Crear review
GET    /reviews/provider/:id    → Reviews de un proveedor
```

### PQRS (`/pqrs`)
```
POST   /pqrs                    → Crear ticket
GET    /pqrs                    → Mis tickets
GET    /pqrs/:id                → Detalle de un ticket
POST   /pqrs/:id/messages       → Enviar mensaje en ticket
```

### Notifications (`/notifications`)
```
GET    /notifications            → Mis notificaciones
PATCH  /notifications/:id/read   → Marcar como leída
POST   /notifications/read-all   → Marcar todas como leídas
POST   /device-tokens            → Registrar token FCM
DELETE /device-tokens/:id        → Eliminar token FCM
```

### Admin (`/admin`)
```
GET    /admin/dashboard/stats    → Métricas del dashboard
GET    /admin/users              → Listar usuarios
GET    /admin/users/:id          → Detalle de usuario
PATCH  /admin/users/:id/status   → Activar/desactivar usuario
GET    /admin/providers          → Listar proveedores
PATCH  /admin/providers/:id/verify → Aprobar/rechazar verificación
PATCH  /admin/providers/:id/status → Suspender/reactivar
GET    /admin/bookings           → Listar bookings
PATCH  /admin/bookings/:id       → Intervenir en booking
GET    /admin/pqrs               → Listar todos los tickets PQRS
PATCH  /admin/pqrs/:id/assign    → Asignar ticket a admin
PATCH  /admin/pqrs/:id/resolve   → Resolver ticket
GET    /admin/payments           → Listar pagos
```

## Validación

Usar `class-validator` de NestJS en DTOs:

```typescript
class CreateBookingDto {
  @IsUUID()
  serviceId: string;

  @IsString()
  @MinLength(10)
  address: string;

  @IsNumber()
  latitude: number;

  @IsNumber()
  longitude: number;

  @IsDateString()
  scheduledAt: string;

  @IsString()
  @MinLength(20)
  @MaxLength(1000)
  description: string;
}
```

## Rate Limiting

| Endpoint | Límite |
|----------|--------|
| `POST /auth/login` | 5 intentos / minuto |
| `POST /auth/send-otp` | 3 envíos / hora |
| `POST /auth/register` | 3 registros / hora / IP |
| General autenticado | 100 requests / minuto |
| General no autenticado | 30 requests / minuto |
| Upload de archivos | 20 uploads / hora |

## Documentación

La API se auto-documenta con `@nestjs/swagger` (OpenAPI 3.0). Disponible en:
- **Local:** http://localhost:3000/api/docs
- **Staging:** https://api-staging.tavuel.com/api/docs
