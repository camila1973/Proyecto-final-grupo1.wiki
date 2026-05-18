# 3. Funcionalidades para el viajero

Para guías paso a paso ver los capítulos 6 a 9.

## 3.1. Descubrimiento

- **Página principal** — buscador central (ciudad, fechas, huéspedes) + propiedades destacadas.
- **Búsqueda** — por ciudad, fechas y número de huéspedes.
- **Filtros avanzados** — precio, amenities, tipo de habitación, tipo de cama, tipo de vista, estrellas.
- **Detalle de propiedad** — carrusel de imágenes, descripción, mapa, amenities, reseñas, habitaciones disponibles.

## 3.2. Reserva

### Carrito y hold de 15 minutos

Al pulsar "Reservar":
1. Se crea una reserva en estado `held`.
2. La habitación queda **bloqueada 15 minutos**.
3. Si no se completa el pago, la reserva pasa a `expired` y la habitación queda libre.

### Estados de una reserva

**Camino feliz:**

```mermaid
flowchart LR
    held([held]) -->|Iniciar pago| submitted([submitted])
    submitted -->|Pago OK| confirmed([confirmed])
    confirmed -->|Check-in| checked_in([checked_in])
    checked_in -->|Check-out| checked_out([checked_out])

    classDef happy fill:#10b981,stroke:#059669,color:#fff
    class held,submitted,confirmed,checked_in,checked_out happy
```

**Salidas alternativas:**

```mermaid
flowchart LR
    held([held]) -->|15 min sin pago| expired([expired])
    held -->|Cancelar| cancelled([cancelled])
    submitted([submitted]) -->|Pago rechazado| failed([failed])
    submitted -->|Cancelar| cancelled
    failed -.->|Reintentar pago| held
    confirmed([confirmed]) -->|Cancelar| cancelled
    confirmed -->|No se presentó| no_show([no_show])

    classDef sad fill:#ef4444,stroke:#b91c1c,color:#fff
    classDef neutral fill:#6b7280,stroke:#4b5563,color:#fff
    class failed,cancelled,no_show sad
    class expired neutral
```

| Estado | Significado |
|---|---|
| `held` | Retenida (15 min) mientras se completa el pago. |
| `submitted` | Pago enviado a Stripe, esperando confirmación. |
| `confirmed` | Pago confirmado. La reserva está garantizada. |
| `checked_in` | El huésped ya hizo check-in. |
| `checked_out` | El huésped ya hizo check-out (estado final feliz). |
| `expired` | Se acabaron los 15 min sin pagar. La habitación se liberó. |
| `failed` | El pago falló. Puede reintentarse. |
| `cancelled` | Cancelada por el viajero o el partner. |
| `no_show` | El huésped nunca llegó. |

## 3.3. Pago

- **Procesador:** Stripe.
- **Métodos:** tarjeta de crédito y débito.
- **Reintentos:** si el pago falla, el viajero puede reintentarlo desde "Mis Reservas". El sistema vuelve a bloquear la habitación (`rehold`).
- **Multi-divisa:** los precios se muestran en la divisa elegida; el cobro se realiza en USD.

## 3.4. Mis Reservas (Trips)

- Pestañas **Activas / Pasadas**.
- Por cada reserva: hotel, fechas, estado, precio total.
- Acciones: completar pago (`held`), cancelar, hacer check-in (app móvil).

## 3.5. Cancelación y reembolso

- El viajero puede **cancelar** una reserva en estados no terminales.
- Antes de confirmar ve una **cotización del reembolso** según la política.
- Una vez cancelada: pasa a `cancelled`, la habitación se libera, el reembolso se procesa y se envían notificaciones.

## 3.6. Check-in con QR (solo móvil)

1. App → "Mis Reservas" → reserva del día.
2. Pulsa **"Hacer check-in"**.
3. **Escanea el QR** del hotel.
4. La reserva pasa a `checked_in`.

## 3.7. Perfil y cuenta

Datos personales, cambio de contraseña, MFA, cierre de sesión y eliminación de cuenta.

## 3.8. Notificaciones por email

- **Reserva confirmada** — al confirmarse el pago.
- **Reserva cancelada** — al cancelar.
- **Check-out completado** — al finalizar la estancia.

← [[Guia-de-Usuario|Volver al índice]]
