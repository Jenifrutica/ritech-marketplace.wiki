# Diagramas

Vistas arquitectónicas (modelo 4+1) y modelo de datos. Fuentes editables en PlantUML en [`deliverables/sprint-2/diagramas/`](https://github.com/Jenifrutica/ritech-marketplace/tree/main/deliverables/sprint-2/diagramas).

## Vista de contexto

Muestra el sistema como una caja única y los actores que interactúan con él. Por el lado de negocio están el comprador de la UE, el vendedor y el propietario de finca; por el lado de operación, el administrador del sistema, el administrador técnico y el transportador. Como sistemas externos aparecen el laboratorio de café (parámetros de calidad), la pasarela/fiducia que custodia el dinero bloqueado (simulada en la primera entrega) y la DIAN/autoridades aduaneras para los documentos de exportación.

![Vista de contexto](diagramas/01-contexto.png)

## Casos de uso

### Actores del sistema

| Actor | Tipo | Relación con el sistema |
| --- | --- | --- |
| Comprador UE | Externo | Busca lotes, negocia por chat, compra, verifica la muestra y aprueba el pago. |
| Vendedor | Externo | Publica lotes y negocia; puede vender desde su propia empresa. |
| Propietario de finca | Externo | Registra la finca y sube certificados; entrega muestras. |
| Administrador del sistema | Interno | Gestiona usuarios, disputas, bloqueos y comisiones. |
| Administrador técnico | Interno | Configuración técnica, auditoría y respaldos. |
| Transportador / Logística | Externo | Actualiza el tracker del pedido. |
| Laboratorio de café (universidad) | Externo | Define los parámetros de calidad. |
| Pasarela / Fiducia (escrow) | Externo (simulado) | Custodia el dinero bloqueado; simulado en la primera entrega. |
| DIAN / Autoridades aduaneras | Externo | Receptor de los documentos de exportación. |

### Diagrama de casos de uso

Diagrama UML de casos de uso con los 10 actores (comprador de la UE, vendedor, propietario de finca, transportador, administrador del sistema, administrador técnico, equipo QA y los externos laboratorio de café, pasarela/fiducia del escrow y DIAN) y los 24 casos de uso CU-01 a CU-24, agrupados por módulo M1 a M7 (épicas LIT-57 a LIT-63) según el catálogo del Entregable A. Las relaciones «include» van de CU-12 hacia CU-13 y CU-14, y de CU-17 hacia CU-18; CU-15 «extend» a CU-18 cuando el veredicto es RECHAZA. El editable está en draw.io (`diagramas/07-casos-de-uso.drawio`).

![Diagrama de casos de uso](diagramas/07-casos-de-uso.png)

## Vista funcional (lollipop y sockets)

Diagrama de componentes UML 2. Cada módulo de negocio (app de Django) provee una interfaz de API representada como lollipop: `Auth API`, `Fincas API`, `Marketplace API`, `Transacciones API`, `Calidad API`, `Logística API` y `Admin API`. La Web UI (React) consume esas APIs (sockets) y los módulos consumen las interfaces que necesitan entre sí. La persistencia se resuelve con la interfaz `PostgreSQL + PostGIS` y los archivos con `S3`.

![Vista funcional](diagramas/02-funcional.png)

## Vista lógica (clases)

Modelo de dominio en clases UML con atributos, métodos y multiplicidades. `Usuario` es abstracto y se especializa en Comprador, Vendedor, Propietario, Administrador (y AdministradorTecnico) y Transportador, de modo que el sistema aplica polimorfismo para los permisos. Las entidades del negocio (Finca, Certificado, PerfilVendedor, Lote, Negociación, Mensaje, Transacción, Escrow, Muestra, VerificaciónCalidad, Disputa, Envío, EventoEnvio y Auditoría) se relacionan con multiplicidades, y los estados se modelan con enumeraciones.

![Vista lógica](diagramas/03-clases.png)

## Vista de desarrollo (capas)

Organización del código en capas, agrupadas por módulo. `controller` expone los endpoints REST y trabaja con DTOs; `service` concentra las reglas de negocio (comisión, inmutabilidad, escrow); `dto`/serializers validan y transfieren datos sin exponer entidades; y `domain`/repository accede a los datos con el ORM de Django. La capa de infraestructura cubre PostgreSQL+PostGIS, S3 y la generación de PDF.

![Vista de desarrollo](diagramas/04-desarrollo.png)

## Vista de despliegue

Nodos de ejecución y protocolos. El usuario usa el navegador; el frontend React se sirve desde S3 + CloudFront; el backend Django (Gunicorn) corre en Elastic Beanstalk y se comunica con RDS PostgreSQL + PostGIS por TCP 5432; los documentos viven en S3 y los logs/métricas en CloudWatch. La pasarela/fiducia del escrow se modela como servicio externo simulado.

![Vista de despliegue](diagramas/05-despliegue.png)

## Modelo entidad-relación

Tablas, columnas y relaciones de la base de datos (PostgreSQL + PostGIS). La tabla `transaccion` es el núcleo: se relaciona con `escrow`, `muestra`, `disputa` y `envio`; `usuario` se relaciona con fincas, lotes, envíos y auditoría. Las fincas guardan su ubicación con `geometry(Polygon, 4326)`.

![Modelo entidad-relación](diagramas/06-er.png)
