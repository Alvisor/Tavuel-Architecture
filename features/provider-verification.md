# Verificacion de Proveedores - Tavuel

> **Modulo:** Confianza y Seguridad
> **Estado:** MVP
> **Ultima actualizacion:** 2026-02-01
> **Responsable:** Equipo de Plataforma

---

## Tabla de Contenidos

1. [Vision General](#1-vision-general)
2. [Flujo de Registro del Proveedor](#2-flujo-de-registro-del-proveedor)
3. [Documentos Requeridos](#3-documentos-requeridos)
4. [Estados de Verificacion](#4-estados-de-verificacion)
5. [Diagrama de Estados](#5-diagrama-de-estados)
6. [Proceso de Revision Manual (MVP)](#6-proceso-de-revision-manual-mvp)
7. [Verificacion Automatizada (Futuro)](#7-verificacion-automatizada-futuro)
8. [Verificacion de Antecedentes](#8-verificacion-de-antecedentes)
9. [Re-verificacion y Renovacion Anual](#9-re-verificacion-y-renovacion-anual)
10. [Politicas de Suspension y Bloqueo](#10-politicas-de-suspension-y-bloqueo)
11. [Manejo de Datos y Cumplimiento Legal](#11-manejo-de-datos-y-cumplimiento-legal)

---

## 1. Vision General

La verificacion de proveedores es el pilar fundamental de confianza en Tavuel. Los usuarios abren las puertas de sus hogares a personas que encuentran a traves de nuestra plataforma; esa decision se sostiene unicamente sobre la confianza que Tavuel pueda garantizar.

### Por que importa

| Dimension | Impacto |
|---|---|
| **Seguridad del usuario** | Los clientes necesitan certeza de que quien entra a su hogar ha sido validado. Un solo incidente de seguridad puede destruir la reputacion de la plataforma. |
| **Calidad del servicio** | Proveedores verificados con credenciales reales entregan un nivel de servicio consistente y profesional. |
| **Cumplimiento legal** | La legislacion colombiana (Ley 1581 de 2012, Ley 1266 de 2008) exige el tratamiento responsable de datos personales y la debida diligencia en plataformas de intermediacion. |
| **Diferenciacion competitiva** | En Bogota existen alternativas informales (grupos de WhatsApp, clasificados). Tavuel se diferencia ofreciendo proveedores verificados y rastreables. |
| **Proteccion del proveedor** | Un proceso claro de verificacion protege a los proveedores honestos de competencia desleal y les da legitimidad frente al cliente. |

### Principios de diseno

- **Friccion minima, seguridad maxima:** El proceso debe ser simple desde el celular del proveedor, pero riguroso en la validacion.
- **Transparencia total:** El proveedor sabe en todo momento en que estado esta su verificacion y que le falta.
- **Datos protegidos:** Los documentos personales se tratan con el maximo nivel de seguridad y se eliminan cuando ya no son necesarios.
- **Escalabilidad:** El proceso manual del MVP esta disenado para migrar a verificacion automatizada sin cambiar la experiencia del proveedor.

---

## 2. Flujo de Registro del Proveedor

### Flujo paso a paso

```mermaid
flowchart TD
    A[Proveedor descarga la app] --> B[Registro con numero celular]
    B --> C[Verificacion OTP via SMS]
    C --> D[Datos basicos del perfil]
    D --> E[Seleccion de categorias de servicio]
    E --> F[Carga de documentos]
    F --> G[Aceptacion de terminos y consentimientos]
    G --> H[Documentos enviados - DOCUMENTS_SUBMITTED]
    H --> I{Revision por equipo Tavuel}
    I -->|Aprobado| J[Cuenta activa - APPROVED]
    I -->|Rechazado| K[Notificacion con motivo - REJECTED]
    K --> L{Proveedor corrige?}
    L -->|Si| F
    L -->|No| M[Cuenta inactiva]
    J --> N[Proveedor visible en la plataforma]
```

### Detalle de cada paso

#### Paso 1: Descarga e instalacion
- El proveedor descarga la app de Tavuel desde Google Play Store (iOS en fase posterior).
- Selecciona el rol "Quiero ofrecer mis servicios".

#### Paso 2: Registro con numero celular
- Ingresa su numero de celular colombiano (+57).
- Recibe un codigo OTP de 6 digitos via SMS (expira en 5 minutos).
- Maximo 3 intentos de OTP antes de bloqueo temporal de 15 minutos.

#### Paso 3: Datos basicos del perfil
El proveedor completa la siguiente informacion:

| Campo | Tipo | Requerido | Validacion |
|---|---|---|---|
| Nombre completo | Texto | Si | Minimo 2 palabras, solo letras y espacios |
| Numero de cedula | Numerico | Si | 6-10 digitos, unico en el sistema |
| Fecha de nacimiento | Fecha | Si | Mayor de 18 anos |
| Direccion de residencia | Texto + Geolocalizacion | Si | Dentro del area de cobertura (Bogota y alrededores) |
| Correo electronico | Email | No | Formato valido, unico en el sistema |
| Foto de perfil | Imagen | Si | Rostro visible, fondo neutro, minimo 500x500px |

#### Paso 4: Seleccion de categorias de servicio
- El proveedor selecciona una o mas categorias: plomeria, electricidad, aseo, pintura, cerrajeria, reparaciones generales, etc.
- Cada categoria puede requerir documentos adicionales (ver seccion 3).

#### Paso 5: Carga de documentos
- Interfaz guiada paso a paso con indicaciones visuales.
- Cada documento tiene un ejemplo de referencia mostrando que se espera.
- La app valida en tiempo real: formato (JPG/PNG), tamano (maximo 10MB), resolucion minima, y que la imagen no este borrosa.

#### Paso 6: Aceptacion de terminos y consentimientos
El proveedor debe aceptar explicitamente:
- Terminos y condiciones de la plataforma.
- Politica de tratamiento de datos personales (Ley 1581).
- Consentimiento para verificacion de antecedentes.
- Consentimiento para consulta en bases de datos publicas.
- Cada consentimiento se registra con timestamp, IP, y version del documento aceptado.

#### Paso 7: Envio y espera
- Se muestra una pantalla de confirmacion con tiempo estimado de revision (24-48 horas habiles en MVP).
- El proveedor recibe una notificacion push y SMS cuando hay actualizacion de su estado.

---

## 3. Documentos Requeridos

### 3.1 Documentos obligatorios (MVP)

#### Cedula de ciudadania - Foto frontal

| Atributo | Detalle |
|---|---|
| **Que es** | Documento de identidad colombiano emitido por la Registraduria Nacional |
| **Formato** | Foto directa desde la camara del celular (no escaneada, no captura de pantalla) |
| **Validaciones** | Imagen nitida, datos legibles (nombre, numero, fecha de expedicion), sin recortes, sin reflejos excesivos |
| **Metadatos capturados** | EXIF de la imagen (fecha, dispositivo), resolucion, tamano |
| **Almacenamiento** | S3 con cifrado AES-256 server-side encryption |

#### Cedula de ciudadania - Foto posterior

| Atributo | Detalle |
|---|---|
| **Que es** | Reverso de la cedula que contiene el codigo de barras y datos biometricos impresos |
| **Formato** | Foto directa desde la camara del celular |
| **Validaciones** | Codigo de barras visible y completo, imagen nitida |
| **Uso futuro** | El codigo de barras permite validacion automatizada contra la Registraduria |

#### Selfie sosteniendo la cedula (prueba de vida)

| Atributo | Detalle |
|---|---|
| **Que es** | Fotografia del proveedor sosteniendo su cedula junto a su rostro |
| **Proposito** | Verificar que la persona que se registra es la misma que aparece en la cedula (prueba de vida basica) |
| **Validaciones** | Rostro visible y sin obstrucciones, cedula legible en la foto, iluminacion adecuada, coincidencia visual entre el rostro y la foto de la cedula |
| **Consideraciones** | No se permite uso de gafas de sol, gorras que oculten el rostro, o filtros digitales |

#### Formulario de consentimiento para verificacion de antecedentes

| Atributo | Detalle |
|---|---|
| **Que es** | Autorizacion expresa del proveedor para que Tavuel consulte sus antecedentes en las bases de datos oficiales colombianas |
| **Formato** | Aceptacion digital con checkbox individual para cada tipo de consulta |
| **Contenido legal** | Texto redactado conforme a la Ley 1581 de 2012 y la Ley 1266 de 2008 |
| **Registro** | Se almacena: texto exacto aceptado, version del documento, timestamp UTC, direccion IP, ID del dispositivo |

### 3.2 Documentos opcionales (MVP)

#### RUT (Registro Unico Tributario)

| Atributo | Detalle |
|---|---|
| **Que es** | Documento de registro tributario emitido por la DIAN |
| **Obligatorio** | No en MVP. Se vuelve obligatorio cuando el proveedor supera el umbral de ingresos que requiere facturacion formal |
| **Proposito** | Validar que el proveedor puede emitir facturas y esta registrado ante la DIAN |
| **Formato** | PDF descargado de la pagina de la DIAN o foto del documento impreso |
| **Validaciones** | NIT legible, nombre coincide con la cedula, estado activo |

#### Certificaciones profesionales

| Atributo | Detalle |
|---|---|
| **Que es** | Documentos que acreditan formacion o competencia en la categoria de servicio |
| **Obligatorio** | No en MVP. En fases futuras sera obligatorio para categorias de alto riesgo |
| **Ejemplos por categoria** | |
| - Electricidad | Certificado CONTE (Consejo Nacional de Tecnico Electricista), tarjeta profesional |
| - Gas | Certificacion de competencia laboral en instalaciones de gas |
| - Plomeria | Certificado de formacion SENA o equivalente |
| - Aseo | No aplica certificacion especifica |
| **Proposito** | Generar confianza adicional y permitir que el proveedor destaque en los resultados de busqueda con un badge de "Certificado" |

### 3.3 Matriz de documentos por categoria

| Documento | Aseo | Plomeria | Electricidad | Gas | Pintura | Cerrajeria |
|---|---|---|---|---|---|---|
| Cedula (frente) | Obligatorio | Obligatorio | Obligatorio | Obligatorio | Obligatorio | Obligatorio |
| Cedula (reverso) | Obligatorio | Obligatorio | Obligatorio | Obligatorio | Obligatorio | Obligatorio |
| Selfie con cedula | Obligatorio | Obligatorio | Obligatorio | Obligatorio | Obligatorio | Obligatorio |
| Consentimiento antecedentes | Obligatorio | Obligatorio | Obligatorio | Obligatorio | Obligatorio | Obligatorio |
| RUT | Opcional | Opcional | Opcional | Opcional | Opcional | Opcional |
| Cert. CONTE | N/A | N/A | Recomendado | N/A | N/A | N/A |
| Cert. Gas | N/A | N/A | N/A | Recomendado | N/A | N/A |
| Cert. SENA | Opcional | Recomendado | Recomendado | Recomendado | Opcional | Opcional |

---

## 4. Estados de Verificacion

### Definicion de estados

| Estado | Codigo | Descripcion | Acciones permitidas del proveedor |
|---|---|---|---|
| **Pendiente de documentos** | `PENDING_DOCUMENTS` | El proveedor creo su cuenta pero no ha completado la carga de todos los documentos obligatorios | Puede navegar la app en modo lectura, no puede recibir solicitudes de servicio |
| **Documentos enviados** | `DOCUMENTS_SUBMITTED` | Todos los documentos obligatorios fueron cargados y estan en cola para revision | Puede editar su perfil pero no puede modificar los documentos enviados. No puede recibir solicitudes |
| **En revision** | `UNDER_REVIEW` | Un administrador de Tavuel esta revisando activamente los documentos | Mismas restricciones que DOCUMENTS_SUBMITTED. El proveedor ve un indicador de que su caso esta siendo revisado |
| **Aprobado** | `APPROVED` | La verificacion fue exitosa. El proveedor esta habilitado para operar en la plataforma | Acceso completo: puede recibir solicitudes, aceptar trabajos, recibir pagos |
| **Rechazado** | `REJECTED` | Los documentos no pasaron la revision. Se indica el motivo especifico | Puede corregir y reenviar documentos (vuelve a DOCUMENTS_SUBMITTED). Maximo 3 intentos |
| **Suspendido** | `SUSPENDED` | La cuenta fue suspendida por incumplimiento, queja grave, o verificacion de antecedentes negativa | No puede operar. Puede ver el motivo de suspension y apelar si aplica |

### Reglas de transicion

| Transicion | De | A | Disparador | Automatico |
|---|---|---|---|---|
| Envio de documentos | `PENDING_DOCUMENTS` | `DOCUMENTS_SUBMITTED` | Proveedor carga todos los documentos obligatorios | Si |
| Inicio de revision | `DOCUMENTS_SUBMITTED` | `UNDER_REVIEW` | Administrador abre el caso en el dashboard | Si (al abrir) |
| Aprobacion | `UNDER_REVIEW` | `APPROVED` | Administrador aprueba la verificacion | No (manual) |
| Rechazo | `UNDER_REVIEW` | `REJECTED` | Administrador rechaza con motivo | No (manual) |
| Reenvio | `REJECTED` | `DOCUMENTS_SUBMITTED` | Proveedor corrige y reenvia documentos | Si |
| Suspension desde activo | `APPROVED` | `SUSPENDED` | Queja grave, antecedentes negativos, fraude detectado | Manual o automatico segun la causa |
| Reactivacion | `SUSPENDED` | `UNDER_REVIEW` | Apelacion aprobada o suspension temporal cumplida | No (manual) |
| Suspension por vencimiento | `APPROVED` | `PENDING_DOCUMENTS` | Vence el periodo de verificacion anual sin renovacion | Si (cron job) |

---

## 5. Diagrama de Estados

### Flujo principal de verificacion

```mermaid
stateDiagram-v2
    [*] --> PENDING_DOCUMENTS : Proveedor crea cuenta

    PENDING_DOCUMENTS --> DOCUMENTS_SUBMITTED : Carga todos los\ndocumentos obligatorios

    DOCUMENTS_SUBMITTED --> UNDER_REVIEW : Admin abre caso\npara revision

    UNDER_REVIEW --> APPROVED : Documentos validos\ny antecedentes limpios
    UNDER_REVIEW --> REJECTED : Documentos invalidos\no inconsistencias

    REJECTED --> DOCUMENTS_SUBMITTED : Proveedor corrige\ny reenvia (max 3 intentos)
    REJECTED --> [*] : Supera maximo\nde intentos

    APPROVED --> SUSPENDED : Queja grave /\nantecedentes negativos /\nfraude
    APPROVED --> PENDING_DOCUMENTS : Vencimiento anual\nsin renovacion

    SUSPENDED --> UNDER_REVIEW : Apelacion aceptada\no suspension temporal cumplida
    SUSPENDED --> [*] : Ban permanente
```

### Flujo de carga de documentos

```mermaid
flowchart TD
    A[Inicio carga de documentos] --> B[Foto cedula - frente]
    B --> B1{Imagen valida?}
    B1 -->|No| B2[Mostrar error especifico\ny solicitar nueva foto]
    B2 --> B
    B1 -->|Si| C[Foto cedula - reverso]
    C --> C1{Imagen valida?}
    C1 -->|No| C2[Mostrar error especifico]
    C2 --> C
    C1 -->|Si| D[Selfie sosteniendo cedula]
    D --> D1{Imagen valida?}
    D1 -->|No| D2[Mostrar error especifico]
    D2 --> D
    D1 -->|Si| E[Consentimiento de antecedentes]
    E --> E1{Todos los checkbox marcados?}
    E1 -->|No| E2[Indicar campos faltantes]
    E2 --> E
    E1 -->|Si| F[Documentos opcionales\nRUT / Certificaciones]
    F --> G[Resumen final de documentos]
    G --> H{Proveedor confirma envio?}
    H -->|Si| I[Estado cambia a\nDOCUMENTS_SUBMITTED]
    H -->|No| J[Puede editar antes de enviar]
    J --> G
```

### Flujo de revision administrativa

```mermaid
flowchart TD
    A[Cola de revision\nDOCUMENTS_SUBMITTED] --> B[Admin selecciona caso\nmas antiguo - FIFO]
    B --> C[Estado cambia a\nUNDER_REVIEW]
    C --> D[Revision de cedula frente]
    D --> D1{Datos legibles y validos?}
    D1 -->|No| R[RECHAZAR con motivo]
    D1 -->|Si| E[Revision de cedula reverso]
    E --> E1{Codigo de barras visible?}
    E1 -->|No| R
    E1 -->|Si| F[Revision de selfie con cedula]
    F --> F1{Coincide rostro con cedula?}
    F1 -->|No| R
    F1 -->|Si| G[Consulta de antecedentes]
    G --> G1{Antecedentes limpios?}
    G1 -->|No| R
    G1 -->|Si| H[Revision de documentos opcionales]
    H --> I[APROBAR]
    I --> J[Notificar proveedor\nvia push + SMS]
    R --> K[Seleccionar motivo de rechazo]
    K --> L[Agregar comentario\nespecifico]
    L --> J
```

---

## 6. Proceso de Revision Manual (MVP)

### 6.1 Dashboard de administracion

En el MVP, la verificacion es realizada por el equipo interno de Tavuel a traves de un dashboard de administracion con las siguientes funcionalidades:

#### Vista de cola de revision

```
+------------------------------------------------------------------+
| COLA DE VERIFICACION                          Pendientes: 47     |
+------------------------------------------------------------------+
| # | Proveedor        | Cedula     | Categoria    | Enviado      |
|---|------------------|------------|--------------|--------------|
| 1 | Maria Lopez G.   | 10234****  | Aseo         | hace 2h      |
| 2 | Carlos Perez R.  | 80456****  | Plomeria     | hace 3h      |
| 3 | Ana Torres M.    | 52789****  | Electricidad | hace 5h      |
+------------------------------------------------------------------+
| [Filtrar por categoria] [Ordenar por: Mas antiguo primero]       |
+------------------------------------------------------------------+
```

#### Vista de detalle del caso

El administrador ve en una sola pantalla:
- **Panel izquierdo:** Datos del proveedor (nombre, cedula, fecha de nacimiento, direccion, categorias).
- **Panel central:** Galeria de documentos con zoom, rotacion, y comparacion lado a lado.
- **Panel derecho:** Checklist de verificacion, campo de notas, y botones de accion (Aprobar / Rechazar).

### 6.2 Checklist de revision

El administrador debe completar cada punto antes de tomar una decision:

| # | Item de verificacion | Criterio de aprobacion |
|---|---|---|
| 1 | Cedula frontal legible | Nombre, numero, foto y fecha de expedicion son claramente legibles |
| 2 | Cedula reverso valido | Codigo de barras completo y visible, sin danos |
| 3 | Selfie coincide con cedula | El rostro en la selfie coincide razonablemente con la foto de la cedula. La cedula en la selfie es la misma que se subio por separado |
| 4 | Datos del perfil consistentes | Nombre y cedula del perfil coinciden con los documentos |
| 5 | Proveedor es mayor de 18 anos | Fecha de nacimiento en la cedula confirma mayoria de edad |
| 6 | Antecedentes judiciales | Sin registros negativos en la Policia Nacional |
| 7 | Antecedentes disciplinarios | Sin registros negativos en la Procuraduria |
| 8 | Antecedentes fiscales | Sin registros negativos en la Contraloria |
| 9 | Documentos no alterados | No hay senales de edicion digital, recortes, o manipulacion |
| 10 | Ubicacion dentro de cobertura | La direccion registrada esta dentro del area de operacion |

### 6.3 Motivos de rechazo predefinidos

| Codigo | Motivo | Mensaje al proveedor |
|---|---|---|
| `DOC_BLURRY` | Documento borroso | "La foto de tu cedula no es lo suficientemente nitida. Por favor toma una nueva foto con buena iluminacion." |
| `DOC_INCOMPLETE` | Documento incompleto | "La foto de tu cedula esta cortada o no muestra todos los datos. Asegurate de que se vea el documento completo." |
| `DOC_EXPIRED` | Cedula vencida | "Tu cedula aparece como vencida. Por favor sube un documento vigente." |
| `SELFIE_MISMATCH` | Selfie no coincide | "No pudimos confirmar que la persona en la selfie sea la misma de la cedula. Por favor toma una nueva selfie sosteniendo tu cedula junto a tu rostro." |
| `SELFIE_QUALITY` | Calidad de selfie | "La selfie no tiene suficiente calidad. Asegurate de tener buena iluminacion y que tu rostro y la cedula sean claramente visibles." |
| `DATA_MISMATCH` | Datos inconsistentes | "Los datos de tu perfil no coinciden con los de tu cedula. Por favor verifica tu nombre y numero de documento." |
| `BG_CHECK_FAIL` | Antecedentes negativos | "Tu verificacion de antecedentes no fue satisfactoria. Si crees que hay un error, puedes contactarnos para revisar tu caso." |
| `UNDERAGE` | Menor de edad | "Debes ser mayor de 18 anos para ofrecer servicios en Tavuel." |
| `DUPLICATE` | Cuenta duplicada | "Ya existe una cuenta registrada con este numero de cedula." |
| `FRAUD_SUSPECTED` | Sospecha de fraude | "Detectamos inconsistencias en tu documentacion. Contacta a soporte si necesitas ayuda." |

### 6.4 SLAs de revision

| Metrica | Objetivo MVP | Objetivo Post-MVP |
|---|---|---|
| Tiempo promedio de revision por caso | 10 minutos | 3 minutos (con automatizacion) |
| Tiempo maximo en cola | 48 horas habiles | 4 horas |
| Tasa de revision correcta | > 95% | > 99% |
| Casos revisados por admin por hora | 6-8 | N/A (automatizado) |

### 6.5 Escalamiento

Cuando un caso no es claro para el administrador de primer nivel:

1. El admin marca el caso como "Requiere escalamiento".
2. Se asigna a un revisor senior o al equipo legal de Tavuel.
3. El SLA para casos escalados es de 72 horas habiles.
4. Se registra el motivo de escalamiento para mejorar el proceso.

---

## 7. Verificacion Automatizada (Futuro)

### 7.1 Integracion con Verifik API

[Verifik](https://verifik.co) es un servicio colombiano de verificacion de identidad que ofrece:

- Validacion de cedula contra la Registraduria Nacional.
- Verificacion facial biometrica (comparacion selfie vs. foto de la cedula).
- Consulta de antecedentes en bases de datos publicas.
- Validacion de RUT contra la DIAN.

### 7.2 Flujo automatizado propuesto

```mermaid
sequenceDiagram
    participant P as Proveedor
    participant App as App Tavuel
    participant API as API Tavuel
    participant V as Verifik API
    participant S3 as AWS S3
    participant Admin as Dashboard Admin

    P->>App: Sube cedula (frente y reverso)
    App->>API: POST /providers/documents
    API->>S3: Almacena imagen cifrada
    API->>V: POST /verify/document (imagen cedula)
    V-->>API: Resultado OCR + validacion Registraduria

    P->>App: Toma selfie con cedula
    App->>API: POST /providers/documents/selfie
    API->>S3: Almacena imagen cifrada
    API->>V: POST /verify/face-match (selfie vs cedula)
    V-->>API: Resultado de coincidencia facial (score 0-100)

    API->>V: POST /verify/background-check (numero cedula)
    V-->>API: Resultado de antecedentes (Policia, Procuraduria, Contraloria)

    alt Score facial >= 85 AND antecedentes limpios AND documento valido
        API-->>App: Verificacion APROBADA automaticamente
        App-->>P: Notificacion de aprobacion
    else Score facial < 85 OR algun antecedente OR documento dudoso
        API->>Admin: Caso enviado a revision manual
        Admin-->>API: Decision del admin
        API-->>App: Resultado de la revision
        App-->>P: Notificacion con resultado
    end
```

### 7.3 Criterios de aprobacion automatica

| Criterio | Umbral |
|---|---|
| Score de coincidencia facial | >= 85/100 |
| Validacion de cedula en Registraduria | Positiva (cedula existe y datos coinciden) |
| Antecedentes judiciales | Sin registros |
| Antecedentes disciplinarios | Sin registros |
| Antecedentes fiscales | Sin registros |
| Calidad de imagen (OCR confidence) | >= 90% |

Si alguno de estos criterios no se cumple, el caso se envia automaticamente a revision manual.

### 7.4 Plan de migracion MVP a automatizado

| Fase | Periodo | Alcance |
|---|---|---|
| **Fase 1** (MVP) | Meses 1-3 | 100% revision manual |
| **Fase 2** | Meses 4-6 | OCR automatico + revision manual de antecedentes |
| **Fase 3** | Meses 7-9 | Verificacion facial automatica + antecedentes via Verifik |
| **Fase 4** | Mes 10+ | Aprobacion automatica para casos claros, revision manual solo para excepciones |

---

## 8. Verificacion de Antecedentes

### 8.1 Tipos de antecedentes consultados

#### Antecedentes judiciales - Policia Nacional de Colombia

| Atributo | Detalle |
|---|---|
| **Fuente** | Policia Nacional de Colombia - Sistema de consulta de antecedentes |
| **URL de consulta** | https://antecedentes.policia.gov.co |
| **Que verifica** | Existencia de procesos penales, ordenes de captura, registros en el sistema penal |
| **Frecuencia de consulta** | Al momento del registro y en cada renovacion anual |
| **Criterio de rechazo** | Cualquier antecedente penal vigente. Antecedentes resueltos se evaluan caso por caso |
| **Metodo MVP** | Consulta manual por el administrador en el portal de la Policia Nacional |
| **Metodo futuro** | Consulta automatizada via Verifik API |

#### Antecedentes disciplinarios - Procuraduria General de la Nacion

| Atributo | Detalle |
|---|---|
| **Fuente** | Procuraduria General de la Nacion - SIRI |
| **URL de consulta** | https://www.procuraduria.gov.co/Pages/Consulta-de-Antecedentes.aspx |
| **Que verifica** | Sanciones disciplinarias a servidores publicos, inhabilidades para contratar con el Estado |
| **Relevancia** | Indica patrones de comportamiento. No es descalificante automatico para todas las categorias |
| **Criterio de evaluacion** | Inhabilidades vigentes resultan en rechazo. Sanciones pasadas se evaluan segun gravedad |

#### Antecedentes fiscales - Contraloria General de la Republica

| Atributo | Detalle |
|---|---|
| **Fuente** | Contraloria General de la Republica - SIRECI |
| **URL de consulta** | https://www.contraloria.gov.co/web/guest/persona-natural |
| **Que verifica** | Responsabilidades fiscales, boletines de deudores del Estado |
| **Relevancia** | Indica problemas de responsabilidad financiera |
| **Criterio de evaluacion** | Responsabilidad fiscal vigente resulta en rechazo |

### 8.2 Proceso de consulta (MVP)

```mermaid
flowchart TD
    A[Admin abre caso de verificacion] --> B[Copia numero de cedula]
    B --> C[Consulta portal Policia Nacional]
    C --> C1{Antecedentes limpios?}
    C1 -->|No| R[Documentar hallazgo\ny rechazar o escalar]
    C1 -->|Si| D[Consulta portal Procuraduria]
    D --> D1{Sin sanciones vigentes?}
    D1 -->|No| R
    D1 -->|Si| E[Consulta portal Contraloria]
    E --> E1{Sin responsabilidad fiscal?}
    E1 -->|No| R
    E1 -->|Si| F[Marcar antecedentes como LIMPIOS]
    F --> G[Guardar captura de pantalla\ncomo evidencia]
    G --> H[Continuar con revision\nde documentos]
    R --> I[Guardar captura de pantalla\ncomo evidencia]
    I --> J[Notificar al proveedor]
```

### 8.3 Registro de evidencia

Para cada consulta de antecedentes se almacena:

| Dato | Descripcion |
|---|---|
| `background_check_id` | UUID unico de la consulta |
| `provider_id` | ID del proveedor |
| `check_type` | `JUDICIAL` / `DISCIPLINARY` / `FISCAL` |
| `source` | URL de la fuente consultada |
| `result` | `CLEAN` / `HAS_RECORDS` / `ERROR` |
| `evidence_s3_key` | Referencia a la captura de pantalla almacenada en S3 |
| `checked_by` | ID del administrador que realizo la consulta |
| `checked_at` | Timestamp UTC de la consulta |
| `notes` | Notas adicionales del administrador |
| `expires_at` | Fecha de vencimiento (1 ano desde la consulta) |

---

## 9. Re-verificacion y Renovacion Anual

### 9.1 Politica de renovacion

La verificacion de un proveedor tiene una vigencia de **12 meses** desde la fecha de aprobacion. Esto garantiza que:

- Los antecedentes del proveedor se mantienen actualizados.
- Los documentos de identidad no han vencido.
- El proveedor sigue cumpliendo los requisitos de la plataforma.

### 9.2 Cronograma de renovacion

```mermaid
gantt
    title Ciclo de Renovacion de Verificacion
    dateFormat  YYYY-MM-DD
    section Notificaciones
    Recordatorio 60 dias antes    :milestone, m1, 2026-11-01, 0d
    Recordatorio 30 dias antes    :milestone, m2, 2026-12-01, 0d
    Recordatorio 15 dias antes    :milestone, m3, 2026-12-16, 0d
    Recordatorio 7 dias antes     :milestone, m4, 2026-12-24, 0d
    Recordatorio diario           :active, d1, 2026-12-25, 2026-12-31
    section Estado
    Periodo de gracia (7 dias)    :crit, g1, 2027-01-01, 2027-01-07
    Suspension automatica         :milestone, s1, 2027-01-08, 0d
```

### 9.3 Proceso de renovacion

| Fase | Tiempo antes del vencimiento | Accion |
|---|---|---|
| **Recordatorio inicial** | 60 dias | Notificacion push + in-app: "Tu verificacion vence en 60 dias. Inicia tu renovacion." |
| **Segundo recordatorio** | 30 dias | Notificacion push + SMS: "Faltan 30 dias para que venza tu verificacion." |
| **Recordatorio urgente** | 15 dias | Notificacion push + SMS + banner persistente en la app |
| **Recordatorio critico** | 7 dias | Notificacion diaria + limitacion de nuevas solicitudes |
| **Vencimiento** | 0 dias | Se restringe la recepcion de nuevas solicitudes. Trabajos en curso pueden completarse |
| **Periodo de gracia** | +7 dias | El proveedor puede renovar sin perder su historial ni calificaciones |
| **Suspension** | +8 dias | Estado cambia a `PENDING_DOCUMENTS`. El proveedor no es visible en la plataforma |

### 9.4 Documentos requeridos para renovacion

| Documento | Siempre requerido | Condicion |
|---|---|---|
| Selfie actualizada con cedula | Si | Siempre en cada renovacion |
| Cedula frente y reverso | Condicional | Solo si la cedula fue renovada o cambio de formato |
| Consentimiento de antecedentes | Si | Se requiere nuevo consentimiento en cada ciclo |
| Consulta de antecedentes | Si | Se ejecuta la verificacion completa nuevamente |
| RUT actualizado | Condicional | Si el proveedor ahora supera el umbral de facturacion |
| Certificaciones profesionales | Condicional | Si se agregaron nuevas categorias de servicio |

### 9.5 Renovacion automatica parcial

Para proveedores con historial impecable (rating >= 4.5, sin quejas graves, mas de 50 servicios completados), la renovacion puede ser simplificada:

- Solo se requiere nueva selfie con cedula y nuevo consentimiento de antecedentes.
- La consulta de antecedentes se realiza automaticamente.
- Si todo esta limpio, se renueva sin revision manual.

---

## 10. Politicas de Suspension y Bloqueo

### 10.1 Tipos de suspension

#### Suspension temporal

| Atributo | Detalle |
|---|---|
| **Duracion** | 7 a 90 dias, segun la gravedad |
| **Causas** | Quejas repetidas de clientes, incumplimiento menor de terminos, verificacion vencida sin renovar |
| **Efecto** | El proveedor no puede recibir nuevas solicitudes. Su perfil no aparece en busquedas. Los trabajos programados se reasignan |
| **Reactivacion** | Automatica al cumplir el periodo, o manual tras resolucion del caso |
| **Notificacion** | Push + SMS + Email con motivo, duracion, y pasos para resolver |

#### Suspension indefinida

| Atributo | Detalle |
|---|---|
| **Duracion** | Hasta que se resuelva la situacion |
| **Causas** | Investigacion en curso por queja grave, antecedentes negativos descubiertos, sospecha de fraude en proceso de investigacion |
| **Efecto** | Igual que suspension temporal pero sin fecha de reactivacion definida |
| **Reactivacion** | Solo tras decision del comite de confianza y seguridad |

#### Ban permanente

| Atributo | Detalle |
|---|---|
| **Duracion** | Permanente. Sin posibilidad de reactivacion |
| **Causas** | Delito comprobado contra un cliente, fraude confirmado, suplantacion de identidad, reincidencia tras multiples suspensiones |
| **Efecto** | Cuenta desactivada permanentemente. Numero de cedula bloqueado para futuros registros |
| **Apelacion** | No aplica para casos de delito. Para otros casos, una unica apelacion ante el comite de confianza y seguridad dentro de los 30 dias siguientes |

### 10.2 Escala de consecuencias

```mermaid
flowchart TD
    A[Incidente reportado] --> B{Gravedad}

    B -->|Leve| C[Advertencia escrita]
    C --> C1[Se registra en historial]
    C1 --> C2{Reincidencia en 90 dias?}
    C2 -->|Si| D
    C2 -->|No| C3[Caso cerrado]

    B -->|Moderada| D[Suspension temporal\n7-30 dias]
    D --> D1[Se registra en historial]
    D1 --> D2{Reincidencia post-suspension?}
    D2 -->|Si| E
    D2 -->|No| D3[Reactivacion normal]

    B -->|Grave| E[Suspension indefinida\n+ Investigacion]
    E --> E1{Resultado de investigacion}
    E1 -->|Absuelto| E2[Reactivacion con\ncondiciones]
    E1 -->|Culpable| F

    B -->|Critica| F[Ban permanente]
    F --> F1[Cedula bloqueada\nen el sistema]
    F1 --> F2[Reporte a autoridades\nsi aplica]
```

### 10.3 Tabla de infracciones y consecuencias

| Infraccion | Gravedad | Primera vez | Segunda vez | Tercera vez |
|---|---|---|---|---|
| Llegar tarde sin avisar | Leve | Advertencia | Suspension 7 dias | Suspension 30 dias |
| No presentarse a un servicio confirmado | Moderada | Suspension 7 dias | Suspension 30 dias | Suspension indefinida |
| Cobrar por fuera de la plataforma | Moderada | Suspension 15 dias | Suspension 60 dias | Ban permanente |
| Trabajo de mala calidad comprobada | Moderada | Advertencia + capacitacion | Suspension 30 dias | Suspension indefinida |
| Comportamiento irrespetuoso | Moderada | Suspension 15 dias | Suspension 60 dias | Ban permanente |
| Dano intencional a propiedad | Grave | Suspension indefinida | Ban permanente | N/A |
| Robo o hurto | Critica | Ban permanente + reporte a autoridades | N/A | N/A |
| Acoso o violencia | Critica | Ban permanente + reporte a autoridades | N/A | N/A |
| Suplantacion de identidad | Critica | Ban permanente | N/A | N/A |
| Documentos falsificados | Critica | Ban permanente | N/A | N/A |

### 10.4 Proceso de apelacion

1. El proveedor recibe notificacion de la decision con motivo detallado.
2. Tiene 15 dias calendario para presentar apelacion a traves del canal de soporte.
3. La apelacion debe incluir evidencia o argumentos que contradigan la decision.
4. El comite de confianza y seguridad revisa la apelacion en un plazo de 10 dias habiles.
5. La decision del comite es comunicada por escrito y es definitiva.
6. En caso de ban permanente por delitos, no hay proceso de apelacion.

---

## 11. Manejo de Datos y Cumplimiento Legal

### 11.1 Arquitectura de almacenamiento

```mermaid
flowchart TD
    subgraph Cliente
        A[App del proveedor]
    end

    subgraph API
        B[API Gateway]
        C[Servicio de verificacion]
    end

    subgraph Almacenamiento
        D[Amazon S3\nDocumentos cifrados\nAES-256-SSE]
        E[PostgreSQL RDS\nMetadatos y estados\nCifrado en reposo]
    end

    subgraph Seguridad
        F[AWS KMS\nGestion de llaves]
        G[AWS CloudTrail\nAuditoria de acceso]
    end

    A -->|HTTPS + TLS 1.3| B
    B --> C
    C -->|Presigned URL\nexpira en 5 min| D
    C -->|Conexion cifrada| E
    D -.->|Llave maestra| F
    E -.->|Llave maestra| F
    D -.->|Log de acceso| G
    E -.->|Log de acceso| G
```

### 11.2 Almacenamiento de documentos en S3

| Configuracion | Valor |
|---|---|
| **Bucket** | `tavuel-provider-documents-{env}` |
| **Region** | `us-east-1` (con replica a `sa-east-1` para latencia) |
| **Cifrado** | AES-256 Server-Side Encryption con llaves gestionadas por AWS KMS |
| **Versionamiento** | Habilitado (para auditoria) |
| **Acceso publico** | Bloqueado completamente (Block Public Access habilitado) |
| **Acceso a documentos** | Solo via presigned URLs con expiracion de 5 minutos, generados por el servicio de verificacion |
| **Estructura de carpetas** | `/{provider_id}/{document_type}/{timestamp}_{uuid}.{ext}` |
| **Ciclo de vida** | Transicion a S3 Glacier despues de 1 ano, eliminacion despues de 5 anos |
| **Replicacion** | Cross-region replication a `sa-east-1` para disaster recovery |

### 11.3 Politicas de retencion de datos

| Tipo de dato | Retencion activa | Retencion archivo | Eliminacion |
|---|---|---|---|
| Fotos de cedula | Mientras el proveedor este activo + 1 ano | Glacier por 4 anos adicionales | 5 anos despues de la ultima verificacion |
| Selfie con cedula | Mientras este activo + 6 meses | Glacier por 2 anos | 2.5 anos despues de la ultima verificacion |
| Capturas de antecedentes | 1 ano (hasta la renovacion) | Glacier por 4 anos | 5 anos despues de la consulta |
| Consentimientos firmados | Mientras el proveedor este registrado + 10 anos | Archivo permanente | Nunca (obligacion legal) |
| Logs de acceso a documentos | 2 anos | 3 anos adicionales | 5 anos |
| Datos del perfil | Mientras este activo | 5 anos despues de la baja | 5 anos despues de la baja |

### 11.4 Cumplimiento con Ley 1581 de 2012 (Habeas Data)

La Ley 1581 de 2012 es el regimen general de proteccion de datos personales en Colombia. Tavuel cumple con los siguientes principios:

| Principio | Implementacion en Tavuel |
|---|---|
| **Legalidad** | El tratamiento de datos se realiza conforme a la ley colombiana. Los datos sensibles (biometricos, antecedentes) reciben proteccion reforzada |
| **Finalidad** | Los datos se recopilan exclusivamente para verificar la identidad y antecedentes del proveedor. No se usan para fines comerciales ni se comparten con terceros sin consentimiento |
| **Libertad** | El tratamiento requiere consentimiento previo, expreso e informado del proveedor. El proveedor puede revocar su consentimiento en cualquier momento |
| **Veracidad** | La informacion recopilada es verificada contra fuentes oficiales. Los datos inexactos se corrigen o eliminan |
| **Transparencia** | El proveedor tiene derecho a conocer que datos tenemos, para que los usamos, y quien tiene acceso a ellos |
| **Acceso y circulacion restringida** | Solo personal autorizado de Tavuel puede acceder a los documentos. Todo acceso queda registrado en logs de auditoria |
| **Seguridad** | Cifrado en transito (TLS 1.3) y en reposo (AES-256). Control de acceso basado en roles (RBAC). Monitoreo continuo |
| **Confidencialidad** | Todo el personal con acceso a datos firma acuerdo de confidencialidad. Los datos no se comparten sin base legal |

### 11.5 Derechos del proveedor (ARCO)

| Derecho | Descripcion | Implementacion |
|---|---|---|
| **Acceso** | El proveedor puede solicitar una copia de todos sus datos personales almacenados | Endpoint `GET /providers/me/data-export` genera un archivo con todos los datos en formato JSON |
| **Rectificacion** | El proveedor puede solicitar la correccion de datos inexactos | Solicitud a traves de soporte. Se verifica contra documentos y se corrige en 5 dias habiles |
| **Cancelacion** | El proveedor puede solicitar la eliminacion de sus datos | Se eliminan todos los datos excepto los que tienen obligacion legal de retencion. Proceso irreversible |
| **Oposicion** | El proveedor puede oponerse al tratamiento de sus datos para fines especificos | Se evalua la solicitud. Si el tratamiento es necesario para el servicio, se informa al proveedor |

### 11.6 Registro de tratamiento de datos

Tavuel mantiene un registro de todas las operaciones de tratamiento de datos personales, como lo exige la Superintendencia de Industria y Comercio (SIC):

| Campo | Descripcion |
|---|---|
| `treatment_id` | Identificador unico del tratamiento |
| `data_subject_id` | ID del proveedor titular de los datos |
| `data_type` | Tipo de dato tratado (cedula, selfie, antecedentes, etc.) |
| `purpose` | Finalidad especifica del tratamiento |
| `legal_basis` | Base legal (consentimiento, obligacion legal, interes legitimo) |
| `processor` | Responsable del tratamiento (Tavuel o tercero como Verifik) |
| `access_log` | Registro de quien accedio al dato, cuando, y por que |
| `retention_period` | Periodo de retencion aplicable |
| `deletion_date` | Fecha programada de eliminacion |

### 11.7 Registro ante la SIC

Tavuel registra sus bases de datos que contienen datos personales ante el Registro Nacional de Bases de Datos (RNBD) de la Superintendencia de Industria y Comercio, segun lo establecido en el Decreto 886 de 2014.

Bases de datos registradas:

| Base de datos | Tipo de datos | Finalidad |
|---|---|---|
| `proveedores_identidad` | Datos personales + biometricos | Verificacion de identidad de proveedores |
| `proveedores_antecedentes` | Datos sensibles | Verificacion de antecedentes judiciales, disciplinarios y fiscales |
| `proveedores_documentos` | Documentos de identidad | Almacenamiento de copias de documentos para verificacion |
| `consentimientos` | Registros de autorizacion | Evidencia de consentimiento informado |

### 11.8 Controles de seguridad

| Control | Implementacion |
|---|---|
| **Cifrado en transito** | TLS 1.3 obligatorio para todas las conexiones |
| **Cifrado en reposo** | AES-256 via AWS KMS para S3 y RDS |
| **Control de acceso** | RBAC con principio de minimo privilegio. Los administradores de verificacion solo ven documentos del caso asignado |
| **Autenticacion de admin** | MFA obligatorio para acceso al dashboard de verificacion |
| **Auditoria de acceso** | CloudTrail registra todo acceso a S3 y RDS. Logs inmutables en bucket separado |
| **Enmascaramiento** | Numeros de cedula se muestran parcialmente (ej: 1023****90) en interfaces que no requieren el dato completo |
| **Rotacion de llaves** | Las llaves KMS se rotan automaticamente cada 365 dias |
| **Monitoreo de anomalias** | Alertas automaticas si un administrador accede a mas de 50 documentos en una hora |
| **Eliminacion segura** | Los documentos eliminados se sobrescriben y no son recuperables |

---

## Anexo A: Modelo de Datos

### Tabla `provider_verifications`

```sql
CREATE TABLE provider_verifications (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    provider_id         UUID NOT NULL REFERENCES providers(id),
    status              VARCHAR(30) NOT NULL DEFAULT 'PENDING_DOCUMENTS',
    attempt_number      INTEGER NOT NULL DEFAULT 1,
    submitted_at        TIMESTAMP WITH TIME ZONE,
    reviewed_at         TIMESTAMP WITH TIME ZONE,
    reviewed_by         UUID REFERENCES admin_users(id),
    rejection_reason    VARCHAR(50),
    rejection_details   TEXT,
    approved_at         TIMESTAMP WITH TIME ZONE,
    expires_at          TIMESTAMP WITH TIME ZONE,
    created_at          TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_at          TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),

    CONSTRAINT valid_status CHECK (status IN (
        'PENDING_DOCUMENTS', 'DOCUMENTS_SUBMITTED', 'UNDER_REVIEW',
        'APPROVED', 'REJECTED', 'SUSPENDED'
    )),
    CONSTRAINT max_attempts CHECK (attempt_number <= 3)
);

CREATE INDEX idx_verifications_provider ON provider_verifications(provider_id);
CREATE INDEX idx_verifications_status ON provider_verifications(status);
CREATE INDEX idx_verifications_expires ON provider_verifications(expires_at);
```

### Tabla `provider_documents`

```sql
CREATE TABLE provider_documents (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    provider_id         UUID NOT NULL REFERENCES providers(id),
    verification_id     UUID NOT NULL REFERENCES provider_verifications(id),
    document_type       VARCHAR(50) NOT NULL,
    s3_bucket           VARCHAR(100) NOT NULL,
    s3_key              VARCHAR(500) NOT NULL,
    file_hash           VARCHAR(64) NOT NULL,
    file_size_bytes     INTEGER NOT NULL,
    mime_type           VARCHAR(50) NOT NULL,
    upload_ip           INET,
    upload_device_id    VARCHAR(200),
    metadata            JSONB DEFAULT '{}',
    created_at          TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    deleted_at          TIMESTAMP WITH TIME ZONE,

    CONSTRAINT valid_document_type CHECK (document_type IN (
        'CEDULA_FRONT', 'CEDULA_BACK', 'SELFIE_WITH_CEDULA',
        'RUT', 'PROFESSIONAL_CERT', 'BACKGROUND_CONSENT'
    ))
);

CREATE INDEX idx_documents_provider ON provider_documents(provider_id);
CREATE INDEX idx_documents_verification ON provider_documents(verification_id);
```

### Tabla `background_checks`

```sql
CREATE TABLE background_checks (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    provider_id         UUID NOT NULL REFERENCES providers(id),
    verification_id     UUID NOT NULL REFERENCES provider_verifications(id),
    check_type          VARCHAR(30) NOT NULL,
    source_url          VARCHAR(500),
    result              VARCHAR(20) NOT NULL,
    evidence_s3_key     VARCHAR(500),
    checked_by          UUID REFERENCES admin_users(id),
    checked_at          TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    notes               TEXT,
    expires_at          TIMESTAMP WITH TIME ZONE NOT NULL,
    created_at          TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),

    CONSTRAINT valid_check_type CHECK (check_type IN (
        'JUDICIAL', 'DISCIPLINARY', 'FISCAL'
    )),
    CONSTRAINT valid_result CHECK (result IN (
        'CLEAN', 'HAS_RECORDS', 'ERROR', 'PENDING'
    ))
);

CREATE INDEX idx_bg_checks_provider ON background_checks(provider_id);
CREATE INDEX idx_bg_checks_expires ON background_checks(expires_at);
```

### Tabla `verification_audit_log`

```sql
CREATE TABLE verification_audit_log (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    provider_id         UUID NOT NULL,
    verification_id     UUID,
    action              VARCHAR(50) NOT NULL,
    performed_by        UUID,
    performed_by_role   VARCHAR(30),
    old_status          VARCHAR(30),
    new_status          VARCHAR(30),
    details             JSONB DEFAULT '{}',
    ip_address          INET,
    user_agent          TEXT,
    created_at          TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_audit_provider ON verification_audit_log(provider_id);
CREATE INDEX idx_audit_created ON verification_audit_log(created_at);
```

---

## Anexo B: Endpoints de API

| Metodo | Endpoint | Descripcion | Rol |
|---|---|---|---|
| `POST` | `/api/v1/providers/documents` | Subir un documento de verificacion | Proveedor |
| `GET` | `/api/v1/providers/me/verification` | Consultar estado de verificacion actual | Proveedor |
| `GET` | `/api/v1/providers/me/documents` | Listar documentos subidos | Proveedor |
| `DELETE` | `/api/v1/providers/me/documents/{id}` | Eliminar un documento (solo en estado PENDING_DOCUMENTS) | Proveedor |
| `POST` | `/api/v1/providers/me/verification/submit` | Enviar documentos para revision | Proveedor |
| `GET` | `/api/v1/admin/verifications` | Listar verificaciones pendientes | Admin |
| `GET` | `/api/v1/admin/verifications/{id}` | Ver detalle de una verificacion | Admin |
| `POST` | `/api/v1/admin/verifications/{id}/approve` | Aprobar una verificacion | Admin |
| `POST` | `/api/v1/admin/verifications/{id}/reject` | Rechazar una verificacion | Admin |
| `POST` | `/api/v1/admin/verifications/{id}/suspend` | Suspender a un proveedor | Admin |
| `GET` | `/api/v1/admin/verifications/{id}/documents/{doc_id}/url` | Obtener presigned URL de un documento | Admin |
| `GET` | `/api/v1/providers/me/data-export` | Exportar todos los datos personales del proveedor | Proveedor |

---

## Anexo C: Notificaciones

| Evento | Canal | Mensaje |
|---|---|---|
| Documentos enviados | Push | "Recibimos tus documentos. Te notificaremos cuando tu verificacion este lista (24-48 horas habiles)." |
| Verificacion aprobada | Push + SMS | "Tu cuenta ha sido verificada. Ya puedes recibir solicitudes de servicio en Tavuel." |
| Verificacion rechazada | Push + SMS | "Tu verificacion necesita ajustes: {motivo}. Ingresa a la app para corregir tus documentos." |
| Cuenta suspendida | Push + SMS + Email | "Tu cuenta ha sido suspendida: {motivo}. Contacta a soporte si necesitas mas informacion." |
| Renovacion en 60 dias | Push | "Tu verificacion vence en 60 dias. Inicia tu renovacion para seguir ofreciendo tus servicios." |
| Renovacion en 7 dias | Push + SMS | "URGENTE: Tu verificacion vence en 7 dias. Renueva ahora para no perder acceso a la plataforma." |
| Verificacion vencida | Push + SMS | "Tu verificacion ha vencido. Renueva tus documentos para reactivar tu cuenta." |
| Ban permanente | SMS + Email | "Tu cuenta en Tavuel ha sido desactivada permanentemente: {motivo}." |
