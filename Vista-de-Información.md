# Vista de Información
## Vista de informacion
### Modelo de contexto
<img alt="Modelo de contexto (2)" src="https://github.com/user-attachments/assets/3dd38479-d3f4-4597-9061-605097d08b1f" />

### Modelo de dominio-Semana 4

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

### Entidades y Relaciones

####  Partner – Property
**Partner** representa una organización externa afiliada a la plataforma (hoteles, hostales, agencias de viaje u operadores turísticos).

- **Relación**: Un Partner puede gestionar una o más Property
- **Property**: Corresponde a los alojamientos que ofrecen servicios a través de TravelHub
- **Cardinalidad**: Cada Property pertenece exclusivamente a un Partner

####  Property – Room – RoomRate
**Property** agrupa las unidades reservables disponibles.

- **Room**: Representa las unidades reservables disponibles para los viajeros
- **RoomRate**: Múltiples tarifas por habitación, permitiendo variaciones de precio según fecha, moneda, disponibilidad o políticas comerciales
- **Relación**: Property 1:N Room, Room 1:N RoomRate

####  Partner – User
**User** representa empleados o administradores del socio.

- **Acceso**: Portal B2B para gestionar reservas, tarifas o reportes financieros
- **Cardinalidad**: Un Partner puede tener múltiples User asociados
- **Nota**: Los viajeros finales NO pertenecen a ningún Partner, solo usuarios operativos

####  User – Booking
**User** (como viajero) crea reservas en la plataforma.

- **Booking**: Representa reservas asociadas a una habitación específica dentro de una propiedad
- **Cardinalidad**: Un User puede crear múltiples Booking

####  Booking – BookingChange – Cancellation
**Booking** mantiene trazabilidad de modificaciones durante su ciclo de vida.

- **BookingChange**: Cada modificación genera una instancia, manteniendo historial de cambios
- **Cancellation**: Incluye motivo de cancelación y monto de reembolso
- **Cardinalidad**: Booking 1:N BookingChange, Booking 0:1 Cancellation

####  Booking – Transaction – Refund
**Transaction** representa el intento de pago.

- **Relación**: Cada Booking está asociada a una única Transaction
- **Refund**: Registra el monto devuelto y su justificación según políticas de cancelación
- **Cardinalidad**: Booking 1:1 Transaction, Transaction 0:1 Refund

#### Resumen

Este modelo permite representar de manera estructurada:
- Operaciones de búsqueda, reserva, modificación y pago
- Relación entre socios comerciales y usuarios
- Trazabilidad completa del ciclo de vida de las reservas

# Modelo de Dominio Refinado – TravelHub-Semana 5

```mermaid
classDiagram

%% =======================
%% IDENTIDAD Y SEGURIDAD
%% =======================

class User {
  -UUID id
  -string email
  -string password_hash
  -boolean mfa_enabled
  -UserStatus status
  +assignRole(role: Role)
  +enableMFA()
  +disable()
}

class Role {
  -UUID id
  -string name
  +addPermission(permission: Permission)
}

class Permission {
  -UUID id
  -string resource
  -string action
}

class Session {
  -UUID id
  -string token
  -datetime expires_at
  +isExpired()
}

class AuditLog {
  -UUID id
  -UUID actor_id
  -string action
  -string resource
  -datetime timestamp
  -string ip_address
}

User "1" --> "1" Role
Role "1" --> "0..*" Permission
User "1" --> "0..*" Session
User "1" --> "0..*" AuditLog

%% =======================
%% GEOGRAFÍA
%% =======================

class Country {
  -string code
  -string name
  -string currency
  -string timezone
}

%% =======================
%% PARTNERS Y PROPIEDADES
%% =======================

class Partner {
  -UUID id
  -string name
  -PartnerType type
  -PartnerStatus status
  +activate()
  +suspend()
}

class Property {
  -UUID id
  -string name
  -string type
  -string city
  -int stars
  -PropertyStatus status
  +activate()
  +deactivate()
}

Partner "1" --> "1..*" Property
Partner "1" --> "0..*" User
Property "1" --> "1" Country

%% =======================
%% HABITACIONES Y TARIFAS
%% =======================

class Room {
  -UUID id
  -string room_type
  -int capacity
  -decimal base_price
  +isAvailable(date)
}

class RoomRate {
  -UUID id
  -date date
  -decimal price
  -string currency
}

Property "1" --> "1..*" Room
Room "1" --> "0..*" RoomRate

%% =======================
%% DISPONIBILIDAD Y HOLD
%% =======================

class Availability {
  -UUID id
  -date date
  -int total_rooms
  -int reserved_rooms
  -int held_rooms
  +reserve(quantity)
  +release(quantity)
  +hold(quantity)
}

class Hold {
  -UUID id
  -int quantity
  -datetime expires_at
  -HoldStatus status
  +isExpired()
  +confirm()
  +cancel()
}

Room "1" --> "0..*" Availability
User "1" --> "0..*" Hold
Hold "1" --> "1" Room

%% =======================
%% RESERVAS
%% =======================

class Booking {
  -UUID id
  -date check_in
  -date check_out
  -int guests
  -decimal total_amount
  -string currency
  -BookingStatus status
  +confirm()
  +cancel(reason)
  +changeDates(newCheckIn, newCheckOut)
}

class BookingChange {
  -UUID id
  -string change_type
  -datetime timestamp
}

class Cancellation {
  -UUID id
  -string reason
  -decimal refund_amount
  -datetime processed_at
}

User "1" --> "0..*" Booking
Booking "1" --> "1" Property
Booking "1" --> "1" Room
Booking "1" --> "0..*" BookingChange
Booking "1" --> "0..1" Cancellation

%% =======================
%% PAGOS
%% =======================

class Transaction {
  -UUID id
  -decimal amount
  -string currency
  -string gateway
  -TransactionStatus status
  -string token_id
  +markAsApproved()
  +markAsFailed()
}

class Refund {
  -UUID id
  -decimal amount
  -datetime processed_at
}

Booking "1" --> "1" Transaction
Transaction "1" --> "0..1" Refund
```

## Detalle de servicio de busquedas - Modelo de entidad de relacion de taxonomias

```mermaid
erDiagram

    taxonomy_categories {
        UUID id PK
        TEXT code UK "amenity, room_type, bed_type, view_type"
        TEXT label "Amenidades, Tipo de habitacion"
        TEXT filter_type "multi_select, single_select"
        INTEGER display_order
        BOOLEAN is_active
        TIMESTAMPTZ created_at
    }

    taxonomy_values {
        UUID id PK
        UUID category_id FK
        TEXT code UK "wifi, suite, king - contrato inmutable"
        TEXT label "WiFi, Suite, Cama King"
        TEXT icon
        INTEGER display_order
        BOOLEAN is_active
        TIMESTAMPTZ created_at
    }

    room_search_index {
        UUID room_id PK "ref inventory-service"
        UUID property_id "ref inventory-service"
        UUID partner_id "ref inventory-service"
        TEXT property_name "IDX trgm"
        TEXT city "IDX trgm"
        TEXT country
        TEXT neighborhood
        DOUBLE_PRECISION lat "IDX GIST"
        DOUBLE_PRECISION lon "IDX GIST"
        TEXT room_type "code taxonomy_values"
        TEXT bed_type "code taxonomy_values"
        TEXT view_type "code taxonomy_values"
        INTEGER capacity "IDX"
        TEXT_ARRAY amenities "IDX GIN - codes taxonomy_values"
        NUMERIC base_price_usd "IDX - precio base de referencia"
        SMALLINT stars
        NUMERIC rating
        INTEGER review_count
        TEXT thumbnail_url "GCS URL - generada por pms-gateway"
        BOOLEAN is_active
        TIMESTAMPTZ last_synced_at
    }

    room_availability {
        UUID room_id PK "FK - proyeccion pasiva"
        DATE from_date PK "inicio del rango disponible"
        DATE to_date "fin del rango exclusivo"
        NUMERIC price_usd "precio para este rango"
    }

    taxonomy_categories ||--o{ taxonomy_values : "tiene"
    room_search_index   ||--o{ room_availability : "proyecta"
    taxonomy_values     }o..o{ room_search_index : "code contrato logico"
```
## Resumen de cardinalidades
Relación | Cardinalidad | Tipo de FK
-- | -- | --
taxonomy_categories → taxonomy_values | 1 a 0..N | FK real en DB
room_search_index → room_availability | 1 a 0..N | FK real en DB
taxonomy_values.code → room_search_index.amenities[] | N a N | Contrato lógico
taxonomy_values.code → room_search_index.room_type | 1 a N | Contrato lógico
room_search_index.property_id → inventory-service | N a 1 | Referencia lógica
room_search_index.partner_id → inventory-service | N a 1 | Referencia lógica

## Evolución del Modelo

El modelo inicial representaba correctamente las relaciones básicas entre Partner, Property, Room y Booking.  
Sin embargo, no reflejaba completamente los problemas centrales del caso (overbooking, multi-país, cumplimiento regulatorio y control de acceso).

El modelo refinado incorpora nuevas entidades que fortalecen la representación del dominio y alinean el diseño con los requisitos funcionales y no funcionales.

---

## Cambios Principales

### 1. Country
Se incorpora para modelar la operación multinacional.

**Motivación:**
- Manejo de moneda
- Regulación (GDPR, LGPD)
- Segmentación por país

---

### 2. Availability
Antes la disponibilidad era un contador en `Room`.  
Ahora se modela por fecha.

**Permite:**
- Control granular de disponibilidad
- Soporte a sincronización en tiempo real
- Prevención de sobreventa

---

### 3. Hold (Carrito Provisional)
Se introduce para bloquear habitaciones temporalmente (15 minutos).

**Permite:**
- Evitar reservas simultáneas
- Representar el carrito provisional del negocio

---

### 4. RBAC (Role + Permission)
Se formaliza el control de acceso.

**Permite:**
- Segregación por país
- Roles diferenciados (admin, hotel, viajero)
- Cumplimiento de seguridad

---

### 5. AuditLog
Se incorpora trazabilidad de acciones sensibles.

**Permite:**
- Cumplimiento PCI-DSS
- Registro de operaciones críticas
- Soporte a investigación de fraude

---

## Estructura Actual del Dominio

### Identidad y Seguridad
- User
- Role
- Permission
- Session
- AuditLog

### Geografía
- Country

### Partners y Propiedades
- Partner
- Property

### Catálogo
- Room
- RoomRate

### Disponibilidad
- Availability
- Hold

### Reservas y Pagos
- Booking
- BookingChange
- Cancellation
- Transaction
- Refund

---

## Beneficios del Modelo Refinado

- Representa explícitamente el problema de overbooking
- Soporta operación multi-país
- Permite cumplimiento regulatorio
- Mejora el control de acceso
- Mantiene trazabilidad completa
- Está alineado con los objetivos arquitectónicos del proyecto