# 11. Cómo gestionar una propiedad (partner)

## Vista del portal del partner

```mermaid
flowchart TB
    MiHotel[💼 Mi Hotel]
    MiHotel --> Resumen[📊 Resumen]
    MiHotel --> Desembolsos[💸 Desembolsos]
    MiHotel --> Propiedades[🏨 Propiedades]
    MiHotel --> Equipo[👥 Equipo]

    Propiedades --> PropDash[Dashboard de propiedad]
    PropDash --> PResumen[📊 Resumen]
    PropDash --> PPagos[💳 Pagos]
    PropDash --> PReservas[📅 Reservas]
    PropDash --> PRooms[🛏️ Habitaciones]

    PropDash --> Editar[✏️ Editar propiedad]
    Editar --> Info[Info]
    Editar --> Tax[Impuestos]
    Editar --> Fees[Fees]
    Editar --> Media[Fotos]
    Editar --> QR[QR check-in]

    PRooms --> RoomDetail[Detalle de room type]
    RoomDetail --> Calendar[📆 Calendario]
    RoomDetail --> Rate[💵 Rate plan]
    RoomDetail --> Blocks[🚧 Blocks]
```

## 11.1. Entrar al dashboard de la propiedad

"Mi Hotel" → pestaña **Propiedades** → pulsa en la propiedad → `/mi-hotel/:propertyId`.

## 11.2. Editar los datos de la propiedad

Pulsa **"Editar propiedad"** → cinco subpestañas:

### Info
Nombre comercial, descripción, dirección completa, coordenadas, categoría (estrellas), amenities y horarios de check-in/check-out.

### Impuestos (Tax)
Define impuestos (IVA, tasas locales) que se aplican automáticamente al checkout del viajero. Configura nombre, tipo (% o monto fijo) y base de aplicación.

### Fees
Cobros adicionales no fiscales (limpieza, resort fee, etc.). Visibles para el viajero antes del pago.

### Media
Sube fotos, reordena por arrastrar y soltar, marca la foto principal (thumbnail).

### QR
Genera el **código QR de check-in** único de la propiedad. Imprímelo y colócalo en recepción o donde sea fácil escanearlo.

## 11.3. Gestionar habitaciones (room types)

Desde la pestaña **Habitaciones** → pulsa en un room type.

### Calendario
Vista mes a mes: verde (disponible), azul (reservada), rojo (bloqueada), gris (pasado).

### Configurar tarifas (rate plan)
1. Tarjeta **Rate Plan** → "Editar".
2. Indica precio base por noche.
3. Define excepciones por rango de fechas (temporada alta, etc.).
4. Guarda.

> Los cambios se propagan al motor de búsqueda en segundos.

### Bloquear fechas (blocks)
1. Tarjeta **Blocks** → "Añadir bloqueo".
2. Indica rango de fechas y motivo.
3. Guarda.

Las fechas bloqueadas desaparecen de los resultados de búsqueda al instante. Los bloqueos **no afectan** a reservas ya existentes.

### Editar el room type
Pulsa **"Editar habitación"** → panel lateral con nombre, descripción, capacidad, amenities y foto.

## 11.4. Sincronización con PMS

Si tu propiedad está conectada a un PMS externo, los cambios en habitaciones, tarifas y disponibilidad pueden llegar automáticamente. Coordina con tu equipo técnico la fuente de verdad para evitar sobreescrituras.

← [[Guia-de-Usuario|Volver al índice]]
