**Solicitud excepciones SCP en entornos AWS**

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
| 1.0                | 29/04/2025         | CCoE -- Rubén      | Draft preliminar               |
|                    |                    | Tejada             |                                |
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
| \*                      | Todo el documento       | AST                     |
+-------------------------+-------------------------+-------------------------+
|                         |                         |                         |
+-------------------------+-------------------------+-------------------------+
|                         |                         |                         |
+-------------------------+-------------------------+-------------------------+
|                         |                         |                         |
+-------------------------+-------------------------+-------------------------+

Contenido

0\. Premisas -- eliminar- [4](#premisas-eliminar-)

1\. Introducción [5](#introducción)

1.1. Tipos de excepción [5](#tipos-de-excepción)

2\. Excepciones de corta duración (\< 24 horas)
[6](#excepciones-de-corta-duración-24-horas)

1.2. Procedimiento [6](#procedimiento)

3\. Excepciones de larga duración ( \> 24 horas)
[7](#excepciones-de-larga-duración-24-horas)

1.3. Procedimiento [7](#procedimiento-1)

4\. Anexos [8](#anexos)

Anexo I. Plantilla de Solicitud Excepción Corta Duración (\<24hrs)
[8](#plantilla-de-solicitud-excepción-corta-duración-24hrs)

Anexo II. Plantilla de Solicitud Excepción Larga Duración (\>24hrs)
[10](#plantilla-de-solicitud-excepción-larga-duración-24hrs)

# Premisas -- eliminar-

> [Proceso simplificado basado en el original "PROC_014: Excepciones
> para Service Control Policies (SCP)" de ProServe" y únicamente incluye
> la información relevante para los responsables de las
> aplicaciones.]{.mark}
>
> [El objetivo de este documento es que sirva como guía para que los
> responsables de las aplicaciones puedan solicitar excepciones a las
> SCP aplicadas en AWS.]{.mark}
>
> [Dado que actualmente no hay sistema de ticketing (OTRS, ServiceNow)
> que permita hacer seguimiento se propone los siguiente:]{.mark}

- [Canalizar las solicitudes/respuestas vía Email]{.mark}

- [Llevar el control de las excepciones activas e histórico en un
  fichero compartido.]{.mark}

# Introducción

> La infraestructura de AST en la plataforma de AWS cuenta con Service
> Control Policies (SCPs) implementadas de forma general. No obstante,
> en situaciones excepcionales, puede ser necesario flexibilizar o
> deshabilitar temporalmente estos controles.
>
> Este documento describe el procedimiento que deben seguir los
> responsables de una aplicación (o el equipo técnico autorizado por
> ellos) para solicitar la modificación de las SCPs, previa
> justificación.
>
> Una vez recibida la solicitud, esta será evaluada por el responsable
> de sistemas o de seguridad, según corresponda, y se procederá a su
> aprobación o rechazo.

## Tipos de excepción

Se han dividido las excepciones en dos tipos:

- **Excepciones de corta duración:** hasta 24 horas.

- **Excepciones de larga duración**: más 24 horas.

# Excepciones de corta duración (\< 24 horas)

Estas excepciones están destinadas a la realización de tareas puntuales
que requieren agilidad. Para ello, se aplican SCPs predefinidas, menos
restrictivas que las vigentes en el entorno estándar.

## Procedimiento

1.  **Solicitud de excepción**

- Envíar un correo electrónico a <ccoe@aragon.es> adjuntando la
  plantilla "Solicitud excepción SCP" (Anexo I)

- La solicitud debe incluir:

  - Cuenta afectada

  - Justificación

  - Duración exacta (máx. 24 horas)

  - Aacciones requeridas

2.  **Aprobación**

- Solicitudes planificadas: Responsable de sistemas.

- Solicitudes de emergencia: Responsable de seguridad.

3.  **Implementación**

- El equipo CCoE aplica la excepción.

4.  **Notificación**

- El equipo CCoE notifica por correo electrónico la aplicación de la
  excepción

5.  **Revocación.**

- Una vez transcurrido el plazo indicado, se revocará automáticamente la
  excepción aplicada.

# Excepciones de larga duración ( \> 24 horas)

> Estas excepciones están orientadas a tareas como migraciones, uso de
> herramientas CI/CD, mantenimiento prolongado o soluciones de
> seguridad. En estos casos, se pueden definir SCPs personalizadas
> adaptadas a las necesidades específicas.

## Procedimiento

1.  **Solicitud de excepción**

- Enviar un correo electrónico a <ccoe@aragon.es> adjuntando la
  plantilla "Solicitud excepción SCP larga duración" (Anexo II).

- La solicitud debe incluir:

  - Cuenta afectada

  - Justificación

  - Duración

  - Acciones requeridas

  - Plan de revisión.

2.  **Aprobación**

- Responsable de sistemas.

3.  **Implementación**

- El equipo CCoE seleccionará la SCP adecuada.

- La SCP se personalizará según los requisitos (roles, fechas,
  condiciones, etc.)

4.  **Notificación**

- El equipo CCoE notificará por correo electrónico la aplicación de la
  excepción.

5.  **Revocación.**

- Una vez finalizado el periodo aprobado o si la excepción ya no es
  necesaria, se revocarán los permisos concedidos y se restaurará la
  configuración previa.

# Anexos

## Plantilla de Solicitud Excepción Corta Duración (\<24hrs) {#plantilla-de-solicitud-excepción-corta-duración-24hrs .Anexo}

+-----------------------------------------------------------------------------------+
| SOLICITUD DE EXCEPCIÓN SCP - CORTA DURACIÓN                                       |
|                                                                                   |
| \-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-- |
|                                                                                   |
| Ticket #: \[NÚMERO\]                                                              |
|                                                                                   |
| Fecha de solicitud: \[YYYY-MM-DD\]                                                |
|                                                                                   |
| Solicitante: \[NOMBRE\] - \[CARGO\]                                               |
|                                                                                   |
| DETALLES DE LA CUENTA                                                             |
|                                                                                   |
| \-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-- |
|                                                                                   |
| ID de Cuenta AWS: \[123456789012\]                                                |
|                                                                                   |
| Nombre de la cuenta: \[NOMBRE-CUENTA\]                                            |
|                                                                                   |
| OU actual: \[NOMBRE-OU\]                                                          |
|                                                                                   |
| JUSTIFICACIÓN                                                                     |
|                                                                                   |
| \-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-- |
|                                                                                   |
| \[DESCRIPCIÓN DETALLADA DE LA NECESIDAD\]                                         |
|                                                                                   |
| DURACIÓN                                                                          |
|                                                                                   |
| \-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-- |
|                                                                                   |
| Inicio: \[YYYY-MM-DD HH:MM\] UTC                                                  |
|                                                                                   |
| Fin: \[YYYY-MM-DD HH:MM\] UTC                                                     |
|                                                                                   |
| Duración total: \[XX\] horas                                                      |
|                                                                                   |
| ACCIONES REQUERIDAS                                                               |
|                                                                                   |
| \-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-- |
|                                                                                   |
| 1\. \[ACCIÓN ESPECÍFICA 1\]                                                       |
|                                                                                   |
| 2\. \[ACCIÓN ESPECÍFICA 2\]                                                       |
|                                                                                   |
| 3\. \[ACCIÓN ESPECÍFICA 3\]                                                       |
|                                                                                   |
| IMPACTO DE NO APROBAR                                                             |
|                                                                                   |
| \-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-- |
|                                                                                   |
| \[DESCRIPCIÓN DEL IMPACTO NEGATIVO\]                                              |
|                                                                                   |
| APROBACIONES                                                                      |
|                                                                                   |
| \-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-- |
|                                                                                   |
| Responsable de Sistemas: \[NOMBRE\] - \[FECHA\]                                   |
|                                                                                   |
| Responsable de Seguridad: \[NOMBRE\] - \[FIRMA/FECHA\] (solo emergencias)         |
|                                                                                   |
| IMPLEMENTACIÓN (A completar por CCOE)                                             |
|                                                                                   |
| \-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-- |
|                                                                                   |
| Implementado por: \[NOMBRE\]                                                      |
|                                                                                   |
| Fecha/hora: \[YYYY-MM-DD HH:MM\]                                                  |
|                                                                                   |
| OU original: \[OU-ID\]                                                            |
|                                                                                   |
| Programación de retorno: \[YYYY-MM-DD HH:MM\]                                     |
+===================================================================================+

## Plantilla de Solicitud Excepción Larga Duración (\>24hrs) {#plantilla-de-solicitud-excepción-larga-duración-24hrs .Anexo}

+----------------------------------------------------------------------+
| RFC: EXCEPCIÓN SCP - LARGA DURACIÓN                                  |
|                                                                      |
| =========================================                            |
|                                                                      |
| RFC #: \[NÚMERO\]                                                    |
|                                                                      |
| Fecha de solicitud: \[YYYY-MM-DD\]                                   |
|                                                                      |
| Solicitante: \[NOMBRE\] - \[CARGO\]                                  |
|                                                                      |
| DETALLES DE LA CUENTA                                                |
|                                                                      |
| =========================================                            |
|                                                                      |
| ID de Cuenta AWS: \[123456789012\]                                   |
|                                                                      |
| Nombre de la cuenta: \[NOMBRE-CUENTA\]                               |
|                                                                      |
| OU actual: \[NOMBRE-OU\]                                             |
|                                                                      |
| TIPO DE EXCEPCIÓN                                                    |
|                                                                      |
| =========================================                            |
|                                                                      |
| \[ \] Acceso Root de Emergencia                                      |
|                                                                      |
| \[ \] Operaciones DR                                                 |
|                                                                      |
| \[ \] Operaciones de Migración                                       |
|                                                                      |
| \[ \] Mantenimiento Programado                                       |
|                                                                      |
| \[ \] Otro: \[ESPECIFICAR\]                                          |
|                                                                      |
| JUSTIFICACIÓN DETALLADA                                              |
|                                                                      |
| =========================================                            |
|                                                                      |
| \[DESCRIPCIÓN DE LA NECESIDAD\]                                      |
|                                                                      |
| DURACIÓN Y REVISIÓN                                                  |
|                                                                      |
| =========================================                            |
|                                                                      |
| Inicio: \[YYYY-MM-DD\]                                               |
|                                                                      |
| Fin: \[YYYY-MM-DD\]                                                  |
|                                                                      |
| Duración total: \[XX\] días                                          |
|                                                                      |
| Frecuencia de revisión: \[Semanal/Mensual\]                          |
|                                                                      |
| Fechas de revisión programadas: \[LISTA DE FECHAS\]                  |
|                                                                      |
| ACCIONES ESPECÍFICAS REQUERIDAS                                      |
|                                                                      |
| =========================================                            |
|                                                                      |
| 1\. \[ACCIÓN ESPECÍFICA 1\]                                          |
|                                                                      |
| 2\. \[ACCIÓN ESPECÍFICA 2\]                                          |
|                                                                      |
| 3\. \[ACCIÓN ESPECÍFICA 3\]                                          |
|                                                                      |
| CONDICIONES ESPECÍFICAS                                              |
|                                                                      |
| =========================================                            |
|                                                                      |
| IPs autorizadas: \[LISTA DE IPs\]                                    |
|                                                                      |
| Roles autorizados: \[LISTA DE ROLES\]                                |
|                                                                      |
| Horarios permitidos: \[HORARIOS\]                                    |
|                                                                      |
| Otras condiciones: \[ESPECIFICAR\]                                   |
|                                                                      |
| PLAN DE MITIGACIÓN DE RIESGOS                                        |
|                                                                      |
| =========================================                            |
|                                                                      |
| \[CONTROLES ADICIONALES IMPLEMENTADOS\]                              |
|                                                                      |
| APROBACIONES CAB                                                     |
|                                                                      |
| =========================================                            |
|                                                                      |
| Responsable de Sistemas: \[NOMBRE\] - \[FECHA\]                      |
|                                                                      |
| IMPLEMENTACIÓN (A completar por CCOE)                                |
|                                                                      |
| =========================================                            |
|                                                                      |
| Implementado por: \[NOMBRE\]                                         |
|                                                                      |
| Fecha/hora: \[YYYY-MM-DD HH:MM\]                                     |
|                                                                      |
| ID de SCP creada: \[POLICY-ID\]                                      |
|                                                                      |
| Configuración de alertas: \[COMPLETADO/PENDIENTE\]                   |
+======================================================================+
