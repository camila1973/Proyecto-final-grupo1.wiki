# Despliegue

Este proyecto usa Pulumi para la infraestructura y GitHub Actions para el despliegue continuo.

## Resumen de la infraestructura (GCP)

- Cloud Run para los 9 microservicios
- Cloud SQL para PostgreSQL
- Memorystore para Redis
- Pub/Sub para eventos en producción
- Cloud Storage para el frontend estático
- Secret Manager para secretos de los servicios
- Pulumi state en un bucket GCS (`gs://travelhub-pulumi-state`)

```mermaid
graph TD
    Users["🌐 Usuarios / App móvil"] --> GCS
    Users --> CR_GW["Cloud Run\napi-gateway"]

    GCS["Cloud Storage\nfrontend estático"]

    subgraph CloudRun["Cloud Run — 9 servicios"]
        CR_GW
        CR_Auth["auth-service"]
        CR_Search["search-service"]
        CR_Inv["inventory-service"]
        CR_Book["booking-service"]
        CR_Pay["payment-service"]
        CR_Notif["notification-service"]
        CR_Part["partners-service"]
        CR_Integ["integration-service"]
    end

    subgraph Data["Datos y mensajería"]
        SQL["Cloud SQL\nPostgreSQL"]
        MEM["Memorystore\nRedis"]
        PS["Pub/Sub\neventos"]
        SM["Secret Manager"]
    end

    CloudRun --> SQL
    CloudRun --> MEM
    CloudRun --> PS
    CloudRun --> SM

    subgraph CI["GitHub Actions"]
        GHA_CI["ci.yml"]
        GHA_Deploy["deploy.yml\n(Pulumi + Docker)"]
    end

    GHA_Deploy -->|pulumi up| CloudRun
    GHA_Deploy -->|deploy-frontend.mjs| GCS
    AR["Artifact Registry\nimágenes Docker"] --> CloudRun
    GHA_Deploy --> AR
```

## Flujo de despliegue — GitHub Actions

El workflow `deploy.yml` se ejecuta cuando:

- se completa el workflow `CI` en la rama `main`
- se ejecuta manualmente con `workflow_dispatch`

El workflow tiene tres caminos según qué cambió:

1. **`deploy-infra`** — Si cambian archivos en `pulumi/` o se activa manualmente. Ejecuta `pulumi up` (construye imágenes, actualiza Cloud Run, provisiona infra) y luego despliega el frontend.
2. **`deploy-services`** — Si cambian servicios NestJS pero no la infraestructura. Construye y sube solo las imágenes afectadas con `gcloud run deploy`.
3. **`deploy-frontend`** — Si cambia solo el frontend. Compila y sincroniza `dist/frontend/` con el bucket de Cloud Storage.

## Comandos locales de infraestructura

```bash
pnpm run infra:install   # instala dependencias de pulumi/
pnpm run infra:preview   # pulumi preview
pnpm run infra:up        # pulumi up
pnpm run infra:down      # pulumi destroy
pnpm run deploy:frontend # compila y sube el frontend al bucket
```

## Script de frontend

El frontend se despliega con `scripts/deploy-frontend.mjs`, que:

1. Obtiene `frontendBucket`, `gatewayUrl` y `stripePublishableKey` desde las salidas de Pulumi.
2. Compila el frontend inyectando esas variables como `VITE_*`.
3. Sincroniza los assets (con cache largo) y luego `index.html` (sin cache) a Cloud Storage.

## Secrets requeridos en GitHub Actions

| Secret | Uso |
|---|---|
| `GCP_SA_KEY` | Autenticación con GCP (JSON del service account) |
| `GCP_PROJECT_ID` | ID del proyecto GCP |
| `PULUMI_CONFIG_PASSPHRASE` | Passphrase de Pulumi (vacío en este repo) |
| `SMTP_USER` | Usuario SMTP para notificaciones |
| `SMTP_PASS` | Contraseña SMTP |
| `SMTP_FROM` | Dirección remitente de emails |
| `STRIPE_SECRET_KEY` | Clave secreta de Stripe |
| `STRIPE_WEBHOOK_SECRET` | Secret del webhook de Stripe |
| `STRIPE_PUBLISHABLE_KEY` | Clave pública de Stripe (usada en build de frontend/mobile) |
| `AUTH_JWT_SECRET` | Secret para firmar JWTs |
| `FIREBASE_PROJECT_ID` | ID del proyecto Firebase |
| `FIREBASE_CLIENT_EMAIL` | Email del service account de Firebase |
| `FIREBASE_PRIVATE_KEY` | Clave privada de Firebase |

## Referencias

- `DEPLOYMENT.md` — guía completa en el repositorio
- `pulumi/Pulumi.yaml` — configuración del proyecto Pulumi
- `.github/workflows/deploy.yml` — workflow de despliegue
- `scripts/deploy-frontend.mjs` — script de deploy del frontend
