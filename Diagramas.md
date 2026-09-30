# Diagramas

Vistas arquitectónicas (modelo 4+1) y modelo de datos. Fuentes PlantUML en [`deliverables/sprint-2/diagramas/`](https://github.com/Jenifrutica/ritech-marketplace/tree/main/deliverables/sprint-2/diagramas).

## Vista de contexto

El sistema como intermediario entre productores de café/cacao de Nariño y compradores de la UE, con los servicios externos (laboratorio de café, escrow simulado y DIAN).

![Vista de contexto](diagramas/01-contexto.png)

## Vista funcional (lollipop y sockets)

Módulos de negocio (apps Django) que proveen y consumen interfaces de API. La Web UI (React) consume las APIs; la persistencia usa PostgreSQL + PostGIS y los archivos S3.

![Vista funcional](diagramas/02-funcional.png)

## Vista lógica (clases)

Modelo de dominio con `Usuario` abstracto y herencia de roles (comprador, vendedor, propietario, administrador, transportador) y las entidades del negocio.

![Vista lógica](diagramas/03-clases.png)

## Vista de desarrollo (capas)

Capas `controller → service → dto → domain/repository`, agrupadas por módulo.

![Vista de desarrollo](diagramas/04-desarrollo.png)

## Vista de despliegue

Navegador → S3 + CloudFront (React) → Elastic Beanstalk (Django) → RDS PostgreSQL + PostGIS, con CloudWatch y S3 para documentos.

![Vista de despliegue](diagramas/05-despliegue.png)

## Modelo entidad-relación

Tablas y relaciones de la base de datos (PostgreSQL + PostGIS).

![Modelo entidad-relación](diagramas/06-er.png)
