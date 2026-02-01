# Git Workflow — Equipo Tavuel

## Estrategia de branches

Usamos **GitHub Flow simplificado** adaptado para un equipo de 2 personas.

```
main (producción)
 └── develop (integración)
      ├── feature/auth-google-signin
      ├── feature/booking-lifecycle
      ├── fix/payment-timeout
      └── hotfix/login-crash
```

### Branches principales

| Branch | Propósito | Protecciones |
|--------|-----------|-------------|
| `main` | Producción. Solo código probado y estable | PR obligatorio, al menos 1 review |
| `develop` | Integración. Features completados listos para testing | PR obligatorio |

### Branches de trabajo

| Prefijo | Uso | Ejemplo |
|---------|-----|---------|
| `feature/` | Nueva funcionalidad | `feature/booking-creation` |
| `fix/` | Corrección de bug | `fix/payment-duplicate-charge` |
| `hotfix/` | Fix urgente en producción | `hotfix/login-crash` |
| `chore/` | Mantenimiento, dependencias, CI | `chore/update-prisma` |
| `docs/` | Documentación | `docs/api-error-codes` |

## Flujo de trabajo diario

### 1. Crear feature branch
```bash
# Asegurarse de estar en develop actualizado
git checkout develop
git pull origin develop

# Crear branch de trabajo
git checkout -b feature/nombre-descriptivo
```

### 2. Hacer commits
```bash
# Commits frecuentes y atómicos
git add <archivos>
git commit -m "feat(bookings): add booking creation endpoint"
```

### 3. Push y crear PR
```bash
# Push al remoto
git push -u origin feature/nombre-descriptivo

# Crear PR hacia develop
gh pr create --base develop --title "feat(bookings): booking creation flow" --body "..."
```

### 4. Code review
- El otro miembro del equipo revisa el PR
- Si hay comentarios, se resuelven
- Aprobación y merge a `develop`

### 5. Release a producción
```bash
# Cuando develop está estable
# Crear PR de develop → main
gh pr create --base main --head develop --title "Release: v0.1.0"
```

## Convención de commits

Usamos **Conventional Commits**:

```
<tipo>(<scope>): <descripción>

[cuerpo opcional]

[footer opcional]
```

### Tipos

| Tipo | Descripción | Ejemplo |
|------|-------------|---------|
| `feat` | Nueva funcionalidad | `feat(auth): add Google Sign-In` |
| `fix` | Corrección de bug | `fix(payments): prevent duplicate charges` |
| `docs` | Documentación | `docs(api): add error codes documentation` |
| `style` | Formato, sin cambio lógico | `style(bookings): fix linting errors` |
| `refactor` | Refactoring sin cambio funcional | `refactor(providers): extract verification logic` |
| `test` | Agregar o modificar tests | `test(bookings): add unit tests for status transitions` |
| `chore` | Mantenimiento | `chore: update dependencies` |

### Scopes (por repo)

**Tavuel-Back:**
`auth`, `users`, `providers`, `verification`, `services`, `bookings`, `payments`, `reviews`, `pqrs`, `notifications`, `media`, `chat`, `admin`, `prisma`, `config`

**Tavuel-App:**
`auth`, `bookings`, `home`, `search`, `tracking`, `reviews`, `pqrs`, `notifications`, `chat`, `profile`, `core`, `shared`

**Tavuel-Front:**
`dashboard`, `users`, `providers`, `bookings`, `pqrs`, `payments`, `reports`, `settings`, `components`, `auth`

## Pull Requests

### Formato del PR

```markdown
## Qué hace este PR

Descripción breve de los cambios.

## Cambios principales

- Lista de cambios
- ...

## Cómo probar

1. Paso 1
2. Paso 2
3. Verificar que...

## Screenshots (si aplica)

## Checklist

- [ ] Tests pasan
- [ ] Sin errores de linting
- [ ] Documentación actualizada (si aplica)
- [ ] Migraciones de DB incluidas (si aplica)
```

### Reglas de merge

- **Squash and merge** para feature branches → develop (un commit limpio)
- **Merge commit** para develop → main (mantener historial)
- Borrar branch después del merge

## Hotfixes

Para bugs críticos en producción:

```bash
# Crear hotfix desde main
git checkout main
git pull origin main
git checkout -b hotfix/descripcion-del-bug

# Hacer el fix, commit, push
git commit -m "fix(módulo): descripción del fix"
git push -u origin hotfix/descripcion-del-bug

# Crear PR hacia main Y develop
gh pr create --base main --title "hotfix: descripción"
# Después del merge a main, cherry-pick a develop o merge main → develop
```

## Versionado

Usamos **Semantic Versioning** (SemVer): `MAJOR.MINOR.PATCH`

- **MAJOR:** Cambios que rompen compatibilidad de API
- **MINOR:** Nueva funcionalidad retrocompatible
- **PATCH:** Corrección de bugs

Para el MVP: empezamos en `0.1.0`

## .gitignore base

```
# Dependencies
node_modules/
.pnpm-store/

# Environment
.env
.env.local
.env.production

# Build
dist/
build/
.next/

# IDE
.vscode/settings.json
.idea/

# OS
.DS_Store
Thumbs.db

# Prisma
prisma/migrations/**/migration_lock.toml

# Flutter
build/
.dart_tool/
.flutter-plugins
.flutter-plugins-dependencies
```
