# Sistema PQRS (Peticiones, Quejas, Reclamos, Sugerencias)

## Resumen

El sistema PQRS de Tavuel permite a clientes y proveedores crear tickets de soporte para resolver problemas relacionados con los servicios. Cumple con la normativa colombiana que obliga a las empresas a tener un mecanismo de PQRS (Ley 1480 de 2011 — Estatuto del Consumidor).

## Tipos de ticket

| Tipo | Código | Descripción | Plazo de respuesta |
|------|--------|-------------|-------------------|
| **Petición** | P | Solicitud de información o acción | 15 días hábiles |
| **Queja** | Q | Inconformidad con el servicio | 15 días hábiles |
| **Reclamo** | R | Solicitud de compensación económica | 15 días hábiles |
| **Sugerencia** | S | Propuesta de mejora | Sin plazo legal |

## Categorías de PQRS

### Para clientes
- Trabajo no realizado correctamente
- Proveedor no se presentó (no-show)
- Daño a propiedad durante el servicio
- Cobro incorrecto / doble cobro
- Comportamiento inadecuado del proveedor
- Solicitud de reembolso
- Otro

### Para proveedores
- Cliente no se presentó / dirección incorrecta
- Condiciones de trabajo inseguras
- Problema con el pago recibido
- Comportamiento inadecuado del cliente
- Otro

## Estados del ticket

```mermaid
stateDiagram-v2
    [*] --> OPEN: Cliente/proveedor crea ticket
    OPEN --> IN_REVIEW: Admin toma el caso
    IN_REVIEW --> WAITING_RESPONSE: Admin solicita info adicional
    WAITING_RESPONSE --> IN_REVIEW: Usuario responde
    IN_REVIEW --> RESOLVED: Admin resuelve
    IN_REVIEW --> ESCALATED: Caso complejo / requiere gerencia
    ESCALATED --> RESOLVED: Se resuelve tras escalamiento
    RESOLVED --> REOPENED: Usuario no satisfecho (máx 1 vez)
    REOPENED --> IN_REVIEW: Admin revisa de nuevo
    RESOLVED --> CLOSED: Auto-cierre tras 7 días sin respuesta
    REOPENED --> RESOLVED: Admin resuelve definitivamente

    note right of OPEN: Plazo legal inicia aquí
    note right of RESOLVED: Notificación al usuario
    note right of CLOSED: No se puede reabrir
```

## Flujo detallado

### 1. Creación del ticket
```mermaid
sequenceDiagram
    participant U as Usuario (App)
    participant B as Backend
    participant A as Admin (Dashboard)
    participant N as Notificaciones

    U->>B: POST /pqrs (bookingId, type, category, description, attachments[])
    B->>B: Validar booking existe y pertenece al usuario
    B->>B: Crear PqrsTicket con estado OPEN
    B->>B: Generar número de radicado: PQRS-2026-000001
    B->>N: Email de confirmación al usuario
    B->>N: Push notification al admin
    B->>A: Nuevo ticket aparece en dashboard
    B-->>U: { ticketId, radicado, status: OPEN }
```

### 2. Gestión por admin
1. Admin ve el ticket en el dashboard con toda la información del booking
2. Admin puede ver evidencias del booking (fotos antes/después)
3. Admin envía mensajes al usuario pidiendo más información
4. Admin puede contactar a la otra parte (proveedor o cliente)
5. Admin resuelve con una de estas acciones:
   - **Reembolso total:** Se devuelve el 100% al cliente
   - **Reembolso parcial:** Se devuelve un porcentaje al cliente
   - **Sin reembolso:** Se explica la decisión
   - **Suspensión del proveedor:** En casos graves
   - **Crédito en plataforma:** Para futuras reservas

### 3. Resolución
- El usuario recibe notificación push + email con la resolución
- Tiene 7 días para reabrir si no está satisfecho (máximo 1 reapertura)
- Después de 7 días sin actividad, el ticket se cierra automáticamente

## Número de radicado

Formato: `PQRS-{AÑO}-{SECUENCIAL_6_DIGITOS}`

Ejemplo: `PQRS-2026-000042`

El número de radicado es obligatorio por ley colombiana y se incluye en todas las comunicaciones.

## Tiempos de respuesta (SLA)

| Prioridad | Criterio | Primera respuesta | Resolución |
|-----------|----------|------------------|------------|
| **Alta** | Reclamo con valor > $200.000 COP | 4 horas | 5 días hábiles |
| **Media** | Quejas sobre calidad del servicio | 24 horas | 10 días hábiles |
| **Baja** | Peticiones de información, sugerencias | 48 horas | 15 días hábiles |

## Mensajería dentro del ticket

- Cada ticket tiene un hilo de mensajes (como un chat)
- Mensajes pueden incluir archivos adjuntos (fotos, documentos)
- Tanto el usuario como el admin pueden enviar mensajes
- Cada mensaje genera una notificación push

## Modelo de datos

```
PqrsTicket {
  id            UUID
  radicado      String (PQRS-2026-XXXXXX)
  bookingId     UUID (nullable — puede no estar asociado a un booking)
  createdById   UUID
  assignedToId  UUID (admin)
  type          PETITION | COMPLAINT | CLAIM | SUGGESTION
  category      String
  subject       String
  status        OPEN | IN_REVIEW | WAITING_RESPONSE | ESCALATED | RESOLVED | REOPENED | CLOSED
  priority      HIGH | MEDIUM | LOW
  resolution    String (nullable)
  resolutionType FULL_REFUND | PARTIAL_REFUND | NO_REFUND | CREDIT | SUSPENSION | null
  refundAmount  Decimal (nullable)
  createdAt     DateTime
  updatedAt     DateTime
  resolvedAt    DateTime (nullable)
  closedAt      DateTime (nullable)
  reopenCount   Int (default 0, max 1)
}

PqrsMessage {
  id          UUID
  ticketId    UUID
  senderId    UUID
  senderRole  CLIENT | PROVIDER | ADMIN
  content     String
  createdAt   DateTime
}

PqrsAttachment {
  id          UUID
  messageId   UUID
  url         String (S3 key)
  mimeType    String
  sizeBytes   Int
  createdAt   DateTime
}
```

## Dashboard admin — Vista de PQRS

El panel administrativo muestra:
- Lista de tickets con filtros por estado, tipo, prioridad, fecha
- Indicador de SLA (tiempo restante para responder)
- Alertas de tickets próximos a vencer
- Estadísticas: tickets abiertos, tiempo promedio de resolución, tasa de resolución
- Vista detallada con: info del booking, evidencias, hilo de mensajes, historial de estados

## Cumplimiento legal

1. **Ley 1480 de 2011:** Todo consumidor tiene derecho a presentar PQRS
2. **Plazo máximo:** 15 días hábiles para respuesta (Art. 14 Ley 1755 de 2015)
3. **Radicado obligatorio:** Debe generarse un número de seguimiento
4. **Confirmación de recepción:** El usuario debe recibir acuse de recibo
5. **Registro:** Todos los PQRS deben quedar registrados por mínimo 2 años
