# 10. Cómo registrarse como partner

> Tiempo estimado: 10-15 minutos.

## Vista general del alta

```mermaid
flowchart TB
    Start[🏨 Hotel decide vender en TravelHub] --> Reg[📝 Formulario<br/>/register/partner]
    Reg --> Org[🏢 Crear organización<br/>razón social · contacto]
    Org --> User[👤 Crear usuario partner<br/>email · contraseña]
    User --> Login[🔓 Sesión iniciada]
    Login --> Portal[💼 Portal 'Mi Hotel'<br/>vacío al inicio]
    Portal --> Props{¿Carga de<br/>propiedades?}
    Props -->|Manual| ManualProps[📋 Asistido por TravelHub]
    Props -->|PMS externo| Sync[🔌 Webhooks + mapeo IDs]
    Props -->|Volumen alto| CSV[📁 Import CSV]
    ManualProps --> Listo
    Sync --> Listo
    CSV --> Listo[✅ Propiedades visibles]
```

## 10.1. Antes de empezar

Ten a mano:
- **Datos legales** de la empresa (razón social, ID fiscal, dirección).
- **Datos de contacto** del responsable.
- **Datos bancarios** para recibir desembolsos.
- **Información de tus propiedades** (nombre, dirección, número de habitaciones, fotos).

## 10.2. Crear la cuenta del partner

### Paso 1 — Ir al registro
Accede a `/register/partner` (o pulsa "Soy hotel" en el encabezado).

### Paso 2 — Datos de la organización
Nombre comercial, razón social, país / ciudad, email principal, teléfono.

### Paso 3 — Crear el usuario partner
Nombre, email (será tu login) y contraseña. Este usuario tendrá acceso completo al portal "Mi Hotel".

### Paso 4 — Confirmación
Se crea la organización, el usuario partner asociado y se inicia sesión automáticamente. Aparece en el encabezado el enlace **"Mi Hotel"**.

## 10.3. Primer login en "Mi Hotel"

El portal aparece prácticamente **vacío** al inicio. El alta de propiedades se realiza con el apoyo del equipo de TravelHub (importación masiva, conexión a PMS o carga manual asistida).

## 10.4. Conectar con tu PMS (opcional)

Disponible para Hotelbeds, TravelClick y RoomRaccoon. Esta configuración la hace el equipo técnico de TravelHub junto con tu equipo de sistemas; no es self-service.

## 10.5. Invitar a más miembros del equipo

Desde la pestaña **Equipo** podrás invitar a otros usuarios partner y asignar gerentes a propiedades (parcialmente implementado).

## 10.6. Buenas prácticas para partners nuevos

- **Foto principal de calidad** — es lo primero que ve el viajero.
- **Descripciones completas** — mayor información = mayor conversión.
- **Política de cancelación clara** — se muestra al viajero antes del pago.
- **Mantén la disponibilidad al día** — especialmente en temporada alta.
- **Activa MFA** — es una cuenta con acceso financiero.

## 10.7. Próximos pasos

- [[GU-Gestionar-Propiedad|11. Cómo gestionar una propiedad]]
- [[GU-Gestionar-Reservas-Partner|12. Cómo gestionar reservas y check-in/check-out]]
- [[GU-Finanzas-y-Desembolsos|13. Cómo leer las finanzas y desembolsos]]

← [[Guia-de-Usuario|Volver al índice]]
