---

## HU001: Buscar disponibilidad

| Campo | Contenido |
|-------|-----------|
| **Identificador** | HU001 |
| **Nombre** | Buscar disponibilidad |
| **Descripción** | Como cliente quiero buscar habitaciones disponibles por rango de fechas, ocupación y tipo para elegir la opción que se ajuste a mi viaje. |
| **Wireframe** | <img width="760" height="780" alt="image" src="https://github.com/user-attachments/assets/9baa4e36-ec55-4f02-92d5-0d71b2b600e8" /> |
| **Criterios de Aceptación** | 1. Al ingresar fechas válidas y número de huéspedes, se listan tipos de habitación disponibles con precio total estimado.<br>2. Si no hay disponibilidad, se muestra mensaje y alternativas (fechas cercanas o tipos alternos).<br>3. Se valida que fecha_fin > fecha_inicio y no se permiten fechas pasadas.<br>4. Los resultados muestran nombre, capacidad, plan de tarifa y políticas relevantes.<br>5. Permite aplicar filtros por tipo de habitación.<br>6. El tiempo de respuesta debe ser ≤ 2s en condiciones normales.<br>7. Los datos deben almacenarse en la base de datos MongoDB. |

---

## HU002: Ver detalles de habitación

| Campo | Contenido |
|-------|-----------|
| **Identificador** | HU002 |
| **Nombre** | Ver detalles de habitación |
| **Descripción** | Como cliente quiero ver detalles de cada tipo de habitación (amenidades, fotos, políticas) para tomar una decisión informada. |
| **Wireframe** |<img width="802" height="822" alt="image" src="https://github.com/user-attachments/assets/2d728691-03ba-4bf3-98f8-1b3e3dbd8f77" />|
| **Criterios de Aceptación** | 1. El detalle muestra: nombre, capacidad, camas, amenidades, fotos, políticas de cancelación y check-in/out, precio por noche y cargos adicionales.<br>2. Las fotos se pueden navegar en carrusel.<br>3. Las políticas se muestran de forma legible y explícita.<br>4. La información debe cargarse desde la base de datos MongoDB.<br>5. La interfaz debe ser accesible y cumplir con WCAG 2.1 AA. |

---

## HU003: Seleccionar habitación y tarifa

| Campo | Contenido |
|-------|-----------|
| **Identificador** | HU003 |
| **Nombre** | Seleccionar habitación y tarifa |
| **Descripción** | Como cliente quiero seleccionar un tipo de habitación y un plan de tarifa (reembolsable/no reembolsable, desayuno incluido, etc.) para continuar con la reserva. |
| **Wireframe** |<img width="406" height="807" alt="image" src="https://github.com/user-attachments/assets/f47b854a-b0bd-41e0-8a94-f158653fab51" />|
| **Criterios de Aceptación** | 1. Puedo elegir entre planes de tarifa disponibles para las fechas; se recalcula el total.<br>2. No permite seleccionar tarifas no aplicables al rango de fechas.<br>3. Se guarda la selección temporalmente en el carrito/pre-reserva.<br>4. El sistema muestra claramente las diferencias entre planes (reembolsable vs no reembolsable).<br>5. El recálculo del precio debe ser inmediato y preciso.<br>6. Los datos se almacenan temporalmente en MongoDB. |

---

## HU004: Crear reserva (pre-reserva)

| Campo | Contenido |
|-------|-----------|
| **Identificador** | HU004 |
| **Nombre** | Crear reserva (pre-reserva) |
| **Descripción** | Como cliente quiero crear una pre-reserva ingresando mis datos para asegurar la disponibilidad mientras pago. |
| **Wireframe** |<img width="457" height="736" alt="image" src="https://github.com/user-attachments/assets/fd4d6fbf-3164-4c65-b080-814052975992" />|
| **Criterios de Aceptación** | 1. Se solicitan datos mínimos: nombre, email, teléfono, país, documento opcional, preferencias.<br>2. Se genera un identificador de pre-reserva con expiración (por ejemplo, 15 minutos).<br>3. Si expira, la disponibilidad se libera automáticamente.<br>4. El sistema valida formato de email y teléfono.<br>5. Se retiene el inventario durante el período de pre-reserva.<br>6. Se implementa TTL (Time To Live) en MongoDB para expiración automática.<br>7. El sistema cumple con RGPD/consentimiento para datos personales. |

---

## HU005: Pago en línea (preautorización/cobro)

| Campo | Contenido |
|-------|-----------|
| **Identificador** | HU005 |
| **Nombre** | Pago en línea (preautorización/cobro) |
| **Descripción** | Como cliente quiero pagar en línea con tarjeta u otros medios para confirmar mi reserva. |
| **Wireframe** |<img width="542" height="722" alt="image" src="https://github.com/user-attachments/assets/1f961d27-0197-47b3-af9e-2953943cc0a2" />|
| **Criterios de Aceptación** | 1. Se redirige a la pasarela de pagos segura y se retorna con estado (aprobado, rechazado, pendiente).<br>2. En caso de aprobación, se confirma la reserva y se envía comprobante.<br>3. En rechazo, se mantiene la pre-reserva hasta su expiración y se muestra opción de reintentar.<br>4. El sistema valida firma/nonce del proveedor de pagos.<br>5. Se manejan webhooks asíncronos para confirmaciones de pago.<br>6. No se almacenan datos de tarjeta (PAN); se usa tokenización.<br>7. El procesamiento debe completarse en ≤ 3s p95.<br>8. Todos los eventos de pago se registran en auditoría. |

---

## HU006: Confirmación de reserva

| Campo | Contenido |
|-------|-----------|
| **Identificador** | HU006 |
| **Nombre** | Confirmación de reserva |
| **Descripción** | Como cliente quiero recibir una confirmación por email/SMS para tener constancia de mi reserva. |
| **Wireframe** |<img width="363" height="836" alt="image" src="https://github.com/user-attachments/assets/a0f82b12-d7e0-4a37-a6e9-dd2d72a96cba" />|
| **Criterios de Aceptación** | 1. Se envía correo con número de reserva, detalles de estancia, políticas y comprobante de pago.<br>2. El estado de la reserva cambia a "Confirmada".<br>3. Puedo ver/descargar la confirmación desde mi perfil o enlace.<br>4. El sistema implementa reintentos con backoff exponencial en caso de fallo de envío.<br>5. Se registra el estado de entregabilidad de cada notificación.<br>6. El cliente puede solicitar reenvío de la confirmación.<br>7. Las notificaciones se encolan para procesamiento asíncrono. |

---

## HU007: Cancelar reserva

| Campo | Contenido |
|-------|-----------|
| **Identificador** | HU007 |
| **Nombre** | Cancelar reserva |
| **Descripción** | Como cliente quiero cancelar mi reserva según políticas para ajustar mis planes. |
| **Wireframe** |<img width="357" height="850" alt="image" src="https://github.com/user-attachments/assets/a32c6d80-f2e9-40ab-9b33-f12e340b8ed4" />
|
| **Criterios de Aceptación** | 1. Si la política es reembolsable y está dentro del plazo, se solicita reversión total/parcial del pago.<br>2. Se notifica el resultado de la cancelación y el tiempo estimado de reembolso.<br>3. Si no es cancelable, se muestra mensaje con la política y no permite la acción.<br>4. Para tarifas no reembolsables, se solicita confirmación final antes de proceder.<br>5. Se valida la ventana de cancelación (ej. 48 horas antes).<br>6. Todas las cancelaciones se registran en auditoría con usuario/fecha/IP/motivo.<br>7. El inventario se libera inmediatamente tras la cancelación. |

---

## HU008: Modificar reserva (fechas, huéspedes)

| Campo | Contenido |
|-------|-----------|
| **Identificador** | HU008 |
| **Nombre** | Modificar reserva (fechas, huéspedes) |
| **Descripción** | Como cliente quiero modificar fechas o cantidad de huéspedes para adecuar mi estancia. |
| **Wireframe** |<img width="540" height="762" alt="image" src="https://github.com/user-attachments/assets/fae3d8a9-0bf0-42e9-8f03-b4855871019e" />|
| **Criterios de Aceptación** | 1. Solo permite modificación si la política lo permite y hay disponibilidad.<br>2. Se recalcula el precio y se cobra/difiere diferencia si aplica.<br>3. Se registra un historial de cambios en la reserva.<br>4. El sistema valida disponibilidad en las nuevas fechas antes de confirmar.<br>5. Se notifica al cliente sobre cambios en el precio total.<br>6. Las modificaciones se auditan con timestamp y usuario.<br>7. Se envía confirmación actualizada tras la modificación exitosa. |

---

## HU009: Check-in en recepción

| Campo | Contenido |
|-------|-----------|
| **Identificador** | HU009 |
| **Nombre** | Check-in en recepción |
| **Descripción** | Como recepcionista quiero registrar el check-in de una reserva para marcar la habitación como ocupada. |
| **Wireframe** |<img width="724" height="461" alt="image" src="https://github.com/user-attachments/assets/5a0e9001-7427-4001-9b1c-1504f91f8255" />|
| **Criterios de Aceptación** | 1. Se valida identidad del huésped y estado "Confirmada".<br>2. Se asigna habitación específica (si no se asignó previamente) y se cambia estado a "Check-in Completado".<br>3. Se registra hora, usuario que atendió, y se puede imprimir o enviar registro.<br>4. Si la política requiere preautorización de depósito, se captura o renueva.<br>5. Si la preautorización falla, no se completa el check-in.<br>6. Se permite early check-in con cargo adicional si aplica.<br>7. Todas las acciones se registran en auditoría. |

---

## HU010: Check-out en recepción

| Campo | Contenido |
|-------|-----------|
| **Identificador** | HU010 |
| **Nombre** | Check-out en recepción |
| **Descripción** | Como recepcionista quiero ejecutar el check-out con cargos extra (minibar, late checkout) para cerrar la estancia correctamente. |
| **Wireframe** |<img width="731" height="465" alt="image" src="https://github.com/user-attachments/assets/8e65f5bd-db5e-4302-b022-dcb49ac6c22c" />|
| **Criterios de Aceptación** | 1. Se agregan cargos extra y se recalcula el total final.<br>2. Se genera cargo adicional en la pasarela de pagos o se devuelve depósito si corresponde.<br>3. Estado de reserva cambia a "Completada" y la habitación a "Limpieza Pendiente".<br>4. Se permite late check-out con cargo si la política lo permite.<br>5. Se libera la preautorización o se devuelve el depósito si no hay cargos adicionales.<br>6. Se emite recibo/factura con desglose de impuestos.<br>7. Todas las transacciones se registran en auditoría. |

---

## HU011: Gestión de catálogo (tipos de habitación)

| Campo | Contenido |
|-------|-----------|
| **Identificador** | HU011 |
| **Nombre** | Gestión de catálogo (tipos de habitación) |
| **Descripción** | Como administrador quiero crear/editar/eliminar tipos de habitación para mantener actualizado el inventario. |
| **Wireframe** |<img width="778" height="723" alt="image" src="https://github.com/user-attachments/assets/83a7510f-b53d-46b7-b7fd-7d8aa565982c" />|
| **Criterios de Aceptación** | 1. CRUD con validaciones: nombre único, capacidad > 0, amenities, fotos.<br>2. No permite eliminación si hay reservas futuras vinculadas.<br>3. Cambios se auditan con usuario/fecha.<br>4. El sistema valida integridad referencial antes de eliminar.<br>5. Se pueden cargar múltiples fotos por tipo de habitación.<br>6. Los cambios se reflejan inmediatamente en búsquedas.<br>7. Solo usuarios con rol "Administrador" pueden realizar estas operaciones. |

---

## HU012: Gestión de tarifas y planes

| Campo | Contenido |
|-------|-----------|
| **Identificador** | HU012 |
| **Nombre** | Gestión de tarifas y planes |
| **Descripción** | Como administrador quiero definir planes de tarifa por temporada, políticas de cancelación y condiciones para controlar precios y promociones. |
| **Wireframe** |<img width="777" height="401" alt="image" src="https://github.com/user-attachments/assets/684de115-c10c-4013-8654-590406035c13" />|
| **Criterios de Aceptación** | 1. Tarifas por fecha, día de la semana, temporada o evento.<br>2. Políticas reembolsables/no reembolsables con ventanas de cancelación.<br>3. Precios se aplican correctamente en búsquedas y reservas.<br>4. Se pueden definir tarifas con desayuno incluido u otros servicios.<br>5. El sistema valida que no haya solapamiento de tarifas conflictivas.<br>6. Los cambios en tarifas no afectan reservas ya confirmadas.<br>7. Se registra historial de cambios de tarifas para auditoría. |

---

## HU013: Calendario de disponibilidad

| Campo | Contenido |
|-------|-----------|
| **Identificador** | HU013 |
| **Nombre** | Calendario de disponibilidad |
| **Descripción** | Como recepcionista/administrador quiero ver un calendario de ocupación por día y tipo de habitación para gestionar la operación. |
| **Wireframe** |<img width="707" height="736" alt="image" src="https://github.com/user-attachments/assets/728839d9-d04a-4ded-9922-ef4a2318ffb6" />|
| **Criterios de Aceptación** | 1. Vista por mes/semana con total de habitaciones disponibles/ocupadas/bloqueadas.<br>2. Permite bloquear habitaciones por mantenimiento.<br>3. Actualización en tiempo casi real al confirmar/cancelar.<br>4. Código de colores para estados: disponible, ocupada, bloqueada, limpieza.<br>5. Se puede filtrar por tipo de habitación.<br>6. Permite navegación entre meses/semanas.<br>7. Muestra porcentaje de ocupación por día. |

---

## HU014: Bloqueo por mantenimiento

| Campo | Contenido |
|-------|-----------|
| **Identificador** | HU014 |
| **Nombre** | Bloqueo por mantenimiento |
| **Descripción** | Como administrador quiero bloquear una habitación por mantenimiento con rango de fechas para asegurar que no se asigne. |
| **Wireframe** |<img width="507" height="684" alt="image" src="https://github.com/user-attachments/assets/076a0525-3058-4f72-b32b-0970d734480b" />|
| **Criterios de Aceptación** | 1. No permite bloquear si ya está ocupada en ese rango; sugiere fechas alternas.<br>2. Las búsquedas excluyen habitaciones bloqueadas.<br>3. Registro de motivo y responsable.<br>4. Se puede especificar el tipo de mantenimiento (preventivo, correctivo, etc.).<br>5. El sistema notifica cuando el bloqueo está próximo a expirar.<br>6. Se puede desbloquear anticipadamente si el mantenimiento finaliza antes.<br>7. Todos los bloqueos se registran en auditoría. |

---

## HU015: Autenticación y perfil de usuario

| Campo | Contenido |
|-------|-----------|
| **Identificador** | HU015 |
| **Nombre** | Autenticación y perfil de usuario |
| **Descripción** | Como cliente quiero registrarme/iniciar sesión y ver mi historial para gestionar mis reservas. |
| **Wireframe** |<img width="770" height="631" alt="image" src="https://github.com/user-attachments/assets/dabec971-4ef3-49b6-9577-19b8c65a6562" />|
| **Criterios de Aceptación** | 1. Registro con email verificado y contraseña segura; login con JWT.<br>2. Puedo ver reservas activas, pasadas y descargar comprobantes.<br>3. Puedo actualizar datos de contacto y preferencias.<br>4. El sistema implementa recuperación de contraseña segura.<br>5. Las contraseñas se almacenan con hash seguro (bcrypt).<br>6. Los tokens JWT tienen expiración configurable y refresh tokens.<br>7. Se implementa RBAC (Role-Based Access Control) para diferentes roles. |

---

## HU016: Notificaciones transaccionales

| Campo | Contenido |
|-------|-----------|
| **Identificador** | HU016 |
| **Nombre** | Notificaciones transaccionales |
| **Descripción** | Como sistema quiero enviar notificaciones de confirmación, modificación, cancelación, check-in y check-out para mantener informado al cliente. |
| **Wireframe** |<img width="797" height="742" alt="image" src="https://github.com/user-attachments/assets/21e73d67-ea73-4ccb-80a9-cbf7d2d7e282" />|
| **Criterios de Aceptación** | 1. Email/SMS se envían en los eventos clave con plantillas claras.<br>2. Reintentos en caso de fallo y registro de entregabilidad.<br>3. El cliente puede actualizar preferencias de notificación (email/sms).<br>4. Se implementa encolado para procesamiento asíncrono.<br>5. Reintentos con backoff exponencial (máximo 3 intentos).<br>6. Circuit breaker se abre por 60s tras fallos consecutivos.<br>7. Tasa de notificación finalmente entregada ≥ 99%. |

---

## HU017: Búsqueda y gestión de reservas por staff

| Campo | Contenido |
|-------|-----------|
| **Identificador** | HU017 |
| **Nombre** | Búsqueda y gestión de reservas por staff |
| **Descripción** | Como recepcionista quiero buscar reservas por nombre, código, fechas o estado para atender solicitudes rápidamente. |
| **Wireframe** |<img width="800" height="711" alt="image" src="https://github.com/user-attachments/assets/909d7c95-8e79-4e1b-b45e-cfa323722f72" />|
| **Criterios de Aceptación** | 1. Filtros por estado: Pre-reserva, Confirmada, Check-in, Completada, Cancelada.<br>2. Resultados con paginación y datos clave.<br>3. Acciones rápidas: ver, modificar, cancelar (según política).<br>4. Búsqueda por múltiples criterios simultáneos.<br>5. Exportación de resultados a CSV.<br>6. Ordenamiento por fecha, estado, nombre.<br>7. Solo usuarios con rol "Staff" o superior pueden acceder. |

---

## HU018: Pagos diferidos y depósitos

| Campo | Contenido |
|-------|-----------|
| **Identificador** | HU018 |
| **Nombre** | Pagos diferidos y depósitos |
| **Descripción** | Como administrador quiero configurar depósitos y pagos diferidos para adecuarme a políticas del hotel. |
| **Wireframe** |<img width="797" height="742" alt="image" src="https://github.com/user-attachments/assets/5f424432-1488-40c8-a40f-fa53d6b22ba3" />|
| **Criterios de Aceptación** | 1. Definir porcentaje de depósito a la reserva y saldo al check-in.<br>2. Pasarela maneja preautorizaciones y captura al check-in.<br>3. Se muestran claramente al cliente antes de pagar.<br>4. El sistema calcula automáticamente el monto del depósito.<br>5. Se puede configurar por tipo de habitación o tarifa.<br>6. Las preautorizaciones tienen validez configurable.<br>7. Se registran todas las transacciones de depósito en auditoría. |

---

## HU019: Soporte multi-moneda e impuestos

| Campo | Contenido |
|-------|-----------|
| **Identificador** | HU019 |
| **Nombre** | Soporte multi-moneda e impuestos |
| **Descripción** | Como cliente quiero ver precios en mi moneda y con impuestos claros para entender el costo final. |
| **Wireframe** |<img width="713" height="514" alt="image" src="https://github.com/user-attachments/assets/462c0d2e-21e8-41dd-a9b9-c186ad076991" />|
| **Criterios de Aceptación** | 1. Conversión de moneda informativa con tasa y fecha de referencia.<br>2. Desglose de impuestos y cargos obligatorios antes de pagar.<br>3. Moneda de cobro real se indica explícitamente.<br>4. Se soportan al menos las monedas principales (USD, EUR, COP).<br>5. Las tasas de cambio se actualizan diariamente.<br>6. El desglose incluye IVA, tasas turísticas y otros cargos.<br>7. El cliente puede cambiar la moneda de visualización. |

---

## HU020: Reportes operativos

| Campo | Contenido |
|-------|-----------|
| **Identificador** | HU020 |
| **Nombre** | Reportes operativos |
| **Descripción** | Como administrador quiero reportes de ocupación, ingresos y cancelaciones por período para tomar decisiones. |
| **Wireframe** | [Pendiente] |
| **Criterios de Aceptación** | 1. Reportes por rango de fechas con exportación CSV.<br>2. KPIs: ocupación %, RevPAR, ADR, cancelaciones, ingresos por canal.<br>3. Filtros por tipo de habitación, tarifa y canal.<br>4. Visualización gráfica de tendencias.<br>5. Comparación con períodos anteriores.<br>6. Reportes se generan en tiempo real o programados.<br>7. Solo usuarios con rol "Administrador" o "Auditor" pueden acceder. |

---

## HU021: Seguridad y auditoría

| Campo | Contenido |
|-------|-----------|
| **Identificador** | HU021 |
| **Nombre** | Seguridad y auditoría |
| **Descripción** | Como auditor quiero ver un registro de acciones sensibles para cumplir con controles. |
| **Wireframe** |<img width="709" height="651" alt="image" src="https://github.com/user-attachments/assets/64858f4a-e24a-460b-8f58-e34431a114ed" />|
| **Criterios de Aceptación** | 1. Se registra: usuario, acción, entidad, cambios, fecha y IP.<br>2. Solo roles autorizados pueden ver el log.<br>3. Logs son inmutables y retenidos por el período definido (≥ 12 meses).<br>4. Se registran todas las acciones sensibles: creación/modificación/cancelación de reservas, cambios de estado, operaciones de pago.<br>5. Los logs incluyen ID de correlación para trazabilidad.<br>6. Se implementa RBAC con roles: Cliente, Staff, Admin, Auditor.<br>7. 100% de peticiones inválidas son bloqueadas y registradas. |

---

## HU022: Accesibilidad y usabilidad

| Campo | Contenido |
|-------|-----------|
| **Identificador** | HU022 |
| **Nombre** | Accesibilidad y usabilidad |
| **Descripción** | Como cliente quiero una interfaz accesible y usable para completar reservas sin fricción. |
| **Wireframe** |N/A|
| **Criterios de Aceptación** | 1. Cumplimiento mínimo WCAG 2.1 AA: contraste, foco visible, etiquetas, navegación por teclado.<br>2. Mensajes de error claros con sugerencias de corrección.<br>3. Tiempos de carga de búsqueda < 2s en condiciones normales.<br>4. Soporte para lectores de pantalla con etiquetas ARIA.<br>5. Auditoría con Lighthouse/axe ≥ 90 puntos.<br>6. Formularios con validación en tiempo real.<br>7. Diseño responsive para móviles, tablets y desktop. |

---