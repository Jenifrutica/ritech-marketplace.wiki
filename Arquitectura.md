# Arquitectura

## Stack tecnológico

| Capa | Elección | Justificación |
| --- | --- | --- |
| Base de datos | PostgreSQL + PostGIS | Geolocalización de fincas (polígonos EUDR) y transacciones con dinero bloqueado (escrow). |
| Backend | Python + Django | Desarrollo rápido, ORM, autenticación y seguridad incluidas. |
| Frontend | React | Framework usado en plataformas reales del sector (Koltiva), con mayor comunidad. |
| Documentos | Generación de PDF | Certificados y constancias de transacción. |
| Despliegue | AWS | S3 + CloudFront (frontend), Elastic Beanstalk (backend), RDS y CloudWatch. |

## Despliegue en AWS

| Componente | Servicio | Artefacto |
| --- | --- | --- |
| Frontend | S3 + CloudFront | Build estático de React. |
| Backend | Elastic Beanstalk | API Django + Gunicorn. |
| Base de datos | RDS | PostgreSQL 16 + PostGIS. |
| Documentos | S3 | Certificados, muestras y PDF. |
| Monitoreo | CloudWatch | Logs y métricas. |

## Modelo de datos (entidades principales)

`Usuario` (con roles), `Finca`, `Certificado`, `PerfilVendedor`, `Lote`, `Negociación`, `Mensaje`, `Transacción`, `Escrow`, `Muestra`, `VerificaciónCalidad`, `Disputa`, `Envío`, `EventoEnvio` y `Auditoría`.

El detalle de tablas, columnas y relaciones está en el diagrama entidad-relación de [Diagramas](Diagramas).

## Patrón de capas

`controller` (API/ViewSets) → `service` (reglas de negocio) → `dto`/serializers → `domain`/repository (Django ORM), agrupado por módulo. Ver la vista de desarrollo en [Diagramas](Diagramas).
