# 8. Cómo cancelar y solicitar reembolso (viajero)

## Vista general de la cancelación

```mermaid
flowchart TB
    Start[🧳 Viajero pulsa 'Cancelar']
    Quote[📋 Cotización de reembolso<br/>según política]
    Confirm{¿Confirma?}
    Cancelled[❌ Reserva 'cancelled']
    Refund[💸 Reembolso a la tarjeta<br/>5-10 días hábiles]
    Free[🛏️ Habitación liberada]
    Email[📧 Email de confirmación]
    Stop[Sigue activa]

    Start --> Quote --> Confirm
    Confirm -->|Sí| Cancelled
    Confirm -->|No| Stop
    Cancelled --> Refund
    Cancelled --> Free
    Cancelled --> Email
```

## 8.1. ¿Qué reservas puedo cancelar?

| Estado | ¿Cancelable desde la UI? | Comentarios |
|---|---|---|
| `held` | ❌ No (vía UI) | Se cancela sola al expirar el hold de 15 min. |
| `submitted` | ✅ Solo web | La cancelación aparece en la web; en móvil no. |
| `confirmed` | ✅ Web y móvil | Caso más común. |
| `checked_in` | ❌ | Gestiona con el hotel. |
| `checked_out` | ❌ | Estancia ya completada. |
| `expired` / `failed` / `cancelled` / `no_show` | ❌ | Ya están en estado terminal. |

## 8.2. Cancelar paso a paso

1. **"Mis Reservas"** → pestaña Activas.
2. Localiza la reserva con estado `submitted` o `confirmed`.
3. Pulsa **"Cancelar"**.
4. Revisa la **cotización del reembolso** (puede ser 100%, parcial o 0% según política).
5. Pulsa **"Sí, cancelar"** para confirmar.

La reserva pasa a `cancelled`, la habitación se libera, se inicia el reembolso y recibirás un email.

## 8.3. ¿Cuánto tarda el reembolso?

- El dinero se devuelve a la misma tarjeta con la que pagaste.
- Stripe procesa al instante, pero **tu banco puede tardar 5-10 días hábiles**.

## 8.4. Cancelaciones iniciadas por el hotel (partner-cancel)

- Solo aplica a reservas `confirmed`.
- Recibirás un **email** notificándotelo.
- El reembolso se gestiona manualmente por soporte de TravelHub (no conectado automáticamente a Stripe aún).

## 8.5. No-show

Si no llegaste y no cancelaste, la reserva pasa a `no_show` tras la fecha de check-in. Se considera **estancia facturable** — no hay reembolso automático. Contacta soporte si crees que hay un error.

## 8.6. Preguntas comunes

**¿Puedo cancelar solo una noche?**
No: se cancela la reserva completa. Para cambiar fechas, contacta con el hotel.

**¿La habitación se libera al instante?**
Sí. En cuanto la reserva pasa a `cancelled`, la habitación queda disponible.

**Me cobraron y no veo la reserva.**
Espera unos minutos. Si tras 30 minutos sigue sin aparecer, contacta soporte con el ID de la transacción.

← [[Guia-de-Usuario|Volver al índice]]
