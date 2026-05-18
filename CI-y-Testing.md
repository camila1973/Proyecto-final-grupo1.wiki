# CI y pruebas

Este documento explica el flujo de integración continua, los comandos de prueba disponibles y los workflows principales del repo.

## CI actual

La integración continua se define en `.github/workflows/ci.yml` y cubre:

1. `typecheck` — Ejecuta `pnpm run typecheck`.
2. `lint` — Ejecuta `pnpm exec nx affected -t lint` (solo proyectos afectados).
3. `build` — Ejecuta `pnpm exec nx affected -t build`.
4. `test` — Ejecuta `pnpm exec nx run-many -t test -- --coverage`.

El workflow se dispara en `push` a `main` y en `pull_request`.

## Workflows del repositorio

### `ci.yml`

Validación principal de PRs y pushes a `main`. Comprueba compilación, lint, tests y subida de cobertura a Codecov. Usa `nx affected` para evitar ejecutar tareas innecesarias.

### `deploy.yml`

Se ejecuta después de CI completado en `main` o de forma manual. Ver [[Despliegue]] para el detalle completo.

### `e2e-frontend.yml`

Workflow manual para ejecutar pruebas Playwright contra el frontend desplegado. Instala navegadores, espera que el API y el frontend estén saludables y corre `pnpm exec nx e2e frontend`. Genera reportes HTML en `playwright-report/frontend`.

### `e2e-mobile.yml`

Workflow manual para ejecutar pruebas móviles con Maestro sobre Android. Construye un APK con `eas build` y ejecuta los flujos en `e2e/mobile/flows/`.

### Otros workflows

- `mobile-build.yml` — build de app móvil para iOS/Android.
- `seed.yml` — ejecución manual de seeds o datos de ejemplo.
- `destroy.yml` — destrucción manual de infraestructura Pulumi.
- `publish-release.yml` — valida, prueba y publica la app.
- `performance-testing.yml` — pruebas de carga con k6. Ver [[Performance-Testing]].

## Comandos principales

```bash
pnpm run typecheck
pnpm run lint
pnpm run test
pnpm run build
```

## Comandos Nx afectados

```bash
pnpm run affected:build
pnpm run affected:test
pnpm run affected:lint
```

## Probar proyectos individuales

```bash
pnpm exec nx test auth-service
pnpm exec nx test booking-service
pnpm exec nx test frontend
pnpm exec nx lint frontend
```

## Pruebas end-to-end frontend (Playwright)

La carpeta E2E web está en `e2e/frontend/`.

```bash
pnpm run e2e:web
pnpm run e2e:web:headed
pnpm run e2e:web:ui
pnpm run e2e:web:flow <ruta-o-archivo>
pnpm run e2e:web:report
pnpm run e2e:web:record
```

## Pruebas end-to-end mobile (Maestro)

```bash
pnpm run e2e:mobile
pnpm run e2e:mobile:flow <flow-name>
pnpm run e2e:mobile:report
pnpm run e2e:mobile:record <flow-name>
```

## Cobertura

El job `test` sube cobertura a Codecov usando `CODECOV_TOKEN` si está disponible.

## Lint y formato

```bash
pnpm run lint       # todos los proyectos
pnpm run lint:fix   # corrige automáticamente donde sea posible
```

## Notas útiles

- Si un cambio solo afecta un subconjunto de proyectos, `nx affected` evita ejecutar tests/build innecesarios.
- Para pruebas E2E locales, asegúrate de tener el frontend desplegado o disponible en `FRONTEND_URL` antes de correr Playwright.
- El workflow `e2e-frontend` espera que el API Gateway y el frontend estén accesibles y saludables antes de lanzar las pruebas.
