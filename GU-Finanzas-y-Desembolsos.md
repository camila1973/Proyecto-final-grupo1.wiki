# 13. Cómo leer las finanzas y desembolsos (partner)

## 13.1. Concepto general

```mermaid
flowchart LR
    V[🧳 Viajero<br/>tarjeta] -->|importe bruto| S[💳 Stripe]
    S -->|cobro| TH[🏗️ TravelHub]
    TH -->|retiene comisión| Com[(💰 Comisión<br/>marketplace)]
    TH -->|importe neto| Disb[(📦 Bolsa de desembolso)]
    Disb -->|transferencia periódica| P[🏨 Partner<br/>cuenta bancaria]

    Cancel[❌ Cancelación] -.->|refund a tarjeta| V
    Cancel -.->|resta del próximo<br/>desembolso| Disb
```

- **Pago** = lo que entra cuando un viajero reserva.
- **Desembolso** = lo que TravelHub te transfiere periódicamente.
- **Comisión** = lo que TravelHub retiene por usar el marketplace.

## 13.2. Pestaña "Pagos" (de una propiedad)

`/mi-hotel/:propertyId?tab=pagos`

| Columna | Significado |
|---|---|
| Fecha | Fecha del pago. |
| Reserva | ID de la reserva asociada. |
| Importe bruto | Lo que cobró el viajero. |
| Comisión | Lo que retiene TravelHub. |
| Importe neto | Lo que recibirás tú. |
| Estado | Capturado, reembolsado, fallido… |

Filtros: por **mes** y paginación.

## 13.3. Pestaña "Desembolsos" (del partner)

`/mi-hotel?tab=desembolsos`

Por cada desembolso: fecha programada / efectiva, importe total, estado (programado, en tránsito, completado, fallido), propiedades incluidas y detalle de reservas.

Filtros: por **mes** y por **propiedad**.

## 13.4. KPIs del Resumen

| KPI | Significado |
|---|---|
| **Ingresos** | Total facturado en reservas confirmadas (antes de comisión). |
| **Ocupación** | Noches vendidas / noches disponibles totales. |
| **Reservas** | Número de reservas confirmadas en el periodo. |
| **Ticket medio** | Ingreso medio por reserva confirmada. |

Las KPI se calculan **por mes** y se pueden comparar con meses anteriores.

## 13.5. Conciliación con tu contabilidad

1. **Mensualmente**, revisa el listado de pagos del mes.
2. **Cruza** contra los desembolsos recibidos en banco: `Σ (importes netos) = Σ (desembolsos del periodo)`.
3. **Reembolsos** — aparecen como importe negativo o como pago "refunded".
4. **Conserva el detalle** — guarda el ID de reserva y el ID de pago.

## 13.6. Glosario financiero rápido

| Término | Significado |
|---|---|
| **Importe bruto** | Lo que pagó el viajero (con impuestos y fees). |
| **Comisión TravelHub** | Porcentaje que retiene el marketplace. |
| **Importe neto** | Lo que recibes tras la comisión. |
| **Desembolso** | Transferencia bancaria de TravelHub a tu cuenta. |
| **Reembolso** | Devolución al viajero por cancelación o disputa. |
| **ADR** | Average Daily Rate — ingreso medio por noche vendida. |
| **Ocupación** | Noches vendidas / noches disponibles. |

## 13.7. Preguntas frecuentes

**¿Con qué frecuencia se hacen los desembolsos?**
Habitualmente mensual. La cadencia y los días exactos se acuerdan en el contrato del partner.

**¿Qué hacer si un desembolso no llega?**
Verifica el estado en la pestaña Desembolsos. Si aparece "completado" pero no lo ves en banco, contacta soporte con el ID del desembolso.

**¿Las facturas se generan automáticamente?**
TravelHub genera el detalle financiero por reserva; la **factura fiscal formal** es responsabilidad del partner.

**¿Puedo descargar todos los datos?**
La exportación masiva (CSV / XLSX) está en el roadmap. Actualmente usa los filtros en pantalla.

← [[Guia-de-Usuario|Volver al índice]]
