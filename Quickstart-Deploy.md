# Quickstart — Deploy rápido (prod)

Resumen de 1 página para que un ingeniero nuevo despliegue TravelHub en la pila `prod`.

## Prerequisitos locales

- Tener `gcloud`, `pulumi`, `pnpm` y `node` instalados y autenticados.
- Acceso al proyecto GCP y permiso para crear recursos (o usar CI que tiene permisos).
- Archivo de cuenta de servicio GCP (JSON) si vas a ejecutar Pulumi localmente.

## Pasos mínimos (local)

1. Clona y entra al repo:

```bash
git clone <repo-url>
cd Proyecto-final-grupo1
pnpm install
```

2. Entra a la carpeta `pulumi` y crea la pila `prod`:

```bash
cd pulumi
pulumi stack init prod
```

> Si vas a desplegar desde cero en otro proyecto GCP, asegúrate de usar `gcloud auth login` y el proyecto correcto:
>
> ```bash
> gcloud auth login
> gcloud config set project <GCP_PROJECT_ID>
> ```

3. Configura los valores requeridos:

```bash
# GCP
pulumi config set --stack prod gcp:project <GCP_PROJECT_ID>
pulumi config set --stack prod gcp:region <GCP_REGION>

# Secrets (usar --secret para valores sensibles)
pulumi config set --secret --stack prod authJwtSecret <AUTH_JWT_SECRET>
pulumi config set --secret --stack prod stripeSecretKey <STRIPE_SECRET>
pulumi config set --secret --stack prod stripeWebhookSecret <STRIPE_WEBHOOK_SECRET>
pulumi config set --stack prod stripePublishableKey <STRIPE_PUBLISHABLE_KEY>
pulumi config set --stack prod smtpHost <SMTP_HOST>
pulumi config set --stack prod smtpUser <SMTP_USER>
pulumi config set --secret --stack prod smtpPass <SMTP_PASS>
pulumi config set --stack prod firebaseProjectId <FIREBASE_PROJECT_ID>
pulumi config set --secret --stack prod firebaseClientEmail <FIREBASE_CLIENT_EMAIL>
pulumi config set --secret --stack prod firebasePrivateKey '<FIREBASE_PRIVATE_KEY_JSON>'
```

En CI, el workflow `deploy.yml` escribe estos valores automáticamente desde los GitHub Secrets — no es necesario repetirlo manualmente.

4. Desplegar:

```bash
pnpm --filter @travelhub/pulumi exec pulumi up --stack prod --yes
```

5. Comprobar servicios:

```bash
# Ver servicios Cloud Run
gcloud run services list --platform managed --region <GCP_REGION>

# Probar health endpoint
curl -fsS https://<SERVICE_HOST>/health
```

## Script de configuración rápida

Puedes automatizar la creación de los valores de configuración con el helper:

```bash
bash ./scripts/pulumi-config.sh prod
# o para otro stack
bash ./scripts/pulumi-config.sh <stack-name>
```

El script usa estas variables de entorno:

- `GCP_PROJECT_ID`
- `GCP_REGION`
- `AUTH_JWT_SECRET`
- `STRIPE_SECRET_KEY`
- `STRIPE_WEBHOOK_SECRET`
- `STRIPE_PUBLISHABLE_KEY`
- `SMTP_HOST`
- `SMTP_USER`
- `SMTP_PASS`
- `FIREBASE_PROJECT_ID`
- `FIREBASE_CLIENT_EMAIL`
- `FIREBASE_PRIVATE_KEY`
- `GCP_SERVICE_ACCOUNT_KEY` o `GCP_SERVICE_ACCOUNT_KEY_FILE`

## Despliegue mediante CI

La pipeline `deploy.yml` realiza build de imágenes, sube a Artifact Registry y ejecuta `pulumi up` usando los GitHub Secrets. Ver [[Despliegue]] para la lista completa de secrets requeridos.

## Si algo falla

- Revisa los logs de `pulumi` y el output del workflow en GitHub Actions.
- Usa `pulumi stack output` para ver URLs y recursos creados.
