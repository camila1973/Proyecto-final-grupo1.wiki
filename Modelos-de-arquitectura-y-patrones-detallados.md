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

## Vista funcional
### Diagrama de componentes
![Modelo de componentes-travel-hub-Punto de vista funcional (2)](https://github.com/user-attachments/assets/83803c9b-9efb-4f25-8708-5a5a46b6dbdc)

### Capa de Presentación
- **TravelHub Web**: Aplicación web cliente
- **TravelHub Mobile**: Aplicación móvil cliente

### Capa de API Gateway
- **API Gateway**: Punto de entrada único con dos componentes internos:
  - **Load Balancer**: Distribución de carga entre instancias de servicios
  - **API Gateway**: Enrutamiento y orquestación de peticiones

### Servicios de Negocio

- **user-service**: Gestión de usuarios, autenticación, roles y autorización
- **search-service**: Búsqueda de hoteles y disponibilidad con capacidad de cache
- **booking-service**: Gestión y orquestación de reservas
- **reporting-service**: Generación de reportes, métricas y dashboards
- **partners-service**: Integración con socios comerciales
- **inventory-service (CQRS)**: Gestión de propiedades, habitaciones, disponibilidad y sincronización con patrón CQRS explícito
- **payment-service**: Procesamiento de pagos, manejo de divisas e integraciones de pago
- **notifications-service**: Envío de notificaciones multicanal
- **pms-service**: Integración con múltiples Property Management Systems, transformación y sincronización de propiedades al inventario

### Infraestructura de Mensajería
- **Cola de mensajes**: Comunicación punto a punto para mensajes dirigidos
- **Message Broker**: Sistema de publicación/suscripción para eventos distribuidos

### Sistemas Externos
- **PMS** (Property Management Systems - múltiples proveedores)
- **Paypal**
- **Mercadopago**
- **Twilio** (SMS/comunicaciones)
- **Sendgrid** (email)

---

## Estilos de Arquitectura

1. **Microservicios:** El sistema está dividido en servicios independientes con responsabilidades específicas cada uno desplegable y escalable de forma independiente.
2. **API Gateway:** Este es nuestro punto de entrada único que maneja routing, load balancing, rate limiting y orquestación de peticiones a los servicios backend.
3. **Arquitectura dirigida por eventos:** Se establecen componentes de comunicacion que desacoplan algunas operaciones de la infrastructura realizada por varios microservicios:
    1. **Message Broker** para comunicación asíncrona mediante publicación/suscripción
    2. **Cola de mensajes** para comunicación punto a punto
4. **CQRS (Command Query Responsibility Segregation):** El inventory-service implementa este patron, separa operaciones de lectura y de escritura para optimizar el acceso a datos de inventario.
5. **Arquitectura por capas:** Separación clara entre capa de presentación, capa de gateway, capa de servicios, y capa de integración.

---

## Patrones de Diseño
1. **Capa de Anti-Corruption:** pms-service protege el dominio interno de TravelHub de las inconsistencias de APIs externas de PMS
2. **CQRS (Command Query Responsibility Segregation):** inventory-service implementa separación explícita entre modelos de lectura y escritura. Optimiza consultas de disponibilidad vs operaciones de actualización de inventario.
3. **Patron Orquestador:** booking-service coordina flujos complejos de creación de reservas e inventory-service coordina sincronizaciones mediante módulo dedicado
4. **Patron Adaptador:** pms-service actúa como adaptador entre TravelHub y múltiples Property Management Systems y transforma datos de diferentes formatos/esquemas a modelo unificado interno
5. **Patron de cache:** search-service implementa cache para optimizar búsquedas frecuentes
6. **Webhooks:** payment-service y pms-service manejan comunicación bidireccional con sistemas externos
7. **Message Broker (Pub/Sub):** Para eventos de dominio que múltiples servicios necesitan conocer como eventos de reservas confirmadas, actualizaciones de inventario, notificaciones de pagos procesados
8. **Cola de mensajes:** Para comandos específicos dirigidos a un servicio particular, comandos de creación de reserva y solicitudes de transformación de datos PMS

## Tácticas de diseño para favorecer el desempeño
1. **Load Balancing:** Distribución inteligente de tráfico entre instancias de servicios
2. **CQRS para Separación de Cargas:** se agregan optimizado con índices, cache agresivo para búsquedas, read replicas y escalado independiente.
3. **Caching Multinivel:** se agrega caching con redis para search-service y inventory-service
4. **Comunicacion asincrona:** se desacoplan tareas largas utilizando comunicacion asincrona con un message broker para que puedan ser orquestadas a través de eventos en lugar de una sola transacción sincrona.
5. **Cola de mensaje:** se busca mantener consistenca de comandos realizados en orden de llegada como reservas y desacoplar su procesamiento sin bloquear el servicio.
6. **Microservicios:** se busca un escalado independiente segun demanda para aprovechar los recursos de la forma mas optima posible.
7. **Autenticación y autorización:** se emplea un servicio de usuarios basado en roles para rechazar solicitudes tempranamente y no sobrecargar microservicios

## Vista de despliegue
### Modelo de despliegue
![Diagrama de despliegue](https://github.com/user-attachments/assets/90000dce-471e-48f4-bb56-01843ff4e1d6)

## Componentes y Servicios del Diagrama

### Capa Externa
- **GitHub**: Repositorio de código y CI/CD automático
- **Dispositivos de Usuario**: Acceso web y móvil

### Public Subnet
- **AWS S3**: Almacenamiento de aplicación web estática
- **AWS CloudFront**: CDN global para distribución de contenido
- **AWS API Gateway**: Punto de entrada único para APIs

### Private Subnet

**Servicios de Aplicación (9 microservicios):**
- user-service
- search-service
- payments-service
- pms-gateway
- notifications-service
- inventory-service
- partners-service
- booking-service
- reporting-service

**Mensajería:**
- Message Queue (comunicación punto a punto)
- Message Broker (publicación/suscripción)

**Cache:**
- search-cache
- inventory-cache

**Bases de Datos (7 bases de datos):**
- users-db
- partners-db
- booking-db
- notifications-db
- inventory-db
- payments-db
- reporting-db

---

## Estilos de Arquitectura

1. Microservicios: El sistema está dividido en 9 servicios independientes, cada uno con responsabilidad específica.
2. Event-Driven Architecture: Comunicación asíncrona mediante Message Broker y Message Queue.
3. API Gateway Pattern: Punto de entrada único que enruta requests a servicios backend.
4. Base de datos por servicio: Cada servicio tiene su propia base de datos.
5. Arquitectura por capas: Separación clara en capas: Presentación, API, Aplicación, Datos, Mensajería.
6. Arquitectura Cloud-Native: Uso de servicios managed de AWS.

---

### Patrones de Arquitectura

#### API Gateway Pattern
Fachada única para acceso a servicios.

- Agregación de múltiples requests backend
- Caching de respuestas frecuentes
- Protección contra sobrecarga
- Compresión de responses

#### Publisher-Subscriber (Pub/Sub)
Un evento notifica múltiples servicios.

- Productores no esperan por consumidores
- Múltiples servicios procesan en paralelo
- Consumidores procesan a su propio ritmo
- Re-procesamiento de eventos sin re-ejecución

#### Command Queue Pattern
Mensajes dirigidos a servicio específico.

- Suaviza picos de carga
- Garantía de entrega de mensajes
- Manejo de fallos sin bloquear cola
- Procesamiento en batch

#### Cache-Aside Pattern
Cache intermedio entre aplicación y base de datos.

- Respuestas ultra-rápidas desde cache
- Reducción significativa de carga en base de datos
- Optimización de tiempo de vida por patrón de acceso

#### Base de datos por servicio
Bases de datos independientes por servicio.

**Cómo favorece la escalabilidad:**
- Escalado independiente por servicio
- Read replicas según necesidad
- Connection pooling optimizado
- Índices específicos por caso de uso

#### CQRS (Command Query Responsibility Segregation)
Separación de modelos de lectura y escritura.

- Modelo de lectura optimizado para consultas
- Modelo de escritura optimizado para consistencia
- Escalado asimétrico (más lecturas que escrituras)

### Detalle de servicio de busquedas - Diagrama de secuencia
```mermaid
sequenceDiagram
    autonumber

    actor PMS as PMS Externo
    participant GW as pms-gateway
    participant S3 as AWS S3
    participant BRK as Message Broker
    participant INV as inventory-service
    participant SRC as search-service
    participant RDS as Redis Cache

    rect rgb(220, 240, 255)
        Note over PMS,SRC: FLUJO 1 - Importacion inicial (batch)

        PMS->>GW: POST /import { rooms[], availability[] }
        GW->>GW: Validar firma y transformar modelo (ACL)
        GW->>S3: Descargar imagen PMS y subir thumbnail
        S3-->>GW: thumbnail_url s3://travelhub-media/rooms/{roomId}/thumb.webp
        GW->>BRK: publish inventory.imported { rooms[], thumbnail_urls[] }
        GW-->>PMS: 202 Accepted

        BRK->>INV: inventory.imported
        INV->>INV: Persistir rooms y disponibilidad inicial
        INV->>BRK: publish inventory.rooms.indexed { rooms[] }

        BRK->>SRC: inventory.rooms.indexed
        SRC->>SRC: Upsert room_search_index
        SRC->>SRC: Insertar rangos en room_availability
    end

    rect rgb(220, 255, 220)
        Note over PMS,SRC: FLUJO 2 - Actualizacion de habitacion

        PMS->>GW: POST /webhook { event: room.updated, room }
        GW->>GW: Validar firma y transformar modelo (ACL)
        GW->>S3: Descargar y subir nuevo thumbnail
        S3-->>GW: thumbnail_url
        GW->>BRK: publish inventory.room.updated { roomId, fields, thumbnail_url }
        GW-->>PMS: 200 OK

        BRK->>INV: inventory.room.updated
        INV->>INV: Actualizar room en inventory-db
        INV->>BRK: publish inventory.room.synced { roomId, updatedFields }

        BRK->>SRC: inventory.room.synced
        SRC->>SRC: Update room_search_index WHERE room_id
        SRC->>RDS: Invalidar cache
    end

    rect rgb(255, 240, 200)
        Note over PMS,SRC: FLUJO 3 - Bloqueo de disponibilidad

        PMS->>GW: POST /webhook { event: availability.blocked, roomId, from, to }
        GW->>GW: Validar firma y transformar fechas
        GW->>BRK: publish availability.blocked { roomId, fromDate, toDate }
        GW-->>PMS: 200 OK

        BRK->>INV: availability.blocked
        INV->>INV: Calcular split de rangos disponibles
        INV->>BRK: publish availability.ranges.updated { roomId, availableRanges[] }

        BRK->>SRC: availability.ranges.updated
        SRC->>SRC: Reemplazar rangos en room_availability
        SRC->>RDS: Invalidar cache
    end

    rect rgb(240, 220, 255)
        Note over PMS,SRC: FLUJO 4 - Actualizacion de precio

        PMS->>GW: POST /webhook { event: price.updated, roomId, from, to, price }
        GW->>GW: Validar firma y transformar precio
        GW->>BRK: publish price.updated { roomId, fromDate, toDate, priceUsd }
        GW-->>PMS: 200 OK

        BRK->>INV: price.updated
        INV->>INV: Actualizar price_usd en rangos disponibles
        INV->>BRK: publish availability.ranges.updated { roomId, availableRanges[] }

        BRK->>SRC: availability.ranges.updated
        SRC->>SRC: Actualizar price_usd en room_availability
        SRC->>RDS: Invalidar cache
    end
```
---

### Tácticas de Arquitectura para Desempeño

#### 1. Cache multinivel

- **CloudFront**: Cache global en edge locations
- **ElastiCache**: Cache regional para datos dinámicos
- **RDS Cache**: Cache a nivel de base de datos

#### 2. Comunicacion Asíncrona

- Operaciones pesadas se procesan en background
- Usuario recibe respuesta inmediata
- Sistema procesa sin bloqueos

#### 3. Escalado independiente por Servicio

- Servicios de lectura (search) escalan más que servicios de escritura
- Servicios críticos mantienen instancias mínimas
- Escalado automático basado en carga

#### 4. Optimización de Base de Datos

- Connection pooling para reutilizar conexiones
- Read replicas para distribuir lecturas
- Índices optimizados por consulta

#### 5. Load Balancing

- API Gateway distribuye requests entre instancias
- Health checks automáticos
- Remoción de instancias degradadas

#### 6. Procesamiento en batches

- Agregaciones programadas en lugar de tiempo real
- Procesamiento nocturno de métricas
- Bulk operations en base de datos

#### 7. CDN

- Contenido servido desde edge cercano al usuario
- Caching de assets estáticos
- Caching de respuestas API

#### 9. Procesamiento Concurrente

- Múltiples llamadas a servicios en paralelo
- Queries a cache ejecutadas simultáneamente

---

### Tácticas de Arquitectura para Escalabilidad

#### 1. Horizontal Scaling

- Instancias se agregan/remueven automáticamente
- Basado en carga, latencia o tamaño de cola
- Cada servicio escala independientemente

#### 2. Particionamiento

- Bases de datos pueden dividirse por clave
- Message broker particionado por tópico
- Procesamiento paralelo por partición

#### 3. Distribución Geográfica

- Arquitectura puede replicarse en múltiples regiones
- CloudFront ya distribuye globalmente
- Route53 dirige a región más cercana

#### 4. Colas de procesamiento

- Colas aceptan todos los requests
- Backend procesa a velocidad constante
- Evita pérdida de requests en picos

#### 5. Elasticidad de Recursos

- App Runner cobra por tiempo de ejecución real
- Recursos se ajustan automáticamente
- Optimización de costos

---

## Beneficios Clave para Desempeño y Escalabilidad

### Desempeño
1. Caching multi-nivel: reduce latencia y carga en backend significativamente
2. Procesamiento asíncrono: mejora experiencia de usuario y throughput
3. Optimización de consultas: mediante índices y read replicas
4. CDN global: proporciona baja latencia mundial
5. Load balancing: distribuye carga eficientemente
6. Compresión y filtrado: reduce uso de bandwidth

### Escalabilidad
1. Auto-scaling horizontal: adapta recursos a demanda automáticamente
2. Microservicios independientes: permiten escalado granular
3. Database per service: evita contención y permite escalado selectivo
4. Queue-based leveling: absorbe picos sin pérdida de requests
5. Arquitectura multi-region: ready permite expansión global
6. Event-driven: facilita procesamiento paralelo masivo

## Justificacion de los patrones con respecto a los ASR
Las decisiones arquitectónicas propuestas para TravelHub están específicamente diseñadas para satisfacer los Atributos de Calidad priorizados del sistema. La combinación de microservicios independientes, cache multinivel, procesamiento asíncrono y auto-scaling horizontal garantizará que los requisitos de desempeño (CQ-D-01, CQ-D-02) y escalabilidad (CQ-E-01, CQ-E-02) se cumplan ampliamente. Esta arquitectura cloud-native aprovechará servicios managed de AWS (App Runner, RDS, ElastiCache, MSK) para lograr elasticidad automática y alta disponibilidad con minimal overhead operacional.

En el aspecto de seguridad y mantenibilidad, la separación de responsabilidades mediante microservicios y el patrón de database-per-service permitirá tanto el aislamiento de datos sensibles (CQ-S-02) como la evolución independiente de cada componente (CQ-M-01). El uso de un servicio dedicado de autenticación (user-service) con validación basada en roles asegurará que los intentos de acceso no autorizado sean bloqueados según lo establecido en CQ-S-01, mientras que la integración con gateways de pago PCI-DSS compliant garantizará el cifrado de transacciones cumpliendo con CQ-S-02. La arquitectura modular, con patrones de adaptador en servicios de integración (payment-service, pms-service), facilitará la integración de nuevos proveedores cumpliendo con CQ-M-02, mientras que la separación en microservicios con CI/CD automatizado permitirá alcanzar los objetivos de cobertura de pruebas establecidos en CQ-M-01.

Finalmente, las tácticas de disponibilidad propuestas mediante health checks automáticos y capacidades de blue-green deployment en App Runner garantizarán que el sistema cumpla con los requisitos de disponibilidad establecidos en CQ-A-01 y CQ-A-02. Los deployments se ejecutarán sin downtime según CQ-A-01, mientras que la arquitectura event-driven permitirá que servicios críticos se comuniquen de forma asíncrona mediante colas y brokers de mensajes, absorbiendo picos de tráfico y facilitando la detección rápida de fallas según CQ-A-02. Esta combinación de decisiones arquitectónicas demuestra que TravelHub cumplirá con los diez ASRs priorizados (CQ-D-01, CQ-D-02, CQ-E-01, CQ-E-02, CQ-S-01, CQ-S-02, CQ-M-01, CQ-M-02, CQ-A-01, CQ-A-02), y está diseñada para superarlos con margen suficiente para acomodar crecimiento futuro y evolución del negocio sin requerir re-arquitectura fundamental.