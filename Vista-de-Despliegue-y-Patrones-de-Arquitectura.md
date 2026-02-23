# Vista de Despliegue

### Modelo de despliegue
![Diagrama de despliegue](https://github.com/user-attachments/assets/90000dce-471e-48f4-bb56-01843ff4e1d6)

### Modelo de despliegue - Revision Semana 5
![Diagrama de despliegue v2-Copy of Page-1](https://github.com/user-attachments/assets/7bafc107-f3b6-4e8e-9c08-af83908b1893)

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