# 7. Cómo pagar una reserva (viajero)

Una vez que has creado una reserva (`held`), el siguiente paso es pagarla con **tarjeta de crédito o débito**, procesado por **Stripe**.

## Flujo de pago (con reintento)

```mermaid
flowchart TB
    Held[🛒 Reserva 'held']
    Pay[💳 Pulsar 'Pagar']
    Submitted[⏳ submitted<br/>esperando Stripe]
    OK{Stripe acepta?}
    Confirmed[✅ confirmed<br/>+ email confirmación]
    Failed[❌ failed<br/>habitación liberada]
    Retry{¿Reintentar?}
    Rehold[🔄 rehold<br/>vuelve a 'held']

    Held --> Pay --> Submitted --> OK
    OK -->|Sí| Confirmed
    OK -->|No| Failed
    Failed --> Retry
    Retry -->|Sí| Rehold
    Rehold --> Pay
    Retry -->|No| Fin[Fin]
```

## 7.1. Antes de empezar

- Necesitas una **tarjeta válida** (Visa, Mastercard, Amex u otras aceptadas por Stripe).
- Asegúrate de tener **conexión estable** durante el proceso.
- Tienes **15 minutos** desde que creaste la reserva.

## 7.2. Flujo de pago en la web

### Paso 1 — Llegar al checkout
Tras pulsar "Reservar" y completar el login llegarás a `/booking/checkout`.

### Paso 2 — Revisar el resumen
Hotel, habitación, fechas, huéspedes y desglose de precio (subtotal + impuestos + fees + **total**).

### Paso 3 — Introducir los datos de tarjeta
Formulario gestionado por Stripe Elements (número, fecha de expiración, CVC).

> Tus datos de tarjeta **nunca se almacenan en TravelHub**: viajan directamente a Stripe, que los tokeniza.

### Paso 4 — Confirmar el pago
Pulsa **"Pagar"**. La reserva pasa de `held` a `submitted` y, si Stripe confirma, a `confirmed`.

### Paso 5 — Pantalla de confirmación
Mensaje de éxito, detalles de la reserva, botón para ir a "Mis Reservas". También recibirás un **email de confirmación**.

## 7.3. ¿Y si el pago falla?

Si Stripe rechaza el pago:

- La reserva pasa a `failed` y la habitación se **libera**.

**Para reintentar:**

1. Ve a "Mis Reservas".
2. Busca la reserva en `failed`.
3. Pulsa **"Reintentar pago"**.
4. TravelHub vuelve a bloquear la habitación (`rehold`) si todavía está disponible.
5. Reintroduce los datos (o usa otra tarjeta) y confirma.

> Si la habitación se reservó entretanto, deberás buscar otra alternativa.

## 7.4. Datos útiles

| Pregunta | Respuesta |
|---|---|
| ¿Cuándo se cobra la tarjeta? | Al confirmar en checkout. El hold de 15 min no genera cargo. |
| ¿Puedo ver el historial de intentos? | Sí, desde "Mis Reservas" y disponible para soporte. |
| ¿El cobro es en mi moneda? | El cargo se realiza en USD; tu banco aplica el tipo de cambio. |
| ¿Puedo obtener factura fiscal? | Contacta directamente con el partner. |

← [[Guia-de-Usuario|Volver al índice]]
