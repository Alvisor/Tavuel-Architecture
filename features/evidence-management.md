# Gestión de Evidencias

## Resumen

El sistema de evidencias es un componente clave de Tavuel que genera confianza entre clientes y proveedores. Consiste en fotos del antes y después del trabajo realizado, que sirven como prueba del servicio prestado y protegen a ambas partes en caso de disputas.

## Tipos de evidencia

| Tipo | Momento | Obligatorio | Quién sube |
|------|---------|-------------|------------|
| **Antes del trabajo** | Al llegar al sitio (estado IN_PROGRESS) | Sí (mín. 1 foto) | Proveedor |
| **Durante el trabajo** | Durante la ejecución | No | Proveedor |
| **Después del trabajo** | Al terminar (estado EVIDENCE_UPLOADED) | Sí (mín. 1 foto) | Proveedor |
| **Evidencia de disputa** | Durante una PQRS | No | Cliente o proveedor |

## Flujo de evidencias

```mermaid
sequenceDiagram
    participant P as Proveedor (App)
    participant B as Backend
    participant S3 as AWS S3
    participant C as Cliente (App)

    Note over P: Booking pasa a IN_PROGRESS
    P->>P: Toma foto(s) del ANTES
    P->>B: POST /bookings/:id/evidence (type=BEFORE, files[])
    B->>B: Validar formato (JPEG/PNG), tamaño (<10MB)
    B->>B: Extraer metadata EXIF (GPS, timestamp)
    B->>S3: Upload con key: evidence/{bookingId}/{type}/{uuid}.jpg
    S3-->>B: URL del archivo
    B->>B: Crear registro Evidence en DB
    B->>C: Push notification: "El proveedor ha subido fotos del estado inicial"

    Note over P: Proveedor realiza el trabajo...

    P->>P: Toma foto(s) del DESPUÉS
    P->>B: POST /bookings/:id/evidence (type=AFTER, files[])
    B->>B: Validar formato y tamaño
    B->>B: Extraer metadata EXIF
    B->>S3: Upload
    S3-->>B: URL del archivo
    B->>B: Crear registro Evidence en DB
    B->>B: Cambiar booking a EVIDENCE_UPLOADED
    B->>C: Push notification: "El proveedor ha terminado. Revisa las fotos y confirma"

    Note over C: Cliente revisa fotos
    C->>B: POST /bookings/:id/complete (satisfecho)
    B->>B: Cambiar booking a COMPLETED
    B->>B: Capturar pago
```

## Reglas de negocio

### Requisitos mínimos
- **Antes:** Mínimo 1 foto, máximo 10 fotos
- **Después:** Mínimo 1 foto, máximo 10 fotos
- **Formato:** JPEG o PNG
- **Tamaño máximo:** 10 MB por foto
- **Resolución mínima:** 640x480 px

### Validaciones
1. Solo el proveedor asignado puede subir evidencias del booking
2. Las fotos de "antes" solo se pueden subir cuando el booking está en IN_PROGRESS
3. Las fotos de "después" solo se pueden subir cuando el booking está en IN_PROGRESS
4. El booking no puede pasar a EVIDENCE_UPLOADED sin al menos 1 foto de antes y 1 de después
5. Las fotos de disputa se pueden subir en cualquier momento durante una PQRS abierta

### Metadata extraída
- **GPS coordinates:** Para verificar que el proveedor estaba en la ubicación del servicio
- **Timestamp:** Para verificar que las fotos son del día del servicio
- **Device info:** Para auditoría

### Almacenamiento

```
S3 Bucket: tavuel-evidence
├── evidence/
│   ├── {bookingId}/
│   │   ├── before/
│   │   │   ├── {uuid}.jpg
│   │   │   └── {uuid}.jpg
│   │   ├── during/
│   │   │   └── {uuid}.jpg
│   │   └── after/
│   │       ├── {uuid}.jpg
│   │       └── {uuid}.jpg
│   └── disputes/
│       └── {pqrsTicketId}/
│           └── {uuid}.jpg
```

### URLs y acceso
- Las URLs de S3 son **pre-signed URLs** con expiración de 1 hora
- Solo el cliente, proveedor del booking y administradores pueden acceder
- Las fotos no son públicas

## Compresión y optimización

1. **En el cliente (app):** Comprimir a calidad 80% JPEG antes de enviar
2. **En el backend:** Generar thumbnail (200x200) para listados
3. **Almacenar:** Original + thumbnail en S3

## Retención de datos

| Tipo | Retención |
|------|-----------|
| Evidencias de bookings completados | 1 año |
| Evidencias de bookings con disputa | 3 años (requisito legal) |
| Evidencias de bookings cancelados | 30 días |

## Uso en disputas

Cuando un cliente abre una PQRS:
1. Las evidencias del booking son automáticamente adjuntadas al ticket
2. El admin puede ver las fotos de antes/después lado a lado
3. Ambas partes pueden subir evidencia adicional
4. Las evidencias son prueba primaria para resolución de disputas

## Modelo de datos

```
Evidence {
  id          UUID
  bookingId   UUID
  type        BEFORE | DURING | AFTER | DISPUTE
  url         String (S3 key)
  thumbnailUrl String (S3 key)
  mimeType    String
  sizeBytes   Int
  metadata    JSON (GPS, timestamp, device)
  uploadedBy  UUID (userId)
  createdAt   DateTime
}
```
