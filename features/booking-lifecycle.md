# Ciclo de Vida de una Reserva (Booking Lifecycle)

**Dominio:** `bookings`
**Fecha:** 2026-02-01
**Estado:** Definición MVP
**Autores:** Equipo Tavuel

---

## 1. Resumen Ejecutivo

Una **reserva (booking)** es la unidad central de negocio de Tavuel. Representa el acuerdo entre un **cliente** y un **proveedor de servicios** para realizar un trabajo del hogar (plomería, electricidad, todero, pintura o aseo) en una ubicación y momento específicos dentro de Bogotá.

El booking atraviesa una máquina de estados estricta desde que el cliente solicita el servicio hasta que se completa, se cancela o se disputa. Cada transición de estado dispara validaciones, efectos secundarios (pagos, notificaciones, eventos) y tiene reglas de negocio asociadas.

### Principios de diseño

- **Una sola fuente de verdad:** El estado del booking en PostgreSQL es la fuente canónica. Redis cachea estados para consultas rápidas, pero la base de datos manda.
- **Transiciones explícitas:** No se permite saltar estados. Cada transición es validada por el servicio `BookingStateMachine`.
- **Auditoría completa:** Cada cambio de estado se registra en `booking_status_history` con timestamp, actor, motivo y metadata.
- **Idempotencia:** Las transiciones de estado son idempotentes — llamar dos veces a la misma transición con el mismo estado actual no produce errores ni duplicados.

---

## 2. Máquina de Estados Completa

### 2.1 Diagrama de Estados

```mermaid
stateDiagram-v2
    [*] --> REQUESTED : Cliente solicita servicio

    REQUESTED --> QUOTED : Proveedor envía cotización
    REQUESTED --> CANCELLED : Cliente cancela / Timeout 30min

    QUOTED --> ACCEPTED : Cliente acepta cotización
    QUOTED --> REQUESTED : Cliente rechaza cotización (re-asignación)
    QUOTED --> CANCELLED : Timeout 24h sin respuesta del cliente

    ACCEPTED --> PROVIDER_EN_ROUTE : Proveedor confirma que va en camino
    ACCEPTED --> CANCELLED : Cliente o proveedor cancelan (con penalidad)

    PROVIDER_EN_ROUTE --> IN_PROGRESS : Proveedor marca inicio del trabajo
    PROVIDER_EN_ROUTE --> CANCELLED : Proveedor no llega (no-show) / Cliente cancela

    IN_PROGRESS --> EVIDENCE_UPLOADED : Proveedor sube evidencia fotográfica
    IN_PROGRESS --> CANCELLED : Cancelación excepcional (admin)
    IN_PROGRESS --> DISPUTED : Cliente reporta problema durante el servicio

    EVIDENCE_UPLOADED --> COMPLETED : Cliente confirma finalización / Auto-complete 48h
    EVIDENCE_UPLOADED --> DISPUTED : Cliente abre disputa sobre el trabajo

    COMPLETED --> DISPUTED : Cliente abre disputa (ventana de 72h)
    COMPLETED --> [*]

    CANCELLED --> [*]

    DISPUTED --> COMPLETED : Admin resuelve a favor del proveedor
    DISPUTED --> CANCELLED : Admin resuelve a favor del cliente (reembolso)
    DISPUTED --> [*]
```

### 2.2 Tabla de Estados

| Estado | Código | Descripción | Actor principal |
|--------|--------|-------------|-----------------|
| `REQUESTED` | `100` | El cliente creó la solicitud de servicio. Esperando que un proveedor cotice. | Cliente |
| `QUOTED` | `200` | El proveedor envió una cotización con precio y tiempo estimado. | Proveedor |
| `ACCEPTED` | `300` | El cliente aceptó la cotización. Se crea la intención de pago. | Cliente |
| `PROVIDER_EN_ROUTE` | `400` | El proveedor confirmó que va en camino a la ubicación del cliente. | Proveedor |
| `IN_PROGRESS` | `500` | El proveedor llegó y está ejecutando el trabajo. | Proveedor |
| `EVIDENCE_UPLOADED` | `600` | El proveedor subió fotos del antes/después como evidencia del trabajo realizado. | Proveedor |
| `COMPLETED` | `700` | El servicio finalizó satisfactoriamente. El pago fue capturado. | Cliente / Sistema |
| `CANCELLED` | `800` | La reserva fue cancelada en cualquier punto del flujo. | Cliente / Proveedor / Sistema |
| `DISPUTED` | `900` | El cliente o proveedor abrió una disputa sobre el servicio. | Cliente / Admin |

---

## 3. Transiciones de Estado — Detalle Completo

### 3.1 `[INICIO] → REQUESTED`

**Disparado por:** Cliente (desde la app móvil)
**Endpoint:** `POST /api/v1/bookings`

**Payload requerido:**
```json
{
  "categoryId": "uuid",
  "subcategoryId": "uuid | null",
  "description": "Texto libre describiendo el problema",
  "address": {
    "street": "Calle 100 #15-20",
    "neighborhood": "Chicó",
    "city": "Bogotá",
    "latitude": 4.6837,
    "longitude": -74.0432,
    "additionalInfo": "Apto 502, Torre B"
  },
  "scheduledAt": "2026-02-05T10:00:00-05:00",
  "urgency": "NORMAL | URGENT",
  "mediaIds": ["uuid"]
}
```

**Validaciones:**
- El cliente tiene un perfil completo (nombre, teléfono verificado, al menos una dirección).
- La categoría existe y está activa para el MVP de Bogotá.
- `scheduledAt` es al menos 2 horas en el futuro para `NORMAL`, o puede ser inmediato para `URGENT`.
- La ubicación está dentro del polígono de cobertura de Bogotá.
- El cliente no tiene más de 3 bookings activos simultáneamente (prevención de abuso).
- Las imágenes adjuntas (opcionales) son formatos válidos (JPEG, PNG, HEIC) y pesan menos de 10 MB cada una.

**Efectos secundarios:**
1. Se crea el registro `booking` en la base de datos con estado `REQUESTED`.
2. Se inserta el primer registro en `booking_status_history`.
3. Se ejecuta el algoritmo de **matching** para encontrar proveedores disponibles (ver sección 3.1.1).
4. Se envían notificaciones push a los proveedores candidatos.
5. Se inicia un **timeout de 30 minutos** — si ningún proveedor cotiza, el booking se cancela automáticamente y se notifica al cliente.
6. Se emite el evento `booking.requested` vía EventEmitter2.

#### 3.1.1 Algoritmo de Matching (MVP)

Para el MVP, el matching es simple:

1. Filtrar proveedores que:
   - Están verificados y activos.
   - Tienen la categoría del servicio en su perfil.
   - Están dentro de un radio de 15 km de la ubicación del cliente.
   - No tienen un booking `IN_PROGRESS` o `PROVIDER_EN_ROUTE` en ese momento.
   - No están en horario de "no disponible".
2. Ordenar por:
   - Rating promedio (descendente).
   - Distancia al cliente (ascendente).
   - Número de trabajos completados (descendente).
3. Enviar la solicitud a los **5 primeros proveedores**. El primero que cotice gana la asignación.

---

### 3.2 `REQUESTED → QUOTED`

**Disparado por:** Proveedor (desde la app móvil)
**Endpoint:** `POST /api/v1/bookings/:bookingId/quote`

**Payload requerido:**
```json
{
  "estimatedPrice": 85000,
  "estimatedDurationMinutes": 90,
  "notes": "Necesito revisar la tubería principal. Puede requerir repuesto.",
  "includesMaterials": false,
  "materialEstimate": 35000
}
```

**Validaciones:**
- El booking está en estado `REQUESTED`.
- El proveedor fue incluido en la lista de candidatos del matching.
- `estimatedPrice` está dentro de los rangos definidos para la categoría (ej. plomería: $30.000 – $500.000 COP).
- `estimatedDurationMinutes` es entre 30 y 480 (8 horas máximo por servicio).
- El proveedor no tiene otro booking aceptado que se solape con el horario.

**Efectos secundarios:**
1. Se actualiza el booking: estado `QUOTED`, se asigna `providerId`, se guardan los datos de la cotización.
2. Se cancelan las notificaciones pendientes a los otros proveedores candidatos.
3. Se notifica al cliente por push: "Tu proveedor ha enviado una cotización de $85.000 COP".
4. Se inicia un **timeout de 24 horas** — si el cliente no responde, el booking se cancela.
5. Se emite el evento `booking.quoted`.

**Nota sobre el modelo de cotización MVP:**
En el MVP solo se acepta una cotización por booking (el primer proveedor que cotiza). En versiones futuras se implementará un sistema de cotizaciones múltiples donde el cliente puede comparar varias propuestas.

---

### 3.3 `QUOTED → ACCEPTED`

**Disparado por:** Cliente (desde la app móvil)
**Endpoint:** `POST /api/v1/bookings/:bookingId/accept`

**Payload requerido:**
```json
{
  "paymentMethodId": "uuid",
  "acceptedTerms": true
}
```

**Validaciones:**
- El booking está en estado `QUOTED`.
- El `paymentMethodId` es un método de pago válido y activo del cliente (tarjeta tokenizada en MercadoPago, o PSE).
- `acceptedTerms` es `true` (el cliente acepta los términos de servicio y la política de cancelación).
- El método de pago no está expirado.

**Efectos secundarios:**
1. Se actualiza el booking a estado `ACCEPTED`.
2. **Se crea la intención de pago en MercadoPago** (payment intent / preference). El monto se **preautoriza** pero NO se captura todavía. Esto reserva los fondos en la tarjeta del cliente sin cobrar.
   - Para PSE: se genera el link de pago pero no se redirige aún.
3. Se guarda el `paymentId` de MercadoPago en la tabla `payments` con estado `AUTHORIZED`.
4. Se notifica al proveedor por push: "El cliente aceptó tu cotización. Confirma cuando vayas en camino."
5. Se emite el evento `booking.accepted`.
6. Se inicia un **timeout basado en `scheduledAt`**: si el proveedor no marca `EN_ROUTE` dentro de los 30 minutos posteriores a la hora programada, se genera una alerta al equipo de soporte.

---

### 3.4 `ACCEPTED → PROVIDER_EN_ROUTE`

**Disparado por:** Proveedor (desde la app móvil)
**Endpoint:** `POST /api/v1/bookings/:bookingId/en-route`

**Payload requerido:**
```json
{
  "currentLatitude": 4.6510,
  "currentLongitude": -74.0550,
  "estimatedArrivalMinutes": 25
}
```

**Validaciones:**
- El booking está en estado `ACCEPTED`.
- La ubicación actual del proveedor es coherente (está dentro de Bogotá).
- `estimatedArrivalMinutes` es razonable (entre 5 y 120 minutos).

**Efectos secundarios:**
1. Se actualiza el booking a estado `PROVIDER_EN_ROUTE`.
2. Se comienza a **trackear la ubicación del proveedor en tiempo real** vía Socket.io. El cliente puede ver el proveedor acercándose en el mapa.
3. Se notifica al cliente por push: "Tu proveedor va en camino. Llegada estimada: 25 minutos."
4. Se emite el evento `booking.provider_en_route`.
5. Se inicia un **timeout de no-show**: si el proveedor no marca `IN_PROGRESS` dentro de `estimatedArrivalMinutes + 30 minutos`, se ejecuta el flujo de no-show del proveedor (ver sección 5.2).

---

### 3.5 `PROVIDER_EN_ROUTE → IN_PROGRESS`

**Disparado por:** Proveedor (desde la app móvil)
**Endpoint:** `POST /api/v1/bookings/:bookingId/start`

**Payload requerido:**
```json
{
  "currentLatitude": 4.6837,
  "currentLongitude": -74.0432,
  "beforePhotos": ["mediaId-1", "mediaId-2"]
}
```

**Validaciones:**
- El booking está en estado `PROVIDER_EN_ROUTE`.
- La ubicación del proveedor está dentro de un **radio de 500 metros** de la dirección del booking (validación de proximidad para confirmar que realmente llegó).
- Se requiere **al menos 1 foto del "antes"** (estado actual del problema que va a resolver). Máximo 5 fotos.
- Las fotos deben haberse subido en los últimos 30 minutos (no se aceptan fotos viejas).

**Efectos secundarios:**
1. Se actualiza el booking a estado `IN_PROGRESS`.
2. Se registra `startedAt` con timestamp del servidor.
3. Se detiene el tracking en tiempo real de ubicación (ya llegó).
4. Se notifica al cliente por push: "El proveedor llegó y comenzó el trabajo."
5. Se emite el evento `booking.in_progress`.
6. Se guardan las referencias a las fotos del "antes" en `booking_evidence` con tipo `BEFORE`.

---

### 3.6 `IN_PROGRESS → EVIDENCE_UPLOADED`

**Disparado por:** Proveedor (desde la app móvil)
**Endpoint:** `POST /api/v1/bookings/:bookingId/upload-evidence`

**Payload requerido:**
```json
{
  "afterPhotos": ["mediaId-3", "mediaId-4"],
  "workSummary": "Se reemplazó la tubería del lavaplatos y se selló la unión. Probado sin filtraciones.",
  "actualDurationMinutes": 75,
  "additionalCosts": 0,
  "additionalCostsDescription": null
}
```

**Validaciones:**
- El booking está en estado `IN_PROGRESS`.
- Se requiere **al menos 2 fotos del "después"** (resultado del trabajo). Máximo 10 fotos.
- Las fotos deben haberse subido en los últimos 60 minutos.
- `workSummary` no puede estar vacío y debe tener al menos 20 caracteres.
- `actualDurationMinutes` debe ser mayor a 0.
- Si `additionalCosts > 0`, se requiere `additionalCostsDescription` y el monto adicional no puede superar el 30% del precio cotizado original (para montos mayores, se requiere aprobación previa del cliente vía chat).

**Efectos secundarios:**
1. Se actualiza el booking a estado `EVIDENCE_UPLOADED`.
2. Se registra `evidenceUploadedAt` con timestamp del servidor.
3. Se guardan las referencias a las fotos del "después" en `booking_evidence` con tipo `AFTER`.
4. Se notifica al cliente por push: "El proveedor terminó el trabajo. Revisa las fotos y confirma la finalización."
5. Se emite el evento `booking.evidence_uploaded`.
6. Se inicia un **timeout de auto-completado de 48 horas** — si el cliente no confirma ni disputa dentro de 48 horas, el booking se completa automáticamente.

---

### 3.7 `EVIDENCE_UPLOADED → COMPLETED`

**Disparado por:** Cliente (desde la app móvil) o Sistema (auto-complete a las 48h)
**Endpoint:** `POST /api/v1/bookings/:bookingId/complete`

**Payload (cuando lo dispara el cliente):**
```json
{
  "rating": 5,
  "comment": "Excelente trabajo, muy profesional.",
  "tip": 10000
}
```

**Payload (cuando lo dispara el sistema):**
```json
{
  "autoCompleted": true,
  "reason": "TIMEOUT_48H"
}
```

**Validaciones:**
- El booking está en estado `EVIDENCE_UPLOADED`.
- Si es el cliente: `rating` es entre 1 y 5. `comment` es opcional. `tip` es opcional y debe ser >= 0.
- Si es auto-complete: han pasado al menos 48 horas desde `evidenceUploadedAt`.

**Efectos secundarios:**
1. Se actualiza el booking a estado `COMPLETED`.
2. Se registra `completedAt` con timestamp del servidor.
3. **Se captura el pago en MercadoPago.** El monto preautorizado se cobra efectivamente al cliente. Si hay costos adicionales aprobados, se cobra el total (cotización + adicionales).
4. Si el cliente dejó propina (`tip > 0`), se crea un pago adicional por la propina.
5. Se calcula la **comisión de Tavuel** (15% del monto del servicio en MVP) y se registra en `platform_fees`.
6. Se programa la **transferencia al proveedor** (monto del servicio - comisión + propina completa).
7. Se crea el registro de `review` si el cliente proporcionó rating.
8. Se notifica al proveedor por push: "Servicio completado. Tu pago de $72.250 COP será transferido en 24-48 horas."
9. Se notifica al cliente por push: "Gracias por usar Tavuel. ¿Cómo fue tu experiencia?" (si fue auto-complete sin rating, se solicita el review).
10. Se emite el evento `booking.completed`.
11. Se actualiza el contador de trabajos completados del proveedor.
12. Se recalcula el rating promedio del proveedor si se proporcionó calificación.

---

### 3.8 `COMPLETED → DISPUTED`

**Disparado por:** Cliente (desde la app móvil)
**Endpoint:** `POST /api/v1/bookings/:bookingId/dispute`

**Payload requerido:**
```json
{
  "reason": "QUALITY | INCOMPLETE | DAMAGE | OVERCHARGE | OTHER",
  "description": "El proveedor no selló correctamente y hay una filtración.",
  "evidenceMediaIds": ["mediaId-5", "mediaId-6"]
}
```

**Validaciones:**
- El booking está en estado `COMPLETED`.
- Han pasado **menos de 72 horas** desde `completedAt` (ventana de disputa).
- `reason` es uno de los valores enumerados.
- `description` tiene al menos 30 caracteres.
- Se recomienda evidencia fotográfica pero no es obligatoria.

**Efectos secundarios:**
1. Se actualiza el booking a estado `DISPUTED`.
2. Se crea un registro en la tabla `disputes` con la información de la queja.
3. **Se congela la transferencia al proveedor** — los fondos quedan retenidos hasta que se resuelva la disputa.
4. Se notifica al proveedor por push: "El cliente ha abierto una disputa sobre tu servicio. El equipo de Tavuel revisará el caso."
5. Se notifica al equipo de soporte por email y notificación en el panel admin.
6. Se emite el evento `booking.disputed`.
7. Se crea un caso en el módulo PQRS asociado al booking.

---

### 3.9 `[CUALQUIER_ESTADO] → CANCELLED`

La cancelación es una transición especial que puede ocurrir desde múltiples estados, cada uno con reglas diferentes.

**Endpoint:** `POST /api/v1/bookings/:bookingId/cancel`

**Payload requerido:**
```json
{
  "reason": "CLIENT_CHANGED_MIND | PROVIDER_UNAVAILABLE | NO_SHOW_PROVIDER | NO_SHOW_CLIENT | TIMEOUT | EMERGENCY | ADMIN_ACTION | OTHER",
  "description": "Texto libre explicando el motivo",
  "cancelledBy": "CLIENT | PROVIDER | SYSTEM | ADMIN"
}
```

La lógica de cancelación se detalla en la sección 5.1 (Política de Cancelación).

---

### 3.10 `QUOTED → REQUESTED` (Rechazo de cotización)

**Disparado por:** Cliente (desde la app móvil)
**Endpoint:** `POST /api/v1/bookings/:bookingId/reject-quote`

**Payload requerido:**
```json
{
  "reason": "PRICE_TOO_HIGH | TIME_TOO_LONG | OTHER",
  "description": "Opcional — comentario libre"
}
```

**Validaciones:**
- El booking está en estado `QUOTED`.

**Efectos secundarios:**
1. Se revierte el booking a estado `REQUESTED`.
2. Se desvincula el proveedor anterior (`providerId` se mueve a `previousProviders[]`).
3. Se re-ejecuta el algoritmo de matching **excluyendo** al proveedor rechazado.
4. Se notifica al proveedor rechazado: "El cliente rechazó tu cotización."
5. Si no quedan proveedores candidatos, el booking se cancela automáticamente con razón `NO_PROVIDERS_AVAILABLE`.
6. Se reinicia el **timeout de 30 minutos** para la nueva ronda de matching.
7. Se permite un **máximo de 3 rondas de re-asignación**. Después de 3 rechazos, el booking se cancela.

---

### 3.11 `DISPUTED → COMPLETED` (Resolución a favor del proveedor)

**Disparado por:** Admin (desde el panel administrativo)
**Endpoint:** `POST /api/v1/admin/disputes/:disputeId/resolve`

**Payload requerido:**
```json
{
  "resolution": "PROVIDER_FAVOR",
  "adminNotes": "La evidencia fotográfica confirma que el trabajo fue completado correctamente.",
  "refundPercentage": 0
}
```

**Efectos secundarios:**
1. Se actualiza el booking de vuelta a estado `COMPLETED`.
2. Se desbloquea la transferencia al proveedor y se ejecuta el pago pendiente.
3. Se notifica al cliente: "Tu caso fue revisado y resuelto. Si necesitas más ayuda, contáctanos."
4. Se notifica al proveedor: "La disputa fue resuelta a tu favor. Tu pago será procesado."
5. Se cierra el caso PQRS asociado.

---

### 3.12 `DISPUTED → CANCELLED` (Resolución a favor del cliente)

**Disparado por:** Admin (desde el panel administrativo)
**Endpoint:** `POST /api/v1/admin/disputes/:disputeId/resolve`

**Payload requerido:**
```json
{
  "resolution": "CLIENT_FAVOR",
  "adminNotes": "El trabajo quedó incompleto. Se procede con reembolso parcial.",
  "refundPercentage": 50
}
```

**Efectos secundarios:**
1. Se actualiza el booking a estado `CANCELLED` con sub-razón `DISPUTE_RESOLVED_CLIENT_FAVOR`.
2. Se ejecuta el **reembolso** al cliente por el porcentaje indicado vía MercadoPago.
3. Se transfiere al proveedor el porcentaje restante (si aplica), menos la comisión de Tavuel.
4. Se notifica al cliente: "Se ha procesado un reembolso del 50% ($42.500 COP) a tu método de pago original."
5. Se notifica al proveedor: "La disputa fue resuelta a favor del cliente. Se aplicó un reembolso parcial."
6. Se registra un **strike** en el perfil del proveedor (ver sección 5.4).
7. Se cierra el caso PQRS asociado.

---

## 4. Diagrama de Flujo Detallado con Actores

```mermaid
stateDiagram-v2
    direction TB

    state "REQUESTED" as REQ
    state "QUOTED" as QUO
    state "ACCEPTED" as ACC
    state "PROVIDER_EN_ROUTE" as ENR
    state "IN_PROGRESS" as INP
    state "EVIDENCE_UPLOADED" as EVD
    state "COMPLETED" as COM
    state "CANCELLED" as CAN
    state "DISPUTED" as DIS

    state "Flujo Principal" as main {
        [*] --> REQ : 👤 Cliente solicita servicio
        REQ --> QUO : 🔧 Proveedor cotiza
        QUO --> ACC : 👤 Cliente acepta y autoriza pago
        ACC --> ENR : 🔧 Proveedor en camino
        ENR --> INP : 🔧 Proveedor llega + fotos "antes"
        INP --> EVD : 🔧 Proveedor sube fotos "después"
        EVD --> COM : 👤 Cliente confirma / ⏰ Auto 48h
    }

    state "Cancelaciones" as cancel {
        REQ --> CAN : ⏰ Timeout 30min / 👤 Cancela
        QUO --> CAN : ⏰ Timeout 24h
        ACC --> CAN : 👤/🔧 Cancela (penalidad)
        ENR --> CAN : 🔧 No-show
        INP --> CAN : 🛡️ Solo admin
    }

    state "Disputas" as dispute {
        INP --> DIS : 👤 Reporta problema
        EVD --> DIS : 👤 Rechaza evidencia
        COM --> DIS : 👤 Disputa (72h)
        DIS --> COM : 🛡️ Admin → proveedor
        DIS --> CAN : 🛡️ Admin → cliente (reembolso)
    }

    state "Re-asignación" as reassign {
        QUO --> REQ : 👤 Rechaza cotización (máx 3 veces)
    }
```

---

## 5. Reglas de Negocio

### 5.1 Política de Cancelación

Las penalizaciones dependen del estado del booking al momento de cancelar y de quién cancela.

#### 5.1.1 Cancelación por el Cliente

| Estado al cancelar | Tiempo antes del servicio | Penalidad | Acción |
|---------------------|--------------------------|-----------|--------|
| `REQUESTED` | N/A | **Sin costo** | Se cancela limpiamente. |
| `QUOTED` | N/A | **Sin costo** | Se cancela. El proveedor es notificado. |
| `ACCEPTED` | > 4 horas antes de `scheduledAt` | **Sin costo** | Se libera la preautorización del pago. |
| `ACCEPTED` | 2–4 horas antes de `scheduledAt` | **15% del monto cotizado** | Se cobra la penalidad. Se transfiere 10% al proveedor y 5% a Tavuel. |
| `ACCEPTED` | < 2 horas antes de `scheduledAt` | **30% del monto cotizado** | Se cobra la penalidad. Se transfiere 20% al proveedor y 10% a Tavuel. |
| `PROVIDER_EN_ROUTE` | N/A | **50% del monto cotizado** | El proveedor ya está en camino. Se cobra. 35% al proveedor, 15% a Tavuel. |
| `IN_PROGRESS` | N/A | **No permitido por el cliente** | El cliente debe esperar a que termine o abrir una disputa. |

#### 5.1.2 Cancelación por el Proveedor

| Estado al cancelar | Penalidad | Acción |
|---------------------|-----------|--------|
| `QUOTED` | **1 strike** | Se desvincula y el booking vuelve a `REQUESTED` para re-matching. |
| `ACCEPTED` | **2 strikes + suspensión temporal 24h** | Se libera el pago del cliente. Re-matching automático. |
| `PROVIDER_EN_ROUTE` | **3 strikes + suspensión 48h** | Se libera el pago del cliente. Re-matching automático. Se envía disculpa al cliente. |
| `IN_PROGRESS` | **Caso especial** — ver sección 5.3. | Evaluación manual por admin. |

#### 5.1.3 Cancelación por Timeout del Sistema

| Situación | Timeout | Acción |
|-----------|---------|--------|
| Nadie cotiza un booking `REQUESTED` | 30 minutos | Booking cancelado. Se notifica al cliente: "No encontramos proveedores disponibles. Intenta de nuevo más tarde." |
| Cliente no responde a cotización `QUOTED` | 24 horas | Booking cancelado. Se libera al proveedor. |
| Proveedor no marca `EN_ROUTE` después de `scheduledAt` | `scheduledAt` + 30 min | Se genera alerta a soporte. A los 60 min se cancela y aplica penalidad de no-show. |
| Proveedor marca `EN_ROUTE` pero no llega | `estimatedArrival` + 30 min | Se ejecuta flujo de no-show (sección 5.2). |

---

### 5.2 No-Show del Proveedor

El no-show del proveedor es un caso grave que afecta la confianza en la plataforma.

**Definición:** Un proveedor tiene un no-show cuando:
- Aceptó una cotización pero no marcó `EN_ROUTE` dentro de los 60 minutos posteriores a `scheduledAt`.
- Marcó `EN_ROUTE` pero no marcó `IN_PROGRESS` dentro de `estimatedArrivalMinutes + 30 minutos`.

**Flujo de no-show:**

```mermaid
flowchart TD
    A[Timeout de arribo expirado] --> B{¿El proveedor respondió a la alerta?}
    B -->|Sí, pide 15 min más| C[Se extiende timeout 15 min una sola vez]
    B -->|No responde en 10 min| D[Se marca como NO-SHOW]
    C --> E{¿Llegó en el tiempo extendido?}
    E -->|Sí| F[Continúa flujo normal → IN_PROGRESS]
    E -->|No| D
    D --> G[Booking se cancela automáticamente]
    G --> H[Se libera preautorización del cliente]
    G --> I[Se aplican 3 strikes al proveedor]
    G --> J[Se suspende proveedor 48h]
    G --> K[Se intenta re-matching con otro proveedor]
    K --> L{¿Hay proveedor disponible?}
    L -->|Sí| M[Nuevo booking REQUESTED automático]
    L -->|No| N[Se notifica al cliente y se cancela definitivamente]
```

**Consecuencias para el proveedor:**
- 3 strikes acumulados.
- Suspensión temporal de 48 horas.
- Acumulación: 3 no-shows en 30 días = suspensión de 15 días. 5 no-shows en 60 días = desactivación permanente (requiere revisión manual para reactivar).

---

### 5.3 Cancelación del Proveedor Durante el Trabajo (IN_PROGRESS)

Este es un caso excepcional que requiere intervención:

**Escenarios válidos:**
- Emergencia personal del proveedor (accidente, enfermedad).
- Problema técnico que excede su capacidad (ej. daño estructural que requiere ingeniero).
- Condiciones inseguras en la ubicación.

**Flujo:**
1. El proveedor solicita cancelación desde la app indicando el motivo.
2. El sistema **NO cancela automáticamente** — crea una alerta prioritaria para el equipo de soporte.
3. Un admin revisa el caso y decide:
   - Si es emergencia legítima: se cancela sin penalidad. Se reembolsa al cliente. Se ofrece re-matching.
   - Si no tiene justificación: se cancela con penalidad máxima (3 strikes + suspensión 7 días). Se reembolsa al cliente.
4. En ambos casos, si el proveedor comenzó trabajo parcial, el admin puede autorizar un pago parcial proporcional al trabajo realizado.

---

### 5.4 Sistema de Strikes

Los strikes son el mecanismo de control de calidad para proveedores.

| Acción | Strikes |
|--------|---------|
| Cancelar booking en estado `QUOTED` | 1 |
| Cancelar booking en estado `ACCEPTED` | 2 |
| Cancelar booking en estado `PROVIDER_EN_ROUTE` | 3 |
| No-show | 3 |
| Disputa resuelta a favor del cliente | 2 |
| Rating <= 2 estrellas | 1 |

**Consecuencias acumuladas:**

| Strikes acumulados (90 días) | Consecuencia |
|-------------------------------|-------------|
| 3 | Advertencia por notificación. |
| 5 | Suspensión temporal de 48 horas. |
| 8 | Suspensión temporal de 7 días. |
| 12 | Desactivación de cuenta. Revisión manual requerida para reactivar. |
| 15+ | Baneo permanente de la plataforma. |

Los strikes expiran después de 90 días si no se acumulan nuevos.

---

### 5.5 No-Show del Cliente

**Definición:** El proveedor llega a la ubicación, confirma proximidad GPS, pero el cliente no está disponible (no abre la puerta, no responde llamadas).

**Flujo:**
1. El proveedor marca "Cliente no disponible" desde la app.
2. El sistema envía push + SMS al cliente: "Tu proveedor llegó. Tienes 15 minutos para responder."
3. El proveedor debe esperar **15 minutos** y tomar una foto como evidencia de que se presentó en la dirección.
4. Si el cliente no responde en 15 minutos:
   - El booking se cancela con motivo `NO_SHOW_CLIENT`.
   - Se cobra al cliente el **50% del monto cotizado** como compensación al proveedor.
   - Se transfiere: 35% al proveedor, 15% a Tavuel.
5. Si el cliente responde dentro de los 15 minutos, el flujo continúa normalmente.

---

## 6. Requisitos de Evidencia Fotográfica

La evidencia fotográfica es un pilar fundamental de confianza en Tavuel. Protege tanto al cliente como al proveedor en caso de disputas.

### 6.1 Fotos del "Antes" (al iniciar el trabajo)

| Campo | Requisito |
|-------|-----------|
| **Cantidad mínima** | 1 foto |
| **Cantidad máxima** | 5 fotos |
| **Momento** | Al marcar `IN_PROGRESS` |
| **Contenido esperado** | Estado actual del problema antes de intervenir |
| **Formatos** | JPEG, PNG, HEIC |
| **Tamaño máximo** | 10 MB por foto |
| **Metadatos requeridos** | GPS (del EXIF o proporcionado por la app), timestamp |
| **Frescura** | Subidas en los últimos 30 minutos |

### 6.2 Fotos del "Después" (al completar el trabajo)

| Campo | Requisito |
|-------|-----------|
| **Cantidad mínima** | 2 fotos |
| **Cantidad máxima** | 10 fotos |
| **Momento** | Al marcar `EVIDENCE_UPLOADED` |
| **Contenido esperado** | Resultado del trabajo finalizado |
| **Formatos** | JPEG, PNG, HEIC |
| **Tamaño máximo** | 10 MB por foto |
| **Metadatos requeridos** | GPS, timestamp |
| **Frescura** | Subidas en los últimos 60 minutos |

### 6.3 Almacenamiento

- Las fotos se suben vía el módulo `media` a **AWS S3** (MinIO en desarrollo local).
- Se almacenan en el bucket `tavuel-evidence` con la ruta: `bookings/{bookingId}/{before|after}/{mediaId}.jpg`.
- Se generan thumbnails automáticos (200x200) para listados vía Bull queue.
- Las fotos de evidencia se retienen por **1 año** después de la finalización del booking (política de retención para disputas legales).
- Las URLs de acceso son **presigned URLs** con expiración de 1 hora para proteger la privacidad.

### 6.4 Validaciones Técnicas

- El módulo `media` valida que el archivo sea realmente una imagen (magic bytes, no solo extensión).
- Se ejecuta un resize automático si la imagen excede 4096x4096 px para optimizar almacenamiento.
- Se strippean metadatos EXIF sensibles (modelo de dispositivo, etc.) pero se conservan GPS y timestamp.
- En el MVP no se implementa detección automática de calidad de imagen, pero se planea para v2 (ML para verificar que las fotos muestren el trabajo real).

---

## 7. Integración con Pagos

### 7.1 Flujo de Pago por Estado

```mermaid
flowchart LR
    A["ACCEPTED<br/>──────────<br/>Preautorización<br/>MercadoPago"] --> B["PROVIDER_EN_ROUTE<br/>──────────<br/>Fondos reservados<br/>No cobrado aún"]
    B --> C["IN_PROGRESS<br/>──────────<br/>Fondos reservados<br/>No cobrado aún"]
    C --> D["EVIDENCE_UPLOADED<br/>──────────<br/>Fondos reservados<br/>Pendiente confirmación"]
    D --> E["COMPLETED<br/>──────────<br/>Captura del pago<br/>Cobro efectivo"]
    E --> F["Pago distribuido<br/>──────────<br/>85% proveedor<br/>15% Tavuel"]
```

### 7.2 Estados del Pago

| Estado del Booking | Estado del Pago | Descripción |
|-------------------|-----------------|-------------|
| `REQUESTED` | Sin pago | No existe intención de pago todavía. |
| `QUOTED` | Sin pago | El cliente aún no ha aceptado. |
| `ACCEPTED` | `AUTHORIZED` | Preautorización creada en MercadoPago. Fondos reservados en la tarjeta del cliente. |
| `PROVIDER_EN_ROUTE` | `AUTHORIZED` | Sin cambio. Fondos siguen reservados. |
| `IN_PROGRESS` | `AUTHORIZED` | Sin cambio. |
| `EVIDENCE_UPLOADED` | `AUTHORIZED` | Sin cambio. Esperando confirmación del cliente. |
| `COMPLETED` | `CAPTURED` | El pago se captura (cobra) efectivamente. |
| `CANCELLED` (antes de `ACCEPTED`) | Sin pago | No había pago que liberar. |
| `CANCELLED` (después de `ACCEPTED`) | `RELEASED` / `PARTIALLY_CAPTURED` | Se libera la preautorización o se cobra penalidad parcial según política. |
| `DISPUTED` | `FROZEN` | El pago está capturado pero la transferencia al proveedor está congelada. |

### 7.3 Distribución del Pago (al completar)

**Ejemplo:** Servicio de plomería cotizado en $85.000 COP, propina de $10.000 COP.

| Concepto | Monto | Destinatario |
|----------|-------|-------------|
| Servicio total | $85.000 | — |
| Comisión Tavuel (15%) | $12.750 | Tavuel |
| Pago al proveedor | $72.250 | Proveedor |
| Propina (100%) | $10.000 | Proveedor |
| **Total cobrado al cliente** | **$95.000** | — |
| **Total recibido por el proveedor** | **$82.250** | — |
| **Ingreso Tavuel** | **$12.750** | — |

### 7.4 Timing de Transferencias

- **Captura del pago:** Inmediata al marcar `COMPLETED`.
- **Transferencia al proveedor:** 24–48 horas hábiles después de `COMPLETED` (para cubrir la ventana de disputa inicial y procesamiento bancario).
- **Preautorizaciones expiran** automáticamente en MercadoPago después de **7 días**. Si un booking no se completa en 7 días, se debe renovar la preautorización o cancelar el booking.

### 7.5 Reembolsos

| Escenario | Tipo de reembolso | Tiempo de procesamiento |
|-----------|-------------------|------------------------|
| Cancelación sin penalidad | Liberación de preautorización (instantáneo, no es un cobro) | Inmediato |
| Cancelación con penalidad parcial | Captura parcial + liberación del resto | 1-3 días hábiles |
| Disputa resuelta a favor del cliente (reembolso total) | Refund completo vía MercadoPago | 5-10 días hábiles |
| Disputa resuelta con reembolso parcial | Refund parcial vía MercadoPago | 5-10 días hábiles |

---

## 8. Notificaciones por Estado

### 8.1 Matriz de Notificaciones

| Transición | Destinatario | Canal | Mensaje |
|-----------|-------------|-------|---------|
| → `REQUESTED` | Proveedores candidatos | Push | "Nueva solicitud de {categoría} en {barrio}. ¡Cotiza ahora!" |
| → `QUOTED` | Cliente | Push | "{nombreProveedor} envió una cotización de ${monto} COP. Revísala." |
| → `ACCEPTED` | Proveedor | Push | "¡{nombreCliente} aceptó tu cotización! Confirma cuando vayas en camino." |
| → `ACCEPTED` | Cliente | Push | "Cotización aceptada. Tu proveedor confirmará cuando esté en camino." |
| → `PROVIDER_EN_ROUTE` | Cliente | Push + SMS | "Tu proveedor va en camino. Llegada estimada: {minutos} min." |
| → `IN_PROGRESS` | Cliente | Push | "El proveedor llegó y comenzó el trabajo." |
| → `EVIDENCE_UPLOADED` | Cliente | Push | "Tu proveedor terminó. Revisa las fotos y confirma." |
| → `COMPLETED` | Proveedor | Push | "Servicio completado. Recibirás ${montoProveedor} COP en 24-48h." |
| → `COMPLETED` | Cliente | Push | "Servicio completado. ¡Gracias por usar Tavuel!" |
| → `CANCELLED` (por cliente) | Proveedor | Push | "El cliente canceló la reserva de {categoría}." |
| → `CANCELLED` (por proveedor) | Cliente | Push | "Tu proveedor canceló. Estamos buscando otro proveedor para ti." |
| → `CANCELLED` (timeout) | Cliente | Push | "No encontramos proveedores disponibles. Intenta más tarde." |
| → `DISPUTED` | Proveedor | Push | "El cliente abrió una disputa. El equipo de Tavuel revisará el caso." |
| → `DISPUTED` | Admin | Email + Panel | "Nueva disputa en booking #{bookingId}. Prioridad: Alta." |
| Disputa resuelta | Cliente + Proveedor | Push | "Tu caso fue revisado y resuelto. Revisa los detalles." |
| No-show proveedor | Cliente | Push + SMS | "Tu proveedor no llegó. Estamos buscando una solución." |
| No-show cliente | Proveedor | Push | "El cliente no está disponible. Espera 15 min antes de marcar no-show." |
| Recordatorio | Cliente | Push | "Recuerda que mañana tienes un servicio de {categoría} a las {hora}." |
| Recordatorio | Proveedor | Push | "Mañana tienes un servicio en {barrio} a las {hora}. ¡No olvides confirmar!" |

### 8.2 Canales de Notificación

| Canal | Tecnología | Cuándo se usa |
|-------|-----------|---------------|
| **Push** | Firebase Cloud Messaging (FCM) | Todas las transiciones de estado. Canal principal. |
| **SMS** | Proveedor por definir (Twilio o local) | Eventos críticos: proveedor en camino, no-show, cancelación post-aceptación. Fallback cuando el usuario no tiene la app abierta. |
| **Email** | SendGrid o SES | Resúmenes de servicio completado, facturas, disputas. No urgente. |
| **In-App** | Socket.io | Actualizaciones en tiempo real cuando la app está abierta (ubicación del proveedor, cambios de estado). |
| **Panel Admin** | WebSocket + notificación visual | Disputas nuevas, no-shows, alertas de soporte. |

### 8.3 Recordatorios Programados

| Tipo | Timing | Destinatario |
|------|--------|-------------|
| Recordatorio 24h antes | 24 horas antes de `scheduledAt` | Cliente + Proveedor |
| Recordatorio 2h antes | 2 horas antes de `scheduledAt` | Cliente + Proveedor |
| Recordatorio de review | 2 horas después de `COMPLETED` (si no dejó review) | Cliente |
| Recordatorio de confirmación | 24h después de `EVIDENCE_UPLOADED` (si no confirmó) | Cliente |

---

## 9. Casos Borde y Manejo de Excepciones

### 9.1 Fallo en la Preautorización de Pago

**Escenario:** El cliente acepta la cotización, pero MercadoPago rechaza la preautorización (fondos insuficientes, tarjeta bloqueada).

**Manejo:**
1. El booking **no** avanza a `ACCEPTED`. Se queda en `QUOTED`.
2. Se notifica al cliente: "No pudimos procesar tu pago. Verifica tu método de pago e intenta de nuevo."
3. El cliente puede reintentar con otro método de pago (hasta 3 intentos).
4. Después de 3 intentos fallidos, se cancela el booking.
5. Se desvincula al proveedor y se le notifica.

---

### 9.2 Proveedor Cancela Después de Marcar EN_ROUTE

**Escenario:** El proveedor confirma que va en camino pero luego decide no ir.

**Manejo:**
1. Se aplican 3 strikes + suspensión 48h.
2. Se libera la preautorización del cliente.
3. Se ejecuta re-matching automático con los proveedores candidatos originales (excluyendo al cancelado).
4. Se notifica al cliente: "Tu proveedor tuvo un inconveniente. Estamos asignándote otro proveedor."
5. Si se encuentra nuevo proveedor, se crea un **nuevo booking** vinculado al original (`rebookedFromId`), y este arranca directamente en `REQUESTED` con prioridad alta.
6. Si no hay proveedor disponible, se cancela y se ofrece al cliente reprogramar con un descuento del 10%.

---

### 9.3 Pérdida de Conexión del Proveedor

**Escenario:** El proveedor pierde conexión a internet durante `PROVIDER_EN_ROUTE` o `IN_PROGRESS`.

**Manejo:**
- El tracking de ubicación se pausa automáticamente.
- El sistema no cancela automáticamente por pérdida de conexión — asume que el proveedor sigue en camino / trabajando.
- Si el proveedor recupera conexión, la app sincroniza automáticamente el estado.
- Los timeouts normales siguen aplicando. Si el proveedor no restaura conexión y no marca el siguiente estado dentro del timeout, se ejecuta el flujo estándar de timeout.
- Las fotos de evidencia pueden tomarse offline y subirse cuando se recupere conexión (la app las encola localmente).

---

### 9.4 Servicio que Excede el Tiempo Estimado

**Escenario:** El proveedor cotizó 90 minutos pero el trabajo toma 3 horas.

**Manejo:**
- No hay penalización automática por exceder el tiempo estimado.
- Si el proveedor excede el 200% del tiempo cotizado (ej. 3 horas en un trabajo de 90 min), el sistema envía una notificación al cliente y al proveedor: "El servicio ha excedido significativamente el tiempo estimado."
- El proveedor puede agregar costos adicionales (máximo 30% del precio original) al subir evidencia, justificando el tiempo extra.
- Si requiere cobrar más del 30%, debe coordinar con el cliente vía chat in-app y obtener aprobación explícita antes de subir evidencia.

---

### 9.5 Cliente Intenta Pagar en Efectivo Fuera de la Plataforma

**Escenario:** El proveedor y el cliente acuerdan un precio por fuera de Tavuel.

**Manejo (mitigación):**
- Tavuel no puede prevenir esto técnicamente al 100%, pero se mitiga con:
  - Las fotos de evidencia y la confirmación digital son obligatorias para cerrar el flujo.
  - El pago se preautoriza al aceptar la cotización — el cliente ya tiene los fondos comprometidos.
  - Términos de servicio prohíben acuerdos por fuera. Violación puede resultar en suspensión.
  - Proveedores con patrón de bookings cancelados después de `ACCEPTED` son flaggeados para revisión.

---

### 9.6 Disputa Después de Auto-Complete (48h)

**Escenario:** El booking se auto-completó porque el cliente no respondió en 48h, pero luego el cliente tiene un reclamo.

**Manejo:**
- El cliente tiene **72 horas adicionales** después del auto-complete para abrir una disputa (total: hasta 120h = 5 días desde que el proveedor subió evidencia).
- Si han pasado más de 72h desde el `COMPLETED`, el cliente no puede abrir disputa desde la app, pero puede contactar soporte vía PQRS.
- Casos excepcionales (daño grave descubierto después) pueden ser manejados manualmente por admin sin límite de tiempo.

---

### 9.7 Booking Programado para un Día Festivo

**Escenario:** El cliente programa un servicio para un domingo o festivo.

**Manejo:**
- Tavuel permite servicios los 7 días de la semana, incluyendo festivos.
- El sistema muestra una nota: "Este servicio está programado para {domingo/festivo}. La disponibilidad de proveedores puede ser limitada."
- En el MVP no se aplica recargo por festivos. Para v2 se evaluará implementar tarifa diferencial.
- Los timeouts de matching son los mismos independientemente del día.

---

### 9.8 Múltiples Dispositivos del Mismo Usuario

**Escenario:** El cliente acepta una cotización desde dos dispositivos simultáneamente.

**Manejo:**
- Las transiciones de estado usan **optimistic locking** con version number en la base de datos.
- La primera solicitud que llegue al servidor gana. La segunda recibe un error `409 Conflict` con mensaje: "Este booking ya fue actualizado."
- Socket.io sincroniza el estado real a todos los dispositivos del usuario en tiempo real.

---

## 10. Modelo de Datos Relacionado

### 10.1 Tabla `bookings`

```sql
CREATE TABLE bookings (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    booking_number  VARCHAR(12) UNIQUE NOT NULL,  -- TAV-XXXXXX formato legible
    client_id       UUID NOT NULL REFERENCES users(id),
    provider_id     UUID REFERENCES providers(id),
    category_id     UUID NOT NULL REFERENCES service_categories(id),
    subcategory_id  UUID REFERENCES service_subcategories(id),

    -- Estado
    status          VARCHAR(30) NOT NULL DEFAULT 'REQUESTED',
    version         INTEGER NOT NULL DEFAULT 1,  -- Optimistic locking

    -- Descripción
    description     TEXT NOT NULL,
    urgency         VARCHAR(10) NOT NULL DEFAULT 'NORMAL',  -- NORMAL, URGENT

    -- Ubicación
    address_street          VARCHAR(255) NOT NULL,
    address_neighborhood    VARCHAR(100),
    address_city            VARCHAR(50) NOT NULL DEFAULT 'Bogotá',
    address_latitude        DECIMAL(10, 8) NOT NULL,
    address_longitude       DECIMAL(11, 8) NOT NULL,
    address_additional_info TEXT,

    -- Programación
    scheduled_at    TIMESTAMPTZ NOT NULL,

    -- Cotización
    estimated_price             INTEGER,           -- En pesos colombianos (sin decimales)
    estimated_duration_minutes  INTEGER,
    includes_materials          BOOLEAN DEFAULT false,
    material_estimate           INTEGER DEFAULT 0,
    quote_notes                 TEXT,

    -- Ejecución
    actual_duration_minutes     INTEGER,
    additional_costs            INTEGER DEFAULT 0,
    additional_costs_description TEXT,
    work_summary                TEXT,

    -- Timestamps de cada estado
    quoted_at               TIMESTAMPTZ,
    accepted_at             TIMESTAMPTZ,
    en_route_at             TIMESTAMPTZ,
    started_at              TIMESTAMPTZ,
    evidence_uploaded_at    TIMESTAMPTZ,
    completed_at            TIMESTAMPTZ,
    cancelled_at            TIMESTAMPTZ,

    -- Cancelación
    cancellation_reason     VARCHAR(50),
    cancellation_description TEXT,
    cancelled_by            VARCHAR(20),  -- CLIENT, PROVIDER, SYSTEM, ADMIN

    -- Re-asignación
    rebooked_from_id        UUID REFERENCES bookings(id),
    previous_providers      UUID[] DEFAULT '{}',
    reassignment_count      INTEGER DEFAULT 0,

    -- Pago
    payment_id              UUID REFERENCES payments(id),

    -- Auditoría
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_bookings_client_id ON bookings(client_id);
CREATE INDEX idx_bookings_provider_id ON bookings(provider_id);
CREATE INDEX idx_bookings_status ON bookings(status);
CREATE INDEX idx_bookings_scheduled_at ON bookings(scheduled_at);
CREATE INDEX idx_bookings_created_at ON bookings(created_at);
```

### 10.2 Tabla `booking_status_history`

```sql
CREATE TABLE booking_status_history (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    booking_id  UUID NOT NULL REFERENCES bookings(id),
    from_status VARCHAR(30),       -- NULL para la creación inicial
    to_status   VARCHAR(30) NOT NULL,
    changed_by  VARCHAR(20) NOT NULL,  -- CLIENT, PROVIDER, SYSTEM, ADMIN
    actor_id    UUID,                   -- ID del usuario que hizo el cambio
    reason      TEXT,
    metadata    JSONB DEFAULT '{}',     -- Datos adicionales según la transición
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_booking_status_history_booking_id ON booking_status_history(booking_id);
```

### 10.3 Tabla `booking_evidence`

```sql
CREATE TABLE booking_evidence (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    booking_id  UUID NOT NULL REFERENCES bookings(id),
    media_id    UUID NOT NULL REFERENCES media(id),
    type        VARCHAR(10) NOT NULL,  -- BEFORE, AFTER
    uploaded_by UUID NOT NULL REFERENCES users(id),
    latitude    DECIMAL(10, 8),
    longitude   DECIMAL(11, 8),
    captured_at TIMESTAMPTZ,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_booking_evidence_booking_id ON booking_evidence(booking_id);
```

---

## 11. Eventos Emitidos (EventEmitter2)

Cada transición de estado emite un evento que otros módulos pueden escuchar de forma desacoplada.

| Evento | Payload clave | Consumidores |
|--------|--------------|-------------|
| `booking.requested` | `bookingId`, `categoryId`, `location` | `notifications` (push a proveedores), `matching` (buscar proveedores) |
| `booking.quoted` | `bookingId`, `providerId`, `price` | `notifications` (push al cliente) |
| `booking.accepted` | `bookingId`, `providerId`, `clientId`, `amount` | `payments` (crear preautorización), `notifications` |
| `booking.provider_en_route` | `bookingId`, `providerLocation`, `eta` | `notifications` (push + SMS al cliente), `realtime` (iniciar tracking) |
| `booking.in_progress` | `bookingId`, `startedAt`, `beforePhotos` | `notifications`, `realtime` (detener tracking) |
| `booking.evidence_uploaded` | `bookingId`, `afterPhotos`, `workSummary` | `notifications`, `scheduler` (programar auto-complete 48h) |
| `booking.completed` | `bookingId`, `amount`, `tip`, `rating` | `payments` (capturar pago), `reviews` (crear review), `notifications`, `providers` (actualizar stats) |
| `booking.cancelled` | `bookingId`, `reason`, `cancelledBy`, `penalty` | `payments` (liberar/capturar parcial), `notifications`, `providers` (aplicar strikes) |
| `booking.disputed` | `bookingId`, `disputeReason` | `payments` (congelar transferencia), `pqrs` (crear caso), `notifications`, `admin` (alerta) |
| `booking.dispute_resolved` | `bookingId`, `resolution`, `refundPercentage` | `payments` (reembolso o liberar fondos), `notifications`, `providers` (strikes si aplica) |

---

## 12. Timeouts y Jobs Programados (Bull Queues)

| Job | Queue | Delay | Acción |
|-----|-------|-------|--------|
| `booking:matching-timeout` | `bookings` | 30 min | Si booking sigue en `REQUESTED`, cancelar con razón `NO_PROVIDERS`. |
| `booking:quote-response-timeout` | `bookings` | 24 horas | Si booking sigue en `QUOTED`, cancelar con razón `CLIENT_NO_RESPONSE`. |
| `booking:en-route-timeout` | `bookings` | Dinámico (`scheduledAt` + 60 min) | Si booking sigue en `ACCEPTED`, ejecutar flujo no-show proveedor. |
| `booking:arrival-timeout` | `bookings` | Dinámico (`estimatedArrival` + 30 min) | Si booking sigue en `PROVIDER_EN_ROUTE`, ejecutar flujo no-show proveedor. |
| `booking:auto-complete` | `bookings` | 48 horas | Si booking sigue en `EVIDENCE_UPLOADED`, marcar como `COMPLETED`. |
| `booking:preauth-expiry-warning` | `payments` | 6 días | Si la preautorización tiene 6 días, alertar a admin para renovar o cancelar. |
| `booking:reminder-24h` | `notifications` | `scheduledAt` - 24h | Enviar recordatorio a cliente y proveedor. |
| `booking:reminder-2h` | `notifications` | `scheduledAt` - 2h | Enviar recordatorio a cliente y proveedor. |
| `booking:review-reminder` | `notifications` | `completedAt` + 2h | Si el cliente no dejó review, enviar recordatorio. |

Todos los jobs son **idempotentes**: si el booking ya cambió de estado cuando el job se ejecuta, el job simplemente no hace nada y se marca como completado.

---

## 13. Consideraciones de Seguridad

- **Autorización:** Cada endpoint valida que el actor (cliente, proveedor, admin) tiene permiso para ejecutar esa transición en ese booking específico. Un cliente no puede completar el booking de otro cliente. Un proveedor no puede cotizar un booking que no le fue asignado.
- **Rate limiting:** Máximo 10 solicitudes de booking por cliente por hora (prevención de spam).
- **Validación de ubicación:** La verificación de proximidad GPS al marcar `IN_PROGRESS` previene que un proveedor marque inicio sin estar físicamente en la ubicación.
- **Fotos inalterables:** Una vez subidas, las fotos de evidencia no pueden ser eliminadas ni reemplazadas. Solo se pueden agregar fotos adicionales.
- **Auditoría completa:** Cada cambio de estado queda registrado con actor, timestamp y motivo. Este log es inmutable y accesible por admins para resolver disputas.
- **Preautorización segura:** Los datos de tarjeta nunca tocan los servidores de Tavuel. Todo se maneja via tokens de MercadoPago (PCI DSS compliance delegado).

---

## 14. Métricas y KPIs del Booking

El módulo de bookings emite métricas para monitoreo operativo:

| Métrica | Descripción | Alerta si |
|---------|-------------|-----------|
| `booking.requested.count` | Bookings creados por hora | < 5 en horario pico (posible problema técnico) |
| `booking.completion_rate` | % de bookings que llegan a `COMPLETED` | < 70% |
| `booking.avg_time_to_quote` | Tiempo promedio desde `REQUESTED` hasta `QUOTED` | > 15 minutos |
| `booking.avg_time_to_complete` | Tiempo promedio del ciclo completo | > 48 horas |
| `booking.cancellation_rate` | % de bookings cancelados | > 30% |
| `booking.no_show_rate` | % de no-shows (cliente + proveedor) | > 5% |
| `booking.dispute_rate` | % de bookings disputados | > 3% |
| `booking.timeout_cancellation_rate` | % cancelados por timeout (sin proveedor) | > 20% |

---

## 15. Resumen de Flujo Happy Path

Para referencia rápida, el flujo exitoso completo sin interrupciones:

```
1. Cliente abre la app → elige categoría → describe problema → selecciona dirección → elige horario → envía solicitud
2. Sistema busca proveedores → envía push a candidatos
3. Proveedor recibe notificación → revisa detalles → envía cotización ($85.000, 90 min)
4. Cliente recibe cotización → revisa precio y perfil del proveedor → acepta → autoriza pago
5. MercadoPago preautoriza $85.000 en la tarjeta del cliente
6. Día del servicio: proveedor marca "voy en camino" → cliente ve al proveedor acercándose en el mapa
7. Proveedor llega → toma fotos del problema → marca inicio del trabajo
8. Proveedor trabaja 75 minutos → toma fotos del resultado → sube evidencia + resumen del trabajo
9. Cliente recibe notificación → revisa fotos → confirma → califica 5 estrellas → deja propina $10.000
10. MercadoPago cobra $95.000 → Tavuel retiene $12.750 (15%) → transfiere $82.250 al proveedor en 24-48h
11. Ambos reciben confirmación → booking cerrado
```

**Tiempo total del flujo:** Desde solicitud hasta completado, el happy path para un servicio programado al día siguiente toma ~24-30 horas. Para un servicio urgente, puede completarse en 2-4 horas.
