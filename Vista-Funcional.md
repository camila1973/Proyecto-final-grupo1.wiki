### Diagrama de componentes
![Diagrama de componentes v2](https://github.com/user-attachments/assets/c749574d-5888-4558-a2fc-51cb957d0ed0)

### Diagrama de componentes refinado - Semana 5
![Diagrama de componentes v2 (1)](https://github.com/user-attachments/assets/31a7cbc9-0c82-4ad1-9700-ee432c8030a7)

### Diagrama de secuencia Detalle de servicio de busquedas - Semana 5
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
```
### Diagrama de secuencia Detalle de servicio de reservas - Semana 5

```mermaid
sequenceDiagram
    autonumber

    actor User
    participant FE as Frontend
    participant BookingSvc as Booking Service
    participant InventorySvc as Inventory Service
    participant PaymentSvc as Payment Service
    participant Gateway as Payment Gateway

    %% Paso 1: Usuario selecciona habitación
    User ->> FE: Selecciona habitación y fechas
    FE ->> BookingSvc: requestCreateHold(roomId, dates, guests)

    %% Paso 2: Crear Hold
    BookingSvc ->> InventorySvc: createHold(roomId, dates, quantity=1)
    InventorySvc ->> InventorySvc: verificar disponibilidad
    InventorySvc ->> InventorySvc: incrementar held_rooms
    InventorySvc -->> BookingSvc: Hold creado (expires_at=+15min)

    BookingSvc -->> FE: Hold confirmado + tiempo restante

    %% Paso 3: Usuario confirma datos y paga
    User ->> FE: Confirma reserva y paga
    FE ->> BookingSvc: confirmBooking(holdId, paymentData)

    %% Paso 4: Crear reserva provisional
    BookingSvc ->> BookingSvc: crear Booking(status=PENDING_PAYMENT)

    %% Paso 5: Procesar pago
    BookingSvc ->> PaymentSvc: processPayment(amount, currency, token)
    PaymentSvc ->> Gateway: charge(token, amount)
    Gateway -->> PaymentSvc: paymentApproved

    PaymentSvc -->> BookingSvc: paymentSuccess

    %% Paso 6: Confirmar reserva
    BookingSvc ->> InventorySvc: confirmHold(holdId)
    InventorySvc ->> InventorySvc: held_rooms--
    InventorySvc ->> InventorySvc: reserved_rooms++
    
    BookingSvc ->> BookingSvc: actualizar Booking(status=CONFIRMED)

    BookingSvc -->> FE: Reserva confirmada
    FE -->> User: Mostrar confirmación
```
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