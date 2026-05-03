**Acuerdo de Uso Excepcional de Access Keys en AWS**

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

[1. Objeto y alcance [4](#objeto-y-alcance)](#objeto-y-alcance)

[1.1. Vigencia y caducidad
[4](#vigencia-y-caducidad)](#vigencia-y-caducidad)

[1.2. Partes y roles [4](#partes-y-roles)](#partes-y-roles)

[2. Condiciones de uso [5](#condiciones-de-uso)](#condiciones-de-uso)

[2.1. Controles mínimos obligatorios
[5](#controles-mínimos-obligatorios)](#controles-mínimos-obligatorios)

[2.2. Uso permitido [5](#uso-permitido)](#uso-permitido)

[2.3. Uso prohibido [5](#uso-prohibido)](#uso-prohibido)

[3. Gestión de Riesgos y Seguridad
[6](#gestión-de-riesgos-y-seguridad)](#gestión-de-riesgos-y-seguridad)

[3.1. Riesgos aceptados [6](#riesgos-aceptados)](#riesgos-aceptados)

[3.2. Custodia y distribución
[6](#custodia-y-distribución)](#custodia-y-distribución)

[3.3. Rotación y revisión
[6](#rotación-y-revisión)](#rotación-y-revisión)

[3.4. Auditoría y alertas
[6](#auditoría-y-alertas)](#auditoría-y-alertas)

[3.5. Incidentes y remediación
[7](#incidentes-y-remediación)](#incidentes-y-remediación)

[4. Declaración y aceptación
[8](#declaración-y-aceptación)](#declaración-y-aceptación)

[4.1. Declaración del solicitante
[8](#declaración-del-solicitante)](#declaración-del-solicitante)

[4.2. Aceptación y firmas
[8](#aceptación-y-firmas)](#aceptación-y-firmas)

# Objeto y alcance

Este acuerdo regula el uso excepcional, temporal y controlado de Access
Keys de AWS en integraciones donde no sea posible la federación/roles,
definiendo responsabilidades, riesgos aceptados y controles mínimos
obligatorios para su emisión y operación segura. Aplica a aplicaciones y
procesos en el ámbito corporativo definido por la organización,
cubriendo la solicitud, aprobación, custodia, uso, rotación, auditoría y
revocación de las claves.

## Vigencia y caducidad

La vigencia de cada excepción será la mínima imprescindible, con un
máximo recomendado de 30 días y caducidad técnica forzada mediante
condición de fecha en la política para impedir usos fuera de la ventana
aprobada.

## Partes y roles

- **Solicitante/Jefe de proyecto:** asume la responsabilidad funcional
  del caso de uso, la veracidad de la justificación y el cumplimiento
  del acuerdo durante toda la vigencia.

- **Equipo técnico de proyecto:** gestiona la creación, custodia segura,
  rotación y revocación de las claves, así como la instrumentación de
  los controles técnicos y auditoría por parte de la aplicación.

- CCoE/Seguridad: evalúa elegibilidad, mínimo privilegio, logging y
  monitoreo, aprueba la excepción y verifica evidencias de control y
  trazabilidad.

# Condiciones de uso

## Controles mínimos obligatorios

- **Mínimo privilegio:** limitar acciones y recursos (ARNs) a lo
  estrictamente necesario y validar políticas antes de emisión;
  complementar con una permission boundary como "techo" para impedir
  ampliaciones no autorizadas.\[3\]\[1\]

- **Segmentación por red y región:** exigir allowlist de IP
  corporativas, preferir VPC endpoints y denegar fuera de regiones
  aprobadas en políticas y/o SCPs.

- **Transporte seguro:** forzar HTTPS/TLS en políticas aplicables y
  reforzar en servicios que lo permitan mediante políticas del recurso.

## Uso permitido

El uso permitido queda limitado al caso de uso aprobado, a los
servicios, acciones y recursos expresamente autorizados, dentro de las
regiones, orígenes de red y ventanas temporales establecidas en este
acuerdo y en las políticas adjuntas. Queda prohibido cualquier uso fuera
de alcance, incluidos accesos a servicios o ARNs no autorizados, y se
bloqueará mediante políticas de identidad, boundaries, endpoint policies
y/o SCPs.

## Uso prohibido

Se prohíbe utilizar Access Keys con cuentas root (por defecto),
compartirlas con terceros no autorizados, incluirlas en código o
ficheros en claro y desactivar controles de logging o alertas asociadas
al monitoreo de su uso. También se prohíbe invocaciones desde redes no
aprobadas, fuera de regiones autorizadas o más allá de la fecha de
caducidad técnica, quedando dichos intentos sujetos a bloqueo y
eliminación de la key comprometida.

# Gestión de Riesgos y Seguridad

## Riesgos aceptados

El uso de Access Keys conlleva riesgos de suplantación de identidad,
abuso de privilegios, cargos económicos no previstos y exposición de
datos si las claves se filtran o son robadas, dada su naturaleza de
credenciales de larga duración. La antigüedad y falta de rotación
incrementan significativamente la probabilidad e impacto de incidente,
por lo que se exige rotación periódica y caducidad técnica para mitigar
dichos riesgos.

## Custodia y distribución

Las claves deberán almacenarse exclusivamente en servicios de secretos
gestionados (por ejemplo, Secrets Manager/Key Vault), con control de
acceso, auditoría y segregación de entornos; queda prohibido el hardcode
y el almacenamiento en texto claro. La entrega de credenciales se
realizará por canales autorizados y registrados, manteniendo
trazabilidad de quién accede y cuándo, y evitando su exposición en
repositorios, tickets o mensajería sin cifrado.

## Rotación y revisión

Se exigirá rotación automática o programada acorde al umbral aprobado,
preferentemente ≤30 días, con verificación continua vía AWS Config y
remediación controlada para claves vencidas. Adicionalmente, se
realizarán revisiones periódicas de permisos efectivos y últimos accesos
para ajustar políticas al mínimo privilegio real observado.

## Auditoría y alertas

Se incorporan herramientas como de CloudTrail con retención suficiente y
alertas ante eventos críticos (Create/Update/DeleteAccessKey, llamadas
fuera de IP/Región, accesos denegados) para facilitar detección temprana
y respuesta. Se mantendrá GuardDuty habilitado para identificar
credenciales potencialmente comprometidas y se integrarán hallazgos en
el flujo de seguridad operativo.

## Incidentes y remediación

Ante sospecha de compromiso, o uso indebido se procederá a la
desactivación inmediata de las claves afectadas, investigación en
CloudTrail, rotación y remediación conforme al playbook de seguridad,
incluyendo comunicación y evidencias de cierre. Los responsables
funcional y técnico de la aplicación asumirán la coordinación con
Seguridad/CCoE y la implementación de medidas preventivas para evitar
recurrencia.

# Declaración y aceptación

## Declaración del solicitante

El solicitante reconoce haber evaluado alternativas más seguras
(roles/federación/credenciales temporales) y acepta que el uso de Access
Keys es una medida excepcional, temporal y condicionada al cumplimiento
íntegro de este acuerdo y de los controles establecidos. El solicitante
se compromete a mantener la aplicación endurecida, actualizada y a no
transferir ni reutilizar las claves fuera del alcance autorizado,
asumiendo las consecuencias por uso o abuso de servicios cloud derivado
de su custodia.

## Aceptación y firmas

Al firmar, las partes declaran conocer y aceptar responsabilidades,
riesgos y controles descritos, y autorizan la emisión/uso de Access Keys
dentro del alcance y vigencia definidos, con sujeción a auditoría,
rotación y revocación en cualquier momento por motivos de seguridad o
incumplimiento. La aceptación implica conformidad con bloqueos técnicos
(condiciones de red, región, fecha y transporte seguro) y con la
supervisión continua mediante las capacidades de auditoría y detección
implementadas.

+-----------------------------------------------------------+
| SOLICITUD                                                 |
+:===========================:+============================:+
| **Fecha del acuerdo:**      | \[YYYY-MM-DD\]              |
+-----------------------------+-----------------------------+
| **Solicitante:**            | \[Nombre\] - \[Cargo\]      |
+-----------------------------+-----------------------------+
| **ID de la cuenta AWS:**    |                             |
+-----------------------------+-----------------------------+
| **Nombre de la cuenta:**    |                             |
+-----------------------------+-----------------------------+
| **Nombre del proyecto:**    |                             |
+-----------------------------+-----------------------------+

  ---------------------------------------------------------
  JUSTIFICACIÓN
  ---------------------------------------------------------
  \[Descripción de la necesidad\]

  ---------------------------------------------------------

> Esta solicitud deberá ser firmada electrónicamente por el solicitante,
> como garantía de autenticidad y conformidad con las condiciones
> establecidas en este documento
