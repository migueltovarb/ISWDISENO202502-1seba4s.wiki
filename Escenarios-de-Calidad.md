Los escenarios de calidad definen cómo el sistema debe comportarse ante estímulos específicos, con medidas cuantificables de éxito.

---

## RN-Q1. Rendimiento: búsqueda de disponibilidad

| Aspecto | Descripción |
|---------|-------------|
| **Contexto** | Carga normal (usuarios navegando) |
| **Estímulo** | El cliente ejecuta "buscar disponibilidad" con fechas válidas y 2 huéspedes |
| **Respuesta** | El sistema calcula disponibilidad y precios y retorna resultados |
| **Medida** | p95 ≤ 2 s; p99 ≤ 4 s; tasa de error < 1% |

### Escenario BDD

**Dado** 50 usuarios concurrentes  
**Cuando** consultan `GET /api/v1/availability` con parámetros válidos  
**Entonces** el p95 de latencia es ≤ 2 s y la tasa de 5xx < 1%

---

## RN-Q2. Rendimiento: confirmación de pago

| Aspecto | Descripción |
|---------|-------------|
| **Contexto** | Pico de demanda (campaña o temporada alta) |
| **Estímulo** | 10 confirmaciones de pago por minuto vía webhook/return URL |
| **Respuesta** | El sistema actualiza reservas a "Confirmada" y emite confirmación |
| **Medida** | p95 de procesamiento ≤ 3 s por confirmación; sin pérdidas de eventos |

### Escenario BDD

**Dado** 10 eventos/min de confirmación  
**Cuando** llegan webhooks firmados  
**Entonces** el sistema confirma la reserva y envía email en ≤ 3 s p95

---

## RN-Q3. Escalabilidad horizontal del API

| Aspecto | Descripción |
|---------|-------------|
| **Contexto** | Incremento súbito de tráfico x3 |
| **Estímulo** | Aumento de RPS en endpoints de búsqueda y reservas |
| **Respuesta** | Se agrega una réplica de la app (stateless) detrás del balanceador; sticky-session no requerida |
| **Medida** | Error rate < 2% durante el escalado; latencia p95 no se degrada > 30% |

---

## RN-Q4. Disponibilidad ante falla de pasarela de pagos

| Aspecto | Descripción |
|---------|-------------|
| **Contexto** | Pasarela externa intermitente |
| **Estímulo** | Timeout o 5xx al intentar preautorizar pago |
| **Respuesta** | Retries con backoff exponencial; la app se mantiene operativa para búsquedas/gestión |
| **Medida** | La funcionalidad no relacionada a pagos mantiene disponibilidad ≥ 99%; máximo 3 reintentos con jitter; circuit breaker abierto 60 s |

---

## RN-Q5. Consistencia de inventario (anti-overbooking)

| Aspecto | Descripción |
|---------|-------------|
| **Contexto** | Reservas simultáneas en mismo rango |
| **Estímulo** | Dos clientes intentan confirmar pago sobre la última unidad disponible |
| **Respuesta** | Validación de inventario justo antes de confirmar; una transacción se rechaza de forma amigable |
| **Medida** | Tasa de overbooking 0%; tiempo de resolución del conflicto ≤ 1 s |

---

## RN-Q6. Seguridad: autenticación/autorización

| Aspecto | Descripción |
|---------|-------------|
| **Contexto** | Acceso a endpoints protegidos |
| **Estímulo** | Petición con JWT inválido/expirado a `POST /api/v1/reservations` |
| **Respuesta** | Retornar 401/403 con mensaje y sin filtrar datos |
| **Medida** | 100% de peticiones inválidas bloqueadas; logs con ID de correlación |

### Escenario BDD

**Dado** un token expirado  
**Cuando** invoco un endpoint protegido  
**Entonces** recibo 401 y no se ejecuta lógica de negocio

---

## RN-Q7. Seguridad: integridad de notificación de pago

| Aspecto | Descripción |
|---------|-------------|
| **Contexto** | Retorno desde pasarela |
| **Estímulo** | Intento de callback sin firma válida o con nonce repetido |
| **Respuesta** | Rechazo del evento; no se cambia el estado de la reserva |
| **Medida** | 0 falsos positivos; todos los callbacks inválidos quedan auditados |

### Escenario BDD

**Dado** un webhook con firma inválida  
**Cuando** es recibido  
**Entonces** se responde 400 y no se modifica la reserva

---

## RN-Q8. Protección contra abuso (rate limiting)

| Aspecto | Descripción |
|---------|-------------|
| **Contexto** | Ataque de fuerza bruta o scraping |
| **Estímulo** | 200 requests/min por IP a `/login` o `/availability` |
| **Respuesta** | Aplicar rate limit (ej: 60 req/min/IP a login, 120 req/min/IP a availability) y devolver 429 |
| **Medida** | Recursos protegidos; disponibilidad general no se degrada > 10% |

---

## RN-Q9. Accesibilidad y usabilidad

| Aspecto | Descripción |
|---------|-------------|
| **Contexto** | Interfaz web pública |
| **Estímulo** | Navegación por teclado y lector de pantalla |
| **Respuesta** | Elementos con foco visible; etiquetas ARIA; contraste suficiente; mensajes de error coherentes |
| **Medida** | Cumplimiento WCAG 2.1 AA en auditoría (Lighthouse/axe) ≥ 90 |

---

## RN-Q10. Observabilidad: trazas y métricas

| Aspecto | Descripción |
|---------|-------------|
| **Contexto** | Flujo de reserva y pago |
| **Estímulo** | Peticiones a availability → pre-reserva → pago → confirmación |
| **Respuesta** | Cada request con trace-id; métricas de latencia, throughput y error rate; logs estructurados |
| **Medida** | 100% de requests con trace-id; dashboards con p95/p99 y tasa de errores por endpoint |

---

## RN-Q11. Resiliencia de notificaciones

| Aspecto | Descripción |
|---------|-------------|
| **Contexto** | Falla SMTP/SMS temporal |
| **Estímulo** | 5xx al enviar email de confirmación |
| **Respuesta** | Reintentos con backoff; encolado para reenvío; alerta si reintentos agotados |
| **Medida** | Tasa de notificación finalmente entregada ≥ 99%; tiempo máximo en cola ≤ 10 min p95 |

---

## RN-Q12. Integridad y retención de auditoría

| Aspecto | Descripción |
|---------|-------------|
| **Contexto** | Acciones sensibles (cancelaciones, asignaciones, cobros) |
| **Estímulo** | Visualizar log por parte de rol Auditor |
| **Respuesta** | Presentar registros inmutables con usuario, acción, entidad, cambios, fecha, IP |
| **Medida** | 100% de acciones sensibles registradas; retención ≥ 12 meses; acceso restringido por RBAC |

---

## Resumen de Atributos de Calidad

| Atributo | Escenarios |
|----------|-----------|
| **⚡ Rendimiento** | RN-Q1, RN-Q2 |
| **📈 Escalabilidad** | RN-Q3 |
| **🛡️ Disponibilidad** | RN-Q4 |
| **🔄 Consistencia** | RN-Q5 |
| **🔒 Seguridad** | RN-Q6, RN-Q7, RN-Q8 |
| **👥 Usabilidad** | RN-Q9 |
| **📊 Observabilidad** | RN-Q10 |
| **🔔 Resiliencia** | RN-Q11 |
| **📝 Auditoría** | RN-Q12 |

---

## Métricas Clave por Escenario

### Rendimiento
- **Búsqueda**: p95 ≤ 2s, p99 ≤ 4s, error < 1%
- **Pago**: p95 ≤ 3s, 0% pérdida de eventos

### Disponibilidad y Resiliencia
- **Sistema general**: ≥ 99.5%
- **Funciones no-pago ante falla**: ≥ 99%
- **Notificaciones**: ≥ 99% entregadas

### Seguridad
- **Bloqueo de accesos inválidos**: 100%
- **Callbacks inválidos auditados**: 100%
- **Rate limiting**: Degradación < 10%

### Calidad
- **Accesibilidad WCAG 2.1 AA**: ≥ 90
- **Trazabilidad**: 100% requests con trace-id
- **Auditoría**: 100% acciones sensibles registradas

---