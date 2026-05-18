# 4. Funcionalidades para el partner (hotelero)

El partner es la organización (cadena, hotel, hostal o agencia) que pone alojamientos a la venta. Su zona se llama **"Mi Hotel"**.

Las guías paso a paso están en los capítulos 10 a 13.

## 4.1. Estructura

```mermaid
flowchart TB
    Partner[🏢 Partner<br/>la organización]
    Users[👥 Usuarios partner]
    Prop1[🏨 Propiedad A]
    Prop2[🏨 Propiedad B]
    Rooms[🛏️ Room types]
    Rates[💵 Tarifas y disponibilidad]
    Blocks[🚧 Bloqueos]
    Resv[📅 Reservas]

    Partner --> Users
    Partner --> Prop1
    Partner --> Prop2
    Prop1 --> Rooms
    Prop1 --> Resv
    Rooms --> Rates
    Rooms --> Blocks
```

## 4.2. Portal "Mi Hotel" — vista del partner

| Pestaña | Contenido |
|---|---|
| **Resumen** | KPI cards (ingresos, ocupación, reservas, ticket medio), gráficos, movimientos del día, vista previa de desembolsos. |
| **Desembolsos** | Listado de liquidaciones con fecha, importe, estado y detalle de reservas. |
| **Propiedades** | Listado de todos los hoteles / hostales del partner. |
| **Equipo** | Gestión de miembros e invitación de gerentes. |

## 4.3. Dashboard de una propiedad

| Pestaña | Contenido |
|---|---|
| **Resumen** | KPIs específicos de la propiedad, gráficos, banner con datos principales. |
| **Pagos** | Pagos recibidos por reservas en esta propiedad, filtrados por mes. |
| **Reservas** | Listado completo con acciones: check-in, check-out, partner-cancel, editar. |
| **Habitaciones** | Listado de tipos de habitación (room types). |

## 4.4. Detalle de una habitación

- **Calendario** — vista mes a mes con estado por celda (disponible / reservada / bloqueada).
- **Rate Plan** — configuración del precio por noche.
- **Blocks** — fechas cerradas (mantenimiento, evento privado, etc.).
- **Próximas reservas** — listado corto.

## 4.5. Edición de la propiedad

Cinco subpestañas: **Info** (descripción, dirección, estrellas, amenities, horarios), **Impuestos**, **Fees**, **Media** (fotos), **QR** (clave única de check-in para imprimir y colocar en recepción).

## 4.6. Integraciones con PMS

- **Webhooks entrantes** — el PMS notifica cambios y TravelHub los aplica automáticamente.
- **Importación masiva por CSV** — carga inicial de inventario.
- **Conectores predefinidos:** Hotelbeds, TravelClick, RoomRaccoon.

## 4.7. Notificaciones al partner

El partner recibe por email:

- **Reserva cancelada** — cuando un viajero cancela una reserva confirmada en sus propiedades.

← [[Guia-de-Usuario|Volver al índice]]
