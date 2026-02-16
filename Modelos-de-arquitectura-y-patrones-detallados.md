## Vista de informacion
### Modelo de contexto
<img alt="Modelo de contexto (2)" src="https://github.com/user-attachments/assets/3dd38479-d3f4-4597-9061-605097d08b1f" />

### Modelo de dominio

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

# TravelHub - Análisis del Diagrama de Despliegue en AWS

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

### 1. Microservicios: El sistema está dividido en 9 servicios independientes, cada uno con responsabilidad específica.

**Beneficios para Desempeño y Escalabilidad:**
- Cada servicio escala independientemente según su carga
- Fallas en un servicio no afectan a los demás
- Optimización y despliegue independiente por servicio
- Equipos pueden trabajar en paralelo

### 2. Event-Driven Architecture
Comunicación asíncrona mediante Message Broker y Message Queue.

**Beneficios para Desempeño y Escalabilidad:**
- Operaciones pesadas se procesan en background
- Las colas absorben picos de tráfico
- Productores y consumidores desacoplados temporalmente
- Procesamiento paralelo de múltiples eventos

### 3. API Gateway Pattern
Punto de entrada único que enruta requests a servicios backend.

**Beneficios para Desempeño y Escalabilidad:**
- Control centralizado de rate limiting
- Caching de respuestas reduce carga en backend
- Distribución inteligente de carga
- Transformación de requests/responses

### 4. Base de datos por servicio
Cada servicio tiene su propia base de datos.

**Beneficios para Desempeño y Escalabilidad:**
- Evita contención de recursos entre servicios
- Cada base de datos escala según necesidades específicas
- Optimización de esquema e índices por caso de uso
- Fallas aisladas por servicio

### 5. Arquitectura por capas
Separación clara en capas: Presentación, API, Aplicación, Datos, Mensajería.

**Beneficios para Desempeño y Escalabilidad:**
- Cada capa optimizada para su función específica
- Escalado diferenciado por capa
- Caching en múltiples niveles
- Múltiples capas de seguridad

### 6. Arquitectura Cloud-Native
Uso de servicios managed de AWS.

**Beneficios para Desempeño y Escalabilidad:**
- Auto-scaling automático
- Alta disponibilidad integrada
- Menos desgaste operacional
- Networking optimizado entre servicios

---

### Patrones de Arquitectura

#### API Gateway Pattern
Fachada única para acceso a servicios.

**Cómo favorece el desempeño:**
- Agregación de múltiples requests backend
- Caching de respuestas frecuentes
- Protección contra sobrecarga
- Compresión de responses

#### Publisher-Subscriber (Pub/Sub)
Un evento notifica múltiples servicios.

**Cómo favorece el desempeño:**
- Productores no esperan por consumidores
- Múltiples servicios procesan en paralelo
- Consumidores procesan a su propio ritmo
- Re-procesamiento de eventos sin re-ejecución

#### Command Queue Pattern
Mensajes dirigidos a servicio específico.

**Cómo favorece el desempeño:**
- Suaviza picos de carga
- Garantía de entrega de mensajes
- Manejo de fallos sin bloquear cola
- Procesamiento en batch

### Patrones de Datos

#### Cache-Aside Pattern
Cache intermedio entre aplicación y base de datos.

**Cómo favorece el desempeño:**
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

**Cómo favorece el desempeño:**
- Modelo de lectura optimizado para consultas
- Modelo de escritura optimizado para consistencia
- Escalado asimétrico (más lecturas que escrituras)

---

## Tácticas de Arquitectura para Desempeño

### 1. Cache multinivel

**Tres niveles de cache:**
- **CloudFront**: Cache global en edge locations
- **ElastiCache**: Cache regional para datos dinámicos
- **RDS Cache**: Cache a nivel de base de datos

**Beneficio:** Reduce latencia y carga en base de datos dramáticamente.

### 2. Comunicacion Asíncrona

**Uso de colas y brokers:**
- Operaciones pesadas se procesan en background
- Usuario recibe respuesta inmediata
- Sistema procesa sin bloqueos

**Beneficio:** Mejora experiencia de usuario y aumenta throughput del sistema.

### 3. Escalado independiente por Servicio

**Auto-scaling diferenciado:**
- Servicios de lectura (search) escalan más que servicios de escritura
- Servicios críticos mantienen instancias mínimas
- Escalado automático basado en carga

**Beneficio:** Optimización de recursos y costos, manteniendo rendimiento.

### 4. Optimización de Base de Datos

**Estrategias implementadas:**
- Connection pooling para reutilizar conexiones
- Read replicas para distribuir lecturas
- Índices optimizados por consulta

**Beneficio:** Queries más rápidos y mayor capacidad de carga.

### 5. Load Balancing

**Distribución de carga:**
- API Gateway distribuye requests entre instancias
- Health checks automáticos
- Remoción de instancias degradadas

**Beneficio:** Uso eficiente de recursos y alta disponibilidad.

### 6. Procesamiento en batches

**Procesamiento por lotes:**
- Agregaciones programadas en lugar de tiempo real
- Procesamiento nocturno de métricas
- Bulk operations en base de datos

**Beneficio:** Reduce carga durante horas pico.

### 7. CDN

**CloudFront global:**
- Contenido servido desde edge cercano al usuario
- Caching de assets estáticos
- Caching de respuestas API

**Beneficio:** Latencia mínima para usuarios globales.

### 9. Procesamiento Concurrente

**Paralelización:**
- Múltiples llamadas a servicios en paralelo
- Queries a cache ejecutadas simultáneamente

**Beneficio:** Reducción significativa de latencia total.

---

## Tácticas de Arquitectura para Escalabilidad

### 1. Horizontal Scaling

**Auto-scaling de servicios:**
- Instancias se agregan/remueven automáticamente
- Basado en carga, latencia o tamaño de cola
- Cada servicio escala independientemente

**Beneficio:** Sistema se adapta a demanda sin intervención manual.

### 2. Particionamiento

**Preparación para sharding:**
- Bases de datos pueden dividirse por clave
- Message broker particionado por tópico
- Procesamiento paralelo por partición

**Beneficio:** Capacidad de escalar linealmente con datos.

### 3. Distribución Geográfica

**Multi-region ready:**
- Arquitectura puede replicarse en múltiples regiones
- CloudFront ya distribuye globalmente
- Route53 dirige a región más cercana

**Beneficio:** Expansión global sin rediseño arquitectónico.

### 4. Queue-Based Load Leveling

**Colas para absorber picos:**
- Colas aceptan todos los requests
- Backend procesa a velocidad constante
- Evita pérdida de requests en picos

**Beneficio:** Sistema estable bajo carga variable.

### 5. Elasticidad de Recursos

**Pago por uso:**
- App Runner cobra por tiempo de ejecución real
- Recursos se ajustan automáticamente
- Optimización de costos

**Beneficio:** Costos proporcionales a carga real.

---

## Beneficios Clave para Desempeño y Escalabilidad

### Desempeño
**Caching multi-nivel** reduce latencia y carga en backend significativamente
**Procesamiento asíncrono** mejora experiencia de usuario y throughput
**Optimización de consultas** mediante índices y read replicas
**CDN global** proporciona baja latencia mundial
**Load balancing** distribuye carga eficientemente
**Compresión y filtrado** reduce uso de bandwidth

### Escalabilidad
**Auto-scaling horizontal** adapta recursos a demanda automáticamente
**Microservicios independientes** permiten escalado granular
**Database per service** evita contención y permite escalado selectivo
**Queue-based leveling** absorbe picos sin pérdida de requests
**Arquitectura multi-region ready** permite expansión global
**Event-driven** facilita procesamiento paralelo masivo
