# Códigos de Error — API Tavuel

## Formato de error

```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Descripción legible por el usuario",
    "details": {}
  }
}
```

## Códigos por módulo

### Auth (AUTH_*)

| Código | HTTP | Mensaje |
|--------|------|---------|
| `AUTH_INVALID_CREDENTIALS` | 401 | Email o contraseña incorrectos |
| `AUTH_ACCOUNT_LOCKED` | 403 | Cuenta bloqueada por múltiples intentos fallidos |
| `AUTH_ACCOUNT_BANNED` | 403 | Cuenta suspendida permanentemente |
| `AUTH_ACCOUNT_INACTIVE` | 403 | Cuenta desactivada |
| `AUTH_EMAIL_ALREADY_EXISTS` | 409 | Ya existe una cuenta con este email |
| `AUTH_PHONE_ALREADY_EXISTS` | 409 | Ya existe una cuenta con este teléfono |
| `AUTH_INVALID_TOKEN` | 401 | Token de acceso inválido o expirado |
| `AUTH_INVALID_REFRESH_TOKEN` | 401 | Refresh token inválido o expirado |
| `AUTH_PHONE_NOT_VERIFIED` | 403 | Teléfono no verificado |
| `AUTH_INVALID_OTP` | 400 | Código OTP inválido o expirado |
| `AUTH_OTP_RATE_LIMIT` | 429 | Demasiados intentos de OTP. Espera antes de intentar de nuevo |
| `AUTH_INVALID_RESET_TOKEN` | 400 | Token de recuperación inválido o expirado |
| `AUTH_SOCIAL_ACCOUNT_CONFLICT` | 409 | Esta cuenta social ya está vinculada a otro usuario |
| `AUTH_WEAK_PASSWORD` | 400 | La contraseña no cumple los requisitos mínimos |

### Users (USER_*)

| Código | HTTP | Mensaje |
|--------|------|---------|
| `USER_NOT_FOUND` | 404 | Usuario no encontrado |
| `USER_UPDATE_FAILED` | 422 | No se pudo actualizar el perfil |
| `USER_AVATAR_TOO_LARGE` | 400 | La imagen supera el tamaño máximo (5 MB) |
| `USER_AVATAR_INVALID_FORMAT` | 400 | Formato de imagen no soportado (usar JPEG o PNG) |

### Providers (PROVIDER_*)

| Código | HTTP | Mensaje |
|--------|------|---------|
| `PROVIDER_NOT_FOUND` | 404 | Proveedor no encontrado |
| `PROVIDER_NOT_VERIFIED` | 403 | Proveedor no verificado. Completa el proceso de verificación |
| `PROVIDER_SUSPENDED` | 403 | Cuenta de proveedor suspendida |
| `PROVIDER_ALREADY_EXISTS` | 409 | Ya tienes un perfil de proveedor |
| `PROVIDER_DOCUMENT_INVALID_TYPE` | 400 | Tipo de documento no válido |
| `PROVIDER_DOCUMENT_TOO_LARGE` | 400 | El documento supera el tamaño máximo (10 MB) |
| `PROVIDER_DOCUMENT_INVALID_FORMAT` | 400 | Formato no soportado (usar JPEG, PNG o PDF) |
| `PROVIDER_INCOMPLETE_DOCUMENTS` | 422 | Faltan documentos requeridos para la verificación |
| `PROVIDER_VERIFICATION_PENDING` | 409 | Ya hay una verificación en proceso |

### Bookings (BOOKING_*)

| Código | HTTP | Mensaje |
|--------|------|---------|
| `BOOKING_NOT_FOUND` | 404 | Booking no encontrado |
| `BOOKING_ACCESS_DENIED` | 403 | No tienes acceso a este booking |
| `BOOKING_INVALID_STATUS_TRANSITION` | 409 | Transición de estado no permitida |
| `BOOKING_PROVIDER_UNAVAILABLE` | 422 | El proveedor no está disponible en esa fecha/hora |
| `BOOKING_SCHEDULE_CONFLICT` | 409 | Ya tienes un booking en ese horario |
| `BOOKING_PAST_DATE` | 400 | No se puede agendar en una fecha pasada |
| `BOOKING_MIN_ADVANCE` | 400 | Se requiere mínimo 2 horas de anticipación |
| `BOOKING_CANCELLATION_NOT_ALLOWED` | 409 | No se puede cancelar en el estado actual |
| `BOOKING_CANCELLATION_PENALTY` | 422 | Se aplicará penalización por cancelación tardía |
| `BOOKING_QUOTE_EXPIRED` | 409 | La cotización ha expirado |
| `BOOKING_EVIDENCE_REQUIRED` | 422 | Se requieren evidencias (fotos) para completar |
| `BOOKING_EVIDENCE_BEFORE_REQUIRED` | 422 | Se requiere al menos 1 foto del "antes" |
| `BOOKING_EVIDENCE_AFTER_REQUIRED` | 422 | Se requiere al menos 1 foto del "después" |
| `BOOKING_ALREADY_REVIEWED` | 409 | Ya calificaste este booking |
| `BOOKING_REVIEW_NOT_ALLOWED` | 409 | Solo se puede calificar bookings completados |
| `BOOKING_TIMEOUT` | 409 | El booking expiró por falta de respuesta |

### Payments (PAYMENT_*)

| Código | HTTP | Mensaje |
|--------|------|---------|
| `PAYMENT_NOT_FOUND` | 404 | Pago no encontrado |
| `PAYMENT_CREATION_FAILED` | 422 | No se pudo crear el pago. Intenta de nuevo |
| `PAYMENT_ALREADY_EXISTS` | 409 | Ya existe un pago para este booking |
| `PAYMENT_METHOD_NOT_SUPPORTED` | 400 | Método de pago no soportado |
| `PAYMENT_DECLINED` | 422 | Pago rechazado por el emisor |
| `PAYMENT_INSUFFICIENT_FUNDS` | 422 | Fondos insuficientes |
| `PAYMENT_EXPIRED` | 409 | El pago expiró. Crea uno nuevo |
| `PAYMENT_REFUND_FAILED` | 422 | No se pudo procesar el reembolso |
| `PAYMENT_REFUND_EXCEEDS_AMOUNT` | 400 | El monto de reembolso excede el pago original |
| `PAYMENT_CAPTURE_FAILED` | 422 | No se pudo capturar el pago |
| `PAYMENT_PSE_BANK_ERROR` | 422 | Error del banco. Intenta con otro método de pago |

### Reviews (REVIEW_*)

| Código | HTTP | Mensaje |
|--------|------|---------|
| `REVIEW_NOT_FOUND` | 404 | Calificación no encontrada |
| `REVIEW_ALREADY_EXISTS` | 409 | Ya calificaste este servicio |
| `REVIEW_BOOKING_NOT_COMPLETED` | 409 | Solo puedes calificar servicios completados |
| `REVIEW_INVALID_RATING` | 400 | La calificación debe ser entre 1 y 5 |
| `REVIEW_COMMENT_TOO_SHORT` | 400 | El comentario debe tener al menos 10 caracteres |

### PQRS (PQRS_*)

| Código | HTTP | Mensaje |
|--------|------|---------|
| `PQRS_NOT_FOUND` | 404 | Ticket no encontrado |
| `PQRS_ACCESS_DENIED` | 403 | No tienes acceso a este ticket |
| `PQRS_ALREADY_CLOSED` | 409 | Este ticket ya está cerrado |
| `PQRS_MAX_REOPENS` | 409 | No se puede reabrir más de una vez |
| `PQRS_MESSAGE_EMPTY` | 400 | El mensaje no puede estar vacío |
| `PQRS_ATTACHMENT_TOO_LARGE` | 400 | El archivo adjunto supera el tamaño máximo (10 MB) |

### Media (MEDIA_*)

| Código | HTTP | Mensaje |
|--------|------|---------|
| `MEDIA_UPLOAD_FAILED` | 422 | No se pudo subir el archivo |
| `MEDIA_FILE_TOO_LARGE` | 400 | El archivo supera el tamaño máximo |
| `MEDIA_INVALID_FORMAT` | 400 | Formato de archivo no soportado |
| `MEDIA_DOWNLOAD_FAILED` | 422 | No se pudo descargar el archivo |

### General (GENERAL_*)

| Código | HTTP | Mensaje |
|--------|------|---------|
| `GENERAL_VALIDATION_ERROR` | 400 | Error de validación en los datos enviados |
| `GENERAL_RATE_LIMIT` | 429 | Demasiadas solicitudes. Espera un momento |
| `GENERAL_INTERNAL_ERROR` | 500 | Error interno del servidor |
| `GENERAL_SERVICE_UNAVAILABLE` | 503 | Servicio temporalmente no disponible |
| `GENERAL_NOT_FOUND` | 404 | Recurso no encontrado |
| `GENERAL_FORBIDDEN` | 403 | No tienes permiso para esta acción |

## Uso en el cliente (Flutter)

```dart
// Ejemplo de manejo de errores en la app
try {
  final response = await api.createBooking(bookingData);
} on ApiException catch (e) {
  switch (e.code) {
    case 'BOOKING_PROVIDER_UNAVAILABLE':
      showSnackbar('El proveedor no está disponible. Elige otra fecha.');
      break;
    case 'BOOKING_SCHEDULE_CONFLICT':
      showSnackbar('Ya tienes un servicio en ese horario.');
      break;
    case 'PAYMENT_DECLINED':
      showSnackbar('Pago rechazado. Intenta con otro método.');
      break;
    default:
      showSnackbar(e.message); // Usar mensaje del servidor
  }
}
```
