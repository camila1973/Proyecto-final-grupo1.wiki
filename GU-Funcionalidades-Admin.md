# 5. Funcionalidades para el administrador

El **administrador** es personal interno de TravelHub. No es un rol de auto-servicio: lo crea el equipo operativo manualmente.

## 5.1. Alcance del rol

El admin tiene acceso transversal a toda la plataforma. Casos típicos:

- **Soporte de primer nivel** — investigar una reserva, ver el estado de un pago, contestar una disputa.
- **Operación** — corregir datos puntuales, desbloquear cuentas, gestionar altas de partners.
- **Auditoría** — revisar movimientos, transiciones de reserva, integridad de inventario.
- **Pruebas internas** — el seed precarga un usuario `admin@travelhub.com` para pruebas end-to-end.

## 5.2. ¿Tiene un panel separado?

**No.** El administrador usa la misma interfaz web que el resto de usuarios — sus permisos elevados se aplican automáticamente.

## 5.3. Buenas prácticas para administradores

- **Trazabilidad** — cualquier acción queda en el audit trail. Documenta siempre el motivo.
- **MFA obligatorio recomendado** — un admin comprometido es un riesgo crítico.
- **Mínimo privilegio** — no usar admin para tareas que un partner pueda resolver desde su propio portal.
- **No tocar datos sin solicitud** — cualquier ajuste debe responder a una petición trazable.

## 5.4. Roadmap (no incluido aún)

- Gestión centralizada de partners (alta, suspensión).
- Vista global de incidencias y disputas.
- Reportes ejecutivos cross-partner.
- Configuración de políticas globales (cancelación, fees del marketplace).
- Cola de moderación de contenidos.

← [[Guia-de-Usuario|Volver al índice]]
