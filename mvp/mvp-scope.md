# MVP Scope — Tavuel Bogotá

## Objetivo

Lanzar una versión mínima viable de Tavuel en Bogotá que permita a clientes contratar servicios del hogar y a proveedores ofrecer sus servicios, con pagos en línea y un sistema básico de confianza.

## Mercado objetivo

- **Ciudad:** Bogotá, Colombia
- **Clientes:** Personas que necesitan servicios del hogar (estratos 3-6)
- **Proveedores:** Trabajadores independientes del hogar con experiencia verificable

## Categorías de servicio MVP

| # | Categoría | Servicios ejemplo |
|---|-----------|-------------------|
| 1 | **Plomería** | Reparación de fugas, destape de cañerías, instalación de grifería, reparación de sanitarios |
| 2 | **Electricidad** | Reparación de tomas, instalación de lámparas, revisión de cableado, instalación de ventiladores |
| 3 | **Todero** | Reparaciones generales, montaje de muebles, instalación de repisas, arreglos menores |
| 4 | **Pintura** | Pintura de habitación, pintura de fachada, resane de paredes, impermeabilización |
| 5 | **Aseo del hogar** | Aseo general, aseo profundo, limpieza post-obra, limpieza de vidrios |

## Features incluidos en MVP

### Autenticación
- [x] Registro con email y contraseña
- [x] Login con email y contraseña
- [x] Google Sign-In
- [x] OTP por SMS para verificación de teléfono
- [x] Refresh tokens (JWT)
- [x] Recuperación de contraseña por email

### Flujo del cliente
- [x] Ver categorías de servicios
- [x] Buscar proveedores por categoría y ubicación
- [x] Ver perfil del proveedor (calificación, reviews, servicios, verificación)
- [x] Crear solicitud de servicio (booking request)
- [x] Recibir cotización del proveedor
- [x] Aceptar/rechazar cotización
- [x] Ver estado del booking en tiempo real
- [x] Revisar evidencias (fotos antes/después)
- [x] Confirmar finalización del servicio
- [x] Pagar con tarjeta de crédito/débito o PSE
- [x] Calificar al proveedor (1-5 estrellas + comentario)
- [x] Ver historial de bookings
- [x] Crear ticket PQRS

### Flujo del proveedor
- [x] Registro como proveedor
- [x] Subir documentos de verificación (cédula, selfie)
- [x] Seleccionar categorías y servicios que ofrece
- [x] Definir zona de cobertura (localidades de Bogotá)
- [x] Definir disponibilidad horaria
- [x] Recibir solicitudes de servicio
- [x] Enviar cotización al cliente
- [x] Aceptar/rechazar bookings
- [x] Marcar llegada al sitio
- [x] Subir evidencias (fotos antes/después)
- [x] Marcar trabajo como completado
- [x] Ver historial de trabajos y ganancias
- [x] Registrar cuenta bancaria para pagos

### Pagos
- [x] Pago con tarjeta de crédito/débito (MercadoPago)
- [x] Pago con PSE — transferencia bancaria (MercadoPago)
- [x] Modelo escrow: pago se retiene hasta completar el servicio
- [x] Reembolsos manuales (admin)
- [x] Comisión Tavuel descontada automáticamente
- [x] Payouts manuales a proveedores (transferencia bancaria semanal)

### Reviews
- [x] Cliente califica al proveedor (1-5 estrellas)
- [x] Comentario de texto obligatorio
- [x] Solo se puede calificar después de booking COMPLETED
- [x] Una calificación por booking
- [x] Promedio visible en perfil del proveedor

### Notificaciones
- [x] Push notifications (Firebase Cloud Messaging)
- [x] Notificaciones en cada cambio de estado del booking
- [x] Notificación de nueva solicitud al proveedor
- [x] Notificación de cotización al cliente
- [x] Recordatorio de booking próximo (24h antes)

### Panel administrativo
- [x] Dashboard con métricas principales (bookings activos, ingresos, usuarios nuevos)
- [x] Gestión de usuarios (listar, ver detalle, activar/desactivar)
- [x] Gestión de proveedores (listar, ver detalle, aprobar/rechazar verificación)
- [x] Gestión de bookings (listar, ver detalle, filtrar por estado)
- [x] Gestión de PQRS (listar, asignar, responder, resolver)
- [x] Gestión de pagos (listar transacciones, ver estado)
- [x] Configuración de categorías y servicios

### Infraestructura
- [x] API REST con NestJS
- [x] PostgreSQL + PostGIS
- [x] Redis para cache y sesiones
- [x] S3 para almacenamiento de archivos
- [x] Docker para desarrollo local
- [x] CI/CD básico con GitHub Actions

## Features diferidos (post-MVP)

### Autenticación
- [ ] Facebook Sign-In
- [ ] Apple Sign-In

### Comunicación
- [ ] Chat in-app entre cliente y proveedor
- [ ] Tracking GPS en vivo del proveedor en camino

### Pagos
- [ ] Nequi como método de pago
- [ ] Efecty (pago en efectivo en puntos físicos)
- [ ] Payouts automáticos a proveedores
- [ ] Facturación electrónica automática (DIAN)

### Verificación
- [ ] Verificación automática de antecedentes (API Verifik)
- [ ] Verificación de certificaciones técnicas (SENA, etc.)

### Escala
- [ ] Multi-ciudad (Medellín, Cali, Barranquilla)
- [ ] Programa de referidos
- [ ] Suscripciones para clientes frecuentes
- [ ] Sistema de niveles para proveedores (bronce, plata, oro)

### Avanzado
- [ ] Búsqueda inteligente con machine learning
- [ ] Pricing dinámico por demanda
- [ ] App web para clientes (PWA)
- [ ] Integración con calendario (Google Calendar)

## Métricas de éxito MVP

| Métrica | Objetivo (3 meses) |
|---------|-------------------|
| Proveedores registrados y verificados | 50 |
| Clientes registrados | 500 |
| Bookings completados | 200 |
| Rating promedio | > 4.0 |
| Tasa de completación de bookings | > 80% |
| Tiempo promedio de resolución PQRS | < 5 días |
| Ingresos por comisión | > $5.000.000 COP |

## Modelo de ingresos MVP

- **Comisión por servicio:** 15% del valor del servicio (pagado por el proveedor)
- **Valor promedio de servicio estimado:** $80.000 - $200.000 COP
- **Comisión promedio por servicio:** $12.000 - $30.000 COP

## Localidades de Bogotá priorizadas

Inicio con localidades de estratos 3-6 con mayor demanda de servicios del hogar:
1. Chapinero
2. Usaquén
3. Suba
4. Engativá
5. Teusaquillo
6. Fontibón
7. Kennedy
