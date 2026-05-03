![Patrón de fondo El contenido generado por IA puede ser
incorrecto.](media/image1.png){width="8.269444444444444in"
height="11.727777777777778in"}

**Registro de Excepciones de Vulnerabilidades en Imágenes Docker**

Ficha de control documental

+-----------------------------------------------------------------+
| Información del documento                                       |
+==========================+======================================+
| **Versión**              | 1.0                                  |
+--------------------------+--------------------------------------+
| **Clasificación**        | Uso Interno                          |
+--------------------------+--------------------------------------+
| **Autor/es**             | Administrador                        |
+--------------------------+--------------------------------------+

+-------------------------------------------------------------------------+
| Registro de cambios                                                     |
+:==============:+:==============:+:==============:+:====================:+
| **Versión**    | **Fecha**      | **Autor**      | **Descripción**      |
+----------------+----------------+----------------+----------------------+
| 1.0            | 22/10/2025     | Cristian       | Primera versión del  |
|                |                | Cabrejas       | documento            |
|                |                | Julián         |                      |
+----------------+----------------+----------------+----------------------+
|                |                |                |                      |
+----------------+----------------+----------------+----------------------+
|                |                |                |                      |
+----------------+----------------+----------------+----------------------+
|                |                |                |                      |
+----------------+----------------+----------------+----------------------+

+-------------------------------------------------------------------+
| Control de revisiones                                             |
+:==============:+:==============:+:==============:+:==============:+
| **Fecha**      | **Revisado     | **Área**       | **Próxima      |
|                | por**          |                | revisión**     |
+----------------+----------------+----------------+----------------+
|                |                |                |                |
+----------------+----------------+----------------+----------------+
|                |                |                |                |
+----------------+----------------+----------------+----------------+
|                |                |                |                |
+----------------+----------------+----------------+----------------+
|                |                |                |                |
+----------------+----------------+----------------+----------------+

+-----------------------------------------------------------+
| Distribución                                              |
+:=================:+:=================:+:=================:+
| **Nombre**        | **Área**          | **Entidad**       |
+-------------------+-------------------+-------------------+
|                   |                   |                   |
+-------------------+-------------------+-------------------+
|                   |                   |                   |
+-------------------+-------------------+-------------------+
|                   |                   |                   |
+-------------------+-------------------+-------------------+
|                   |                   |                   |
+-------------------+-------------------+-------------------+

Contenido

1\. Introducción [4](#introducción)

2\. Criterios para una excepción [5](#criterios-para-una-excepción)

3\. Estructura del registro [6](#estructura-del-registro)

4\. Registro de excepciones [7](#registro-de-excepciones)

# Introducción

Este documento sirve como registro oficial para documentar y rastrear
las excepciones aprobadas para vulnerabilidades de seguridad detectadas
en imágenes Docker utilizadas en la infraestructura de AWS (ECS y
Lambdas con contenedores). Estas excepciones se aplican solo cuando una
vulnerabilidad de nivel \"high\" o \"critical\" no puede resolverse
inmediatamente, pero el despliegue debe continuar por razones operativas
o técnicas.

El propósito es:

- Mantener un historial auditable de las decisiones tomadas.

- Asegurar que las excepciones sean temporales y se revisen
  periódicamente.

- Documentar los riesgos asumidos y las medidas de mitigación
  implementadas.

# Criterios para una excepción

- La vulnerabilidad debe ser evaluada por el CCoE.

- Se requiere aprobación de al menos un miembro del equipo.

- Se llevarán revisiones periódicas para solventar la vulnerabilidad.

- Si la vulnerabilidad se resuelve, la entrada debe actualizarse con el
  estado \"Resuelta\" y la fecha correspondiente.

# Estructura del registro

El registro se mantiene en una tabla para facilitar la consulta y el
seguimiento. Cada fila representa una excepción única. Los campos
incluyen:

- **ID Vulnerabilidad**: CVE o identificador del escáner (e.g.,
  CVE-2023-12345).

- **Descripción**: Breve explicación de la vulnerabilidad.

- **Criticidad**: Critical, high.

- **Medidas de Contención**: Acciones de mitigación implementadas (e.g.,
  firewalls, monitoreo adicional).

- **Riesgos Asumidos**: Posibles consecuencias si se explota la
  vulnerabilidad.

- **Fecha de Excepción**: Cuándo se aprobó la excepción.

- **Motivo de Excepción**: Justificación detallada.

- **Responsable**: Persona o equipo que aprobó.

- **Estado**: Activa, En Revisión, Resuelta.

- **Fecha de Resolución**: (Si aplica) Cuándo se resolvió.

# 

# Registro de excepciones

+----------------+----------------+------------+--------------+-------------------+-----------------+-----------------------------------+-----------------+-------------+---------------+
| ID             | Descripcion    | Criticidad | Medidas de   | Riesgos Asumidos  | Fecha de        | Motivo de Excepcion               | Responsable     | Estado      | Fecha de      |
| Vulnerabilidad |                |            | Contencion   |                   | Excepcion       |                                   |                 |             | Resolucion    |
+:===============+:===============+:===========+:=============+:========+:========+:=======+:=======+:================+:================+:=======+:=======+:=====+:=====+:======+:======+
| CVE-2025-59375 |  La            |  High      |  -Límites de |  Si un atacante   |  23/10/2025     |  La versión de Redhat utilizada   |                 |  Activa     |               |
|                | vulnerabilidad |            | recursos     | consigue explotar |                 | no dispone de un parche para la   |                 |             |               |
|                | CVE-2025-59375 |            | para la      | la vulnerabilidad |                 | vulnerabilidad                    |                 |             |               |
|                | afecta a la    |            | tarea de ECS | puede provocar un |                 | (openjdk17-1.23-6.1758133908)     |                 |             |               |
|                | biblioteca     |            |              | agotamiento de    |                 |                                   |                 |             |               |
|                | libexpat (un   |            | -Privilegios | recursos          |                 |                                   |                 |             |               |
|                | parser XML) en |            | mínimos      |                   |                 |                                   |                 |             |               |
|                | versiones      |            |              |                   |                 |                                   |                 |             |               |
|                | anteriores a   |            | -WAF         |                   |                 |                                   |                 |             |               |
|                | 2.7.2. Se      |            |              |                   |                 |                                   |                 |             |               |
|                | trata de un    |            |              |                   |                 |                                   |                 |             |               |
|                | problema de    |            |              |                   |                 |                                   |                 |             |               |
|                | asignación de  |            |              |                   |                 |                                   |                 |             |               |
|                | memoria        |            |              |                   |                 |                                   |                 |             |               |
|                | dinámica       |            |              |                   |                 |                                   |                 |             |               |
|                | excesiva, que  |            |              |                   |                 |                                   |                 |             |               |
|                | permite a un   |            |              |                   |                 |                                   |                 |             |               |
|                | atacante       |            |              |                   |                 |                                   |                 |             |               |
|                | provocar un    |            |              |                   |                 |                                   |                 |             |               |
|                | agotamiento de |            |              |                   |                 |                                   |                 |             |               |
|                | recursos (DoS) |            |              |                   |                 |                                   |                 |             |               |
|                | al enviar un   |            |              |                   |                 |                                   |                 |             |               |
|                | documento XML  |            |              |                   |                 |                                   |                 |             |               |
|                | pequeño y      |            |              |                   |                 |                                   |                 |             |               |
|                | malicioso para |            |              |                   |                 |                                   |                 |             |               |
|                | su análisis    |            |              |                   |                 |                                   |                 |             |               |
+----------------+----------------+------------+--------------+-------------------+-----------------+-----------------------------------+-----------------+-------------+---------------+
|                |                |            |              |                   |                 |                                   |                 |             |               |
+----------------+----------------+------------+--------------+-------------------+-----------------+-----------------------------------+-----------------+-------------+---------------+
|                |                |            |              |                   |                 |                                   |                 |             |               |
+----------------+----------------+------------+--------------+-------------------+-----------------+-----------------------------------+-----------------+-------------+---------------+
|                |                |            |              |                   |                 |                                   |                 |             |               |
+----------------+----------------+------------+--------------+---------+---------+--------+--------+-----------------+-----------------+--------+--------+------+------+-------+-------+
|                |                |            |                        |                  |                          |                          |               |              |       |
+----------------+----------------+------------+------------------------+------------------+--------------------------+--------------------------+---------------+--------------+-------+
|                |                |            |                        |                  |                          |                          |               |              |       |
+----------------+----------------+------------+------------------------+------------------+--------------------------+--------------------------+---------------+--------------+-------+
|                |                |            |                        |                  |                          |                          |               |              |       |
+----------------+----------------+------------+------------------------+------------------+--------------------------+--------------------------+---------------+--------------+-------+
|                |                |            |                        |                  |                          |                          |               |              |       |
+----------------+----------------+------------+------------------------+------------------+--------------------------+--------------------------+---------------+--------------+-------+
|                |                |            |                        |                  |                          |                          |               |              |       |
+----------------+----------------+------------+------------------------+------------------+--------------------------+--------------------------+---------------+--------------+-------+
|                |                |            |                        |                  |                          |                          |               |              |       |
+----------------+----------------+------------+------------------------+------------------+--------------------------+--------------------------+---------------+--------------+-------+
|                |                |            |                        |                  |                          |                          |               |              |       |
+----------------+----------------+------------+------------------------+------------------+--------------------------+--------------------------+---------------+--------------+-------+
|                |                |            |                        |                  |                          |                          |               |              |       |
+----------------+----------------+------------+------------------------+------------------+--------------------------+--------------------------+---------------+--------------+-------+
