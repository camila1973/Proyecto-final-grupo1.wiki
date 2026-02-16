## Modelo de contexto

## Modelo de dominio

```mermaid
classDiagram

class Partner {
  +UUID id
  +string name
  +PartnerType type
  +string country
  +string status
}

class User {
  +UUID id
  +string email
  +string password_hash
  +Role role
  +string country_code
  +boolean mfa_enabled
}

class Session {
  +UUID id
  +string token
  +datetime expires_at
}

class Permission {
  +UUID id
  +string resource
  +string action
}

class Property {
  +UUID id
  +string name
  +string type
  +string city
  +int stars
  +string status
}

class Room {
  +UUID id
  +string room_type
  +int capacity
  +decimal base_price_usd
  +int availability_count
}

class RoomRate {
  +UUID id
  +date date
  +decimal price
  +string currency
}

class Booking {
  +UUID id
  +date check_in
  +date check_out
  +int guests
  +decimal total_amount
  +string currency
  +BookingStatus status
}

class BookingChange {
  +UUID id
  +string change_type
  +json old_value
  +json new_value
  +datetime timestamp
}

class Cancellation {
  +UUID id
  +string reason
  +decimal refund_amount
  +datetime processed_at
}

class Transaction {
  +UUID id
  +decimal amount
  +string currency
  +string gateway
  +TransactionStatus status
  +string token_id
}

class Refund {
  +UUID id
  +decimal amount
  +string reason
  +datetime processed_at
}

Partner "1" --> "1..*" Property
Property "1" --> "1..*" Room
Room "1" --> "0..*" RoomRate

User "1" --> "0..*" Session
User "1" --> "0..*" Permission
User "1" --> "0..*" Booking

Booking --> Room
Booking "1" --> "0..*" BookingChange
Booking "1" --> "0..1" Cancellation
Booking "1" --> "1" Transaction

Transaction "1" --> "0..1" Refund
Partner "1" --> "0..*" User : employs
User "0..1" --> "1" Partner : belongs_to

```
El modelo de dominio de TravelHub representa las entidades principales involucradas en la gestión del ciclo de vida de reservas hoteleras dentro de la plataforma, así como sus relaciones con los socios comerciales que ofrecen el inventario.

## Entidades y Relaciones

###  Partner – Property
**Partner** representa una organización externa afiliada a la plataforma (hoteles, hostales, agencias de viaje u operadores turísticos).

- **Relación**: Un Partner puede gestionar una o más Property
- **Property**: Corresponde a los alojamientos que ofrecen servicios a través de TravelHub
- **Cardinalidad**: Cada Property pertenece exclusivamente a un Partner

###  Property – Room – RoomRate
**Property** agrupa las unidades reservables disponibles.

- **Room**: Representa las unidades reservables disponibles para los viajeros
- **RoomRate**: Múltiples tarifas por habitación, permitiendo variaciones de precio según fecha, moneda, disponibilidad o políticas comerciales
- **Relación**: Property 1:N Room, Room 1:N RoomRate

###  Partner – User
**User** representa empleados o administradores del socio.

- **Acceso**: Portal B2B para gestionar reservas, tarifas o reportes financieros
- **Cardinalidad**: Un Partner puede tener múltiples User asociados
- **Nota**: Los viajeros finales NO pertenecen a ningún Partner, solo usuarios operativos

###  User – Booking
**User** (como viajero) crea reservas en la plataforma.

- **Booking**: Representa reservas asociadas a una habitación específica dentro de una propiedad
- **Cardinalidad**: Un User puede crear múltiples Booking

###  Booking – BookingChange – Cancellation
**Booking** mantiene trazabilidad de modificaciones durante su ciclo de vida.

- **BookingChange**: Cada modificación genera una instancia, manteniendo historial de cambios
- **Cancellation**: Incluye motivo de cancelación y monto de reembolso
- **Cardinalidad**: Booking 1:N BookingChange, Booking 0:1 Cancellation

###  Booking – Transaction – Refund
**Transaction** representa el intento de pago.

- **Relación**: Cada Booking está asociada a una única Transaction
- **Refund**: Registra el monto devuelto y su justificación según políticas de cancelación
- **Cardinalidad**: Booking 1:1 Transaction, Transaction 0:1 Refund

## Resumen

Este modelo permite representar de manera estructurada:
- Operaciones de búsqueda, reserva, modificación y pago
- Relación entre socios comerciales y usuarios
- Trazabilidad completa del ciclo de vida de las reservas

## Punto de vista funcional
### Diagrama de componentes
![Modelo de componentes-travel-hub-Punto de vista funcional (1)](https://github.com/user-attachments/assets/c543b2fe-cac8-4e48-8c32-fe0a5f235809)
