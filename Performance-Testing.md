# Performance testing

Esta guía describe cómo ejecutar pruebas de carga y smoke para TravelHub usando k6.

## Qué cubre

El repositorio tiene un workflow manual de GitHub Actions en `.github/workflows/performance-testing.yml` que corre:

- smoke test de búsqueda (`scenarios/smoke/search.js`)
- smoke test de booking (`scenarios/smoke/booking.js`)
- test de carga de búsqueda (`scenarios/load/search.js`)

## Workflow de GitHub Actions

Inputs disponibles en `performance-testing.yml`:

- `profile` — `smoke`, `load`, `all`
- `gateway_url` — URL del API Gateway desplegado (opcional; si no se pasa, usa la variable de repositorio `GATEWAY_URL`)

Perfiles:

| Perfil | Qué ejecuta |
|---|---|
| `smoke` | `scenarios/smoke/search.js` + `scenarios/smoke/booking.js` |
| `load` | `scenarios/load/search.js` |
| `all` | smoke + load |

Los resultados se suben como artefactos del workflow desde `performance-tests/results/`.

## Comandos locales

```bash
cd performance-tests
npm install

# Test de carga de búsqueda
npm run test:load:search

# Todos los smoke tests
npm run test:smoke:all

# Todo (smoke + carga)
npm run test:all
```

## Variables de entorno

Los scripts esperan que `GATEWAY_URL` apunte al API Gateway activo:

```bash
GATEWAY_URL=http://localhost:3000 npm run test:load:search
```

## Notas

- `test:load:search` genera `results/results-search-load.json` y un reporte HTML en `results/summary-search-load.html`.
- Las pruebas de carga son especialmente útiles para validar la capacidad del API Gateway y del servicio de búsqueda bajo tráfico sostenido.
- Asegúrate de tener un entorno estable antes de ejecutar `load` para evitar resultados no representativos.
