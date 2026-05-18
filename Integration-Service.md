# Integration Service

Puerto **3008**. Punto de entrada único para todos los datos externos de socios: webhooks genéricos de partners, adaptadores PMS específicos por vendor (Hotelbeds, TravelClick, RoomRaccoon) e importación masiva por CSV. Traduce payloads externos a eventos internos, mapea IDs externos a UUIDs de TravelHub y llama a `inventory-service` y `booking-service` vía REST.

El `api-gateway` **no** enruta a este servicio — los socios externos lo llaman directamente. Es invisible para el frontend y la app móvil.

```
External PMS / Hotel Partners
        │
        ├── POST /webhooks/:partnerId/events   ← genérico (partner adopta contrato TravelHub)
        ├── POST /webhooks/hotelbeds           ← adaptador vendor
        ├── POST /webhooks/travelclick         ← adaptador vendor
        ├── POST /webhooks/roomraccoon         ← adaptador vendor
        └── POST /import/csv                   ← carga masiva CSV
        │
  ┌─────▼──────────────────┐
  │   integration-service  │  :3008
  │   auth + HMAC          │
  │   schema validation    │
  │   external ID mapping  │
  │   job tracking         │
  └──────┬─────────────────┘
         ├──────────────► inventory-service :3003
         └──────────────► booking-service   :3004
```

---

## Estructura de código

```
services/integration-service/src/
├── app.module.ts
├── main.ts
├── database/
├── external-id/
│   └── external-id.service.ts     # resolve() / register() — mapeo externo↔interno
├── webhooks/
│   ├── generic/                   # POST /webhooks/:partnerId/events
│   └── vendors/
│       ├── hotelbeds/
│       ├── travelclick/
│       └── roomraccoon/
├── events/
│   └── handlers/                  # un handler por tipo de evento
├── csv-import/                    # POST /import/csv + job tracking
├── fx/
│   └── fx.service.ts              # convertToUsd() — mock por defecto
└── clients/
    ├── inventory.client.ts
    └── booking.client.ts
```

---

## Autenticación — HMAC-SHA256

Todos los requests entrantes (webhooks y CSV) requieren:

```
X-TravelHub-Signature: <hex-digest>
```

Cálculo:
```
HMAC-SHA256(signingSecret, rawRequestBody).digest('hex')
```

Genera una firma para pruebas:
```bash
pnpm generate-hmac --secret secret-partner-1 --body '{"eventId":"evt-001",...}'
```

---

## Webhook genérico

```
POST /webhooks/:partnerId/events
Content-Type: application/json
X-TravelHub-Signature: <hex>
```

### Envelope del evento

```json
{
  "eventId":    "evt-001",
  "eventType":  "property.created",
  "occurredAt": "2026-04-01T10:00:00Z",
  "data": { }
}
```

### Tipos de evento soportados

| `eventType` | Llamada downstream |
|---|---|
| `property.created` / `property.updated` | `inventory-service` |
| `room.created` / `room.updated` | `inventory-service` |
| `room.availability.updated` | `inventory-service` |
| `room.price.updated` | `inventory-service` (con conversión FX si aplica) |
| `booking.confirmed` | `booking-service` |
| `hold.created` / `hold.released` | `booking-service` |

### Códigos de respuesta

| HTTP | Significado |
|---|---|
| `200` | Aceptado. Body: `{ "status": "ok" }` o `{ "status": "duplicate" }` |
| `401` | HMAC inválido o ausente |
| `404` | Partner desconocido |
| `422` | Validación fallida o entidad sin mapeo |
| `500` | Error upstream — el partner debe reintentar |

---

## Adaptadores vendor

| Vendor | Endpoint | Variable de entorno |
|---|---|---|
| Hotelbeds | `POST /webhooks/hotelbeds` | `WEBHOOK_SECRET_HOTELBEDS` |
| TravelClick | `POST /webhooks/travelclick` | `WEBHOOK_SECRET_TRAVELCLICK` |
| RoomRaccoon | `POST /webhooks/roomraccoon` | `WEBHOOK_SECRET_ROOMRACCOON` |

---

## Importación CSV

### Subir archivo

```
POST /import/csv
Content-Type: multipart/form-data

Campos:
  file       — archivo CSV
  type       — "properties" | "rooms"
  partnerId  — UUID del partner en TravelHub
```

Respuesta `202 Accepted`:
```json
{ "jobId": "uuid", "status": "queued", "rowCount": 42 }
```

### Estado del job

```
GET /import/csv/jobs/:jobId
```

### Formato CSV — propiedades

```csv
externalId,name,type,city,countryCode,stars
fiesta-americana-gdl,Fiesta Americana Guadalajara,hotel,Guadalajara,MX,5
```

### Formato CSV — habitaciones

```csv
externalId,externalPropertyId,roomType,capacity,totalRooms,basePriceUsd
fiesta-gdl-superior-king,fiesta-americana-gdl,double,2,30,189.00
```

Importa propiedades primero — las habitaciones referencian `externalPropertyId` que debe existir en el mapeo.

---

## Variables de entorno

| Variable | Default | Descripción |
|---|---|---|
| `PORT` | `3008` | Puerto HTTP |
| `DATABASE_URL` | `postgres://...@localhost:5435/integration_service` | Conexión Postgres |
| `REDIS_HOST` | `localhost` | Host Redis |
| `INVENTORY_SERVICE_URL` | `http://localhost:3003` | URL base de inventory-service |
| `BOOKING_SERVICE_URL` | `http://localhost:3004` | URL base de booking-service |
| `FX_MOCK` | `true` | `false` para usar conversión FX real |

---

## Comandos locales

```bash
# Iniciar el servicio
pnpm run serve:integration

# Migrar y sembrar la BD
pnpm exec nx run integration-service:migrate
pnpm exec nx run integration-service:seed

# Tests
nx test integration-service

# Generar firma HMAC para pruebas manuales
pnpm generate-hmac --secret secret-partner-1 --body '<json>'
```

Partners sembrados por el seed:

| Partner | `partner_id` | `signing_secret` |
|---|---|---|
| Partner 1 (Cancún) | `a1000000-0000-0000-0000-000000000001` | `secret-partner-1` |
| Partner 2 (CDMX + Cancún hostel) | `a1000000-0000-0000-0000-000000000002` | `secret-partner-2` |
