# Proyecto final 1

### Integrantes

| Nombre | Correo |
|--------|--------|
| Carlos Garcia | cj.garcias1@uniandes.edu.co |
| Carlos Bayona | c.bayona@uniandes.edu.co |
| Camila Guayara | c.guayara@uniandes.edu.co |
| Jaime Alonso | ja.alonso@uniandes.edu.co |

---

## Guía de Usuario

Documentación funcional para viajeros, partners y equipos no técnicos.

| Página | Descripción |
|---|---|
| [[Guia-de-Usuario]] | Índice completo de la guía de usuario |
| [[GU-Introduccion]] | ¿Qué es TravelHub? Vista general y propuesta de valor |
| [[GU-Usuarios-y-Roles]] | Cuatro roles: invitado, viajero, partner, admin |
| [[GU-Funcionalidades-Viajero]] | Búsqueda, reserva, estados, pago, check-in |
| [[GU-Funcionalidades-Partner]] | Portal Mi Hotel, propiedades, habitaciones, PMS |
| [[GU-Funcionalidades-Admin]] | Alcance del admin y buenas prácticas |
| [[GU-Buscar-y-Reservar]] | Paso a paso: de la búsqueda al hold de 15 min |
| [[GU-Como-Pagar]] | Stripe, reintentos, confirmación, comprobantes |
| [[GU-Cancelar-y-Reembolso]] | Políticas, reembolso, partner-cancel, no-show |
| [[GU-Check-in-QR]] | Check-in con QR desde la app móvil |
| [[GU-Registro-Partner]] | Alta de organización y usuario partner |
| [[GU-Gestionar-Propiedad]] | Info, tarifas, fotos, QR, bloqueos |
| [[GU-Gestionar-Reservas-Partner]] | Check-in/out manual, partner-cancel, movimientos del día |
| [[GU-Finanzas-y-Desembolsos]] | Pagos, desembolsos, KPIs, conciliación |
| [[GU-Glosario-y-FAQ]] | Términos clave y preguntas frecuentes |

---

## Documentación técnica (implementación final — GCP)

El proyecto fue implementado sobre **Google Cloud Platform**. Las páginas siguientes reflejan el estado real del sistema.

| Página | Descripción |
|---|---|
| [[Arquitectura-y-Servicios]] | Monorepo Nx, 9 microservicios, puertos, flujo de requests y tecnologías |
| [[Setup-Local]] | Requisitos, instalación y comandos para levantar el proyecto en desarrollo |
| [[Quickstart-Deploy]] | Pasos mínimos para desplegar a producción desde cero |
| [[Despliegue]] | GitHub Actions, Pulumi, Cloud Run, secretos requeridos |
| [[CI-y-Testing]] | Workflows de CI, comandos de prueba, E2E y cobertura |
| [[Performance-Testing]] | Pruebas de carga con k6, perfiles smoke/load, comandos locales |
| [[Integration-Service]] | Webhooks PMS, adaptadores vendor, importación CSV, HMAC |

---

## Planeación original (diseño inicial — AWS)

Las siguientes páginas documentan el diseño y la planeación del proyecto antes de la implementación. El diseño original contemplaba una arquitectura sobre **AWS** (App Runner, S3, CloudFront, MSK); durante la implementación se migró a GCP. Se conservan como registro de las decisiones de arquitectura y los atributos de calidad priorizados.

- [[Vista-Funcional]]
- [[Modelos-de-arquitectura-y-patrones-detallados]]
- [[Vista-de-Despliegue-y-Patrones-de-Arquitectura]]
- [[Vista-de-Información]]
- [[Justificacion-de-los-patrones-con-respecto-a-los-ASR]]
- [[Normas-de-Trabajo]]