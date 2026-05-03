**Uso Controlado de Access Keys en AWS**

CCoE

Ficha de control documental

+---------------------------------------------------------------------------------------------+
| Información del documento                                                                   |
+=====================================+=======================================================+
| **Versión**                         | 1.0                                                   |
+-------------------------------------+-------------------------------------------------------+
| **Clasificación**                   | Uso Interno                                           |
+-------------------------------------+-------------------------------------------------------+
| **Autor/es**                        | Administrador                                         |
+-------------------------------------+-------------------------------------------------------+

+-----------------------------------------------------------------------------------------------+
| Registro de cambios                                                                           |
+:==================:+:==================:+:==================:+:==============================:+
| **Versión**        | **Fecha**          | **Autor**          | **Descripción**                |
+--------------------+--------------------+--------------------+--------------------------------+
| 1.0                | 11/09/2025         | Pablo Sebastián    | Primera versión del documento  |
|                    |                    | Volpe da Silva     |                                |
+--------------------+--------------------+--------------------+--------------------------------+
|                    |                    |                    |                                |
+--------------------+--------------------+--------------------+--------------------------------+
|                    |                    |                    |                                |
+--------------------+--------------------+--------------------+--------------------------------+
|                    |                    |                    |                                |
+--------------------+--------------------+--------------------+--------------------------------+

+---------------------------------------------------------------------------------------+
| Control de revisiones                                                                 |
+:==================:+:==================:+:======================:+:==================:+
| **Fecha**          | **Revisado por**   | **Área**               | **Próxima          |
|                    |                    |                        | revisión**         |
+--------------------+--------------------+------------------------+--------------------+
|                    |                    |                        |                    |
+--------------------+--------------------+------------------------+--------------------+
|                    |                    |                        |                    |
+--------------------+--------------------+------------------------+--------------------+
|                    |                    |                        |                    |
+--------------------+--------------------+------------------------+--------------------+
|                    |                    |                        |                    |
+--------------------+--------------------+------------------------+--------------------+

+-----------------------------------------------------------------------------+
| Distribución                                                                |
+:=======================:+:=======================:+:=======================:+
| **Nombre**              | **Área**                | **Entidad**             |
+-------------------------+-------------------------+-------------------------+
|                         |                         |                         |
+-------------------------+-------------------------+-------------------------+
|                         |                         |                         |
+-------------------------+-------------------------+-------------------------+
|                         |                         |                         |
+-------------------------+-------------------------+-------------------------+
|                         |                         |                         |
+-------------------------+-------------------------+-------------------------+

Contenido

#  {#section .TOC-Heading}

[1. Introducción [4](#introducción)](#introducción)

[2. Requisitos Previos [5](#requisitos-previos)](#requisitos-previos)

[3. Procedimiento de Implementación
[6](#procedimiento-de-implementación)](#procedimiento-de-implementación)

[3.1. Solicitud de Excepción
[6](#solicitud-de-excepción)](#solicitud-de-excepción)

[3.2. Implementación Técnica
[6](#implementación-técnica)](#implementación-técnica)

[4. Responsabilidades externas
[8](#responsabilidades-externas)](#responsabilidades-externas)

[5. Gestión de Incidentes y Remediación
[9](#gestión-de-incidentes-y-remediación)](#gestión-de-incidentes-y-remediación)

# Introducción

Este procedimiento establece las directrices para el uso excepcional y
temporal de Access Keys en AWS IAM, aplicable únicamente cuando no
existan alternativas viables como la federación mediante Entra ID, roles
IAM o credenciales temporales STS. El objetivo es minimizar los riesgos
asociados a credenciales de larga duración, promoviendo el principio de
\"Zero Trust\" y controles estrictos de seguridad.

Las claves son generadas manualmente por el CCoE, asignadas a un usuario
IAM específico, con una expiración máxima de 6 meses, y entregadas
mediante Onetime Secret.

# Requisitos Previos

Antes de solicitar o implementar Access Keys, se deben cumplir los
siguientes requisitos:

1.  **Evaluación de alternativas:** Demostrar que no es posible utilizar
    Entra ID, federación SAML/OIDC, roles IAM con assume role, o
    credenciales temporales STS. Incluir un análisis técnico
    justificando la necesidad de Access Keys.

2.  **Caso de uso documentado:** Incluir propósito, recursos (ARNs),
    acciones requeridas, entornos, IPs/redes permitidas, regiones
    aprobadas, responsable, y ventana temporal de uso (máximo 6 meses).

3.  **Aprobación requerida:** Obtener visto bueno del jefe de proyectio
    y el equipo de CCoE.

4.  **Monitorización habilitada:** Asegurar que CloudTrail, GuardDuty y
    IAM Access Analyzer estén activos en la cuenta AWS.

# Procedimiento de Implementación

El procedimiento se divide en fases: solicitud, implementación,
operación y cierre. Sigue un enfoque paso a paso para garantizar el
cumplimiento.

## Solicitud de Excepción

- **Paso 1:** La solicitante entrega el documento de arquitectura con el
  caso de uso, incluyendo todos los elementos mencionados en los
  requisitos previos.

- **Paso 2:** Revisión por CCoE/Seguridad: Verificar viabilidad, mínimo
  privilegio, logging, y configuración de Secrets Manager.

- **Paso 3:** Aprobación formal por el jefe de proyecto y el responsable
  del CCoE.

- **Paso 4:** Registro de la excepción en un repositorio central
  evidencias.

## Implementación Técnica

Sigue los principios innegociables: excepción controlada, propietario
responsable, mínimo privilegio, trazabilidad y acceso controlado a
claves.

- **Usuario dedicado por aplicación:** Crear un IAM User exclusivo por
  integración/aplicación. Prohibidos usuarios compartidos para distintas
  apps. Acceso solo programático (sin consola).

<!-- -->

- **Permisos mínimos (Principio de Mínimo Privilegio):** Conceder solo
  acciones y recursos

- **Restricciones de acceso por IP o red:**

  - Limitar uso a rangos IP permitidos por AST (condición aws:SourceIp).

  - Considerar VPC endpoints y condiciones aws:SourceVpce para reforzar.

  - Denegar acceso fuera de regiones aprobadas (aws:RequestedRegion).

- **Rotación de claves:**

  - Rotación manual cada 6 meses. Máximo 1 Access Key activa por
    usuario.

  - **Entrega de claves:** Las Access Keys se generan manualmente por el
    CCoE y se entregan al responsable mediante Onetime Secret. No se
    almacenan en código fuente ni en repositorios.

- **Controles adicionales:**

  - **Transporte seguro:** Forzar HTTPS/TLS (aws:SecureTransport) y TLS
    ≥1.2.

  - **Auditoría:** Habilitar CloudTrail multi-región, GuardDuty para
    detección de compromisos.

  - **Access Analyzer:** Detectar exposiciones públicas/cross-account.

# Responsabilidades externas

- **No hardcodear las keys en el código fuente:** Usar inyección
  dinámica o secrets managers.

- **La aplicación debe estar securizada y tener mantenimiento activo:**
  Aplicar parches de seguridad, actualizaciones y revisiones regulares.

- **Responsabilidad del uso/abuso de los servicios cloud:** El
  responsable del proyecto monitorea y asume costos/impactos derivados
  de la aplicación.

# Gestión de Incidentes y Remediación

En caso de sospecha de compromiso o uso indebido de Access Keys, se
aplicarán las siguientes medidas:

- Desactivación inmediata de las claves afectadas.

- Investigación mediante registros de CloudTrail.

- Aplicación del playbook de seguridad para rotación y remediación.

- Comunicación formal del incidente y registro de evidencias de cierre.

- Coordinación entre los responsables funcional y técnico de la
  aplicación con Seguridad y CCoE.

- Implementación de medidas preventivas para evitar recurrencia.
