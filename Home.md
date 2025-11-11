# Sistema de Reservas Hoteleras

## Descripción del Proyecto

### Visión General

Sistema integral de gestión de reservas hoteleras que permite a los clientes buscar disponibilidad, seleccionar habitaciones, realizar pagos en línea y gestionar sus reservas de forma autónoma. Simultáneamente, proporciona al personal del hotel herramientas para administrar el inventario, procesar check-in/check-out y generar reportes operativos.

### Objetivos del Sistema

- **Para Clientes**: Experiencia de reserva fluida, transparente y segura desde cualquier dispositivo
- **Para Staff**: Herramientas eficientes para gestión operativa diaria y administración de reservas
- **Para el Negocio**: Maximizar ocupación, optimizar ingresos y mantener trazabilidad completa de operaciones

### Alcance Funcional

El sistema cubre el ciclo completo de vida de una reserva hotelera:

1. **Búsqueda y Selección**: Disponibilidad en tiempo real con múltiples opciones de tarifas y políticas
2. **Reserva y Pago**: Pre-reservas con retención temporal de inventario y pagos seguros en línea
3. **Gestión de Reservas**: Modificación y cancelación según políticas configurables
4. **Operaciones Hoteleras**: Check-in/check-out, gestión de inventario, calendario de ocupación
5. **Notificaciones**: Comunicación automática en eventos clave del ciclo de reserva
6. **Administración**: Seguridad, auditoría, reportes y analítica operativa

### Características Principales

- ✅ **Búsqueda inteligente** con validación de fechas y cálculo automático de precios
- ✅ **Múltiples planes de tarifa** (reembolsable/no reembolsable, con/sin desayuno)
- ✅ **Integración con pasarela de pagos** con manejo de estados asíncronos
- ✅ **Pre-reservas con expiración** para evitar overbooking
- ✅ **Gestión de políticas** de cancelación, horarios y estancias
- ✅ **Portal del cliente** para autogestión de reservas
- ✅ **Sistema de roles** (Cliente, Recepcionista, Administrador, Auditor)
- ✅ **Auditoría completa** de operaciones sensibles
- ✅ **Notificaciones transaccionales** por email/SMS
- ✅ **Reportes operativos** con métricas clave (ocupación, ingresos, RevPAR, ADR)

### Stack Tecnológico

- **Backend**: Spring Boot (Java)
- **Base de Datos**: MongoDB
- **Arquitectura**: Clean Architecture con separación por capas
- **Seguridad**: JWT, HTTPS/TLS 1.2+, RBAC
- **APIs**: RESTful con documentación OpenAPI/Swagger
- **Observabilidad**: Logging estructurado, métricas, trazas distribuidas

### Atributos de Calidad Clave

| Atributo | Objetivo |
|----------|----------|
| **Rendimiento** | Búsqueda ≤ 2s (p95), Pago ≤ 3s (p95) |
| **Disponibilidad** | ≥ 99.5% en horario operativo |
| **Seguridad** | OWASP ASVS nivel 2, cifrado end-to-end |
| **Escalabilidad** | Arquitectura stateless, escalado horizontal |
| **Usabilidad** | WCAG 2.1 AA, i18n (ES/EN) |
| **Consistencia** | 0% overbooking, validación de inventario en tiempo real |

### Modelo de Entregas

El proyecto se desarrolla en **3 releases incrementales**:

- **Release 1 (MVP)**: Flujo completo de reserva end-to-end con operaciones básicas
- **Release 2**: Modificaciones, calendario avanzado, reportes operativos
- **Release 3**: Optimizaciones, multi-moneda, analítica extendida

---

## Navegación de la Documentación

### 📋 Requerimientos
- [Historias de Usuario](Historias-de-Usuario) - 22 HU completas con criterios de aceptación
- [Criterios BDD](Criterios-BDD) - Given-When-Then para las 8 HU priorizadas
- [Requerimientos Funcionales](Requerimientos-Funcionales) - 26 RF detallados
- [Requerimientos No Funcionales](Requerimientos-No-Funcionales) - 27 RNF organizados por categoría

### 🎯 Diseño y Arquitectura
- [Escenarios de Calidad](Escenarios-de-Calidad) - 12 escenarios con métricas cuantificables
- [User Story Mapping](User-Story-Mapping) - Mapa de historias con 3 releases
- [Modelo de Dominio](Modelo-de-Dominio) - Entidades, agregados y relaciones
- [Arquitectura del Sistema](Arquitectura) - Vistas C4, componentes y despliegue

### 🔧 Implementación
- [API Endpoints](API-Endpoints) - Especificación completa de servicios REST
- [Modelo de Datos](Modelo-de-Datos) - Schemas MongoDB con índices
- [Seguridad](Seguridad) - Autenticación, autorización y protección de datos

### 📊 Operaciones
- [Guía de Despliegue](Despliegue) - Configuración de entornos y CI/CD
- [Monitoreo y Observabilidad](Monitoreo) - Métricas, logs y trazas
- [Pruebas](Pruebas) - Estrategia de testing y cobertura
