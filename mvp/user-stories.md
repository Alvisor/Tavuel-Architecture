# User Stories — MVP Tavuel

## Roles

- **Cliente:** Persona que solicita un servicio del hogar
- **Proveedor:** Profesional que presta el servicio
- **Admin:** Operador de la plataforma Tavuel

---

## Epic 1: Autenticación

### US-001: Registro de cliente
**Como** cliente, **quiero** registrarme con mi email y contraseña **para** poder solicitar servicios.

**Criterios de aceptación:**
- Campos: nombre completo, email, contraseña, teléfono
- Validación de email único
- Contraseña mínimo 8 caracteres con 1 mayúscula y 1 número
- Envío de OTP por SMS para verificar teléfono
- Después del registro, redirigir al home

### US-002: Login con email
**Como** usuario registrado, **quiero** iniciar sesión con mi email y contraseña **para** acceder a mi cuenta.

**Criterios de aceptación:**
- Campos: email, contraseña
- Mostrar error si credenciales incorrectas
- Bloquear cuenta tras 5 intentos fallidos (desbloqueo por email)
- Generar access token (15 min) y refresh token (7 días)

### US-003: Google Sign-In
**Como** usuario, **quiero** registrarme/iniciar sesión con Google **para** un acceso más rápido.

**Criterios de aceptación:**
- Botón "Continuar con Google"
- Si el email de Google ya existe, vincular cuentas
- Si es nuevo, crear cuenta y pedir teléfono

### US-004: Verificación de teléfono por OTP
**Como** usuario, **quiero** verificar mi teléfono con un código SMS **para** poder usar la plataforma.

**Criterios de aceptación:**
- Enviar código de 6 dígitos por SMS
- Código expira en 5 minutos
- Máximo 3 reenvíos por hora
- Campo de entrada con auto-fill del SMS

### US-005: Recuperación de contraseña
**Como** usuario, **quiero** recuperar mi contraseña **para** acceder si la olvidé.

**Criterios de aceptación:**
- Enviar link de recuperación por email
- Link expira en 1 hora
- Permitir definir nueva contraseña

---

## Epic 2: Registro y verificación de proveedor

### US-010: Registro como proveedor
**Como** trabajador del hogar, **quiero** registrarme como proveedor **para** ofrecer mis servicios.

**Criterios de aceptación:**
- Mismos campos que cliente + tipo de cuenta "proveedor"
- Después del registro, iniciar flujo de verificación
- Mostrar que la cuenta está pendiente de verificación

### US-011: Subir documentos de verificación
**Como** proveedor, **quiero** subir mis documentos **para** ser verificado y poder recibir trabajos.

**Criterios de aceptación:**
- Subir foto de cédula (frente y reverso)
- Subir selfie sosteniendo la cédula
- Validar que las fotos son legibles (resolución mínima)
- Mostrar estado: "Documentos enviados — en revisión"

### US-012: Seleccionar servicios ofrecidos
**Como** proveedor verificado, **quiero** seleccionar las categorías y servicios que ofrezco **para** recibir solicitudes relevantes.

**Criterios de aceptación:**
- Ver lista de categorías disponibles (Plomería, Electricidad, etc.)
- Seleccionar una o más categorías
- Dentro de cada categoría, seleccionar servicios específicos
- Definir precio base por cada servicio (o rango)

### US-013: Definir zona de cobertura
**Como** proveedor, **quiero** definir las zonas donde trabajo **para** recibir solo solicitudes cercanas.

**Criterios de aceptación:**
- Seleccionar localidades de Bogotá donde opera
- Opción de marcar un radio desde una dirección base
- Mapa visual con las zonas seleccionadas

### US-014: Definir disponibilidad horaria
**Como** proveedor, **quiero** definir mi horario disponible **para** que los clientes sepan cuándo puedo trabajar.

**Criterios de aceptación:**
- Definir horario por día de la semana
- Franjas de hora inicio — hora fin
- Poder bloquear días específicos

---

## Epic 3: Búsqueda y solicitud de servicio

### US-020: Ver categorías de servicios
**Como** cliente, **quiero** ver las categorías disponibles **para** encontrar el tipo de servicio que necesito.

**Criterios de aceptación:**
- Pantalla principal con 5 categorías con ícono y nombre
- Al seleccionar una categoría, ver los servicios disponibles
- Orden por relevancia/popularidad

### US-021: Buscar proveedores por ubicación
**Como** cliente, **quiero** ver proveedores cercanos a mi ubicación **para** elegir uno conveniente.

**Criterios de aceptación:**
- Pedir permiso de ubicación
- Mostrar proveedores ordenados por distancia
- Filtrar por: categoría, calificación mínima, disponibilidad
- Mostrar: nombre, foto, calificación, distancia, precio base

### US-022: Ver perfil del proveedor
**Como** cliente, **quiero** ver el perfil completo de un proveedor **para** decidir si lo contrato.

**Criterios de aceptación:**
- Foto de perfil, nombre, calificación promedio
- Badge de "Verificado" si está aprobado
- Lista de servicios con precios base
- Reviews recientes de otros clientes
- Cantidad de trabajos completados
- Tiempo en la plataforma

### US-023: Crear solicitud de servicio
**Como** cliente, **quiero** solicitar un servicio a un proveedor **para** que venga a mi hogar.

**Criterios de aceptación:**
- Seleccionar servicio específico
- Ingresar dirección del servicio (con mapa)
- Seleccionar fecha y hora preferida
- Descripción del problema (texto + fotos opcionales)
- Confirmar y enviar solicitud
- Estado inicial: REQUESTED

### US-024: Recibir y responder cotización
**Como** cliente, **quiero** recibir la cotización del proveedor **para** decidir si acepto el precio.

**Criterios de aceptación:**
- Push notification cuando el proveedor envía cotización
- Ver: precio total, desglose (mano de obra + materiales estimados), tiempo estimado
- Botones: Aceptar / Rechazar / Negociar (enviar mensaje)
- Al aceptar, booking pasa a ACCEPTED y se solicita pago

---

## Epic 4: Ejecución del servicio

### US-030: Proveedor recibe solicitud
**Como** proveedor, **quiero** recibir notificación de una nueva solicitud **para** evaluarla y responder.

**Criterios de aceptación:**
- Push notification con resumen del servicio
- Ver: tipo de servicio, dirección, fecha/hora, descripción
- Botones: Enviar cotización / Rechazar
- Timeout de 30 minutos para responder

### US-031: Proveedor envía cotización
**Como** proveedor, **quiero** enviar una cotización al cliente **para** acordar el precio del servicio.

**Criterios de aceptación:**
- Campos: precio de mano de obra, costo estimado de materiales, tiempo estimado
- Nota opcional para el cliente
- Enviar cotización cambia booking a QUOTED

### US-032: Proveedor en camino
**Como** proveedor, **quiero** marcar que voy en camino **para** que el cliente sepa que estoy llegando.

**Criterios de aceptación:**
- Botón "Voy en camino" cambia booking a PROVIDER_EN_ROUTE
- Cliente recibe push notification
- (Futuro: tracking GPS en vivo)

### US-033: Iniciar trabajo y subir evidencias
**Como** proveedor, **quiero** marcar inicio del trabajo y tomar fotos del antes **para** documentar el estado inicial.

**Criterios de aceptación:**
- Botón "Llegué / Iniciar trabajo" cambia a IN_PROGRESS
- Cámara se abre para tomar fotos del "antes"
- Mínimo 1 foto requerida
- Fotos se suben a S3 con metadata GPS

### US-034: Completar trabajo y subir evidencias
**Como** proveedor, **quiero** marcar el trabajo como terminado y subir fotos del después **para** que el cliente verifique.

**Criterios de aceptación:**
- Botón "Trabajo terminado"
- Cámara para fotos del "después" (mínimo 1)
- Booking pasa a EVIDENCE_UPLOADED
- Cliente recibe push para revisar

### US-035: Cliente confirma finalización
**Como** cliente, **quiero** revisar las evidencias y confirmar que el trabajo está bien **para** liberar el pago.

**Criterios de aceptación:**
- Ver fotos antes/después lado a lado
- Botón "Confirmar — Todo bien" → booking COMPLETED → pago se captura
- Botón "Reportar problema" → abre flujo PQRS
- Auto-completar tras 48 horas sin respuesta

---

## Epic 5: Pagos

### US-040: Pagar con tarjeta
**Como** cliente, **quiero** pagar con mi tarjeta de crédito o débito **para** completar la transacción.

**Criterios de aceptación:**
- Integración con MercadoPago Checkout API
- Soportar Visa, Mastercard, American Express
- Pago se autoriza (hold) al aceptar cotización
- Pago se captura al confirmar completación del servicio
- Mostrar confirmación de pago exitoso

### US-041: Pagar con PSE
**Como** cliente, **quiero** pagar con transferencia bancaria PSE **para** pagar desde mi banco.

**Criterios de aceptación:**
- Seleccionar banco de la lista
- Redirigir al portal del banco
- Callback de éxito/fallo
- Timeout de 15 minutos para completar

### US-042: Proveedor ve sus ganancias
**Como** proveedor, **quiero** ver mis ganancias **para** saber cuánto he generado.

**Criterios de aceptación:**
- Resumen: ganancias del día, semana, mes
- Lista de transacciones con detalle (booking, monto, comisión, neto)
- Estado de cada payout: pendiente, procesado, transferido

---

## Epic 6: Reviews

### US-050: Calificar al proveedor
**Como** cliente, **quiero** calificar al proveedor después del servicio **para** ayudar a otros usuarios.

**Criterios de aceptación:**
- Pantalla de calificación aparece tras confirmar completación
- Estrellas 1-5 (obligatorio)
- Comentario de texto (obligatorio, mín. 10 caracteres)
- Una calificación por booking
- No se puede editar después de enviar

### US-051: Ver reviews en perfil
**Como** cliente, **quiero** ver las reviews de un proveedor **para** tomar mejor decisión.

**Criterios de aceptación:**
- Calificación promedio con número de reviews
- Lista de reviews ordenadas por fecha (más recientes primero)
- Distribución de estrellas (gráfico de barras)

---

## Epic 7: PQRS

### US-060: Crear ticket PQRS
**Como** usuario, **quiero** crear un ticket de queja o reclamo **para** resolver un problema con un servicio.

**Criterios de aceptación:**
- Seleccionar tipo (Petición, Queja, Reclamo, Sugerencia)
- Seleccionar categoría del problema
- Descripción del problema
- Adjuntar fotos/documentos opcionales
- Asociar a un booking (opcional)
- Recibir número de radicado

### US-061: Seguimiento de PQRS
**Como** usuario, **quiero** ver el estado de mi ticket **para** saber si está siendo atendido.

**Criterios de aceptación:**
- Ver estado actual del ticket
- Ver mensajes del admin
- Responder con mensajes adicionales
- Ver resolución cuando se cierre

---

## Epic 8: Notificaciones

### US-070: Recibir push notifications
**Como** usuario, **quiero** recibir notificaciones en mi teléfono **para** estar al tanto de mis bookings.

**Criterios de aceptación:**
- Notificación en cada cambio de estado del booking
- Notificación de nueva solicitud (proveedor)
- Notificación de nueva cotización (cliente)
- Notificación de mensaje en PQRS
- Recordatorio 24h antes del servicio

---

## Epic 9: Panel administrativo

### US-080: Dashboard de métricas
**Como** admin, **quiero** ver un dashboard con métricas clave **para** monitorear la plataforma.

**Criterios de aceptación:**
- Bookings activos, completados hoy, cancelados hoy
- Ingresos del día/semana/mes
- Usuarios nuevos del día/semana/mes
- PQRS abiertos y próximos a vencer
- Gráfico de tendencia de bookings

### US-081: Gestión de proveedores
**Como** admin, **quiero** gestionar proveedores **para** mantener la calidad de la plataforma.

**Criterios de aceptación:**
- Lista de proveedores con filtros (estado verificación, categoría, calificación)
- Ver documentos subidos
- Aprobar / Rechazar verificación con nota
- Suspender / Reactivar proveedor
- Ver historial de bookings del proveedor

### US-082: Gestión de PQRS
**Como** admin, **quiero** gestionar tickets PQRS **para** resolver problemas de los usuarios.

**Criterios de aceptación:**
- Lista de tickets con filtros (estado, tipo, prioridad, SLA)
- Asignarme un ticket
- Enviar mensajes al usuario
- Resolver con acción (reembolso, crédito, suspensión)
- Indicador de SLA (tiempo restante)

### US-083: Gestión de bookings
**Como** admin, **quiero** ver y gestionar bookings **para** intervenir si hay problemas.

**Criterios de aceptación:**
- Lista de bookings con filtros (estado, fecha, categoría)
- Ver detalle completo: cliente, proveedor, estado, evidencias, pago
- Poder cancelar un booking con razón
- Poder forzar completación o reembolso

---

## Priorización

| Prioridad | Epics | Justificación |
|-----------|-------|---------------|
| **P0 - Crítico** | Auth, Búsqueda, Ejecución, Pagos | Sin esto no hay producto |
| **P1 - Alto** | Registro proveedor, Reviews | Necesario para confianza |
| **P2 - Medio** | PQRS, Notificaciones | Necesario para operación |
| **P3 - Bajo** | Panel admin | Puede iniciar manual con DB directa |
