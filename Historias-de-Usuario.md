## HU-1: Buscar disponibilidad

**Como** cliente  
**Quiero** buscar habitaciones disponibles por rango de fechas, ocupación y tipo  
**Para** elegir la opción que se ajuste a mi viaje

### Criterios de Aceptación:
1. Al ingresar fechas válidas y número de huéspedes, se listan tipos de habitación disponibles con precio total estimado.
2. Si no hay disponibilidad, se muestra mensaje y alternativas (fechas cercanas o tipos alternos).
3. Se valida que `fecha_fin > fecha_inicio` y no se permiten fechas pasadas.

---

## HU-2: Ver detalles de habitación

**Como** cliente  
**Quiero** ver detalles de cada tipo de habitación (amenidades, fotos, políticas)  
**Para** tomar una decisión informada

### Criterios de Aceptación:
1. El detalle muestra: nombre, capacidad, camas, amenidades, fotos, políticas de cancelación y check-in/out, precio por noche y cargos adicionales.
2. Las fotos se pueden navegar en carrusel.
3. Las políticas se muestran de forma legible y explícita.

---

## HU-3: Seleccionar habitación y tarifa

**Como** cliente  
**Quiero** seleccionar un tipo de habitación y un plan de tarifa (reembolsable/no reembolsable, desayuno incluido, etc.)  
**Para** continuar con la reserva

### Criterios de Aceptación:
1. Puedo elegir entre planes de tarifa disponibles para las fechas; se recalcula el total.
2. No permite seleccionar tarifas no aplicables al rango de fechas.
3. Se guarda la selección temporalmente en el carrito/pre-reserva.

---

## HU-4: Crear reserva (pre-reserva)

**Como** cliente  
**Quiero** crear una pre-reserva ingresando mis datos  
**Para** asegurar la disponibilidad mientras pago

### Criterios de Aceptación:
1. Se solicitan datos mínimos: nombre, email, teléfono, país, documento opcional, preferencias.
2. Se genera un identificador de pre-reserva con expiración (por ejemplo, 15 minutos).
3. Si expira, la disponibilidad se libera automáticamente.

---

## HU-5: Pago en línea (preautorización/cobro)

**Como** cliente  
**Quiero** pagar en línea con tarjeta u otros medios  
**Para** confirmar mi reserva

### Criterios de Aceptación:
1. Se redirige a la pasarela de pagos segura y se retorna con estado (aprobado, rechazado, pendiente).
2. En caso de aprobación, se confirma la reserva y se envía comprobante.
3. En rechazo, se mantiene la pre-reserva hasta su expiración y se muestra opción de reintentar.

---

## HU-6: Confirmación de reserva

**Como** cliente  
**Quiero** recibir una confirmación por email/SMS  
**Para** tener constancia de mi reserva

### Criterios de Aceptación:
1. Se envía correo con número de reserva, detalles de estancia, políticas y comprobante de pago.
2. El estado de la reserva cambia a "Confirmada".
3. Puedo ver/descargar la confirmación desde mi perfil o enlace.

---

## HU-7: Cancelar reserva

**Como** cliente  
**Quiero** cancelar mi reserva según políticas  
**Para** ajustar mis planes

### Criterios de Aceptación:
1. Si la política es reembolsable y está dentro del plazo, se solicita reversión total/parcial del pago.
2. Se notifica el resultado de la cancelación y el tiempo estimado de reembolso.
3. Si no es cancelable, se muestra mensaje con la política y no permite la acción.

---

## HU-8: Modificar reserva (fechas, huéspedes)

**Como** cliente  
**Quiero** modificar fechas o cantidad de huéspedes  
**Para** adecuar mi estancia

### Criterios de Aceptación:
1. Solo permite modificación si la política lo permite y hay disponibilidad.
2. Se recalcula el precio y se cobra/difiere diferencia si aplica.
3. Se registra un historial de cambios en la reserva.

---

## HU-9: Check-in en recepción

**Como** recepcionista  
**Quiero** registrar el check-in de una reserva  
**Para** marcar la habitación como ocupada

### Criterios de Aceptación:
1. Se valida identidad del huésped y estado "Confirmada".
2. Se asigna habitación específica (si no se asignó previamente) y se cambia estado a "Check-in Completado".
3. Se registra hora, usuario que atendió, y se puede imprimir o enviar registro.

---

## HU-10: Check-out en recepción

**Como** recepcionista  
**Quiero** ejecutar el check-out con cargos extra (minibar, late checkout)  
**Para** cerrar la estancia correctamente

### Criterios de Aceptación:
1. Se agregan cargos extra y se recalcula el total final.
2. Se genera cargo adicional en la pasarela de pagos o se devuelve depósito si corresponde.
3. Estado de reserva cambia a "Completada" y la habitación a "Limpieza Pendiente".

---

## HU-11: Gestión de catálogo (tipos de habitación)

**Como** administrador  
**Quiero** crear/editar/eliminar tipos de habitación  
**Para** mantener actualizado el inventario

### Criterios de Aceptación:
1. CRUD con validaciones: nombre único, capacidad > 0, amenities, fotos.
2. No permite eliminación si hay reservas futuras vinculadas.
3. Cambios se auditan con usuario/fecha.

---

## HU-12: Gestión de tarifas y planes

**Como** administrador  
**Quiero** definir planes de tarifa por temporada, políticas de cancelación y condiciones  
**Para** controlar precios y promociones

### Criterios de Aceptación:
1. Tarifas por fecha, día de la semana, temporada o evento.
2. Políticas reembolsables/no reembolsables con ventanas de cancelación.
3. Precios se aplican correctamente en búsquedas y reservas.

---

## HU-13: Calendario de disponibilidad

**Como** recepcionista/administrador  
**Quiero** ver un calendario de ocupación por día y tipo de habitación  
**Para** gestionar la operación

### Criterios de Aceptación:
1. Vista por mes/semana con total de habitaciones disponibles/ocupadas/bloqueadas.
2. Permite bloquear habitaciones por mantenimiento.
3. Actualización en tiempo casi real al confirmar/cancelar.

---

## HU-14: Bloqueo por mantenimiento

**Como** administrador  
**Quiero** bloquear una habitación por mantenimiento con rango de fechas  
**Para** asegurar que no se asigne

### Criterios de Aceptación:
1. No permite bloquear si ya está ocupada en ese rango; sugiere fechas alternas.
2. Las búsquedas excluyen habitaciones bloqueadas.
3. Registro de motivo y responsable.

---

## HU-15: Autenticación y perfil de usuario

**Como** cliente  
**Quiero** registrarme/iniciar sesión y ver mi historial  
**Para** gestionar mis reservas

### Criterios de Aceptación:
1. Registro con email verificado y contraseña segura; login con JWT.
2. Puedo ver reservas activas, pasadas y descargar comprobantes.
3. Puedo actualizar datos de contacto y preferencias.

---

## HU-16: Notificaciones transaccionales

**Como** sistema  
**Quiero** enviar notificaciones de confirmación, modificación, cancelación, check-in y check-out  
**Para** mantener informado al cliente

### Criterios de Aceptación:
1. Email/SMS se envían en los eventos clave con plantillas claras.
2. Reintentos en caso de fallo y registro de entregabilidad.
3. El cliente puede actualizar preferencias de notificación (email/sms).

---

## HU-17: Búsqueda y gestión de reservas por staff

**Como** recepcionista  
**Quiero** buscar reservas por nombre, código, fechas o estado  
**Para** atender solicitudes rápidamente

### Criterios de Aceptación:
1. Filtros por estado: Pre-reserva, Confirmada, Check-in, Completada, Cancelada.
2. Resultados con paginación y datos clave.
3. Acciones rápidas: ver, modificar, cancelar (según política).

---

## HU-18: Pagos diferidos y depósitos

**Como** administrador  
**Quiero** configurar depósitos y pagos diferidos  
**Para** adecuarme a políticas del hotel

### Criterios de Aceptación:
1. Definir porcentaje de depósito a la reserva y saldo al check-in.
2. Pasarela maneja preautorizaciones y captura al check-in.
3. Se muestran claramente al cliente antes de pagar.

---

## HU-19: Soporte multi-moneda e impuestos

**Como** cliente  
**Quiero** ver precios en mi moneda y con impuestos claros  
**Para** entender el costo final

### Criterios de Aceptación:
1. Conversión de moneda informativa con tasa y fecha de referencia.
2. Desglose de impuestos y cargos obligatorios antes de pagar.
3. Moneda de cobro real se indica explícitamente.

---

## HU-20: Reportes operativos

**Como** administrador  
**Quiero** reportes de ocupación, ingresos y cancelaciones por período  
**Para** tomar decisiones

### Criterios de Aceptación:
1. Reportes por rango de fechas con exportación CSV.
2. KPIs: ocupación %, RevPAR, ADR, cancelaciones, ingresos por canal.
3. Filtros por tipo de habitación, tarifa y canal.

---

## HU-21: Seguridad y auditoría

**Como** auditor  
**Quiero** ver un registro de acciones sensibles  
**Para** cumplir con controles

### Criterios de Aceptación:
1. Se registra: usuario, acción, entidad, cambios, fecha y IP.
2. Solo roles autorizados pueden ver el log.
3. Logs son inmutables y retenidos por el período definido.

---

## HU-22: Accesibilidad y usabilidad

**Como** cliente  
**Quiero** una interfaz accesible y usable  
**Para** completar reservas sin fricción

### Criterios de Aceptación:
1. Cumplimiento mínimo WCAG 2.1 AA: contraste, foco visible, etiquetas, navegación por teclado.
2. Mensajes de error claros con sugerencias de corrección.
3. Tiempos de carga de búsqueda < 2s en condiciones normales.

---