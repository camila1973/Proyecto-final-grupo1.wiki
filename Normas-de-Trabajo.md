# Normas de Trabajo – TravelHub

Este documento define las normas y convenciones de trabajo adoptadas por el equipo del proyecto **TravelHub**. Su objetivo es garantizar un flujo de trabajo ordenado, colaborativo y trazable a lo largo de todo el ciclo de desarrollo.

---

## 1. Framework de Trabajo: GitHub Flow

El equipo utiliza **GitHub Flow** como metodología de control de versiones y colaboración. Este flujo es simple, basado en ramas y orientado a despliegues frecuentes.

### Principios clave de GitHub Flow

- La rama `main` siempre debe estar en un estado desplegable y estable.
- Todo el desarrollo de nuevas funcionalidades, correcciones o mejoras se realiza en ramas dedicadas, creadas a partir de `main`.
- Los cambios se integran a `main` únicamente a través de **Pull Requests** revisados y aprobados.
- No se hace commit directamente sobre `main`.

---

## 2. Nombrado de Ramas

El nombre de todas las ramas debe seguir el siguiente patrón:

```
feature/nombre-descriptivo
```

### Reglas

- Usar **minúsculas** y **guiones** (`-`) para separar palabras. No usar espacios ni guiones bajos.
- El prefijo `feature/` aplica para nuevas funcionalidades. Para otros tipos de trabajo se pueden usar:
  - `fix/nombre-descriptivo` – correcciones de bugs.
  - `hotfix/nombre-descriptivo` – correcciones urgentes sobre un release.
  - `docs/nombre-descriptivo` – cambios en documentación.
  - `chore/nombre-descriptivo` – tareas de mantenimiento o configuración.
- El nombre descriptivo debe ser conciso pero informativo, indicando qué se está desarrollando.

### Ejemplos válidos

```
feature/busqueda-de-vuelos
feature/autenticacion-usuario
fix/error-formulario-pago
hotfix/crash-pantalla-inicio
docs/actualizar-wiki-normas
```

---

## 3. Normas para Abrir Pull Requests

Todo Pull Request debe cumplir con los siguientes requisitos antes de ser abierto:

### 3.1 Descripción del PR

El PR debe incluir una descripción clara y completa que explique:

- **Qué** se implementó o corrigió.
- **Por qué** se realizó el cambio (contexto del issue o requerimiento).
- **Cómo** se puede verificar o probar el cambio (pasos de prueba o criterios de validación).

### 3.2 Campos obligatorios del PR

Cada Pull Request **debe incluir** la siguiente información en su descripción:

| Campo | Descripción |
|---|---|
| **Número de issue** | Referencia al issue asociado, ej. `Closes #42` o `Refs #42` |
| **Proyecto** | Nombre del proyecto o módulo afectado dentro de TravelHub |
| **Desarrollador** | Usuario de GitHub que desarrolló el issue, ej. `@camila1973` |
| **Descripción** | Resumen de los cambios realizados |
| **Pasos de prueba** | Cómo verificar que el cambio funciona correctamente |

### Plantilla sugerida para PRs

```markdown
## Descripción
<!-- Describe brevemente qué hace este PR y por qué es necesario -->

## Issue relacionado
Closes #[número_de_issue]

## Proyecto
<!-- Ej: Módulo de Búsqueda, Autenticación, Pagos, etc. -->

## Desarrollado por
@[usuario_github]

## Pasos para probar
1. ...
2. ...
3. ...

## Criterios de aceptación cubiertos
- [ ] Criterio 1
- [ ] Criterio 2

## Notas adicionales
<!-- Cualquier información relevante para el revisor -->
```

### 3.3 Reglas adicionales

- El PR no puede tener conflictos sin resolver con `main`.
- El PR debe estar vinculado al issue correspondiente en el proyecto de GitHub.
- Al menos **un miembro del equipo** debe revisar y aprobar el PR antes de hacer el merge.
- El autor del PR **no puede hacer merge de su propio PR** sin una revisión externa, salvo casos de urgencia documentados.
- Se deben resolver todos los comentarios del revisor antes de hacer merge.

---

## 4. Normas para el Manejo de Issues

### 4.1 Cierre de Issues

> ⚠️ **Un issue NO debe cerrarse hasta que TODOS sus criterios de aceptación hayan sido cumplidos.**

- Los criterios de aceptación deben estar definidos al momento de crear el issue.
- El cierre de un issue solo puede realizarse cuando:
  - Todos los criterios de aceptación están marcados como completados.
  - El PR asociado ha sido aprobado y mergeado a `main`.
  - El cambio ha sido verificado en el ambiente correspondiente (si aplica).
- Si un issue se cierra automáticamente por un merge pero sus criterios no están completos, debe **reabrirse** inmediatamente.

### 4.2 Etiquetas de Issues

Se recomienda usar etiquetas para clasificar el estado y tipo de cada issue:

| Etiqueta | Descripción |
|---|---|
| `feature` | Nueva funcionalidad |
| `bug` | Corrección de error |
| `documentation` | Cambio en documentación |
| `in progress` | Actualmente en desarrollo |
| `blocked` | Bloqueado por dependencia externa |
| `ready for review` | Listo para revisión de PR |

---

## 5. Normas de Release

### 5.1 Calendario de Releases

- Los releases se realizan **2 días antes de finalizar cada sprint**.
- Esta ventana de tiempo permite identificar y corregir problemas antes de la entrega final del sprint.
- El responsable del release debe notificar al equipo con al menos 24 horas de anticipación.

### 5.2 Proceso de Release

1. Verificar que todos los issues del sprint tienen sus criterios de aceptación cumplidos.
2. Asegurarse de que `main` está estable y sin conflictos.
3. Crear el tag de versión siguiendo el esquema de versionamiento (ver sección 6).
4. Generar el **Release** en GitHub con:
   - Nombre de la versión (ej. `v1.3.0`)
   - Descripción de los cambios incluidos (changelog)
   - Fecha del release
5. Comunicar al equipo que el release ha sido publicado.

### 5.3 Release Candidates

- Antes del release oficial, se puede publicar un **Release Candidate** (ej. `v1.3.0-rc.1`) para validación interna.
- Si el RC es aprobado sin cambios, se publica como release final.

---

## 6. Versionamiento

### 6.1 Patrón de Versionamiento

El proyecto sigue el estándar **Semantic Versioning (SemVer)**:

```
v1.x.x
```

Donde:

| Segmento | Descripción |
|---|---|
| `1` (MAJOR) | Versión mayor. Fija en `1` mientras el proyecto esté en su primera versión estable. Cambia solo ante cambios incompatibles con versiones anteriores. |
| `x` (MINOR) | Incrementa con cada nuevo release del sprint o correcciones post-release. |
| `x` (PATCH) | Reservado para hotfixes críticos que no pueden esperar al siguiente release. |

### 6.2 Bump de Versión post-Release

> **Las correcciones realizadas después de un release producen un bump del MINOR version.**

- Ejemplo: si el último release fue `v1.3.0`, una corrección posterior genera `v1.4.0`.
- Solo las correcciones urgentes y críticas (hotfixes) producen un bump de PATCH: `v1.3.1`.

### 6.3 Ejemplos de versionamiento

| Situación | Versión anterior | Nueva versión |
|---|---|---|
| Release de sprint | `v1.2.0` | `v1.3.0` |
| Corrección post-release | `v1.3.0` | `v1.4.0` |
| Hotfix crítico | `v1.3.0` | `v1.3.1` |

---

## 7. Revisión de Código (Code Review)

- Todo PR debe ser revisado con criterio técnico y constructivo.
- Los comentarios deben ser claros, respetuosos y orientados a mejorar el código.
- El revisor debe verificar:
  - Que el código cumple con los criterios de aceptación del issue.
  - Que no introduce deuda técnica innecesaria.
  - Que incluye pruebas básicas si aplica.
  - Que no rompe funcionalidades existentes.

---

## 8. Comunicación y Coordinación

- Todo cambio relevante al flujo de trabajo debe ser discutido y acordado por el equipo antes de implementarse.
- Se utilizan los **comentarios de los issues y PRs en GitHub** como medio principal de comunicación técnica asincrónica.
- Cualquier bloqueo debe reportarse en el issue correspondiente para visibilidad del equipo.

---

## Resumen rápido

| Norma | Regla |
|---|---|
| Framework | GitHub Flow |
| Rama base | `main` (siempre estable) |
| Patrón de branch | `feature/nombre-descriptivo` |
| PR | Debe incluir descripción, issue, proyecto y desarrollador |
| Cierre de issues | Solo cuando TODOS los criterios de aceptación estén cumplidos |
| Release | 2 días antes de finalizar el sprint |
| Corrección post-release | Bump de MINOR version |
| Hotfix crítico | Bump de PATCH version |
| Versionamiento | SemVer `v1.x.x` |

---

*Documento mantenido por el equipo de TravelHub. Ante dudas o sugerencias, abrir un issue con la etiqueta `documentation`.*
