# Setup de Desarrollo Local

## Prerequisitos

| Herramienta | Versión mínima | Instalación |
|-------------|---------------|-------------|
| **Git** | 2.30+ | [git-scm.com](https://git-scm.com) |
| **Node.js** | 20 LTS | [nodejs.org](https://nodejs.org) (recomendado: usar `nvm`) |
| **pnpm** | 9.x | `npm install -g pnpm` |
| **Docker Desktop** | 4.x | [docker.com](https://www.docker.com/products/docker-desktop/) |
| **Flutter** | 3.x | [flutter.dev/get-started](https://docs.flutter.dev/get-started/install) |
| **Android Studio** | Latest | [developer.android.com](https://developer.android.com/studio) |
| **VS Code** | Latest | [code.visualstudio.com](https://code.visualstudio.com) |

### Extensiones de VS Code recomendadas

**Para backend (NestJS):**
- ESLint
- Prettier
- Prisma
- Thunder Client (REST client)
- Docker

**Para Flutter:**
- Flutter
- Dart
- Flutter Riverpod Snippets

**Para frontend (Next.js):**
- ESLint
- Prettier
- Tailwind CSS IntelliSense

## 1. Clonar los repos

```bash
# Crear directorio del proyecto
mkdir Tavuel && cd Tavuel

# Clonar todos los repos
git clone https://github.com/Alvisor/Tavuel-App.git
git clone https://github.com/Alvisor/Tavuel-Back.git
git clone https://github.com/Alvisor/Tavuel-Front.git
git clone https://github.com/Alvisor/Tavuel-Architecture.git
```

## 2. Backend (Tavuel-Back)

### Levantar servicios con Docker

```bash
cd Tavuel-Back

# Levantar PostgreSQL, Redis y MinIO
docker compose up -d

# Verificar que los servicios están corriendo
docker compose ps
```

Servicios disponibles:
| Servicio | Puerto | Credenciales |
|----------|--------|-------------|
| PostgreSQL | 5432 | `tavuel` / `tavuel_dev` |
| Redis | 6379 | Sin contraseña |
| MinIO (S3 local) | 9000 (API) / 9001 (Console) | `minioadmin` / `minioadmin` |

### Configurar variables de entorno

```bash
# Copiar archivo de ejemplo
cp .env.example .env

# Editar si es necesario (los valores por defecto funcionan con docker-compose)
```

### Instalar dependencias y ejecutar

```bash
# Instalar dependencias
pnpm install

# Ejecutar migraciones de Prisma
pnpm prisma migrate dev

# Seed de datos iniciales (categorías, servicios, admin)
pnpm prisma db seed

# Iniciar en modo desarrollo
pnpm run start:dev
```

**Backend disponible en:** http://localhost:3000
**Swagger docs:** http://localhost:3000/api/docs
**Prisma Studio:** `pnpm prisma studio` → http://localhost:5555

### Comandos útiles del backend

```bash
pnpm run start:dev       # Desarrollo con hot-reload
pnpm run start:debug     # Debug mode (Node inspector)
pnpm run build           # Build de producción
pnpm run test            # Unit tests
pnpm run test:e2e        # End-to-end tests
pnpm prisma migrate dev  # Crear/aplicar migración
pnpm prisma studio       # UI visual de la base de datos
pnpm prisma generate     # Regenerar Prisma Client
```

## 3. App móvil (Tavuel-App)

### Configurar Flutter

```bash
cd Tavuel-App

# Verificar instalación de Flutter
flutter doctor

# Obtener dependencias
flutter pub get

# Generar código (Riverpod, json_serializable, etc.)
dart run build_runner build
```

### Ejecutar la app

```bash
# Listar dispositivos disponibles
flutter devices

# Ejecutar en Android emulador
flutter run

# Ejecutar en dispositivo específico
flutter run -d <device-id>

# Ejecutar en Chrome (debug web)
flutter run -d chrome
```

### Configurar entorno

Editar `lib/core/constants/env.dart`:
```dart
// Apuntar al backend local
// Si usas emulador Android: 10.0.2.2 en vez de localhost
static const String apiBaseUrl = 'http://10.0.2.2:3000/v1';
```

## 4. Admin Frontend (Tavuel-Front)

```bash
cd Tavuel-Front

# Instalar dependencias
pnpm install

# Copiar variables de entorno
cp .env.example .env.local

# Iniciar en modo desarrollo
pnpm dev
```

**Admin disponible en:** http://localhost:3001

## 5. Verificar que todo funciona

1. Docker services running: `docker compose ps` (en Tavuel-Back)
2. Backend: Abrir http://localhost:3000/api/docs — debe mostrar Swagger
3. App: `flutter run` — debe compilar y mostrar pantalla de login
4. Admin: Abrir http://localhost:3001 — debe mostrar login del admin

## Troubleshooting

### Puerto 3000 ocupado
```bash
# Windows
netstat -ano | findstr :3000
taskkill /PID <PID> /F

# Mac/Linux
lsof -i :3000
kill -9 <PID>
```

### Docker no levanta PostgreSQL
```bash
# Verificar logs
docker compose logs postgres

# Reiniciar limpio
docker compose down -v
docker compose up -d
```

### Prisma migrate falla
```bash
# Reset completo de la base de datos
pnpm prisma migrate reset

# Esto borra todos los datos y re-ejecuta migraciones + seed
```

### Flutter no encuentra dispositivos
```bash
# Verificar configuración
flutter doctor -v

# Reiniciar ADB (Android)
adb kill-server && adb start-server
```

### MinIO: crear bucket inicial
```bash
# Acceder a MinIO Console: http://localhost:9001
# Login: minioadmin / minioadmin
# Crear buckets: tavuel-evidence, tavuel-avatars, tavuel-documents
```
