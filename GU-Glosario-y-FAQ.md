# 14. Glosario y preguntas frecuentes

## 14.1. Glosario

### Generales
- **TravelHub** — Marketplace de alojamientos turísticos que conecta viajeros con hoteles, hostales y agencias.
- **Frontend (web)** — Aplicación accesible desde el navegador. La usan viajeros y partners.
- **App móvil** — Aplicación nativa para iOS y Android, pensada para viajeros. Incluye el check-in con QR.

### Usuarios y roles
- **Invitado** — Usuario no autenticado; puede explorar pero no reservar.
- **Viajero (guest)** — Usuario registrado que reserva alojamientos.
- **Partner** — Organización hotelera que pone alojamientos a la venta.
- **Usuario partner** — Persona física que accede al portal "Mi Hotel".
- **Manager** — Usuario partner asignado a una propiedad específica (parcialmente implementado).
- **Administrador (admin)** — Personal interno de TravelHub.

### Reservas
- **Reserva (Reservation)** — Acuerdo entre viajero y hotel para usar una habitación en unas fechas.
- **Hold** — Estado inicial de 15 minutos en que la habitación queda bloqueada para que el viajero complete el pago.
- **Estados:** held → submitted → confirmed → checked_in → checked_out (camino feliz). Ver [[GU-Funcionalidades-Viajero]] para el mapa completo.
- **No-show** — El viajero no se presentó. Pasa a `no_show` automáticamente tras la fecha de check-in.
- **Partner-cancel** — Cancelación iniciada por el hotelero (solo sobre reservas `confirmed`).

### Propiedad e inventario
- **Propiedad (Property)** — Un hotel, hostal o alojamiento concreto. Pertenece a un partner.
- **Room type (tipo de habitación)** — Categoría de habitación dentro de una propiedad. Se gestiona como un único agregado.
- **Rate Plan** — Configuración de precios por noche del room type.
- **Block** — Fecha en la que un room type no está a la venta (mantenimiento, evento, etc.).
- **Amenities** — Servicios y comodidades (WiFi, piscina, gym, etc.).

### Pagos y finanzas
- **Stripe** — Procesador de pagos usado por TravelHub.
- **Refund (reembolso)** — Devolución al viajero por cancelación o disputa.
- **Disbursement (desembolso)** — Transferencia que TravelHub hace al partner como liquidación.
- **Comisión** — Porcentaje que TravelHub retiene en cada reserva.
- **ADR** — Average Daily Rate. Ingreso medio por noche vendida.
- **Ocupación** — Noches vendidas / noches disponibles.

### Integraciones
- **PMS (Property Management System)** — Sistema interno del hotel. Hotelbeds, TravelClick, RoomRaccoon son ejemplos.
- **Webhook** — Notificación automática que un sistema externo envía a TravelHub cuando algo cambia.
- **Bulk import (CSV)** — Carga masiva de inventario mediante archivo CSV.

### Seguridad
- **JWT** — Token de sesión emitido tras iniciar sesión.
- **MFA** — Multi-Factor Authentication. Autenticación en dos pasos.

---

## 14.2. Preguntas frecuentes — Viajero

**¿Necesito una cuenta para buscar?**
No. Solo necesitas cuenta para reservar.

**¿Cómo cambio el idioma o la divisa?**
Desde el selector en el encabezado (web) o en Ajustes (móvil).

**¿Puedo reservar para alguien más?**
Sí, pero la reserva queda a tu nombre. Indica el nombre del huésped principal en el checkout.

**¿Qué pasa con mis datos de tarjeta?**
Nunca se almacenan en TravelHub. Stripe los tokeniza directamente.

**Me llegó dos veces el cargo, ¿qué hago?**
Verifica en "Mis Reservas" si hay dos reservas. Si hay un solo registro, contacta soporte con los datos.

**¿Puedo modificar fechas?**
No hay flujo automatizado. Lo recomendable es cancelar y crear una nueva reserva, o contactar con el hotel.

---

## 14.3. Preguntas frecuentes — Partner

**¿Puedo dar de alta propiedades sin ayuda?**
El alta inicial se gestiona con el equipo de TravelHub. Una vez creadas, la gestión es self-service.

**¿TravelHub me envía clientes nuevos o solo gestiona los míos?**
TravelHub funciona como **canal de venta**: cualquier viajero puede encontrarte si tu propiedad coincide con su búsqueda.

**¿Qué comisión cobra TravelHub?**
Depende del contrato con cada partner. Se muestra en el detalle de cada pago.

**¿Puedo bloquear fechas para evento privado?**
Sí. Ve a la habitación → tarjeta "Blocks" → añade un bloqueo. Las fechas desaparecen de los resultados al instante.

**¿Cómo funciona el QR?**
Cada propiedad tiene su clave única. El QR se genera desde "Editar propiedad → QR" y se imprime una vez.

**¿Y si tengo overbooking accidental?**
Usa partner-cancel sobre la reserva más reciente y coordina con soporte el reembolso al viajero. La causa raíz suele ser desincronización con el PMS.

---

## 14.4. Preguntas frecuentes — Corporativo / no técnico

**¿En qué se diferencia TravelHub de otros marketplaces como Booking?**
TravelHub combina marketplace + portal de gestión hotelera + integraciones PMS en una única plataforma.

**¿Es self-service para el hotel?**
Mayormente sí, una vez activada la cuenta. El alta inicial puede requerir apoyo del equipo de TravelHub.

**¿La plataforma cumple con GDPR / LGPD?**
Las funciones básicas (consentimiento, derecho de eliminación, exportación de datos) están incluidas en el flujo de registro y la gestión de cuenta.

← [[Guia-de-Usuario|Volver al índice]]
