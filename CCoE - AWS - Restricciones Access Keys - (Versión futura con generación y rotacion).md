**Restricciones Access Keys**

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
| 1.0                | DD/MM/AAAA         | Autor              | Primera versión del documento  |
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

1\. Escriba aquí su título 1 [4](#_Toc189638791)

# Introducción

Este procedimiento establece las directrices para el uso excepcional y
temporal de Access Keys en AWS IAM, aplicable solo cuando no existan
alternativas viables, como la federación mediante Entra ID u otros
mecanismos de autenticación temporal. El propósito es minimizar los
riesgos asociados a credenciales de larga duración, promoviendo el
principio \" Zero Trust\" y controles estrictos de seguridad, incluyendo
el almacenamiento seguro en AWS Secrets Manager para consulta controlada
por usuarios autorizados.

El uso de Access Keys debe considerarse una excepción controlada, con
una fecha de caducidad obligatoria. Se prioriza siempre el uso de roles
IAM, credenciales temporales vía STS (Security Token Service) o
federación para reducir la superficie de ataque. Este documento se basa
en las mejores prácticas de AWS, incluyendo principios de mínimo
privilegio, trazabilidad y monitoreo continuo.

Ámbito de aplicación: Aplicaciones, procesos o integraciones que
requieran acceso programático a recursos AWS de forma temporal y
justificada, como proxies o servicios on-premises que no puedan utilizar
mecanismos nativos de AWS.

Propósito: Garantizar la seguridad, responsabilidad y auditoría en el
manejo de Access Keys, evitando exposiciones innecesarias, promoviendo
la rotación, revocación oportuna y consulta segura de claves mediante
AWS Secrets Manager.

# Requisitos Previos

Antes de solicitar o implementar Access Keys, se deben cumplir los
siguientes requisitos:

1.  **Evaluación de alternativas:** Demostrar que no es posible utilizar
    Entra ID, federación SAML/OIDC, roles IAM con assume role, o
    credenciales temporales STS. Incluir un análisis técnico
    justificando la necesidad de Access Keys.

2.  **Caso de uso documentado:** Detallar el propósito, recursos
    involucrados (ARNs), acciones requeridas, entornos
    (preproduccion/producción), IPs/redes permitidas, regiones
    aprobadas, responsable, ventana temporal de uso (máximo 3-6 meses,
    renovable con revisión) y método de consulta de claves.

3.  **Aprobación requerida:** Obtener visto bueno del jefe de proyectio
    y el equipo de CCoE.

4.  **Almacenamiento seguro:** Utilizar AWS Secrets Manager para
    almacenar y gestionar Access Keys, con políticas de acceso que
    restrinjan la consulta a usuarios/roles autorizados.

5.  **Monitorización habilitada:** Asegurar que CloudTrail, GuardDuty y
    IAM Access Analyzer estén activos en la cuenta AWS.

# Procedimiento de Implementación

El procedimiento se divide en fases: solicitud, implementación,
operación y cierre. Sigue un enfoque paso a paso para garantizar el
cumplimiento.

## Solicitud de Excepción

- **Paso 1:** El solicitante prepara un documento con: caso de uso,
  recursos/ARNs, acciones necesarias, IPs/redes permitidas, regiones
  aprobadas, KMS key (si aplica), owner, custodio, ventana temporal,
  método de almacenamiento (Secrets Manager) y usuarios/roles
  autorizados para consultar las claves.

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
  integración/aplicación. Prohibido usuarios compartidos para distintas
  apps. Acceso solo programático (sin consola).

- **Permisos mínimos (Principio de Mínimo Privilegio):**

  - Conceder solo acciones y recursos específicos (e.g., s3:GetObject
    para un bucket/prefix concreto).

<!-- -->

- **Restricciones de acceso por IP o red:**

  - Limitar uso a rangos IP permitidos por AST (condición aws:SourceIp).

  - Considerar VPC endpoints y condiciones aws:SourceVpce para reforzar.

  - Denegar acceso fuera de regiones aprobadas (aws:RequestedRegion).

- **Explorar posibilidad de asumir un rol (AssumeRole):**

  - Si la aplicación/proxy se ejecuta fuera de AWS (e.g., on-premises),
    priorizar AWS STS AssumeRole para obtener credenciales temporales
    (15 min--36 h).

  - Configuración: Usar una Access Key inicial con permisos limitados
    solo para asumir el rol. Revisar viabilidad técnica y mecanismos de
    autenticación (e.g., MFA si aplica procesos humanos).

  - **Beneficio:** Reduce riesgo al evitar credenciales permanentes.

- **Almacenamiento y consulta segura de Access Keys:**

  - **Almacenamiento:** Guardar Access Keys exclusivamente en AWS
    Secrets Manager. Prohibido incluir claves en código fuente,
    repositorios o archivos sin cifrado.

  - **Consulta:** Configurar políticas de acceso en Secrets Manager para
    permitir la consulta (secretsmanager:GetSecretValue) solo a usuarios
    o roles IAM autorizados explícitamente. Usar condiciones como
    aws:SourceIp o MFA para reforzar.

  - **Distribución:** Inyectar claves en aplicaciones mediante variables
    de entorno en entornos controlados/cifrados, o vía pipelines CI/CD
    integrados con Secrets Manager.

- **Rotación de claves:**

  - Rotación automática cada ≤30 días. Máximo 1 Access Key activa por
    usuario.

  - **Mecanismo:** Configurar rotación en Secrets Manager con Lambda.

  - **Proceso:** Generar nueva clave, actualizar en Secrets Manager,
    propagar a la aplicación, desactivar/eliminar la antigua.

- **Controles adicionales:**

  - Transporte seguro: Forzar HTTPS/TLS (aws:SecureTransport) y TLS
    ≥1.2.

  - Auditoría: Habilitar CloudTrail multi-región, GuardDuty para
    detección de compromisos.

  - Access Analyzer: Detectar exposiciones públicas/cross-account.

# Responsabilidades externas

- No hardcodear las keys en el código fuente: Usar inyección dinámica o
  secrets managers.

- La aplicación debe estar securizada y tener mantenimiento activo:
  Aplicar parches de seguridad, actualizaciones y revisiones regulares.

- Responsabilidad del uso/abuso de los servicios cloud: El responsable
  del proyecto monitorea y asume costos/impactos derivados de la
  aplicación.
