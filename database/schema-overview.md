# Database Schema Overview

## Motor de base de datos

**PostgreSQL 16** con extensión **PostGIS** para geolocalización.

ORM: **Prisma 5.x** con schema declarativo.

## Diagrama de entidades

```mermaid
erDiagram
    User ||--o{ SocialAccount : has
    User ||--o{ DeviceToken : has
    User ||--o| Provider : "can be"
    User ||--o{ Booking : "creates as client"
    User ||--o{ Review : writes
    User ||--o{ PqrsTicket : creates
    User ||--o{ Notification : receives
    User ||--o{ ChatMessage : sends

    Provider ||--o{ ProviderDocument : uploads
    Provider ||--o| BackgroundCheck : has
    Provider ||--o| BankAccount : has
    Provider ||--o{ ProviderAvailability : defines
    Provider ||--o{ ProviderService : offers
    Provider ||--o{ Booking : "assigned to"

    ServiceCategory ||--o{ Service : contains
    Service ||--o{ ProviderService : "offered by"
    Service ||--o{ Booking : "booked for"

    Booking ||--o{ BookingStatusHistory : tracks
    Booking ||--o| Payment : has
    Booking ||--o{ Evidence : documents
    Booking ||--o| Review : receives
    Booking ||--o{ PqrsTicket : "related to"
    Booking ||--o{ ChatMessage : context

    PqrsTicket ||--o{ PqrsMessage : contains
    PqrsMessage ||--o{ PqrsAttachment : has
```

## Entidades detalladas

### User
Tabla central de usuarios. Tanto clientes como proveedores son Users; los proveedores tienen un registro adicional en la tabla Provider.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | UUID | PK |
| email | String | Único, login principal |
| passwordHash | String | bcrypt hash (nullable para social login) |
| firstName | String | Nombre |
| lastName | String | Apellido |
| phone | String | Teléfono con código de país (+57) |
| phoneVerified | Boolean | Verificado por OTP |
| avatarUrl | String? | Foto de perfil (S3) |
| role | Enum | CLIENT, PROVIDER, ADMIN |
| status | Enum | ACTIVE, INACTIVE, BANNED |
| createdAt | DateTime | Registro |
| updatedAt | DateTime | Última actualización |

### SocialAccount
Vinculación con proveedores de autenticación social.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | UUID | PK |
| userId | UUID | FK → User |
| provider | Enum | GOOGLE, FACEBOOK, APPLE |
| providerId | String | ID del usuario en el proveedor social |
| email | String | Email del proveedor social |

### DeviceToken
Tokens de dispositivo para push notifications.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | UUID | PK |
| userId | UUID | FK → User |
| token | String | FCM token |
| platform | Enum | ANDROID, IOS |
| isActive | Boolean | Token vigente |
| createdAt | DateTime | |

### Provider
Datos específicos del proveedor de servicios.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | UUID | PK |
| userId | UUID | FK → User (1:1) |
| bio | String? | Descripción del proveedor |
| verificationStatus | Enum | PENDING_DOCUMENTS, DOCUMENTS_SUBMITTED, UNDER_REVIEW, APPROVED, REJECTED, SUSPENDED |
| rating | Decimal | Calificación promedio (calculada) |
| totalReviews | Int | Total de reviews |
| totalBookings | Int | Total de bookings completados |
| coverageArea | Geometry | Zona de cobertura (PostGIS polygon) |
| address | String? | Dirección base |
| latitude | Decimal | Coordenada |
| longitude | Decimal | Coordenada |
| approvedAt | DateTime? | Fecha de aprobación |

### ProviderDocument
Documentos subidos por el proveedor para verificación.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | UUID | PK |
| providerId | UUID | FK → Provider |
| type | Enum | CEDULA_FRONT, CEDULA_BACK, SELFIE_WITH_CEDULA, RUT, CERTIFICATION |
| url | String | S3 key |
| status | Enum | PENDING, APPROVED, REJECTED |
| rejectionReason | String? | Razón de rechazo |
| uploadedAt | DateTime | |
| reviewedAt | DateTime? | |

### BackgroundCheck
Verificación de antecedentes del proveedor.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | UUID | PK |
| providerId | UUID | FK → Provider (1:1) |
| status | Enum | PENDING, IN_PROGRESS, PASSED, FAILED |
| policeCheck | Boolean? | Antecedentes Policía Nacional |
| disciplinaryCheck | Boolean? | Antecedentes Procuraduría |
| fiscalCheck | Boolean? | Antecedentes Contraloría |
| checkedAt | DateTime? | |
| expiresAt | DateTime? | Válido por 1 año |
| notes | String? | |

### BankAccount
Cuenta bancaria del proveedor para payouts.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | UUID | PK |
| providerId | UUID | FK → Provider (1:1) |
| bankName | String | Nombre del banco |
| accountType | Enum | SAVINGS, CHECKING |
| accountNumber | String | Número de cuenta (encriptado) |
| accountHolder | String | Titular |
| documentType | Enum | CC, NIT |
| documentNumber | String | Número de documento |
| isVerified | Boolean | Verificada por admin |

### ProviderAvailability
Disponibilidad horaria del proveedor.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | UUID | PK |
| providerId | UUID | FK → Provider |
| dayOfWeek | Int | 0=Lunes ... 6=Domingo |
| startTime | Time | Hora inicio |
| endTime | Time | Hora fin |
| isActive | Boolean | Disponible ese día |

### ServiceCategory
Categorías de servicios (Plomería, Electricidad, etc.).

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | UUID | PK |
| name | String | Nombre de la categoría |
| slug | String | URL-friendly name |
| description | String | Descripción |
| iconUrl | String? | Ícono de la categoría |
| isActive | Boolean | Activa |
| sortOrder | Int | Orden de visualización |

### Service
Servicios específicos dentro de una categoría.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | UUID | PK |
| categoryId | UUID | FK → ServiceCategory |
| name | String | Nombre del servicio |
| slug | String | URL-friendly name |
| description | String | Descripción |
| basePrice | Decimal? | Precio base sugerido |
| isActive | Boolean | Activo |
| sortOrder | Int | Orden |

### ProviderService
Relación N:N entre proveedores y servicios que ofrecen.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | UUID | PK |
| providerId | UUID | FK → Provider |
| serviceId | UUID | FK → Service |
| price | Decimal | Precio del proveedor para este servicio |
| description | String? | Nota personalizada |
| isActive | Boolean | |

### Booking
Reserva de servicio — entidad central del negocio.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | UUID | PK |
| clientId | UUID | FK → User (cliente) |
| providerId | UUID | FK → Provider |
| serviceId | UUID | FK → Service |
| status | Enum | REQUESTED, QUOTED, ACCEPTED, PROVIDER_EN_ROUTE, IN_PROGRESS, EVIDENCE_UPLOADED, COMPLETED, CANCELLED, DISPUTED |
| address | String | Dirección del servicio |
| latitude | Decimal | Coordenada |
| longitude | Decimal | Coordenada |
| scheduledAt | DateTime | Fecha/hora programada |
| description | String | Descripción del problema |
| quotedPrice | Decimal? | Precio cotizado por proveedor |
| quotedMaterials | Decimal? | Materiales estimados |
| estimatedDuration | Int? | Duración estimada (minutos) |
| quoteNote | String? | Nota de la cotización |
| startedAt | DateTime? | Inicio real del trabajo |
| completedAt | DateTime? | Finalización real |
| cancelledAt | DateTime? | Fecha de cancelación |
| cancellationReason | String? | Razón de cancelación |
| cancelledBy | Enum? | CLIENT, PROVIDER, ADMIN |
| createdAt | DateTime | |
| updatedAt | DateTime | |

### BookingStatusHistory
Historial de cambios de estado del booking para auditoría.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | UUID | PK |
| bookingId | UUID | FK → Booking |
| fromStatus | Enum? | Estado anterior (null si es creación) |
| toStatus | Enum | Estado nuevo |
| changedBy | UUID | FK → User |
| note | String? | Nota opcional |
| createdAt | DateTime | |

### Payment
Pago asociado a un booking.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | UUID | PK |
| bookingId | UUID | FK → Booking (1:1) |
| externalId | String | ID en MercadoPago |
| method | Enum | CREDIT_CARD, DEBIT_CARD, PSE, NEQUI |
| status | Enum | PENDING, AUTHORIZED, CAPTURED, REFUNDED, PARTIALLY_REFUNDED, FAILED, EXPIRED |
| amount | Decimal | Monto total |
| commissionRate | Decimal | Porcentaje comisión Tavuel |
| commissionAmount | Decimal | Monto comisión |
| providerAmount | Decimal | Monto neto para proveedor |
| currency | String | COP |
| paidAt | DateTime? | Fecha de pago |
| capturedAt | DateTime? | Fecha de captura |
| refundedAt | DateTime? | Fecha de reembolso |
| refundAmount | Decimal? | Monto reembolsado |
| metadata | JSON | Datos adicionales de MercadoPago |
| createdAt | DateTime | |
| updatedAt | DateTime | |

### Evidence
Fotos de evidencia del servicio.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | UUID | PK |
| bookingId | UUID | FK → Booking |
| type | Enum | BEFORE, DURING, AFTER, DISPUTE |
| url | String | S3 key |
| thumbnailUrl | String? | Thumbnail S3 key |
| mimeType | String | image/jpeg, image/png |
| sizeBytes | Int | Tamaño en bytes |
| metadata | JSON? | GPS, timestamp, device info |
| uploadedBy | UUID | FK → User |
| createdAt | DateTime | |

### Review
Calificación del cliente al proveedor.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | UUID | PK |
| bookingId | UUID | FK → Booking (1:1) |
| clientId | UUID | FK → User |
| providerId | UUID | FK → Provider |
| rating | Int | 1-5 estrellas |
| comment | String | Comentario (mín. 10 chars) |
| createdAt | DateTime | |

### PqrsTicket
Ticket de PQRS (Petición, Queja, Reclamo, Sugerencia).

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | UUID | PK |
| radicado | String | PQRS-2026-XXXXXX |
| bookingId | UUID? | FK → Booking (opcional) |
| createdById | UUID | FK → User |
| assignedToId | UUID? | FK → User (admin) |
| type | Enum | PETITION, COMPLAINT, CLAIM, SUGGESTION |
| category | String | Categoría del problema |
| subject | String | Asunto |
| status | Enum | OPEN, IN_REVIEW, WAITING_RESPONSE, ESCALATED, RESOLVED, REOPENED, CLOSED |
| priority | Enum | HIGH, MEDIUM, LOW |
| resolution | String? | Resolución |
| resolutionType | Enum? | FULL_REFUND, PARTIAL_REFUND, NO_REFUND, CREDIT, SUSPENSION |
| refundAmount | Decimal? | |
| createdAt | DateTime | |
| updatedAt | DateTime | |
| resolvedAt | DateTime? | |
| closedAt | DateTime? | |
| reopenCount | Int | Default 0, max 1 |

### PqrsMessage
Mensaje dentro de un ticket PQRS.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | UUID | PK |
| ticketId | UUID | FK → PqrsTicket |
| senderId | UUID | FK → User |
| senderRole | Enum | CLIENT, PROVIDER, ADMIN |
| content | String | Texto del mensaje |
| createdAt | DateTime | |

### PqrsAttachment
Archivo adjunto a un mensaje PQRS.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | UUID | PK |
| messageId | UUID | FK → PqrsMessage |
| url | String | S3 key |
| mimeType | String | |
| sizeBytes | Int | |
| createdAt | DateTime | |

### Notification
Notificación enviada a un usuario.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | UUID | PK |
| userId | UUID | FK → User |
| type | Enum | BOOKING_UPDATE, PAYMENT, PQRS, REVIEW, SYSTEM |
| title | String | Título |
| body | String | Contenido |
| data | JSON? | Datos para deep link |
| isRead | Boolean | Leída |
| sentAt | DateTime | |
| readAt | DateTime? | |

### ChatMessage
Mensajes del chat entre cliente y proveedor (futuro, pero el modelo se crea ahora).

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | UUID | PK |
| bookingId | UUID | FK → Booking |
| senderId | UUID | FK → User |
| content | String | Texto del mensaje |
| type | Enum | TEXT, IMAGE, SYSTEM |
| imageUrl | String? | S3 key si es imagen |
| isRead | Boolean | |
| createdAt | DateTime | |

## Índices importantes

- `User.email` — Unique index
- `User.phone` — Unique index
- `Provider.userId` — Unique index
- `Booking.clientId` + `Booking.status` — Composite index (bookings activos del cliente)
- `Booking.providerId` + `Booking.status` — Composite index (bookings activos del proveedor)
- `Booking.scheduledAt` — Index (buscar por fecha)
- `Provider.latitude, Provider.longitude` — PostGIS spatial index
- `Booking.latitude, Booking.longitude` — PostGIS spatial index
- `PqrsTicket.radicado` — Unique index
- `Payment.externalId` — Unique index

## Convenciones

- **IDs:** UUID v4 generados por la base de datos
- **Timestamps:** UTC siempre, conversión a COT (UTC-5) en el cliente
- **Soft delete:** No se usa. Los registros se marcan con status INACTIVE/CANCELLED/BANNED
- **Moneda:** Todos los montos en COP (pesos colombianos), tipo Decimal(12,2)
- **Encriptación:** Datos sensibles (accountNumber) encriptados con AES-256 en la aplicación
