## Para las 8 HU Priorizadas

---

## HU-1: Buscar disponibilidad

**Como** cliente, **quiero** buscar habitaciones disponibles por rango de fechas, ocupación y tipo.

### Escenario 1: Búsqueda válida con resultados

**Dado que** ingreso `fecha_inicio` 2025-12-10, `fecha_fin` 2025-12-15 y 2 huéspedes  
**Cuando** consulto disponibilidad  
**Entonces** se listan tipos de habitación disponibles con precio total estimado  
**Y** cada resultado muestra nombre, capacidad, plan de tarifa y políticas relevantes

### Escenario 2: Sin resultados

**Dado que** ingreso un rango de fechas sin disponibilidad  
**Cuando** consulto disponibilidad  
**Entonces** se muestra un mensaje "No hay disponibilidad"  
**Y** se sugieren fechas cercanas o tipos de habitación alternos

### Escenario 3: Validación de fechas

**Dado que** ingreso `fecha_fin` anterior o igual a `fecha_inicio`, o fechas en el pasado  
**Cuando** consulto disponibilidad  
**Entonces** se muestra un error de validación indicando el formato y reglas de fechas

### Escenario 4: Filtros por tipo de habitación

**Dado que** selecciono "Suite" como filtro  
**Cuando** consulto disponibilidad  
**Entonces** solo veo resultados del tipo "Suite" si existieran disponibles

---

## HU-3: Seleccionar habitación y tarifa

**Como** cliente, **quiero** seleccionar un tipo de habitación y un plan de tarifa.

### Escenario 1: Selección válida

**Dado que** hay disponibilidad de "Doble" con tarifa "Reembolsable"  
**Cuando** selecciono tipo y tarifa  
**Entonces** se muestra el precio total recalculado  
**Y** la selección se guarda en una pre-reserva temporal (carrito)

### Escenario 2: Tarifa no aplicable

**Dado que** la tarifa "No reembolsable" no aplica a las fechas elegidas  
**Cuando** intento seleccionarla  
**Entonces** se impide la selección y se muestra una explicación

### Escenario 3: Cambio de tarifa

**Dado que** ya seleccioné una tarifa  
**Cuando** cambio a otra tarifa  
**Entonces** se actualiza el total y se mantiene la coherencia de políticas

---

## HU-4: Crear reserva (pre-reserva)

**Como** cliente, **quiero** crear una pre-reserva ingresando mis datos.

### Escenario 1: Creación exitosa

**Dado que** tengo una selección de habitación y tarifa  
**Y** completo mis datos mínimos válidos (nombre, email, teléfono)  
**Cuando** creo la pre-reserva  
**Entonces** se genera un identificador con expiración de 15 minutos  
**Y** la disponibilidad queda retenida hasta la expiración o confirmación de pago

### Escenario 2: Datos inválidos

**Dado que** omito el email o ingreso un formato inválido  
**Cuando** creo la pre-reserva  
**Entonces** se rechaza la operación con mensajes de validación por campo

### Escenario 3: Expiración automática

**Dado que** se creó una pre-reserva  
**Y** han pasado más de 15 minutos sin pago  
**Cuando** consulto el estado  
**Entonces** la pre-reserva está expirada y la disponibilidad liberada

---

## HU-5: Pago en línea (preautorización/cobro)

**Como** cliente, **quiero** pagar en línea para confirmar mi reserva.

### Escenario 1: Pago aprobado

**Dado que** tengo una pre-reserva activa  
**Cuando** realizo el pago en la pasarela y es aprobado  
**Entonces** la reserva cambia a "Confirmada"  
**Y** recibo comprobante y confirmación por email

### Escenario 2: Pago rechazado

**Dado que** tengo una pre-reserva activa  
**Cuando** realizo el pago y es rechazado  
**Entonces** la pre-reserva sigue activa hasta su expiración  
**Y** puedo reintentar el pago

### Escenario 3: Pago pendiente

**Dado que** la pasarela retorna estado "pendiente"  
**Cuando** el sistema recibe confirmación asíncrona posterior  
**Entonces** actualiza el estado a "Confirmada" o "Rechazada" según la notificación

### Escenario 4: Seguridad de retorno

**Dado que** soy redirigido de la pasarela al sitio  
**Cuando** regreso  
**Entonces** el sistema valida la firma/nonce del proveedor antes de actualizar el estado

---

## HU-6: Confirmación de reserva

**Como** cliente, **quiero** recibir confirmación por email/SMS.

### Escenario 1: Envío automático tras pago aprobado

**Dado que** el pago fue aprobado  
**Cuando** la reserva pasa a "Confirmada"  
**Entonces** se envía email con número de reserva, datos de estancia y políticas  
**Y** el envío queda registrado con estado de entregabilidad

### Escenario 2: Reenvío manual

**Dado que** no encuentro mi confirmación  
**Cuando** solicito reenvío desde mi perfil o por enlace  
**Entonces** se vuelve a enviar y se registra el intento

### Escenario 3: Visualización en portal

**Dado que** tengo una reserva confirmada  
**Cuando** accedo a mi portal o link seguro  
**Entonces** puedo ver/descargar la confirmación y el comprobante

---

## HU-7: Cancelar reserva

**Como** cliente, **quiero** cancelar según políticas.

### Escenario 1: Cancelación reembolsable en ventana válida

**Dado que** mi tarifa es reembolsable con cancelación hasta 48 horas antes  
**Y** estoy dentro del plazo  
**Cuando** cancelo  
**Entonces** se inicia reversión del pago total/parcial según política  
**Y** recibo confirmación con tiempo estimado de devolución

### Escenario 2: Cancelación fuera de ventana

**Dado que** la ventana de cancelación expiró  
**Cuando** intento cancelar  
**Entonces** no se permite y se muestra la política correspondiente

### Escenario 3: Tarifa no reembolsable

**Dado que** mi tarifa es no reembolsable  
**Cuando** intento cancelar  
**Entonces** se notifica que no hay reembolso y se solicita confirmación final para proceder a "Cancelada sin reembolso"

### Escenario 4: Auditoría

**Dado que** se procesa una cancelación  
**Cuando** se completa  
**Entonces** se registra en el log de auditoría con usuario/fecha/IP y motivo

---

## HU-9: Check-in en recepción

**Como** recepcionista, **quiero** registrar el check-in.

### Escenario 1: Check-in exitoso

**Dado que** la reserva está "Confirmada"  
**Y** el huésped presenta identificación válida  
**Cuando** registro el check-in  
**Entonces** se asigna o confirma la habitación específica  
**Y** el estado pasa a "Check-in Completado"

### Escenario 2: Preautorización de garantía

**Dado que** la política requiere preautorización de depósito  
**Cuando** inicio el check-in  
**Entonces** el sistema captura o renueva la preautorización  
**Y** si falla, se notifica y no se completa el check-in

### Escenario 3: Llegada anticipada

**Dado que** el huésped llega antes del horario  
**Y** hay habitación disponible  
**Cuando** registro el check-in  
**Entonces** se permite con posible cargo por early check-in según tarifa

---

## HU-10: Check-out en recepción

**Como** recepcionista, **quiero** ejecutar el check-out con cargos extra.

### Escenario 1: Check-out con cargos adicionales

**Dado que** el huésped consumió minibar  
**Cuando** agrego cargos y confirmo check-out  
**Entonces** se recalcula el total y se carga el adicional  
**Y** el estado pasa a "Completada" y la habitación a "Limpieza Pendiente"

### Escenario 2: Late check-out

**Dado que** el huésped solicita salida tardía  
**Cuando** la política lo permite y hay disponibilidad  
**Entonces** se aplica el cargo correspondiente y se ajusta la hora de salida

### Escenario 3: Devolución de depósito

**Dado que** se dejó un depósito de garantía  
**Cuando** no hay cargos adicionales  
**Entonces** se libera la preautorización o se devuelve el depósito

### Escenario 4: Factura/recibo

**Dado que** se completó el check-out  
**Cuando** genero el recibo  
**Entonces** se emite en el formato requerido con desglose de impuestos

---