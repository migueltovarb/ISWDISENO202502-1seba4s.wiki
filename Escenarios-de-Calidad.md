<html>
<body>
<!--StartFragment--><h3 style="background-color: transparent;">EC01 — Tiempo de respuesta (RNF-01)</h3>
Atributo | Descripción
-- | --
Identificador | EC01
Atributo de Calidad | Rendimiento — Tiempo de respuesta (RNF-01)
Escenario | Cliente ejecuta búsqueda de disponibilidad en condiciones normales
Estímulo | Petición GET /api/v1/availability con fechas válidas y 2 huéspedes
Fuente del Estímulo | Cliente web o móvil
Entorno | Sistema en operación normal; dataset representativo; caché configurada
Artefacto | API de búsqueda y motor de disponibilidad
Respuesta | El sistema retorna listado de opciones con precios y disponibilidad
Medida de Respuesta | • p95 de latencia ≤ 2 s (staging con dataset representativo)  • p99 de latencia ≤ 4 s bajo pico definido • Tasa de error < 1% • Respuesta incluye request-id/trace-id para correlación

<!--EndFragment-->
</body>
</html>