# Protección de Datos — Cumplimiento Ley 1581 de 2012

## Marco legal aplicable

- **Ley 1581 de 2012:** Régimen General de Protección de Datos Personales
- **Decreto 1377 de 2013:** Reglamenta parcialmente la Ley 1581
- **Ley 1266 de 2008:** Habeas Data financiero
- **Ley 1480 de 2011:** Estatuto del Consumidor (PQRS)
- **Ley 1755 de 2015:** Derecho de petición

## Roles según la ley

| Rol | Entidad | Responsabilidad |
|-----|---------|----------------|
| **Responsable del tratamiento** | Tavuel S.A.S. | Define finalidad y medios del tratamiento de datos |
| **Encargado del tratamiento** | AWS (S3), MercadoPago, Firebase | Procesan datos por cuenta de Tavuel |
| **Titular** | Clientes y proveedores | Dueños de los datos personales |

## Datos personales recopilados

### Datos de clientes

| Dato | Tipo | Finalidad | Base legal |
|------|------|-----------|------------|
| Nombre completo | Identificación | Identificación en la plataforma | Consentimiento |
| Email | Contacto | Comunicación, autenticación | Consentimiento |
| Teléfono | Contacto | Verificación OTP, comunicación | Consentimiento |
| Dirección del servicio | Ubicación | Prestación del servicio | Ejecución del contrato |
| Coordenadas GPS | Ubicación | Geolocalización de proveedores | Consentimiento |
| Datos de pago | Financiero | Procesamiento de pagos | Ejecución del contrato |
| Foto de perfil | Identificación | Personalización | Consentimiento |

### Datos de proveedores

| Dato | Tipo | Finalidad | Base legal |
|------|------|-----------|------------|
| Nombre completo | Identificación | Identificación en la plataforma | Consentimiento |
| Cédula de ciudadanía | Sensible | Verificación de identidad | Consentimiento explícito |
| Selfie con cédula | Biométrico/Sensible | Verificación de identidad | Consentimiento explícito |
| Antecedentes judiciales | Sensible | Seguridad de los clientes | Consentimiento explícito |
| Cuenta bancaria | Financiero | Pagos al proveedor | Ejecución del contrato |
| Ubicación en tiempo real | Ubicación | Prestación del servicio | Consentimiento |

### Datos sensibles (requieren autorización expresa)

Según el Art. 5 de la Ley 1581, son datos sensibles:
- Fotos de cédula de ciudadanía
- Selfie con cédula (datos biométricos)
- Antecedentes judiciales y disciplinarios

**Tratamiento:** Requieren autorización expresa, específica e informada del titular. No se puede condicionar la prestación del servicio a la autorización del tratamiento de datos sensibles, EXCEPTO cuando es necesario para la finalidad del servicio (en este caso, la verificación de proveedores es esencial para la seguridad).

## Autorización de tratamiento de datos

### Momento de recolección
1. **Registro (clientes y proveedores):** Checkbox obligatorio con link a la política de privacidad
2. **Verificación de proveedor:** Autorización adicional explícita para tratamiento de datos sensibles (cédula, antecedentes)
3. **Ubicación:** Permiso del sistema operativo + consentimiento en la app

### Texto de autorización (resumen)

> Al registrarte en Tavuel, autorizas el tratamiento de tus datos personales conforme a nuestra Política de Privacidad y la Ley 1581 de 2012. Tus datos serán utilizados para: (1) prestación del servicio, (2) comunicación relacionada con el servicio, (3) procesamiento de pagos, (4) mejora de la plataforma. Puedes ejercer tus derechos de acceso, corrección, supresión y revocatoria escribiendo a datos@tavuel.com.

### Autorización de datos sensibles (proveedores)

> Para tu verificación como proveedor, necesitamos tratar los siguientes datos sensibles: fotografía de tu cédula de ciudadanía, selfie con cédula, y consulta de antecedentes judiciales. Esta autorización es voluntaria, pero necesaria para operar como proveedor en la plataforma. Tus documentos se almacenan encriptados y solo son accesibles por el equipo de verificación de Tavuel.

## Derechos de los titulares (Art. 8 Ley 1581)

Los usuarios pueden ejercer estos derechos enviando solicitud a `datos@tavuel.com`:

| Derecho | Descripción | Plazo de respuesta |
|---------|-------------|-------------------|
| **Acceso** | Conocer qué datos tiene Tavuel sobre ellos | 10 días hábiles |
| **Actualización** | Corregir datos incorrectos o desactualizados | 15 días hábiles |
| **Rectificación** | Corregir datos inexactos | 15 días hábiles |
| **Supresión** | Eliminar datos cuando no hay base legal para retenerlos | 15 días hábiles |
| **Revocatoria** | Revocar la autorización de tratamiento | 15 días hábiles |
| **Consulta** | Consultar la información que se tiene | 10 días hábiles |
| **Reclamo** | Reclamar por incumplimiento de la ley | 15 días hábiles |

### Implementación en la app

- **Sección "Mis datos"** en el perfil del usuario
- Botón "Descargar mis datos" (export en JSON/PDF)
- Botón "Eliminar mi cuenta" con confirmación
- Formulario de contacto para solicitudes especiales

## Almacenamiento y seguridad

### Medidas técnicas

| Medida | Implementación |
|--------|---------------|
| **Encriptación en tránsito** | HTTPS/TLS 1.3 en todas las comunicaciones |
| **Encriptación en reposo** | AES-256 para datos sensibles en DB, S3 Server-Side Encryption |
| **Hashing de contraseñas** | bcrypt con salt rounds = 12 |
| **Datos bancarios** | Encriptados con AES-256, clave en AWS KMS |
| **Datos de pago** | Procesados por MercadoPago (PCI DSS Level 1), Tavuel no almacena datos de tarjetas |
| **Documentos de verificación** | S3 bucket privado, acceso por pre-signed URLs con expiración |
| **Logs de auditoría** | Registro de acceso a datos sensibles |

### Medidas organizacionales

- Solo el equipo de verificación accede a documentos de identidad
- Acceso basado en roles (RBAC) en el panel admin
- Política de contraseñas fuertes para administradores
- Revisión periódica de permisos de acceso

## Retención de datos

| Tipo de dato | Retención | Base legal |
|--------------|-----------|------------|
| Datos de cuenta activa | Mientras la cuenta esté activa | Ejecución del contrato |
| Datos tras eliminación de cuenta | 30 días (periodo de gracia) + anonimización | Consentimiento |
| Documentos de verificación | 5 años tras última actividad | Obligación legal |
| Transacciones de pago | 10 años | Obligación tributaria (Art. 632 ET) |
| Evidencias de servicios | 1 año (3 años si hay disputa) | Interés legítimo |
| Logs de auditoría | 2 años | Interés legítimo |
| PQRS | 2 años mínimo | Ley 1480 |

## Transferencias internacionales

| Proveedor | País | Datos transferidos | Base legal |
|-----------|------|-------------------|------------|
| AWS (S3, infraestructura) | EE.UU. | Todos los datos | Cláusulas contractuales tipo |
| Firebase (FCM) | EE.UU. | Device tokens, user IDs | Cláusulas contractuales tipo |
| MercadoPago | Argentina/EE.UU. | Datos de pago | Autorización del titular |
| Google (Auth) | EE.UU. | Email, nombre | Autorización del titular |

**Nota:** Según la SIC (Superintendencia de Industria y Comercio), las transferencias a países con nivel adecuado de protección o con cláusulas contractuales son permitidas.

## Registro ante la SIC

Tavuel debe registrar sus bases de datos ante el Registro Nacional de Bases de Datos (RNBD) de la SIC:

- **Base de datos de clientes**
- **Base de datos de proveedores**
- **Base de datos de empleados**

Plazo: Dentro de los 2 meses siguientes al inicio de operaciones.

URL: https://rnbd.sic.gov.co

## Oficial de Protección de Datos

Designar un responsable interno de protección de datos:
- **Email:** datos@tavuel.com
- **Responsabilidades:** Atender solicitudes de titulares, supervisar cumplimiento, capacitar al equipo

## Política de privacidad

Debe estar disponible en:
- App móvil (link en registro y en configuración)
- Sitio web de Tavuel
- Panel administrativo

Contenido mínimo (Art. 12 Ley 1581):
1. Nombre y datos de contacto del responsable
2. Tratamiento al cual serán sometidos los datos
3. Finalidad del tratamiento
4. Derechos del titular
5. Mecanismos para ejercer los derechos
6. Carácter facultativo de las respuestas sobre datos sensibles

## Incidentes de seguridad

En caso de brecha de datos:
1. **Contención inmediata** (< 4 horas)
2. **Evaluación del impacto** (< 24 horas)
3. **Notificación a la SIC** si afecta datos sensibles (< 72 horas)
4. **Notificación a titulares afectados** (< 72 horas)
5. **Plan de remediación y prevención**
