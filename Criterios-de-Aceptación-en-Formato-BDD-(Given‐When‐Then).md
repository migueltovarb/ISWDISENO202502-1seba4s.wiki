## Para las 4 HU Priorizadas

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