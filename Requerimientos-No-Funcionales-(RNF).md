## Rendimiento y Escalabilidad

### RNF-01. Tiempo de respuesta

Búsqueda de disponibilidad debe responder en ≤ 2 s en condiciones normales (p95), ≤ 4 s en p99 bajo carga pico.

### RNF-02. Throughput

El sistema debe soportar al menos 50 búsquedas concurrentes y 10 confirmaciones de pago/min en el entorno productivo del curso; escalable horizontalmente si se aumenta carga.

### RNF-03. Escalabilidad

La arquitectura debe permitir escalar el API stateless detrás de un balanceador, con caché para catálogos y tarifas.

---

## Confiabilidad y Disponibilidad

### RNF-04. Disponibilidad

El sistema debe tener disponibilidad objetivo ≥ 99.5% en horario operativo del curso; manejo de fallas de pasarela sin degradación total.

### RNF-05. Consistencia

Debe garantizar consistencia eventual en vistas de calendario y consistencia fuerte en confirmación de reserva/pago.

### RNF-06. Tolerancia a fallos

Reintentos exponenciales en notificaciones y webhooks de pago; circuit breakers ante fallos externos.

---

## Seguridad

### RNF-07. Autenticación/Autorización

Uso de JWT para APIs, expiración configurable, refresh tokens seguros; RBAC por rol.

### RNF-08. Protección de datos

Cifrado en tránsito (HTTPS/TLS 1.2+), y en reposo para datos sensibles (por ejemplo, tokens de pago, PII crítica).

### RNF-09. Cumplimiento y buenas prácticas

No almacenar PAN de tarjetas; delegar datos de tarjeta a la pasarela (tokenización). Seguir OWASP ASVS nivel 2 y OWASP Top 10.

### RNF-10. Auditoría e inmutabilidad

Registros de auditoría deben ser inmutables y retenidos por ≥ 12 meses (configurable en el curso).

### RNF-11. Protección contra abuso

Rate limiting por IP/usuario para endpoints críticos (login, pagos, disponibilidad).

---

## Usabilidad y Accesibilidad

### RNF-12. Accesibilidad

Interfaz web con cumplimiento WCAG 2.1 AA en contraste, foco visible, etiquetas y navegación por teclado.

### RNF-13. Internacionalización

Soporte de i18n para textos y formatos (fecha/moneda); al menos ES y EN.

### RNF-14. UX de errores

Mensajes de error claros, con códigos y sugerencias de corrección; estados vacíos con instrucciones.

---

## Mantenibilidad y Calidad del Código

### RNF-15. Estructura y estándares

Código organizado por capas (controllers, services, repositories, domain, dtos, config), siguiendo Clean Architecture adaptada a Spring.

### RNF-16. Pruebas

Cobertura mínima 70% en servicios de dominio; pruebas de integración de los endpoints principales (HU críticas).

### RNF-17. Observabilidad

Logging estructurado (JSON), métricas (latencia, throughput, errores, colas de notificaciones), y trazas distribuidas para pagos y reserva.

### RNF-18. Documentación de APIs

APIs documentadas con OpenAPI/Swagger, ejemplos de requests/responses y códigos de error.

### RNF-19. Gestión de configuración

Parámetros sensibles (claves de pago, SMTP) fuera del código (variables de entorno/Secrets).

### RNF-20. Versionado de API

Versionado en rutas (`/api/v1/...`) y política de deprecación.

---

## Datos y Almacenamiento

### RNF-21. Modelo de datos

Schema en Mongo debe soportar índices por campos de búsqueda (fechas, estado, tipo, email), y TTL para pre-reservas expiradas.

### RNF-22. Integridad

Validaciones de integridad a nivel de servicio (por ejemplo, evitar overbooking) y transacciones multi-documento si aplica (con compensaciones).

### RNF-23. Retención y privacidad

Políticas de retención de datos personales con posibilidad de anonimización de reservas históricas para prácticas de privacidad.

---

## Despliegue y Operaciones

### RNF-24. Entornos

Separación de entornos dev/test/prod del curso, con datos y claves independientes.

### RNF-25. Despliegue

Despliegue automatizado (CI) y scripts para inicialización de catálogos (tipos de habitación, tarifas).

### RNF-26. Backups

Backups diarios de Mongo en prod del curso y restauración verificada al menos 1 vez durante el proyecto.

### RNF-27. Monitoreo de salud

Endpoint `/actuator/health` habilitado y verificado por el balanceador; alarmas en fallos de webhooks de pago.

---

## Resumen por Categoría

| Categoría | RNFs |
|-----------|------|
| **⚡ Rendimiento y Escalabilidad** | RNF-01, RNF-02, RNF-03 |
| **🛡️ Confiabilidad y Disponibilidad** | RNF-04, RNF-05, RNF-06 |
| **🔒 Seguridad** | RNF-07, RNF-08, RNF-09, RNF-10, RNF-11 |
| **👥 Usabilidad y Accesibilidad** | RNF-12, RNF-13, RNF-14 |
| **🔧 Mantenibilidad y Calidad** | RNF-15, RNF-16, RNF-17, RNF-18, RNF-19, RNF-20 |
| **💾 Datos y Almacenamiento** | RNF-21, RNF-22, RNF-23 |
| **🚀 Despliegue y Operaciones** | RNF-24, RNF-25, RNF-26, RNF-27 |

---

## Métricas Clave

### Rendimiento
- **Latencia p95**: ≤ 2s (búsqueda)
- **Latencia p99**: ≤ 4s (búsqueda bajo carga)
- **Throughput**: 50 búsquedas concurrentes, 10 pagos/min

### Disponibilidad
- **Uptime objetivo**: ≥ 99.5%
- **Consistencia**: Eventual (calendario) / Fuerte (pagos)

### Calidad
- **Cobertura de pruebas**: ≥ 70% (servicios de dominio)
- **Retención de logs**: ≥ 12 meses

### Seguridad
- **Cifrado**: TLS 1.2+ (tránsito), AES (reposo)
- **Estándares**: OWASP ASVS nivel 2, OWASP Top 10
- **Tokens**: JWT con expiración configurable

---

## Navegación

- [← Volver a Requerimientos Funcionales](Requerimientos-Funcionales)
- [← Volver al Home](Home)
- [Ver Escenarios de Calidad →](Escenarios-de-Calidad)