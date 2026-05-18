# 2. Usuarios y roles

TravelHub maneja **cuatro tipos de usuarios**. Cada uno ve una interfaz diferente y tiene permisos distintos.

## Cómo se origina cada rol

```mermaid
flowchart TB
    Anon[🌐 Invitado<br/>no registrado]
    Anon -->|registro abierto| Guest[🧳 Viajero]
    Anon -->|registro asistido<br/>de partner| PartnerUser[🏨 Usuario partner]
    PartnerUser -.->|invita<br/>parcialmente implementado| Manager[🛎️ Manager<br/>de propiedad]
    Internal[👷 Equipo TravelHub] -->|crea manualmente| Admin[🛠️ Administrador]

    classDef anon fill:#6b7280,stroke:#4b5563,color:#fff
    classDef guest fill:#10b981,stroke:#059669,color:#fff
    classDef partner fill:#3b82f6,stroke:#1d4ed8,color:#fff
    classDef admin fill:#f59e0b,stroke:#d97706,color:#fff
    class Anon anon
    class Guest guest
    class PartnerUser,Manager partner
    class Internal,Admin admin
```

## Resumen rápido

| Rol | ¿Quién es? | ¿Qué hace? | ¿Dónde lo usa? |
|---|---|---|---|
| **Invitado (no registrado)** | Cualquier visitante anónimo. | Buscar alojamientos y ver detalles. No puede reservar. | Web y móvil. |
| **Viajero (guest)** | Usuario registrado que reserva alojamiento. | Reservar, pagar, cancelar, hacer check-in, ver historial. | Web y móvil. |
| **Partner (hotelero)** | Cadena, hotel, hostal o agencia con propiedades. | Administrar propiedades, habitaciones, tarifas, reservas, finanzas. | Portal "Mi Hotel" en la web. |
| **Administrador** | Personal interno de TravelHub. | Acceso transversal a la plataforma. Soporte y operación. | Web. |

## Detalle por rol

### 🌐 Invitado (no registrado)

**Puede:** ver la página principal, buscar alojamientos, aplicar filtros, ver el detalle de una propiedad.

**No puede:** reservar (al pulsar "Reservar", se le pedirá iniciar sesión), acceder al portal del partner ni a "Mis Reservas".

### 🧳 Viajero (guest)

Se registra con email y contraseña y opcionalmente configura MFA.

**Puede todo lo del invitado, más:**
- Reservar una habitación (bloqueada 15 min para completar el pago).
- Pagar con tarjeta de crédito a través de Stripe.
- Ver el historial en **Mis Reservas** ("Trips" en la app móvil).
- Cancelar reservas activas y recibir reembolso según política.
- Hacer **check-in con código QR** desde la app móvil.
- Recibir notificaciones por email (confirmación, cancelación, check-out).

### 🏨 Partner (hotelero)

Tiene un portal propio llamado **"Mi Hotel"** con pestañas: Resumen, Desembolsos, Propiedades, Equipo. Y para cada propiedad: Resumen, Pagos, Reservas, Habitaciones.

### 🛠️ Administrador

Personal interno. Acceso total a través de la plataforma (soporte, operación, auditoría). No existe panel separado hoy — usa la misma app con permisos elevados.

## Cómo se obtiene cada rol

| Rol | Cómo se llega |
|---|---|
| Invitado | Por defecto, al abrir la app. |
| Viajero | Registro abierto desde `/register`. |
| Partner | Registro asistido desde `/register/partner`. |
| Administrador | Creado manualmente por el equipo interno. |

## Identidad y seguridad

- **Autenticación** — email + contraseña.
- **MFA opcional** — autenticación en dos pasos disponible para viajeros y partners.
- **Sesión** — basada en token JWT; caduca por inactividad.
- **Datos personales** — flujos de registro y baja cumplen con RGPD / LGPD.

← [[Guia-de-Usuario|Volver al índice]]
