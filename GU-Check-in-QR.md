# 9. Cómo hacer check-in con QR (viajero, app móvil)

TravelHub permite saltarse la cola de recepción usando un **código QR** que el hotel coloca a la vista. El check-in con QR está disponible **solo en la app móvil**.

## Secuencia del check-in con QR

```mermaid
sequenceDiagram
    actor V as 🧳 Viajero
    participant App as 📱 App móvil
    participant TH as 🏗️ TravelHub
    participant H as 🏨 Hotel
    participant DB as 🗄️ Reserva

    H->>H: Imprime y coloca QR<br/>(travelhub://checkin?key=...)
    V->>App: Abre 'Mis Reservas'
    App->>TH: Lista reservas
    TH-->>App: Reserva de hoy ('confirmed')
    V->>App: Pulsa 'Hacer check-in'
    App->>App: Abre cámara y escanea QR
    App->>TH: Envía clave del QR + reserva
    TH->>TH: Valida<br/>(clave · reserva · fecha)
    TH->>DB: Marca 'checked_in'
    TH-->>App: ✅ OK
    App-->>V: Pantalla de éxito
```

## 9.1. Antes de llegar

- **Reserva confirmada** — solo reservas en `confirmed` pueden hacer check-in.
- **Día del check-in** — la opción aparece el día previsto de entrada.
- **App móvil instalada** y sesión iniciada.

## 9.2. Flujo paso a paso

1. Inicia sesión en la app.
2. Pestaña inferior **"Viajes"** → selecciona la reserva de hoy.
3. Pulsa **"Hacer check-in"** → la app abre el lector de QR.
4. Escanea el QR del hotel (recepción, lobby, puerta de habitación).
5. Si todo es correcto: reserva pasa a **`checked_in`** y la app muestra confirmación.

## 9.3. ¿Qué valida el backend?

- Que la clave del QR corresponde a la propiedad reservada.
- Que la reserva está en `confirmed`.
- Que la fecha es la correcta.

El QR **solo funciona en el hotel correcto, para la reserva correcta y el día correcto**.

## 9.4. Problemas comunes

| Problema | Solución |
|---|---|
| La cámara no abre | Concede permiso desde Ajustes → TravelHub → Cámara |
| El QR no se reconoce | Asegúrate de que el QR pertenece a tu hotel. Aumenta el brillo del cartel. |
| "Reserva no disponible para check-in" | Verifica que el estado sea `confirmed` y que sea el día de check-in. |
| No tengo la app móvil | Haz el check-in tradicional en recepción. |

## 9.5. ¿Y el check-out?

El check-out lo realiza **el partner** desde su panel. No hay flujo de QR de salida. Una vez marcado, recibirás un email con el resumen de tu estancia.

← [[Guia-de-Usuario|Volver al índice]]
