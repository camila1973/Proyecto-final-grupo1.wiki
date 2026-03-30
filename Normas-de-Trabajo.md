<p>Este documento define las normas y convenciones de trabajo adoptadas por el equipo del proyecto <strong>TravelHub</strong>. Su objetivo es garantizar un flujo de trabajo ordenado, colaborativo y trazable a lo largo de todo el ciclo de desarrollo.</p>
<hr>
<h2>1. Framework de Trabajo: GitHub Flow</h2>
<p>El equipo utiliza <strong>GitHub Flow</strong> como metodología de control de versiones y colaboración. Este flujo es simple, basado en ramas y orientado a despliegues frecuentes.</p>
<h3>Principios clave de GitHub Flow</h3>
<ul>
<li>La rama <code>main</code> siempre debe estar en un estado desplegable y estable.</li>
<li>Todo el desarrollo de nuevas funcionalidades, correcciones o mejoras se realiza en ramas dedicadas, creadas a partir de <code>main</code>.</li>
<li>Los cambios se integran a <code>main</code> únicamente a través de <strong>Pull Requests</strong> revisados y aprobados.</li>
<li>No se hace commit directamente sobre <code>main</code>.</li>
</ul>
<hr>
<h2>2. Nombrado de Ramas</h2>
<p>El nombre de todas las ramas debe seguir el siguiente patrón:</p>
<pre><code>feature/nombre-descriptivo
</code></pre>
<h3>Reglas</h3>
<ul>
<li>Usar <strong>minúsculas</strong> y <strong>guiones</strong> (<code>-</code>) para separar palabras. No usar espacios ni guiones bajos.</li>
<li>El prefijo <code>feature/</code> aplica para nuevas funcionalidades. Para otros tipos de trabajo se pueden usar:
<ul>
<li><code>fix/nombre-descriptivo</code> – correcciones de bugs.</li>
<li><code>hotfix/nombre-descriptivo</code> – correcciones urgentes sobre un release.</li>
<li><code>docs/nombre-descriptivo</code> – cambios en documentación.</li>
<li><code>chore/nombre-descriptivo</code> – tareas de mantenimiento o configuración.</li>
</ul>
</li>
<li>El nombre descriptivo debe ser conciso pero informativo, indicando qué se está desarrollando.</li>
</ul>
<h3>Ejemplos válidos</h3>
<pre><code>feature/busqueda-de-vuelos
feature/autenticacion-usuario
fix/error-formulario-pago
hotfix/crash-pantalla-inicio
docs/actualizar-wiki-normas
</code></pre>
<hr>
<h2>3. Normas para Abrir Pull Requests</h2>
<p>Todo Pull Request debe cumplir con los siguientes requisitos antes de ser abierto:</p>
<h3>3.1 Descripción del PR</h3>
<p>El PR debe incluir una descripción clara y completa que explique:</p>
<ul>
<li><strong>Qué</strong> se implementó o corrigió.</li>
<li><strong>Por qué</strong> se realizó el cambio (contexto del issue o requerimiento).</li>
<li><strong>Cómo</strong> se puede verificar o probar el cambio (pasos de prueba o criterios de validación).</li>
</ul>
<h3>3.2 Campos obligatorios del PR</h3>
<p>Cada Pull Request <strong>debe incluir</strong> la siguiente información en su descripción:</p>

Campo | Descripción
-- | --
Número de issue | Referencia al issue asociado, ej. Closes #42 o Refs #42
Proyecto | Nombre del proyecto o módulo afectado dentro de TravelHub
Desarrollador | Usuario de GitHub que desarrolló el issue, ej. @camila1973
Descripción | Resumen de los cambios realizados
Pasos de prueba | Cómo verificar que el cambio funciona correctamente


<hr>
<p><em>Documento mantenido por el equipo de TravelHub. Ante dudas o sugerencias, abrir un issue con la etiqueta <code>documentation</code>.</em></p></body></html>