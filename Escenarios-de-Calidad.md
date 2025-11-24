---

## EC01: Seguridad - Acceso sin autenticación

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | EC01 |
| **Atributo de Calidad** | Seguridad (RNF01) |
| **Escenario** | Un usuario intenta usar el sistema sin haber iniciado sesión |
| **Estímulo** | El usuario intenta acceder a cualquier funcionalidad del sistema sin credenciales |
| **Fuente del Estímulo** | Usuario no autenticado |
| **Entorno** | Sistema funcionando normalmente |
| **Artefacto** | Módulo de autenticación y sistema de seguridad |
| **Respuesta** | El sistema bloquea el acceso y solicita que inicie sesión |
| **Medida de Respuesta** | • El usuario no puede realizar ninguna acción sin haber iniciado sesión<br>• El sistema muestra mensaje: "Debe iniciar sesión para continuar"<br>• El bloqueo ocurre inmediatamente<br>• Se registra el intento en el historial del sistema |

---

## EC02: Rendimiento - Búsqueda de disponibilidad

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | EC02 |
| **Atributo de Calidad** | Rendimiento (RNF01) |
| **Escenario** | Carga normal con usuarios navegando |
| **Estímulo** | El cliente ejecuta "buscar disponibilidad" con fechas válidas y 2 huéspedes |
| **Fuente del Estímulo** | Cliente desde interfaz web |
| **Entorno** | Sistema bajo carga normal (50 usuarios concurrentes) |
| **Artefacto** | API de búsqueda y motor de disponibilidad |
| **Respuesta** | El sistema calcula disponibilidad y precios y retorna resultados |
| **Medida de Respuesta** | • p95 de latencia ≤ 2 s<br>• p99 de latencia ≤ 4 s<br>• Tasa de error < 1%<br>• Tasa de 5xx < 1% |

---

## EC03: Rendimiento - Confirmación de pago

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | EC03 |
| **Atributo de Calidad** | Rendimiento (RNF02) |
| **Escenario** | Pico de demanda durante campaña o temporada alta |
| **Estímulo** | 10 confirmaciones de pago por minuto vía webhook/return URL |
| **Fuente del Estímulo** | Pasarela de pagos externa |
| **Entorno** | Sistema bajo carga pico |
| **Artefacto** | Módulo de procesamiento de pagos y webhooks |
| **Respuesta** | El sistema actualiza reservas a "Confirmada" y emite confirmación |
| **Medida de Respuesta** | • p95 de procesamiento ≤ 3 s por confirmación<br>• Sin pérdidas de eventos<br>• El sistema confirma la reserva y envía email en ≤ 3 s p95<br>• Tasa de éxito ≥ 99% |

---

## EC04: Escalabilidad - Escalado horizontal del API

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | EC04 |
| **Atributo de Calidad** | Escalabilidad (RNF03) |
| **Escenario** | Incremento súbito de tráfico x3 |
| **Estímulo** | Aumento de RPS (Requests Per Second) en endpoints de búsqueda y reservas |
| **Fuente del Estímulo** | Múltiples clientes concurrentes |
| **Entorno** | Sistema bajo carga súbita |
| **Artefacto** | API stateless y balanceador de carga |
| **Respuesta** | Se agrega una réplica de la app (stateless) detrás del balanceador; sticky-session no requerida |
| **Medida de Respuesta** | • Error rate < 2% durante el escalado<br>• Latencia p95 no se degrada > 30%<br>• El escalado ocurre automáticamente<br>• Tiempo de escalado < 5 minutos |

---

## EC05: Disponibilidad - Falla de pasarela de pagos

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | EC05 |
| **Atributo de Calidad** | Disponibilidad (RNF04) |
| **Escenario** | Pasarela externa intermitente |
| **Estímulo** | Timeout o 5xx al intentar preautorizar pago |
| **Fuente del Estímulo** | Pasarela de pagos externa |
| **Entorno** | Falla temporal de servicio externo |
| **Artefacto** | Módulo de integración con pasarela de pagos |
| **Respuesta** | Retries con backoff exponencial; la app se mantiene operativa para búsquedas/gestión |
| **Medida de Respuesta** | • La funcionalidad no relacionada a pagos mantiene disponibilidad ≥ 99%<br>• Máximo 3 reintentos con jitter<br>• Circuit breaker abierto 60 s<br>• Se notifica al usuario sobre el problema temporal |

---

## EC06: Consistencia - Anti-overbooking

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | EC06 |
| **Atributo de Calidad** | Consistencia de inventario (RNF05) |
| **Escenario** | Reservas simultáneas en mismo rango |
| **Estímulo** | Dos clientes intentan confirmar pago sobre la última unidad disponible |
| **Fuente del Estímulo** | Múltiples clientes concurrentes |
| **Entorno** | Sistema bajo carga con inventario limitado |
| **Artefacto** | Motor de gestión de inventario y reservas |
| **Respuesta** | Validación de inventario justo antes de confirmar; una transacción se rechaza de forma amigable |
| **Medida de Respuesta** | • Tasa de overbooking 0%<br>• Tiempo de resolución del conflicto ≤ 1 s<br>• Mensaje claro al cliente rechazado<br>• Se sugieren alternativas disponibles |

---

## EC07: Seguridad - Autenticación con token inválido

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | EC07 |
| **Atributo de Calidad** | Seguridad - Autenticación/Autorización (RNF06) |
| **Escenario** | Acceso a endpoints protegidos |
| **Estímulo** | Petición con JWT inválido/expirado a POST /api/v1/reservations |
| **Fuente del Estímulo** | Cliente con token inválido o expirado |
| **Entorno** | Sistema funcionando normalmente |
| **Artefacto** | Módulo de autenticación JWT y middleware de seguridad |
| **Respuesta** | Retornar 401/403 con mensaje y sin filtrar datos |
| **Medida de Respuesta** | • 100% de peticiones inválidas bloqueadas<br>• Logs con ID de correlación<br>• No se ejecuta lógica de negocio<br>• Respuesta inmediata < 100ms |

---

## EC08: Seguridad - Integridad de notificación de pago

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | EC08 |
| **Atributo de Calidad** | Seguridad - Integridad (RNF07) |
| **Escenario** | Retorno desde pasarela de pagos |
| **Estímulo** | Intento de callback sin firma válida o con nonce repetido |
| **Fuente del Estímulo** | Posible atacante o error de integración |
| **Entorno** | Sistema funcionando normalmente |
| **Artefacto** | Módulo de validación de webhooks de pago |
| **Respuesta** | Rechazo del evento; no se cambia el estado de la reserva |
| **Medida de Respuesta** | • 0 falsos positivos<br>• Todos los callbacks inválidos quedan auditados<br>• Se responde 400 y no se modifica la reserva<br>• Alerta de seguridad si hay múltiples intentos |

---

## EC09: Seguridad - Protección contra abuso (Rate Limiting)

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | EC09 |
| **Atributo de Calidad** | Seguridad - Protección contra abuso (RNF08) |
| **Escenario** | Ataque de fuerza bruta o scraping |
| **Estímulo** | 200 requests/min por IP a /login o /availability |
| **Fuente del Estímulo** | Posible atacante o bot malicioso |
| **Entorno** | Sistema bajo ataque |
| **Artefacto** | Middleware de rate limiting |
| **Respuesta** | Aplicar rate limit (60 req/min/IP a login, 120 req/min/IP a availability) y devolver 429 |
| **Medida de Respuesta** | • Recursos protegidos<br>• Disponibilidad general no se degrada > 10%<br>• Se bloquea IP temporalmente tras exceder límite<br>• Se registra en logs de seguridad |

---

## EC10: Accesibilidad - Navegación por teclado y lector de pantalla

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | EC10 |
| **Atributo de Calidad** | Accesibilidad y usabilidad (RNF09) |
| **Escenario** | Interfaz web pública |
| **Estímulo** | Navegación por teclado y lector de pantalla |
| **Fuente del Estímulo** | Usuario con discapacidad visual o motora |
| **Entorno** | Sistema funcionando normalmente |
| **Artefacto** | Interfaz web frontend |
| **Respuesta** | Elementos con foco visible; etiquetas ARIA; contraste suficiente; mensajes de error coherentes |
| **Medida de Respuesta** | • Cumplimiento WCAG 2.1 AA en auditoría (Lighthouse/axe) ≥ 90<br>• Todos los elementos interactivos accesibles por teclado<br>• Contraste de color ≥ 4.5:1<br>• Etiquetas ARIA en todos los componentes |

---

## EC11: Observabilidad - Trazas y métricas

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | EC11 |
| **Atributo de Calidad** | Observabilidad (RNF10) |
| **Escenario** | Flujo de reserva y pago |
| **Estímulo** | Peticiones a availability → pre-reserva → pago → confirmación |
| **Fuente del Estímulo** | Cliente completando flujo de reserva |
| **Entorno** | Sistema funcionando normalmente |
| **Artefacto** | Sistema de logging, métricas y trazas distribuidas |
| **Respuesta** | Cada request con trace-id; métricas de latencia, throughput y error rate; logs estructurados |
| **Medida de Respuesta** | • 100% de requests con trace-id<br>• Dashboards con p95/p99 y tasa de errores por endpoint<br>• Logs estructurados en formato JSON<br>• Correlación end-to-end de transacciones |

---

## EC12: Resiliencia - Falla de notificaciones

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | EC12 |
| **Atributo de Calidad** | Resiliencia de notificaciones (RNF11) |
| **Escenario** | Falla SMTP/SMS temporal |
| **Estímulo** | 5xx al enviar email de confirmación |
| **Fuente del Estímulo** | Servicio de email/SMS externo |
| **Entorno** | Falla temporal de servicio externo |
| **Artefacto** | Sistema de notificaciones y cola de mensajes |
| **Respuesta** | Reintentos con backoff; encolado para reenvío; alerta si reintentos agotados |
| **Medida de Respuesta** | • Tasa de notificación finalmente entregada ≥ 99%<br>• Tiempo máximo en cola ≤ 10 min p95<br>• Máximo 3 reintentos con backoff exponencial<br>• Alerta a operaciones si falla definitivamente |

---

## EC13: Auditoría - Integridad y retención

| Atributo | Descripción |
|----------|-------------|
| **Identificador** | EC13 |
| **Atributo de Calidad** | Integridad y retención de auditoría (RNF12) |
| **Escenario** | Acciones sensibles (cancelaciones, asignaciones, cobros) |
| **Estímulo** | Visualizar log por parte de rol Auditor |
| **Fuente del Estímulo** | Usuario con rol Auditor |
| **Entorno** | Sistema funcionando normalmente |
| **Artefacto** | Sistema de auditoría y logs inmutables |
| **Respuesta** | Presentar registros inmutables con usuario, acción, entidad, cambios, fecha, IP |
| **Medida de Respuesta** | • 100% de acciones sensibles registradas<br>• Retención ≥ 12 meses<br>• Acceso restringido por RBAC<br>• Logs inmutables (append-only)<br>• Incluye timestamp, usuario, IP, cambios antes/después |

---