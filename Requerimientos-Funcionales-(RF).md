## RF-01. Búsqueda de disponibilidad

El sistema debe permitir buscar disponibilidad por rango de fechas, número de huéspedes, y tipo de habitación, validando que la `fecha_fin` sea posterior a `fecha_inicio` y que no se seleccionen fechas pasadas.

---

## RF-02. Visualización de detalles de habitación

El sistema debe mostrar detalles de tipos de habitación: capacidad, camas, amenidades, fotos, políticas, tarifa por noche, impuestos y cargos adicionales.

---

## RF-03. Selección de plan de tarifa

El sistema debe permitir seleccionar un plan de tarifa aplicable (reembolsable/no reembolsable, desayuno, promociones) y recalcular el total según fechas y ocupación.

---

## RF-04. Pre-reserva y retención de inventario

El sistema debe crear pre-reservas con expiración (p. ej., 15 min) que retengan temporalmente el inventario hasta confirmación de pago o expiración.

---

## RF-05. Registro de datos del huésped

El sistema debe capturar datos mínimos del cliente (nombre, email, teléfono, país) con validaciones de formato.

---

## RF-06. Pasarela de pagos en línea

El sistema debe integrarse con una pasarela de pagos para preautorización/cobro y recibir estados: aprobado, rechazado, pendiente, incluyendo validación de firma/nonce.

---

## RF-07. Confirmación de reserva

Tras pago aprobado, el sistema debe confirmar la reserva, generar un número único y enviar confirmación por email/SMS con detalles y comprobante.

---

## RF-08. Cancelación de reserva

El sistema debe permitir cancelar reservas según políticas (ventanas, penalidades) y gestionar reversión total/parcial del pago cuando aplique.

---

## RF-09. Modificación de reserva

El sistema debe permitir modificar fechas, número de huéspedes o plan de tarifa cuando haya disponibilidad y las políticas lo permitan, recalculando el precio.

---

## RF-10. Gestión de check-in

El sistema debe permitir al staff registrar check-in, validar identidad, asignar habitación específica y actualizar estado de la reserva.

---

## RF-11. Gestión de check-out

El sistema debe permitir registrar check-out, aplicar cargos adicionales (minibar, late checkout), calcular total final y emitir recibo/factura.

---

## RF-12. Catálogo de tipos de habitación

El sistema debe permitir CRUD de tipos de habitación con validaciones (nombre único, capacidad>0, amenities, fotos), bloqueando eliminación si hay reservas futuras.

---

## RF-13. Gestión de tarifas y políticas

El sistema debe permitir definir planes de tarifa por temporada, día, evento y políticas (reembolsable/no reembolsable, ventana de cancelación, depósitos).

---

## RF-14. Calendario de ocupación

El sistema debe mostrar un calendario con ocupación por día y tipo de habitación, permitiendo bloqueo por mantenimiento con motivo y rango de fechas.

---

## RF-15. Búsqueda y gestión de reservas por staff

El sistema debe permitir al staff buscar reservas por nombre, código, fecha y estado, con acciones de ver, modificar y cancelar según permisos.

---

## RF-16. Notificaciones transaccionales

El sistema debe enviar notificaciones en eventos clave: pre-reserva, confirmación, modificación, cancelación, check-in, check-out, con reintentos y registro de entregabilidad.

---

## RF-17. Pagos diferidos y depósitos

El sistema debe soportar depósitos (porcentaje a la reserva) y captura de preautorizaciones en check-in según política.

---

## RF-18. Multi-moneda e impuestos

El sistema debe mostrar precios en moneda de preferencia del usuario (informativa) y en moneda de cobro real, con desglose de impuestos y tasas.

---

## RF-19. Reportes operativos

El sistema debe generar reportes de ocupación, ingresos, cancelaciones, RevPAR, ADR por rango de fechas, con opción de exportación CSV.

---

## RF-20. Autenticación/Autorización

El sistema debe permitir registro/login con email, recuperación de contraseña, y roles (Cliente, Recepcionista, Administrador, Auditor) con permisos apropiados.

---

## RF-21. Auditoría

El sistema debe registrar acciones sensibles (creación/edición/cancelación, cambios de estado, operaciones de pago) con usuario, fecha, IP, y cambios.

---

## RF-22. Integración de notificaciones externas

El sistema debe integrarse con servicios SMTP/SMS para envío de notificaciones, con plantillas parametrizables.

---

## RF-23. Gestión de inventario en tiempo real

El sistema debe mantener consistencia de inventario ante múltiples sesiones simultáneas mediante pre-reservas, locks y validación en confirmación de pago.

---

## RF-24. Políticas de estancia

El sistema debe soportar horarios de check-in/out, estancias mínimas/máximas, ocupación máxima por tipo y reglas para niños/extra-bed.

---

## RF-25. Portal del cliente

El sistema debe proveer al cliente un portal para ver reservas activas/pasadas, descargar comprobantes, modificar/cancelar, y actualizar preferencias de notificación.

---

## RF-26. Soporte a canales

Opcionalmente, el sistema debe permitir marcar el canal de origen de la reserva (web directa, teléfono, walk-in, OTA) para fines de reporte.

---

## Resumen por Categoría

### 🔍 Búsqueda y Visualización
- RF-01, RF-02, RF-03

### 📝 Gestión de Reservas
- RF-04, RF-05, RF-07, RF-08, RF-09

### 💳 Pagos
- RF-06, RF-17, RF-18

### 🏨 Operaciones Hoteleras
- RF-10, RF-11, RF-12, RF-13, RF-14, RF-15, RF-24

### 🔔 Notificaciones
- RF-16, RF-22

### 👤 Usuarios y Seguridad
- RF-20, RF-21

### 📊 Reportes y Analítica
- RF-19, RF-26

### ⚙️ Infraestructura
- RF-23, RF-25

---