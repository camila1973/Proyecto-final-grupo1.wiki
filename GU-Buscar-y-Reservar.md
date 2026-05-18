# 6. Cómo buscar y reservar (viajero)

> Tiempo estimado: 3-5 minutos.

## Vista general del flujo

```mermaid
flowchart LR
    A[🔍 Buscar<br/>ciudad · fechas · huéspedes] --> B[📋 Resultados<br/>+ filtros]
    B --> C[🏨 Detalle<br/>propiedad]
    C --> D{¿Logueado?}
    D -->|No| E[🔑 Login / Registro]
    E --> F
    D -->|Sí| F[🛒 Hold 15 min<br/>reserva 'held']
    F --> G[💳 Checkout]
    G --> H[✅ Confirmada]
    F -.->|15 min sin pagar| X[❌ Expired]
```

## 6.1. Buscar un alojamiento

### Paso 1 — Abrir TravelHub
- Web: entra a la página principal.
- Móvil: abre la app y ve a la pestaña "Buscar".

### Paso 2 — Rellenar el buscador
- **Ciudad** (con sugerencias de autocompletado).
- **Fechas** — check-in y check-out.
- **Número de huéspedes.**

Pulsa **Buscar**.

### Paso 3 — Revisar los resultados
Cada tarjeta muestra foto, nombre, dirección, valoración y precio "desde" por noche.

> Los precios aún no incluyen impuestos ni fees — los verás desglosados en el checkout.

### Paso 4 — Aplicar filtros (opcional)
- **Precio min / max.**
- **Amenities** (WiFi, piscina, parking, etc.).
- **Tipo de habitación, cama, vista.**
- **Estrellas.**

Los filtros se aplican en vivo y se reflejan en la URL (se puede compartir la búsqueda).

## 6.2. Ver el detalle de una propiedad

Pulsa en una tarjeta para ver: carrusel de fotos, descripción completa, mapa, amenities, reseñas y habitaciones disponibles para tus fechas.

## 6.3. Reservar una habitación

### Paso 1 — Elegir la habitación
Pulsa **"Reservar"** en la habitación que te interesa.

### Paso 2 — Iniciar sesión o registrarte
- Si ya estás autenticado, pasas directamente al checkout.
- Si no, el sistema te lleva a login/registro. Al crear la cuenta, vuelves automáticamente al flujo.

### Paso 3 — El "hold" de 15 minutos
En cuanto pulsas "Reservar", la habitación queda **bloqueada para ti durante 15 minutos**:

- Tu reserva queda en estado `held`.
- Nadie más puede reservarla en ese intervalo.
- Si no completas el pago, la reserva pasa a `expired` y la habitación queda libre.

### Paso 4 — Revisar el resumen
En el checkout verás: hotel, habitación, fechas, huéspedes y **desglose de precio** (subtotal + impuestos + fees + total).

> Continúa en [[GU-Como-Pagar]].

## 6.4. Consejos

- **Compartir una búsqueda** — la URL contiene todos los filtros.
- **Cambios de divisa / idioma** — el selector está en el encabezado.
- **Sesión caducada durante el checkout** — al volver a iniciar sesión, el sistema intenta recuperar la reserva `held` si todavía está vigente.

## 6.5. ¿Qué pasa si pierdo el hold?

Si los 15 minutos expiran:

- La reserva queda como `expired` y la habitación vuelve a estar disponible.
- Puedes reintentar la búsqueda y crear una nueva reserva.
- Tu pago **no** se cobró (el cobro solo ocurre al confirmar en checkout).

← [[Guia-de-Usuario|Volver al índice]]
