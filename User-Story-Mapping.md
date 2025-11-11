## Enfoque Aplicado

Siguiendo la metodología de Jeff Patton para User Story Mapping:

- **Eje horizontal**: Actividades del usuario (épicas) que representan el flujo de valor
- **Eje vertical**: Historias y tareas ordenadas por importancia/prioridad
- **Delimitación de releases**: MVP (Release 1) y releases subsecuentes
- **Enfoque**: Iterativo y centrado en el usuario (cliente y staff)

---

## Épicas (Actividades Principales - Eje Horizontal)

1. **Descubrir/Buscar disponibilidad**
2. **Evaluar opciones** (detalles, tarifas, políticas)
3. **Reservar** (pre-reserva y datos del huésped)
4. **Pagar y confirmar**
5. **Gestionar mi reserva** (modificar/cancelar)
6. **Llegar y hospedarse** (check-in)
7. **Salir** (check-out)
8. **Operación hotelera** (inventario, tarifas, calendario, mantenimiento)
9. **Notificaciones y comunicación**
10. **Administración, seguridad y auditoría**
11. **Reportes y analítica**
12. **Staff: Búsqueda/gestión de reservas**

---

## Historias y Tareas por Épica (Eje Vertical)

### 1. Descubrir/Buscar disponibilidad

#### Historias
- **HU-1**: Buscar disponibilidad por fechas, ocupación, tipo
- Filtro avanzado por tipo de habitación/amenidades

#### Tareas
- Validar fechas (no pasado, fin > inicio)
- Calcular precios por noche y total
- Sugerir alternativas sin disponibilidad

---

### 2. Evaluar opciones (detalles, tarifas, políticas)

#### Historias
- **HU-2**: Ver detalles de habitación (amenidades, fotos, políticas)
- **HU-3**: Seleccionar plan de tarifa (reembolsable/no reembolsable, desayuno)

#### Tareas
- Carrusel de fotos y ficha técnica
- Mostrar políticas de cancelación y horarios
- Recalcular total al cambiar tarifa

---

### 3. Reservar (pre-reserva y datos del huésped)

#### Historias
- **HU-4**: Crear pre-reserva con expiración
- **HU-5**: Capturar datos del huésped (nombre, email, teléfono)

#### Tareas
- Generar identificador de pre-reserva y hold de inventario
- Validar campos y RGPD/consentimiento
- TTL de pre-reservas en DB

---

### 4. Pagar y confirmar

#### Historias
- **HU-5**: Pago en línea (aprobado/rechazado/pendiente)
- **HU-6**: Confirmación (email/SMS con comprobante)

#### Tareas
- Redirección segura a pasarela y validación de firma/nonce
- Manejo de webhooks asíncronos
- Plantillas de notificación y registro de entregabilidad

---

### 5. Gestionar mi reserva (modificar/cancelar)

#### Historias
- **HU-7**: Cancelar reserva según política
- **HU-8**: Modificar fechas/huéspedes (si aplica)
- **HU-15**: Autenticación y perfil para ver historial y comprobantes

#### Tareas
- Recalcular precio y penalidades
- Reversión total/parcial de pago
- Historial de cambios

---

### 6. Llegar y hospedarse (check-in)

#### Historias
- **HU-9**: Check-in en recepción (validación identidad, asignación)
- **HU-18**: Preautorización/depósitos en check-in (si aplica)

#### Tareas
- Asignación de habitación específica
- Captura/renovación de preautorización
- Early check-in con cargo si corresponde

---

### 7. Salir (check-out)

#### Historias
- **HU-10**: Check-out con cargos extra (minibar, late checkout)

#### Tareas
- Cálculo de extras y total final
- Captura final o liberación de depósito
- Emisión de recibo/factura

---

### 8. Operación hotelera (inventario, tarifas, calendario, mantenimiento)

#### Historias
- **HU-11**: CRUD tipos de habitación
- **HU-12**: Gestión de tarifas/políticas por temporada
- **HU-13**: Calendario de ocupación
- **HU-14**: Bloqueo por mantenimiento
- **HU-17**: Búsqueda/gestión de reservas por staff

#### Tareas
- Validaciones de integridad (no eliminar con reservas futuras)
- Bloqueo con motivo y rango
- Vista mensual/semanal de ocupación

---

### 9. Notificaciones y comunicación

#### Historias
- **HU-16**: Notificaciones transaccionales (confirmar/modificar/cancelar/check-in/out)

#### Tareas
- Encolado y reintentos
- Preferencias del cliente (email/SMS)
- Logs de entregabilidad

---

### 10. Administración, seguridad y auditoría

#### Historias
- **HU-21**: Seguridad y auditoría (RBAC, logs)
- **HU-22**: Accesibilidad y usabilidad

#### Tareas
- JWT y roles (Cliente, Staff, Admin, Auditor)
- Logs inmutables con retención
- Cumplir WCAG 2.1 AA

---

### 11. Reportes y analítica

#### Historias
- **HU-20**: Reportes operativos (ocupación, ingresos, KPIs)
- **HU-19**: Soporte multi-moneda e impuestos

#### Tareas
- Exportación CSV
- Desglose de impuestos y conversión informativa

---

## MVP (Release 1) — Línea de Corte

### Objetivo del MVP
Permitir el **flujo completo de reserva básica end-to-end**: buscar → elegir → pagar → confirmar, con operaciones básicas de check-in/out por staff.

### Incluido en MVP

#### Funcionalidad Cliente
- ✅ Buscar disponibilidad (HU-1) + validar fechas + precios
- ✅ Ver detalles y seleccionar tarifa (HU-2, HU-3)
- ✅ Pre-reserva + datos mínimos (HU-4, HU-5-datos)
- ✅ Pago y confirmación (HU-5, HU-6)
- ✅ Cancelación reembolsable básica (HU-7, caso estándar)

#### Funcionalidad Staff
- ✅ Check-in y Check-out básicos sin extras complejos (HU-9, HU-10 sin late checkout)
- ✅ Inventario mínimo: CRUD tipos de habitación + tarifas simples (HU-11, HU-12 básicos)
- ✅ Búsqueda básica de reservas por código/estado

#### Infraestructura
- ✅ Notificaciones de confirmación y cancelación (HU-16 esenciales)
- ✅ Seguridad básica (login cliente + staff, RBAC mínimo)
- ✅ Auditoría de cambios críticos (HU-21 básico)

### Excluido del MVP (→ R2/R3)

- ❌ Modificación de reserva (HU-8) → R2
- ❌ Bloqueos por mantenimiento (HU-14) → R2
- ❌ Calendario avanzado (HU-13) → R2
- ❌ Reportes (HU-20) → R2
- ❌ Multi-moneda e impuestos complejos (HU-19) → R2
- ❌ Accesibilidad completa AA → R2 (mínimos en R1)

---

## Mapa de Releases

| Épica | Release 1 (MVP) | Release 2 | Release 3 |
|-------|----------------|-----------|-----------|
| **1) Descubrir / Buscar disponibilidad** | • HU-1 Buscar disponibilidad por fechas, ocupación y tipo<br>• Validar fechas (no pasado, fin > inicio)<br>• Cálculo de precios por noche y total<br>• Sugerir alternativas si no hay disponibilidad | • Filtros avanzados (amenidades, rango de precio)<br>• Ordenar por precio/capacidad | • Búsqueda optimizada con caché y recomendaciones |
| **2) Evaluar opciones** | • HU-2 Ver detalles de habitación (fotos, amenities, políticas)<br>• HU-3 Seleccionar plan de tarifa (reembolsable/no reemb., desayuno)<br>• Recalcular total al cambiar tarifa | • Comparar tipos de habitación en paralelo | • Reviews/calificaciones (si se incluye en alcance) |
| **3) Reservar** | • HU-4 Crear pre-reserva con expiración (TTL)<br>• Captura de datos mínimos (nombre, email, teléfono)<br>• Hold de inventario por pre-reserva | • Datos adicionales (documento, preferencias, llegada estimada)<br>• Validación de reglas de estancia mínima/máxima | • Integración con programas de fidelidad (opcional) |
| **4) Pagar y confirmar** | • HU-5 Pago en línea (aprobado/rechazado/pendiente)<br>• Validación de firma/nonce y manejo de webhooks<br>• HU-6 Confirmación (email/SMS con comprobante) | • Reintentos/colas robustas de notificación<br>• Reenvío manual de confirmación | • Soporte de métodos de pago adicionales (ej. wallets) |
| **5) Gestionar mi reserva** | • HU-7 Cancelación reembolsable básica (según política) | • HU-8 Modificar reserva (fechas/huéspedes) con recalculo y diferencias<br>• Cancelación fuera de ventana/no reembolsable con confirmación | • Autoservicio completo con historial de cambios descargable |
| **6) Llegar y hospedarse** | • HU-9 Check-in en recepción (validación, asignación de habitación) | • Depósitos/preautorización avanzada en check-in (HU-18) | • Early check-in con cálculo automático de cargos |
| **7) Salir** | • HU-10 Check-out básico y recibo/factura | • Late check-out y cargos adicionales (minibar, daños) | • Cierre automatizado con conciliación de pagos |
| **8) Operación hotelera** | • HU-11 CRUD tipos de habitación (validaciones)<br>• HU-12 Tarifas simples y políticas básicas | • HU-13 Calendario de ocupación (vista mes/semana)<br>• HU-14 Bloqueo por mantenimiento (motivo, rango) | • Tarifas por temporada/evento y reglas dinámicas avanzadas |
| **9) Notificaciones** | • HU-16 Notificaciones esenciales: confirmación y cancelación | • Notificaciones para modificación, check-in/out y estados de pago<br>• Preferencias (email/SMS) | • Métricas de entregabilidad y plantillas avanzadas |
| **10) Administración y seguridad** | • HU-21 Seguridad y auditoría básicas (JWT, roles mínimos, logs críticos)<br>• HU-22 Accesibilidad mínima (base WCAG) | • Auditoría completa (inmutabilidad, retención)<br>• Accesibilidad AA completa | • Controles avanzados de seguridad |
| **11) Reportes y analítica** | — | • HU-20 Reportes operativos (ocupación, ingresos, cancelaciones) con exportación CSV | • KPIs extendidos (RevPAR, ADR por canal), segmentación y tendencias |
| **12) Staff: Búsqueda/gestión** | • Búsqueda básica por código/estado | • HU-17 Gestión avanzada (nombre, fechas, estado; acciones rápidas) | • Panel operativo con colas y SLA internos |

---

## Visualización del Story Map