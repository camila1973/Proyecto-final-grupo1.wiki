# 12. Cómo gestionar reservas (partner)

## Vista del partner sobre el ciclo de la reserva

```mermaid
flowchart LR
    Pay[💳 Viajero paga<br/>automático] --> confirmed([confirmed])
    confirmed -->|Check-in QR o manual| checked_in([checked_in])
    checked_in -->|Check-out manual| checked_out([checked_out])
    confirmed -->|Partner-cancel<br/>overbooking, cierre…| cancelled([cancelled])
    confirmed -->|Job diario<br/>no se presentó| no_show([no_show])

    classDef happy fill:#10b981,stroke:#059669,color:#fff
    classDef sad fill:#ef4444,stroke:#b91c1c,color:#fff
    classDef start fill:#3b82f6,stroke:#1d4ed8,color:#fff
    class confirmed,checked_in,checked_out happy
    class cancelled,no_show sad
    class Pay start
```

> El partner actúa sobre reservas a partir de **`confirmed`**.

## 12.1. Acceder a las reservas

"Mi Hotel" → propiedad → pestaña **Reservas** (`/mi-hotel/:propertyId?tab=reservas`).

Cada fila muestra: ID de reserva, huésped, habitación, fechas, **estado** (con badge de color), importe y botones de acción contextual.

## 12.2. Estados que verás

| Estado | Significado para el partner |
|---|---|
| `held` | El viajero está pagando ahora mismo (no actúes). |
| `submitted` | Pago enviado a Stripe, esperando confirmación. |
| `confirmed` | Confirmada. Habitación garantizada. |
| `checked_in` | Huésped ya hizo check-in. |
| `checked_out` | Huésped ya hizo check-out (estado final feliz). |
| `cancelled` | Cancelada (por viajero o por ti). |
| `no_show` | El huésped nunca llegó (marcada automáticamente). |
| `expired` | El hold de 15 min expiró sin pago. |
| `failed` | El pago falló. |

## 12.3. Hacer check-in (manual, desde el portal)

1. Localiza la reserva en `confirmed`.
2. Pulsa **"Check-in"**.
3. Confirma → la reserva pasa a `checked_in`.

> El check-in con QR desde la app del viajero produce exactamente el mismo efecto.

## 12.4. Hacer check-out

1. Localiza la reserva en `checked_in`.
2. Pulsa **"Check-out"** → confirma.
3. La reserva pasa a `checked_out`.
4. El sistema envía un **email** automático al viajero con el resumen de la estancia.

## 12.5. Cancelar una reserva (partner-cancel)

1. Localiza la reserva en `confirmed`.
2. Pulsa **"Cancelar"** → confirma con el motivo.
3. La reserva pasa a `cancelled` y se notifica al viajero.
4. La habitación queda liberada.

> El reembolso al viajero **no se procesa automáticamente** vía Stripe. Coordina con el equipo de soporte de TravelHub.

**Limitaciones:**
- Solo sobre `confirmed` (no `submitted` ni `checked_in`).

## 12.6. Editar una reserva

Desde `/mi-hotel/:propertyId/reservas/:reservationId/editar`:
- Corregir datos del huésped (nombre, documento, contacto).
- Añadir notas internas (no visibles para el viajero).

> Las **fechas, habitación e importe** son inmutables tras la confirmación.

## 12.7. Reservas que aparecen sin acción tuya

- **`no_show`** — marcadas automáticamente una vez al día si el check-in ya pasó sin registrarse. Consideradas billables.
- **`expired`** — el viajero no pagó en 15 min; el sistema libera la habitación automáticamente.

## 12.8. Movimientos del día (vista rápida)

En el **Resumen** de la propiedad, el bloque "Movimientos del día" muestra:
check-ins previstos, check-outs previstos, reservas nuevas y cancelaciones. La pantalla más útil para la **recepción del día a día**.

## 12.9. Buenas prácticas

- Revisa el QR todos los días al abrir.
- Cierra check-outs el mismo día para evitar ruido en métricas.
- Documenta siempre el motivo de las cancelaciones del partner.
- No marques no-shows manualmente — el sistema lo hace solo.

← [[Guia-de-Usuario|Volver al índice]]
