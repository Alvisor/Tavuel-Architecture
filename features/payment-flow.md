# Flujo de Pagos — Tavuel

**Fecha:** 2026-02-01
**Estado:** Definido para MVP
**Proveedor de pagos:** MercadoPago Colombia
**Módulo backend:** `src/modules/payments/`

---

## Tabla de contenidos

1. [Visión general del modelo de pagos](#1-visión-general-del-modelo-de-pagos)
2. [Métodos de pago soportados](#2-métodos-de-pago-soportados)
3. [Ciclo de vida del pago vinculado a booking](#3-ciclo-de-vida-del-pago-vinculado-a-booking)
4. [Diagrama de secuencia completo](#4-diagrama-de-secuencia-completo)
5. [Modelo de comisiones](#5-modelo-de-comisiones)
6. [Pago a proveedores (payouts)](#6-pago-a-proveedores-payouts)
7. [Integración con MercadoPago](#7-integración-con-mercadopago)
8. [Manejo de errores](#8-manejo-de-errores)
9. [Política de reembolsos](#9-política-de-reembolsos)
10. [Consideraciones tributarias (IVA)](#10-consideraciones-tributarias-iva)
11. [Seguridad y cumplimiento PCI](#11-seguridad-y-cumplimiento-pci)
12. [Modelo de datos](#12-modelo-de-datos)
13. [Webhooks y reconciliación](#13-webhooks-y-reconciliación)

---

## 1. Visión general del modelo de pagos

Tavuel actúa como **intermediario de pagos** entre el cliente y el proveedor de servicios del hogar. El dinero no va directamente del cliente al proveedor; en su lugar, Tavuel retiene el pago hasta que el servicio se completa satisfactoriamente.

### Principios fundamentales

| Principio | Descripción |
|-----------|-------------|
| **Escrow implícito** | El pago del cliente se autoriza/captura a través de Tavuel. El proveedor recibe su pago después de la finalización del servicio. |
| **Protección al cliente** | Si el servicio no se presta o hay incumplimiento, el cliente puede recibir reembolso total o parcial. |
| **Protección al proveedor** | Una vez completado el servicio y confirmado por el cliente, el pago está garantizado. |
| **Transparencia** | Ambas partes ven el desglose: precio del servicio, comisión de Tavuel e impuestos. |
| **Sin manejo de efectivo** | Para MVP, todos los pagos son digitales. No se maneja efectivo. |

### Flujo de alto nivel

```mermaid
flowchart LR
    C[Cliente] -->|Paga| T[Tavuel<br/>Intermediario]
    T -->|Retiene hasta<br/>completar servicio| T
    T -->|Comisión| TV[Tavuel<br/>Ingresos]
    T -->|Pago neto| P[Proveedor]
```

### Por qué escrow y no pago directo

1. **Confianza:** El cliente sabe que si el proveedor no llega o hace mal el trabajo, puede recuperar su dinero.
2. **Garantía para el proveedor:** El proveedor sabe que el cliente ya pagó antes de ir al domicilio.
3. **Monetización:** Tavuel retiene su comisión antes de transferir al proveedor.
4. **Control de calidad:** El mecanismo de retención incentiva a los proveedores a prestar un buen servicio.

---

## 2. Métodos de pago soportados

### MVP (Lanzamiento Bogotá)

| Método | Tipo | Comisión MercadoPago* | Tiempo de acreditación | Notas |
|--------|------|----------------------|----------------------|-------|
| **Tarjeta de crédito** | Visa, Mastercard, Amex, Diners | 3.49% + IVA | Inmediato | Soporta autorización y captura diferida |
| **Tarjeta débito** | Visa Débito, Mastercard Débito | 3.49% + IVA | Inmediato | No soporta autorización diferida; se captura de inmediato |
| **PSE** | Transferencia bancaria | ~$3,000 COP + IVA por transacción | 1-3 días hábiles para confirmación | Redirección al banco del cliente |

*Las comisiones de MercadoPago son aproximadas y pueden variar. Verificar tarifas vigentes en [mercadopago.com.co](https://www.mercadopago.com.co).

### Fase 2 (Post-MVP)

| Método | Tipo | Estado | Notas |
|--------|------|--------|-------|
| **Nequi** | Billetera digital | Planeado | Alta adopción en Colombia, especialmente en público joven |
| **Efecty** | Pago en efectivo en punto físico | Evaluación | Complejidad: el cliente paga en tienda y hay que esperar confirmación |
| **Daviplata** | Billetera digital | Evaluación | Depende de integración MercadoPago |
| **Pagos recurrentes** | Suscripción para servicios periódicos | Evaluación | Para clientes que agendan aseo semanal, por ejemplo |

### Decisión: No efectivo en MVP

El efectivo se excluye del MVP por las siguientes razones:
- Imposibilidad de garantizar el escrow (el cliente podría no pagar al proveedor).
- Complejidad de reconciliación manual.
- Riesgo de seguridad para proveedores que manejan efectivo.
- MercadoPago cobra comisión adicional por efectivo con tiempos de acreditación de hasta 48h.

---

## 3. Ciclo de vida del pago vinculado a booking

Cada pago está atado 1:1 a un booking. No existen pagos sin booking asociado.

### Estados del pago

```mermaid
stateDiagram-v2
    [*] --> PENDING: Booking aceptado por proveedor
    PENDING --> AUTHORIZED: Cliente autoriza pago (tarjeta)
    PENDING --> PROCESSING: Cliente inicia PSE
    PROCESSING --> AUTHORIZED: Banco confirma transferencia
    PROCESSING --> FAILED: Banco rechaza o timeout
    AUTHORIZED --> CAPTURED: Servicio completado
    AUTHORIZED --> REFUNDED: Cancelación pre-servicio
    CAPTURED --> PARTIALLY_REFUNDED: Disputa parcial resuelta
    CAPTURED --> REFUNDED: Disputa total resuelta
    FAILED --> PENDING: Cliente reintenta pago
    PENDING --> EXPIRED: Timeout (30 min sin pagar)
    EXPIRED --> [*]
    REFUNDED --> [*]
    CAPTURED --> [*]
    PARTIALLY_REFUNDED --> [*]
```

### Mapeo pago <-> booking

| Estado Booking | Estado Pago | Acción |
|---------------|-------------|--------|
| `REQUESTED` | — | No hay pago aún. El cliente solicita, esperando proveedor. |
| `ACCEPTED` | `PENDING` | El proveedor acepta. Se crea el intent de pago. El cliente tiene 30 min para pagar. |
| `ACCEPTED` | `AUTHORIZED` | Cliente pagó con tarjeta. Dinero autorizado (hold) pero no capturado. |
| `ACCEPTED` | `PROCESSING` | Cliente inició PSE. Esperando confirmación del banco. |
| `CONFIRMED` | `AUTHORIZED` | Pago confirmado. Proveedor puede dirigirse al domicilio. |
| `IN_PROGRESS` | `AUTHORIZED` | Proveedor está realizando el servicio. Dinero sigue en hold. |
| `COMPLETED` | `CAPTURED` | Servicio completado y confirmado. Se captura el pago. |
| `CANCELLED` | `REFUNDED` | Cancelación. Se reembolsa según política. |
| `DISPUTED` | `CAPTURED` | Disputa abierta. Pago capturado, pendiente de resolución. |

### Flujo detallado paso a paso

#### Paso 1: Creación del intent de pago (Booking ACCEPTED)

Cuando un proveedor acepta un booking:

1. El backend crea un registro `Payment` en estado `PENDING`.
2. Se genera una `preference` en MercadoPago con el monto total.
3. Se devuelve al cliente el `preference_id` o `init_point` (URL de pago).
4. Se inicia un timer de **30 minutos**. Si el cliente no paga, el pago pasa a `EXPIRED` y el booking se cancela automáticamente.

#### Paso 2: Cliente paga (AUTHORIZED / PROCESSING)

**Con tarjeta de crédito:**
1. El cliente ingresa datos de tarjeta en el checkout (Checkout Pro o API).
2. MercadoPago autoriza el cobro (hold en la tarjeta).
3. Webhook IPN notifica al backend: pago `authorized`.
4. Backend actualiza `Payment.status = AUTHORIZED`.
5. Backend actualiza `Booking.status = CONFIRMED`.
6. Se notifica al proveedor: "El cliente ha pagado, puedes dirigirte al domicilio".

**Con tarjeta débito:**
1. El cliente ingresa datos de tarjeta débito.
2. MercadoPago captura el pago de inmediato (no hay autorización diferida en débito).
3. Webhook IPN notifica: pago `approved`.
4. Backend actualiza `Payment.status = CAPTURED` (se salta AUTHORIZED).
5. Backend actualiza `Booking.status = CONFIRMED`.

**Con PSE:**
1. El cliente selecciona PSE y elige su banco.
2. MercadoPago redirige al portal del banco.
3. El cliente autoriza la transferencia en su banco.
4. El banco confirma (o rechaza) la transferencia.
5. MercadoPago notifica vía webhook: `approved` o `rejected`.
6. Backend actualiza estados correspondientemente.

#### Paso 3: Captura del pago (Booking COMPLETED)

Cuando el servicio se marca como completado:

1. El cliente confirma la finalización del servicio en la app (o se auto-confirma después de 24h sin respuesta).
2. Backend llama a MercadoPago API para capturar el pago autorizado (solo para tarjetas de crédito con autorización diferida).
3. MercadoPago confirma la captura.
4. Backend actualiza `Payment.status = CAPTURED`.
5. Se calcula la comisión de Tavuel y el monto neto para el proveedor.
6. Se registra el monto en la cuenta virtual del proveedor (`ProviderBalance`).

#### Paso 4: Reembolso (si aplica)

Ver sección [9. Política de reembolsos](#9-política-de-reembolsos).

---

## 4. Diagrama de secuencia completo

### Flujo principal: Pago con tarjeta de crédito (autorización + captura)

```mermaid
sequenceDiagram
    autonumber
    actor Cliente
    participant App as App Flutter
    participant Back as Backend NestJS
    participant MP as MercadoPago
    participant DB as PostgreSQL
    actor Proveedor

    Note over Cliente, Proveedor: FASE 1 — Creación del booking
    Cliente->>App: Solicita servicio (categoría, dirección, fecha)
    App->>Back: POST /bookings
    Back->>DB: Crear booking (status: REQUESTED)
    Back-->>App: Booking creado
    Back->>Proveedor: Push notification: "Nueva solicitud"

    Note over Cliente, Proveedor: FASE 2 — Proveedor acepta
    Proveedor->>Back: PATCH /bookings/:id/accept
    Back->>DB: Booking status → ACCEPTED
    Back->>MP: POST /checkout/preferences (monto, items, back_urls)
    MP-->>Back: preference_id + init_point
    Back->>DB: Crear Payment (status: PENDING, mp_preference_id)
    Back-->>App: Booking aceptado + datos de pago
    Back->>Cliente: Push: "Tu solicitud fue aceptada. Paga para confirmar."

    Note over Cliente, Proveedor: FASE 3 — Cliente paga
    Cliente->>App: Abre pantalla de pago
    App->>MP: Checkout Pro (WebView) o API tokenización
    Cliente->>MP: Ingresa datos de tarjeta
    MP->>MP: Autoriza cobro (hold en tarjeta)
    MP-->>App: Resultado: approved/rejected
    MP->>Back: Webhook IPN: payment.authorized
    Back->>DB: Payment status → AUTHORIZED
    Back->>DB: Booking status → CONFIRMED
    Back->>Proveedor: Push: "Pago confirmado. Dirígete al domicilio."
    Back->>Cliente: Push: "Pago autorizado. El proveedor va en camino."

    Note over Cliente, Proveedor: FASE 4 — Servicio en progreso
    Proveedor->>Back: PATCH /bookings/:id/start
    Back->>DB: Booking status → IN_PROGRESS
    Back->>Cliente: Push: "El proveedor ha llegado y comenzó el servicio."

    Note over Cliente, Proveedor: FASE 5 — Servicio completado + captura
    Proveedor->>Back: PATCH /bookings/:id/complete
    Back->>DB: Booking status → COMPLETED
    Back->>Cliente: Push: "Servicio completado. Confirma para liberar el pago."
    Cliente->>App: Confirma servicio completado + calificación
    App->>Back: POST /bookings/:id/confirm
    Back->>MP: POST /v1/payments/:id (capture: true)
    MP-->>Back: Payment captured
    Back->>DB: Payment status → CAPTURED
    Back->>DB: Registrar ProviderBalance (monto neto)
    Back->>Proveedor: Push: "Pago capturado. Se acreditará en tu próximo pago."
    Back->>Cliente: Push: "Gracias por usar Tavuel."
```

### Flujo alternativo: Pago con PSE

```mermaid
sequenceDiagram
    autonumber
    actor Cliente
    participant App as App Flutter
    participant Back as Backend NestJS
    participant MP as MercadoPago
    participant Banco as Banco del Cliente

    Note over Cliente, Banco: Después de que el proveedor acepta (FASE 2 del flujo principal)

    Cliente->>App: Selecciona PSE como método de pago
    App->>Back: POST /payments/:id/pse (banco seleccionado)
    Back->>MP: POST /v1/payments (payment_method: PSE, bank_id)
    MP-->>Back: redirect_url (portal del banco)
    Back->>DB: Payment status → PROCESSING
    Back-->>App: redirect_url

    App->>Cliente: Abre WebView con portal del banco
    Cliente->>Banco: Autoriza transferencia (usuario + clave + token)
    Banco-->>MP: Transferencia confirmada
    MP->>Back: Webhook IPN: payment.approved
    Back->>DB: Payment status → AUTHORIZED
    Back->>DB: Booking status → CONFIRMED
    Back->>Cliente: Push: "Pago PSE confirmado."
    Back->>App: Cierra WebView, muestra confirmación

    Note over Cliente, Banco: Si el banco rechaza
    Banco-->>MP: Transferencia rechazada
    MP->>Back: Webhook IPN: payment.rejected
    Back->>DB: Payment status → FAILED
    Back->>Cliente: Push: "Tu pago PSE fue rechazado. Intenta de nuevo."
```

### Flujo de cancelación y reembolso

```mermaid
sequenceDiagram
    autonumber
    actor Cliente
    participant App as App Flutter
    participant Back as Backend NestJS
    participant MP as MercadoPago
    participant DB as PostgreSQL

    Cliente->>App: Cancela booking
    App->>Back: PATCH /bookings/:id/cancel (reason)
    Back->>DB: Consultar Booking + Payment

    alt Pago en estado AUTHORIZED (tarjeta crédito)
        Back->>MP: POST /v1/payments/:id/refunds (amount: total)
        MP-->>Back: Refund exitoso (void de autorización)
        Back->>DB: Payment status → REFUNDED
        Note right of Back: No hay comisión de MercadoPago<br/>porque fue void, no refund
    else Pago en estado CAPTURED
        Back->>MP: POST /v1/payments/:id/refunds (amount: según política)
        MP-->>Back: Refund procesado
        Back->>DB: Payment status → REFUNDED o PARTIALLY_REFUNDED
        Back->>DB: Ajustar ProviderBalance si aplica
        Note right of Back: MercadoPago puede cobrar<br/>comisión por refund
    else Pago en estado PROCESSING (PSE pendiente)
        Back->>MP: POST /v1/payments/:id (status: cancelled)
        MP-->>Back: Payment cancelado
        Back->>DB: Payment status → CANCELLED
    end

    Back->>DB: Booking status → CANCELLED
    Back->>Cliente: Push: "Booking cancelado. Reembolso en proceso."
```

---

## 5. Modelo de comisiones

### Estructura de comisión

Tavuel cobra una comisión porcentual sobre el **precio total del servicio** que paga el cliente.

| Concepto | Valor | Notas |
|----------|-------|-------|
| **Comisión Tavuel** | 15% del precio del servicio | Negociable por categoría en el futuro |
| **IVA sobre comisión** | 19% sobre el 15% | Obligatorio en Colombia (ver sección 10) |
| **Comisión MercadoPago** | 3.49% + IVA (tarjeta) / ~$3,000 COP (PSE) | Lo asume Tavuel, no el proveedor |

### Ejemplo numérico

Un servicio de plomería con precio de **$100,000 COP**:

```
Precio del servicio:                    $100,000 COP
Comisión Tavuel (15%):                  - $15,000 COP
IVA sobre comisión (19% de $15,000):    - $2,850 COP  (Tavuel lo declara ante DIAN)
Comisión MercadoPago (3.49% + IVA):     - $4,155 COP  (asumida por Tavuel)
                                        ─────────────
Neto para el proveedor:                  $85,000 COP
Ingreso bruto Tavuel:                    $15,000 COP
Ingreso neto Tavuel (menos MP e IVA):    $7,995 COP
```

### Visibilidad para las partes

**El cliente ve:**
- Precio total del servicio: $100,000 COP
- (Opcionalmente en el futuro: desglose de "Servicio $85,000 + Tarifa Tavuel $15,000")

**El proveedor ve:**
- Precio del servicio: $100,000 COP
- Comisión Tavuel: -$15,000 COP
- Tu ganancia: $85,000 COP

### Configuración en base de datos

```typescript
// Tabla: commission_config
{
  id: uuid,
  category_id: uuid | null,  // null = aplica a todas las categorías
  percentage: 15.0,           // Porcentaje de comisión
  min_amount: 0,              // Comisión mínima en COP (para servicios muy baratos)
  effective_from: Date,
  effective_until: Date | null,
  created_at: Date,
}
```

Esto permite cambiar la comisión por categoría y en el tiempo sin tocar código.

---

## 6. Pago a proveedores (payouts)

### MVP: Transferencias manuales semanales

Para el MVP, los pagos a proveedores se hacen **manualmente** por transferencia bancaria.

#### Proceso

```mermaid
flowchart TD
    A[Servicios completados durante la semana] --> B[Lunes: Corte semanal automático]
    B --> C[Sistema genera reporte de liquidación]
    C --> D[Admin revisa en panel Tavuel-Front]
    D --> E{¿Datos bancarios correctos?}
    E -->|Sí| F[Admin ejecuta transferencia bancaria]
    E -->|No| G[Contactar proveedor para actualizar datos]
    G --> D
    F --> H[Marcar como pagado en sistema]
    H --> I[Notificar al proveedor]
```

#### Ciclo de pago

| Aspecto | Detalle |
|---------|---------|
| **Frecuencia** | Semanal (corte domingo 23:59, pago martes) |
| **Monto mínimo** | $20,000 COP (si el saldo es menor, se acumula) |
| **Método** | Transferencia bancaria (cuenta de ahorros o corriente) |
| **Datos requeridos** | Banco, tipo de cuenta, número de cuenta, titular, cédula |
| **Responsable** | Administrador de Tavuel (manual en MVP) |

#### Tabla: provider_payouts

```typescript
{
  id: uuid,
  provider_id: uuid,
  amount: Decimal,             // Monto total a pagar
  commission_deducted: Decimal, // Comisión ya descontada
  period_start: Date,          // Inicio del período (lunes)
  period_end: Date,            // Fin del período (domingo)
  status: 'PENDING' | 'PROCESSING' | 'PAID' | 'FAILED',
  bank_reference: string,      // Referencia de la transferencia
  paid_at: Date | null,
  created_at: Date,
}
```

### Fase 2: Payouts automáticos

En la evolución post-MVP se planea implementar:

1. **MercadoPago Split Payments:** Configurar marketplace con split automático donde MercadoPago envía el porcentaje correspondiente al proveedor directamente.
2. **Frecuencia diaria o por servicio:** En lugar de semanal, pagar al proveedor inmediatamente después de cada servicio completado.
3. **Wallet interna:** Los proveedores acumulan saldo y pueden solicitar retiro cuando quieran (similar a Rappi).

---

## 7. Integración con MercadoPago

### Tipo de integración

Para el MVP se usa una **integración híbrida**:

| Componente | Tipo de integración | Razón |
|------------|-------------------|-------|
| **Tarjeta de crédito/débito** | **Checkout Pro** (WebView) | Más rápido de implementar, MercadoPago maneja la UI de captura de tarjeta, menor responsabilidad PCI |
| **PSE** | **API de pagos** (server-side) | PSE requiere integración por API para manejar la redirección al banco |
| **Webhooks** | **IPN (Instant Payment Notification)** | Notificaciones asíncronas de cambio de estado |

### Por qué Checkout Pro y no API pura para tarjetas en MVP

| Criterio | Checkout Pro | API (Checkout API / Transparent) |
|----------|-------------|----------------------------------|
| Tiempo de implementación | 1-2 días | 5-7 días |
| UI de tarjeta | MercadoPago la provee | Hay que construirla |
| PCI DSS | MercadoPago maneja todo (SAQ-A) | Necesita tokenización client-side (SAQ A-EP) |
| Autorización diferida | Soportada con `auto_capture: false` | Soportada |
| UX | Redirect/WebView (menos fluido) | Integrada en la app (más fluido) |
| Fase 2 migration | Se migra a API para mejor UX | — |

**Decisión MVP:** Checkout Pro para velocidad de desarrollo y menor riesgo PCI.
**Decisión Fase 2:** Migrar a Checkout API para UX nativa en Flutter.

### Configuración de credenciales

```typescript
// Variables de entorno (NUNCA en código)
MERCADOPAGO_ACCESS_TOKEN=APP_USR-xxxx       // Token de producción
MERCADOPAGO_PUBLIC_KEY=APP_USR-xxxx          // Para tokenización client-side (futuro)
MERCADOPAGO_WEBHOOK_SECRET=xxxx              // Para validar firma de webhooks
MERCADOPAGO_SANDBOX_ACCESS_TOKEN=TEST-xxxx   // Token de sandbox
```

### Crear preferencia de pago (Checkout Pro)

```typescript
// payments.service.ts
import { MercadoPagoConfig, Preference } from 'mercadopago';

async createPaymentPreference(booking: Booking, payment: Payment) {
  const client = new MercadoPagoConfig({
    accessToken: this.configService.get('MERCADOPAGO_ACCESS_TOKEN'),
  });

  const preference = new Preference(client);

  const result = await preference.create({
    body: {
      items: [
        {
          id: booking.id,
          title: `Servicio de ${booking.category.name}`,
          description: `Proveedor: ${booking.provider.name}`,
          quantity: 1,
          unit_price: booking.price,  // Precio en COP (entero, sin decimales)
          currency_id: 'COP',
        },
      ],
      payer: {
        email: booking.client.email,
        name: booking.client.firstName,
        surname: booking.client.lastName,
      },
      back_urls: {
        success: `${APP_URL}/payments/result?status=success&booking=${booking.id}`,
        failure: `${APP_URL}/payments/result?status=failure&booking=${booking.id}`,
        pending: `${APP_URL}/payments/result?status=pending&booking=${booking.id}`,
      },
      auto_return: 'approved',
      notification_url: `${BACKEND_URL}/webhooks/mercadopago`,
      external_reference: payment.id,  // ID interno del pago para reconciliación
      statement_descriptor: 'TAVUEL',  // Nombre que aparece en el extracto bancario
      binary_mode: false,              // false permite estados pendientes (PSE)
      expires: true,
      expiration_date_from: new Date().toISOString(),
      expiration_date_to: new Date(Date.now() + 30 * 60 * 1000).toISOString(), // 30 min
      payment_methods: {
        excluded_payment_types: [
          { id: 'ticket' },   // Excluir Efecty/Baloto para MVP
          { id: 'atm' },      // Excluir cajeros
        ],
        installments: 1,       // Solo pago de contado para MVP
      },
    },
  });

  return {
    preferenceId: result.id,
    initPoint: result.init_point,       // URL para producción
    sandboxInitPoint: result.sandbox_init_point,
  };
}
```

### Flujo PSE (API directa)

PSE requiere una integración diferente porque es un flujo de redirección:

```typescript
// payments.service.ts
import { MercadoPagoConfig, Payment } from 'mercadopago';

async createPSEPayment(booking: Booking, payment: Payment, bankId: string) {
  const client = new MercadoPagoConfig({
    accessToken: this.configService.get('MERCADOPAGO_ACCESS_TOKEN'),
  });

  const mpPayment = new Payment(client);

  const result = await mpPayment.create({
    body: {
      transaction_amount: booking.price,
      description: `Servicio de ${booking.category.name} - Tavuel`,
      payment_method_id: 'pse',
      payer: {
        email: booking.client.email,
        entity_type: 'individual',
        identification: {
          type: booking.client.documentType,   // 'CC', 'CE', etc.
          number: booking.client.documentNumber,
        },
      },
      transaction_details: {
        financial_institution: bankId,  // Código del banco (ej: '1007' para Bancolombia)
      },
      callback_url: `${APP_URL}/payments/pse/callback?booking=${booking.id}`,
      notification_url: `${BACKEND_URL}/webhooks/mercadopago`,
      external_reference: payment.id,
    },
  });

  // result.transaction_details.external_resource_url = URL del banco para redirigir
  return {
    paymentId: result.id,
    redirectUrl: result.transaction_details.external_resource_url,
    status: result.status,  // 'pending' para PSE
  };
}
```

### Lista de bancos PSE

Se obtiene dinámicamente desde MercadoPago:

```typescript
async getPSEBanks(): Promise<Bank[]> {
  // GET /v1/payment_methods/search?marketplace=NONE
  // Filtrar por payment_type_id = 'bank_transfer'
  // Cachear en Redis por 24 horas
  const cacheKey = 'pse:banks';
  const cached = await this.redis.get(cacheKey);
  if (cached) return JSON.parse(cached);

  const response = await this.mercadoPagoClient.get('/v1/payment_methods');
  const pse = response.find(pm => pm.id === 'pse');
  const banks = pse.financial_institutions;

  await this.redis.set(cacheKey, JSON.stringify(banks), 'EX', 86400);
  return banks;
}
```

### Webhooks (IPN - Instant Payment Notification)

MercadoPago envía notificaciones HTTP POST al backend cuando el estado de un pago cambia.

#### Endpoint del webhook

```typescript
// webhooks.controller.ts
@Controller('webhooks')
export class WebhooksController {
  @Post('mercadopago')
  @HttpCode(200)  // MercadoPago espera 200 OK
  async handleMercadoPagoWebhook(
    @Body() body: MercadoPagoWebhookDto,
    @Headers('x-signature') signature: string,
    @Headers('x-request-id') requestId: string,
    @Query('data.id') dataId: string,
  ) {
    // 1. Validar firma HMAC del webhook
    this.webhookService.validateSignature(signature, requestId, dataId);

    // 2. Procesar según tipo de notificación
    if (body.type === 'payment') {
      await this.paymentService.handlePaymentWebhook(body.data.id);
    }

    // 3. Siempre retornar 200 (si no, MercadoPago reintenta)
    return { received: true };
  }
}
```

#### Procesamiento del webhook

```typescript
// payments.service.ts
async handlePaymentWebhook(mpPaymentId: string) {
  // 1. Consultar el pago en MercadoPago para obtener estado actual
  const mpPayment = await this.mercadoPago.getPayment(mpPaymentId);

  // 2. Buscar nuestro pago por external_reference
  const payment = await this.prisma.payment.findUnique({
    where: { id: mpPayment.external_reference },
    include: { booking: true },
  });

  if (!payment) {
    this.logger.warn(`Payment not found for MP payment ${mpPaymentId}`);
    return;
  }

  // 3. Idempotencia: si ya procesamos este estado, ignorar
  if (payment.mpStatus === mpPayment.status) {
    return;
  }

  // 4. Actualizar según estado
  switch (mpPayment.status) {
    case 'approved':
      await this.markAsAuthorized(payment, mpPayment);
      break;
    case 'rejected':
      await this.markAsFailed(payment, mpPayment);
      break;
    case 'pending':
      // PSE en proceso, no hacer nada aún
      break;
    case 'cancelled':
      await this.markAsCancelled(payment, mpPayment);
      break;
    case 'refunded':
      await this.markAsRefunded(payment, mpPayment);
      break;
  }
}
```

#### Reintentos de MercadoPago

MercadoPago reintenta los webhooks si no recibe un HTTP 200:

| Intento | Delay |
|---------|-------|
| 1 | Inmediato |
| 2 | 5 minutos |
| 3 | 45 minutos |
| 4 | 6 horas |
| 5 | 2 días |
| 6 | 4 días |

**Importante:** El procesamiento de webhooks debe ser **idempotente**. MercadoPago puede enviar el mismo webhook múltiples veces.

---

## 8. Manejo de errores

### Pagos fallidos

| Código MercadoPago | Significado | Acción en Tavuel |
|--------------------|-------------|------------------|
| `cc_rejected_call_for_authorize` | Tarjeta requiere autorización telefónica | Mostrar: "Contacta a tu banco para autorizar la compra" |
| `cc_rejected_insufficient_amount` | Fondos insuficientes | Mostrar: "Fondos insuficientes. Intenta con otro método." |
| `cc_rejected_bad_filled_card_number` | Número de tarjeta incorrecto | Mostrar: "Verifica el número de tarjeta." |
| `cc_rejected_bad_filled_date` | Fecha de vencimiento incorrecta | Mostrar: "Verifica la fecha de vencimiento." |
| `cc_rejected_bad_filled_security_code` | CVV incorrecto | Mostrar: "Verifica el código de seguridad." |
| `cc_rejected_high_risk` | Rechazado por fraude | Mostrar: "Tu pago fue rechazado. Intenta con otro método." |
| `cc_rejected_blacklist` | Tarjeta en lista negra | Mostrar: "No se puede procesar esta tarjeta." |
| `cc_rejected_max_attempts` | Máximo de intentos alcanzado | Mostrar: "Demasiados intentos. Espera 24h o usa otro método." |
| `pending_contingency` | Procesamiento pendiente | Mostrar: "Pago en proceso. Te notificaremos cuando se confirme." |

### Pagos expirados

```typescript
// Cron job que corre cada 5 minutos
@Cron('*/5 * * * *')
async expireStalePayments() {
  const expiredPayments = await this.prisma.payment.findMany({
    where: {
      status: 'PENDING',
      createdAt: {
        lt: new Date(Date.now() - 30 * 60 * 1000),  // Más de 30 min
      },
    },
    include: { booking: true },
  });

  for (const payment of expiredPayments) {
    await this.prisma.$transaction([
      this.prisma.payment.update({
        where: { id: payment.id },
        data: { status: 'EXPIRED' },
      }),
      this.prisma.booking.update({
        where: { id: payment.bookingId },
        data: { status: 'CANCELLED', cancelReason: 'PAYMENT_EXPIRED' },
      }),
    ]);

    // Notificar a ambas partes
    await this.notificationService.send(payment.booking.clientId,
      'Tu pago expiró. El booking ha sido cancelado.');
    await this.notificationService.send(payment.booking.providerId,
      'El cliente no completó el pago. El booking ha sido cancelado.');
  }
}
```

### Cobros duplicados

Para prevenir cobros duplicados se implementan las siguientes medidas:

1. **Idempotency key:** Cada creación de pago usa un `idempotency_key` único (el ID del pago interno). Si se envía dos veces, MercadoPago ignora la segunda.

2. **Validación pre-creación:** Antes de crear una preferencia/pago, verificar que no existe un pago activo para ese booking.

```typescript
async createPayment(bookingId: string) {
  // Verificar que no existe pago activo
  const existingPayment = await this.prisma.payment.findFirst({
    where: {
      bookingId,
      status: { in: ['PENDING', 'PROCESSING', 'AUTHORIZED'] },
    },
  });

  if (existingPayment) {
    throw new ConflictException(
      'Ya existe un pago activo para este booking.',
    );
  }

  // Crear pago...
}
```

3. **Reconciliación diaria:** Cron job que compara pagos en MercadoPago con pagos internos para detectar inconsistencias.

### Timeout de PSE

PSE puede tardar hasta 3 días hábiles en confirmar. El flujo de espera es:

1. Pago creado con estado `PROCESSING`.
2. Timer de 72 horas.
3. Si no llega webhook de confirmación en 72h, consultar directamente a MercadoPago API.
4. Si sigue pendiente o no existe, marcar como `FAILED` y notificar al cliente.

---

## 9. Política de reembolsos

### Reglas de reembolso según momento de cancelación

```mermaid
flowchart TD
    A[Cliente solicita cancelación] --> B{¿Estado del booking?}

    B -->|ACCEPTED<br/>Pago PENDING| C[Cancelar pago pendiente<br/>Reembolso: 100%<br/>Sin costo]
    B -->|CONFIRMED<br/>Pago AUTHORIZED| D{¿Cuánto tiempo<br/>antes del servicio?}
    B -->|IN_PROGRESS| E[No se permite cancelación<br/>del cliente.<br/>Abrir disputa/PQRS.]
    B -->|COMPLETED| F[No se permite cancelación.<br/>Abrir disputa/PQRS.]

    D -->|Más de 2 horas<br/>antes| G[Reembolso: 100%<br/>Void de autorización]
    D -->|Entre 30 min<br/>y 2 horas| H[Reembolso: 80%<br/>Penalización 20%]
    D -->|Menos de<br/>30 minutos| I[Reembolso: 50%<br/>Penalización 50%]

    style C fill:#4CAF50,color:white
    style G fill:#4CAF50,color:white
    style H fill:#FFC107,color:black
    style I fill:#FF9800,color:white
    style E fill:#F44336,color:white
    style F fill:#F44336,color:white
```

### Tabla detallada de reembolsos

| Escenario | Quién cancela | Estado booking | Reembolso al cliente | Penalización |
|-----------|--------------|---------------|---------------------|-------------|
| Cliente cancela antes de pagar | Cliente | ACCEPTED | N/A (no pagó) | Ninguna |
| Cliente cancela >2h antes del servicio | Cliente | CONFIRMED | 100% | Ninguna |
| Cliente cancela 30min-2h antes | Cliente | CONFIRMED | 80% | 20% para Tavuel (costos operativos) |
| Cliente cancela <30min antes | Cliente | CONFIRMED | 50% | 25% proveedor + 25% Tavuel |
| Proveedor cancela | Proveedor | Cualquiera | 100% | Strike al proveedor (3 strikes = suspensión) |
| Proveedor no llega | Proveedor | CONFIRMED | 100% | Strike + penalización monetaria futura |
| Servicio deficiente (disputa) | Admin | COMPLETED | 0-100% (según caso) | Caso por caso, resuelto por Admin |
| Error de cobro / duplicado | Sistema | Cualquiera | 100% | Ninguna |

### Proceso de reembolso técnico

```typescript
async processRefund(paymentId: string, percentage: number, reason: string) {
  const payment = await this.prisma.payment.findUnique({
    where: { id: paymentId },
  });

  const refundAmount = Math.round(payment.amount * (percentage / 100));

  // Llamar a MercadoPago
  const refund = await this.mercadoPago.refund.create({
    payment_id: payment.mpPaymentId,
    body: {
      amount: percentage < 100 ? refundAmount : undefined, // undefined = refund total
    },
  });

  // Actualizar estado interno
  await this.prisma.payment.update({
    where: { id: paymentId },
    data: {
      status: percentage === 100 ? 'REFUNDED' : 'PARTIALLY_REFUNDED',
      refundAmount,
      refundReason: reason,
      refundedAt: new Date(),
      mpRefundId: refund.id.toString(),
    },
  });

  // Si es refund parcial y ya se acreditó al proveedor, ajustar balance
  if (payment.status === 'CAPTURED' && percentage < 100) {
    await this.adjustProviderBalance(payment, refundAmount);
  }
}
```

### Tiempos de reembolso

| Método original | Tiempo de reembolso | Notas |
|----------------|--------------------|----|
| Tarjeta de crédito (void) | Inmediato a 48h | Si es void de autorización, generalmente inmediato |
| Tarjeta de crédito (refund) | 5-30 días hábiles | Depende del banco emisor |
| Tarjeta débito | 5-15 días hábiles | Depende del banco |
| PSE | 5-15 días hábiles | Se devuelve a la cuenta de origen |

---

## 10. Consideraciones tributarias (IVA)

### Marco legal

En Colombia, Tavuel como plataforma tecnológica de intermediación debe considerar:

1. **IVA sobre la comisión:** La comisión que Tavuel cobra es un servicio de intermediación gravado con **IVA del 19%**.
2. **El servicio del proveedor:** Los servicios del hogar pueden estar gravados o excluidos de IVA dependiendo del caso. Para proveedores persona natural en régimen simplificado (no responsable de IVA), no aplica.
3. **Retención en la fuente:** Si el proveedor es persona natural, Tavuel puede ser agente de retención dependiendo del monto.

### Facturación

| Transacción | Factura emitida por | IVA |
|-------------|-------------------|-----|
| Comisión Tavuel al proveedor | Tavuel al proveedor | 19% sobre la comisión |
| Pago del cliente por servicio | Proveedor al cliente (en el futuro) | Depende del régimen del proveedor |
| Comisión MercadoPago a Tavuel | MercadoPago a Tavuel | Incluido en la comisión de MP |

### Ejemplo con IVA

```
Servicio:                          $100,000 COP
Comisión Tavuel (15%):             $15,000 COP
  - Base gravable:                 $12,605 COP
  - IVA (19%):                     $2,395 COP
  - Total comisión con IVA:        $15,000 COP

Factura Tavuel → Proveedor:
  Concepto: Servicio de intermediación
  Subtotal: $12,605 COP
  IVA 19%:  $2,395 COP
  Total:    $15,000 COP
```

### Nota importante

> La estructura tributaria exacta debe ser validada con un **contador público colombiano** antes del lanzamiento. Las reglas pueden variar según el régimen tributario de Tavuel (responsable o no responsable de IVA), el volumen de transacciones y las actualizaciones de la normativa DIAN. Este documento presenta un modelo de referencia, no asesoría tributaria.

---

## 11. Seguridad y cumplimiento PCI

### Principio fundamental: Tavuel NUNCA almacena datos de tarjeta

```mermaid
flowchart LR
    subgraph "App Flutter (Cliente)"
        A[Cliente ingresa<br/>datos de tarjeta]
    end

    subgraph "MercadoPago"
        B[Tokenización]
        C[Procesamiento]
        D[Almacenamiento seguro<br/>PCI DSS Level 1]
    end

    subgraph "Backend Tavuel"
        E[Solo recibe:<br/>- payment_id<br/>- status<br/>- last_four_digits]
    end

    A -->|HTTPS directo| B
    B --> C
    C --> D
    C -->|Webhook| E

    style D fill:#4CAF50,color:white
    style E fill:#2196F3,color:white
```

### Datos que Tavuel SÍ almacena

| Dato | Ejemplo | Razón |
|------|---------|-------|
| `mp_payment_id` | `12345678` | Referencia para consultas y reembolsos |
| `mp_preference_id` | `123456789-abc` | Referencia de la preferencia de pago |
| `last_four_digits` | `****4532` | Para mostrar al cliente "Pagaste con tarjeta terminada en 4532" |
| `payment_method` | `visa`, `pse` | Para analytics y reportes |
| `status` | `approved` | Estado del pago |
| `status_detail` | `accredited` | Detalle del estado |

### Datos que Tavuel NUNCA almacena

- Numero completo de tarjeta (PAN)
- Fecha de vencimiento
- Codigo de seguridad (CVV/CVC)
- PIN de tarjeta debito
- Credenciales bancarias del cliente (PSE)

### Medidas de seguridad adicionales

1. **HTTPS obligatorio:** Todas las comunicaciones entre App, Backend y MercadoPago usan TLS 1.2+.

2. **Validacion de webhooks:** Cada webhook de MercadoPago se valida con firma HMAC para prevenir notificaciones falsas.

```typescript
validateSignature(xSignature: string, xRequestId: string, dataId: string): void {
  const parts = xSignature.split(',');
  const ts = parts.find(p => p.trim().startsWith('ts='))?.split('=')[1];
  const hash = parts.find(p => p.trim().startsWith('v1='))?.split('=')[1];

  const manifest = `id:${dataId};request-id:${xRequestId};ts:${ts};`;
  const expectedHash = createHmac('sha256', this.webhookSecret)
    .update(manifest)
    .digest('hex');

  if (hash !== expectedHash) {
    throw new UnauthorizedException('Invalid webhook signature');
  }
}
```

3. **Rate limiting en endpoints de pago:** Limitar intentos de pago por IP y por usuario para prevenir ataques de enumeracion de tarjetas.

```typescript
@Throttle({ default: { ttl: 60000, limit: 5 } })  // 5 intentos por minuto
@Post('payments')
async createPayment() { ... }
```

4. **Logs de auditoría:** Cada operación de pago se registra con timestamp, usuario, IP y resultado.

5. **Acceso restringido:** Solo el módulo de pagos tiene acceso a las credenciales de MercadoPago. Otros módulos interactúan a través del `PaymentsService`.

6. **Ambiente de sandbox:** Desarrollo y staging usan credenciales de prueba de MercadoPago. Las credenciales de producción solo existen en el servidor de producción.

---

## 12. Modelo de datos

### Diagrama entidad-relación (módulo de pagos)

```mermaid
erDiagram
    BOOKING ||--|| PAYMENT : tiene
    PAYMENT ||--o{ PAYMENT_EVENT : registra
    PAYMENT ||--o{ REFUND : puede_tener
    PROVIDER ||--o{ PROVIDER_BALANCE : acumula
    PROVIDER_BALANCE }o--|| PAYMENT : originado_por
    PROVIDER ||--o{ PROVIDER_PAYOUT : recibe
    PROVIDER_PAYOUT ||--o{ PROVIDER_BALANCE : liquida

    BOOKING {
        uuid id PK
        uuid client_id FK
        uuid provider_id FK
        string status
        decimal price
        datetime scheduled_at
    }

    PAYMENT {
        uuid id PK
        uuid booking_id FK
        string status
        decimal amount
        string currency
        string payment_method
        string mp_payment_id
        string mp_preference_id
        string mp_status
        string mp_status_detail
        string last_four_digits
        string external_reference
        decimal commission_amount
        decimal provider_net_amount
        decimal refund_amount
        string refund_reason
        string mp_refund_id
        datetime authorized_at
        datetime captured_at
        datetime refunded_at
        datetime expired_at
        datetime created_at
        datetime updated_at
    }

    PAYMENT_EVENT {
        uuid id PK
        uuid payment_id FK
        string event_type
        string old_status
        string new_status
        jsonb mp_raw_data
        string source
        datetime created_at
    }

    REFUND {
        uuid id PK
        uuid payment_id FK
        decimal amount
        string reason
        string status
        string mp_refund_id
        string initiated_by
        datetime created_at
    }

    PROVIDER_BALANCE {
        uuid id PK
        uuid provider_id FK
        uuid payment_id FK
        decimal amount
        string type
        string description
        datetime created_at
    }

    PROVIDER_PAYOUT {
        uuid id PK
        uuid provider_id FK
        decimal amount
        string status
        date period_start
        date period_end
        string bank_reference
        datetime paid_at
        datetime created_at
    }
```

### Tabla PAYMENT_EVENT (audit log)

Cada cambio de estado de un pago se registra como evento inmutable:

```typescript
// Ejemplo de eventos para un pago exitoso
[
  { event_type: 'CREATED', old_status: null, new_status: 'PENDING', source: 'system' },
  { event_type: 'MP_WEBHOOK', old_status: 'PENDING', new_status: 'AUTHORIZED', source: 'mercadopago' },
  { event_type: 'CAPTURE_REQUESTED', old_status: 'AUTHORIZED', new_status: 'CAPTURED', source: 'system' },
]
```

---

## 13. Webhooks y reconciliación

### Flujo de webhooks

```mermaid
flowchart TD
    A[MercadoPago envía webhook] --> B[POST /webhooks/mercadopago]
    B --> C{Firma válida?}
    C -->|No| D[HTTP 401 - Rechazar]
    C -->|Sí| E[Consultar pago en MP API]
    E --> F{Pago encontrado<br/>internamente?}
    F -->|No| G[Log warning + HTTP 200]
    F -->|Sí| H{Estado ya procesado?}
    H -->|Sí| I[Ignorar - Idempotente<br/>HTTP 200]
    H -->|No| J[Procesar cambio de estado]
    J --> K[Actualizar Payment]
    J --> L[Actualizar Booking si aplica]
    J --> M[Enviar notificaciones]
    J --> N[Registrar PaymentEvent]
    K --> O[HTTP 200]
    L --> O
    M --> O
    N --> O
```

### Reconciliación diaria

Para detectar discrepancias entre MercadoPago y la base de datos interna, se ejecuta un cron job diario:

```typescript
// Corre todos los días a las 3:00 AM
@Cron('0 3 * * *')
async dailyReconciliation() {
  // 1. Obtener pagos del día anterior en nuestro sistema
  const yesterday = subDays(new Date(), 1);
  const internalPayments = await this.prisma.payment.findMany({
    where: {
      createdAt: { gte: startOfDay(yesterday), lt: endOfDay(yesterday) },
      status: { not: 'EXPIRED' },
    },
  });

  // 2. Para cada pago, consultar estado en MercadoPago
  for (const payment of internalPayments) {
    if (!payment.mpPaymentId) continue;

    const mpPayment = await this.mercadoPago.getPayment(payment.mpPaymentId);

    if (this.statusMismatch(payment, mpPayment)) {
      this.logger.error(`RECONCILIATION MISMATCH: Payment ${payment.id}
        Internal: ${payment.status}, MP: ${mpPayment.status}`);

      // Registrar en tabla de discrepancias para revisión manual
      await this.prisma.reconciliationIssue.create({
        data: {
          paymentId: payment.id,
          internalStatus: payment.status,
          mpStatus: mpPayment.status,
          resolvedAt: null,
        },
      });
    }
  }
}
```

### Alertas

| Evento | Canal | Destinatario |
|--------|-------|-------------|
| Webhook con firma inválida | Slack + Email | Equipo técnico |
| Discrepancia en reconciliación | Slack + Email | Equipo técnico + Admin |
| Pago > $500,000 COP | Email | Admin financiero |
| 3+ pagos fallidos seguidos del mismo cliente | Log | Equipo de fraude (futuro) |
| Webhook no procesado (error 500) | Slack | Equipo técnico |

---

## Resumen de endpoints del módulo de pagos

| Método | Endpoint | Descripción | Auth |
|--------|----------|-------------|------|
| `POST` | `/payments/preference` | Crear preferencia de pago (Checkout Pro) | Cliente |
| `POST` | `/payments/pse` | Crear pago PSE | Cliente |
| `GET` | `/payments/pse/banks` | Listar bancos disponibles para PSE | Cliente |
| `GET` | `/payments/:id` | Consultar estado de un pago | Cliente/Proveedor (dueño) |
| `GET` | `/payments/booking/:bookingId` | Consultar pago de un booking | Cliente/Proveedor (dueño) |
| `POST` | `/payments/:id/capture` | Capturar pago autorizado | Sistema (interno) |
| `POST` | `/payments/:id/refund` | Solicitar reembolso | Admin |
| `POST` | `/webhooks/mercadopago` | Recibir webhooks de MercadoPago | MercadoPago (firma) |
| `GET` | `/admin/payments` | Listar todos los pagos (con filtros) | Admin |
| `GET` | `/admin/payments/reconciliation` | Ver discrepancias de reconciliación | Admin |
| `GET` | `/admin/providers/:id/balance` | Ver balance de un proveedor | Admin |
| `GET` | `/admin/payouts` | Ver historial de payouts | Admin |
| `POST` | `/admin/payouts/:id/mark-paid` | Marcar payout como pagado | Admin |
| `GET` | `/providers/me/balance` | Ver mi balance acumulado | Proveedor |
| `GET` | `/providers/me/payouts` | Ver historial de mis payouts | Proveedor |

---

## Referencias

- [MercadoPago Developers Colombia](https://www.mercadopago.com.co/developers/es/docs)
- [Checkout Pro - MercadoPago](https://www.mercadopago.com.co/developers/es/docs/checkout-pro/landing)
- [API de Pagos - MercadoPago](https://www.mercadopago.com.co/developers/es/reference/payments/_payments/post)
- [Webhooks IPN - MercadoPago](https://www.mercadopago.com.co/developers/es/docs/your-integrations/notifications/webhooks)
- [PSE Colombia - MercadoPago](https://www.mercadopago.com.co/developers/es/docs/checkout-api/payment-methods/bank-transfer)
- [DIAN - Normativa IVA](https://www.dian.gov.co)
- [PCI DSS Compliance](https://www.pcisecuritystandards.org)
- [ADR-001: Stack Tecnológico](../adr/001-tech-stack.md)
- [ADR-003: Monolito Modular](../adr/003-modular-monolith.md)
