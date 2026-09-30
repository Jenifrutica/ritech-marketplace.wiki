# Requisitos

## Requerimientos funcionales

| ID | Módulo | Descripción |
| --- | --- | --- |
| RF-01 | Usuarios y seguridad | Registro y autenticación de usuarios por rol (comprador, vendedor, propietario, admin sistema, admin técnico, logístico). |
| RF-02 | Usuarios y seguridad | Verificación de identidad a partir de identificación y firma registradas una sola vez. |
| RF-03 | Usuarios y seguridad | Ocultar la información privada (ubicación, fincas) entre usuarios. |
| RF-04 | Usuarios y seguridad | Bloqueo y baneo de usuarios ante intento de fraude por parte del administrador. |
| RF-05 | Fincas y EUDR | Registro de fincas con geolocalización (polígono PostGIS) y área. |
| RF-06 | Fincas y EUDR | Carga de certificados de la finca (origen Nariño, no deforestación, orgánico) con vigencia. |
| RF-07 | Fincas y EUDR | Estado de cumplimiento EUDR por finca (habilitada/bloqueada). |
| RF-08 | Fincas y EUDR | Registro del perfil del vendedor (capacidad, producto, variedad, calidad comprometida). |
| RF-09 | Marketplace | Publicación de lotes de café/cacao con cantidad mínima de 100 kg y precio fijo o a acordar. |
| RF-10 | Marketplace | Búsqueda y filtros de lotes para compradores por producto, origen, cantidad y precio. |
| RF-11 | Marketplace | Chat de negociación entre comprador y vendedor. |
| RF-12 | Marketplace | Transacción de venta inmutable una vez acordada. |
| RF-13 | Transacciones | Bloqueo de dinero (escrow) hasta la aceptación del producto. |
| RF-14 | Transacciones | Cálculo de comisiones del 1% con valor mínimo para comprador y vendedor. |
| RF-15 | Transacciones | Gestión de disputas por parte del administrador. |
| RF-16 | Calidad | Registro de la muestra del producto por el propietario/vendedor. |
| RF-17 | Calidad | Verificación de calidad muestra vs. producto recibido con parámetros del laboratorio. |
| RF-18 | Calidad | Veredicto del comprador que libera o retiene el pago. |
| RF-19 | Logística | Actualización de estados del pedido por el transportador. |
| RF-20 | Logística | Tracker del pedido visible para comprador y vendedor. |
| RF-21 | Administración | Panel del administrador del sistema (usuarios, disputas, bloqueos, comisiones). |
| RF-22 | Administración | Panel del administrador técnico (auditoría y respaldos). |
| RF-23 | Administración | Despliegue de la plataforma en AWS. |
| RF-24 | Administración | Verificación de los requisitos no funcionales antes de cada release. |

## Requerimientos no funcionales

| ID | Atributo | Descripción |
| --- | --- | --- |
| RNF-01 | Exactitud funcional | Cálculos correctos de comisiones (1% con mínimo) y de pesos. |
| RNF-02 | Usabilidad | Protección contra errores de captura de datos en formularios. |
| RNF-03 | Fiabilidad e integridad | La transacción de venta es inmutable y durable. |
| RNF-04 | Mantenibilidad | Código evolucionable por módulos, con arquitectura por capas. |
| RNF-05 | Seguridad | Protección de documentos y datos privados de los usuarios. |
| RNF-06 | Respaldo | Respaldo automático en la nube (AWS). |
| RNF-07 | Rendimiento | Búsquedas y listados con tiempos de respuesta aceptables. |
| RNF-08 | Disponibilidad | Releases mensuales desplegadas en línea sin interrupción prolongada. |
| RNF-09 | Privacidad | La ubicación y datos de fincas solo se revelan en negociación activa. |
| RNF-10 | Internacionalización | Soporte multi-idioma para compradores de la UE (pendiente). |
| RNF-11 | Auditoría | Registro de acciones para el administrador técnico. |

## Restricciones

| Tipo | Descripción |
| --- | --- |
| Tecnológicas | PostgreSQL + PostGIS, Django (Python), React y AWS (S3+CloudFront, Elastic Beanstalk, RDS, CloudWatch). |
| Regulatorias | Cumplimiento EUDR (no deforestación), certificación de origen Nariño y solo productores de Colombia (no Ecuador). |
| De negocio | Sin inventario, comisión del 1% con valor mínimo y cantidad mínima de 100 kg por lote. |
| De alcance (primera entrega) | Sin pasarela de pago real (escrow simulado) ni logística real (solo tracker). |
| De proceso | Sprints de 2 semanas, releases mensuales y entrega por módulos con aprobación del stakeholder. |
| De idioma | Compradores de la Unión Europea; el soporte multi-idioma queda pendiente. |

## Reglas de negocio

| # | Regla |
| --- | --- |
| RN-1 | Cantidad mínima por exportación: 100 kg. |
| RN-2 | Productos de café y cacao de origen Nariño; debe certificarse el origen. |
| RN-3 | El propietario sube la certificación de origen en un espacio dedicado de la app. |
| RN-4 | Datos por exportación: precio de venta o acuerdo de precio, origen y cantidad. |
| RN-5 | Nombre, identificación y firma se ingresan una sola vez; pesos y datos de envío cambian por venta. |
| RN-6 | Una vez acordada la transacción de venta, no se puede modificar nada (bloqueo estricto). |
| RN-7 | Dinero bloqueado (escrow): se libera al vendedor solo cuando el comprador acepta el producto. |
| RN-8 | Control de calidad: el propietario entrega muestra; al llegar, el comprador verifica que sea la misma; si acepta, se paga. |
| RN-9 | Parámetros de calidad definidos con el laboratorio de café de la universidad. |
| RN-10 | Solo productores de Colombia (Ecuador no); sí se acepta café de otros departamentos. |
| RN-11 | Comisión a comprador y vendedor en cada compra (1% con valor mínimo). |
| RN-12 | Bloqueo/baneo de usuarios por intento de fraude. |
| RN-13 | Los usuarios no ven información privada de otros (ubicación, fincas). |
| RN-14 | Logística: se modela el rol y el tracker, sin implementación real en la primera entrega. |
| RN-15 | Entregas por módulos funcionales y releases mensuales (ágil). |

## Calidad del software: ISO/IEC 25010

La norma ISO/IEC 25010 (familia SQuaRE) define ocho características de calidad del producto. Estas se usan como marco para priorizar y verificar los requisitos no funcionales del proyecto.

| Característica | Aplicación en RiTech | RNF |
| --- | --- | --- |
| Adecuación funcional | Cubre el flujo completo: fincas/certificados, marketplace, escrow, calidad y tracker. | RF-01 a RF-24 |
| Eficiencia de desempeño | Búsquedas y listados ágiles; índices geoespaciales (PostGIS). | RNF-07 |
| Compatibilidad | API REST con JSON; interoperabilidad con navegadores de la UE y multi-idioma. | RNF-10 |
| Usabilidad | Formularios con validación que evitan errores de captura. | RNF-02 |
| Fiabilidad | Transacción inmutable y durable; respaldos automáticos en AWS. | RNF-03, RNF-06 |
| Seguridad | Autenticación por roles, protección de documentos y datos privados. | RNF-05, RNF-09 |
| Mantenibilidad | Arquitectura por capas y modular (controller/service/dto/domain). | RNF-04 |
| Portabilidad | Despliegue en AWS con componentes desacoplados (S3, Beanstalk, RDS). | RNF-08 |

Para el alcance de la primera entrega se priorizan **adecuación funcional**, **seguridad** y **fiabilidad**; la **portabilidad** y la **internacionalización** quedan como mejora posterior.
