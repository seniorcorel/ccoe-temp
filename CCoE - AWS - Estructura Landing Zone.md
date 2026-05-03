**Estructura de la Landing Zone de España**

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
| 1.0                | 31/03/2026         | David Madorrán     | Primera versión del documento  |
|                    |                    | Torralba           |                                |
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

1\. Introducción [5](#introducción)

2\. Estructura General [6](#estructura-general)

2.1. Cuenta Root -- EMEAPayer796 [8](#cuenta-root-emeapayer796)

3\. Preproduction [9](#preproduction)

3.1. SCPs aplicadas [9](#scps-aplicadas)

4\. Production [10](#production)

4.1. SCPs aplicadas [10](#scps-aplicadas-1)

5\. Decomissioning [11](#decomissioning)

5.1. SCPs aplicadas [11](#scps-aplicadas-2)

6\. Deuda Técnica [12](#deuda-técnica)

6.1. SCPs aplicadas [12](#scps-aplicadas-3)

7\. Forensics [13](#forensics)

7.1. SCPs aplicadas [13](#scps-aplicadas-4)

8\. Infraestructura [14](#infraestructura)

8.1. SCPs aplicadas [14](#scps-aplicadas-5)

8.2. Aft [14](#aft)

8.3. Backup [15](#backup)

8.4. backup-onprem [15](#backup-onprem)

8.5. breakglass [15](#breakglass)

8.6. DevOps [15](#devops)

8.7. Marketplace [16](#marketplace)

8.8. Monitoring [16](#monitoring)

8.9. Networking [16](#networking)

9\. Sandbox [17](#sandbox)

9.1. SCPs aplicadas [17](#scps-aplicadas-6)

9.2. Ccoe-lab [17](#ccoe-lab)

10\. Security [18](#security)

10.1. SCPs aplicadas [18](#scps-aplicadas-7)

10.2. Audit [18](#audit)

10.3. Log Archive [19](#log-archive)

# Introducción

El presente documento tiene como propósito describir la estructura
actual de las cuentas de la Landing Zone de España en el servicio AWS
Organizations. Las cuentas se organizan mediante Unidades Organizativas
(OUs) que agrupan las cuentas según criterios funcionales, de entorno o
de responsabilidad. Cada OU cuenta con sus propias cuentas asociadas y
aplica un conjunto de Service Control Policies (SCPs) a nivel de OU, las
cuales pueden diferir entre unas y otras en función de los requisitos de
seguridad, cumplimiento y gobernanza de cada área.

# Estructura General

La Landing Zone de España (LZ a partir de ahora) en AWS Organizations
está estructurada alrededor de un modelo jerárquico basado en Unidades
Organizativas (Organizational Units -- OUs).

Esta organización agrupa las cuentas AWS de forma lógica en OUs según
criterios como entorno (producción, preproducción o sandbox) y unidad
funcional. En el caso de la LZ de España no hay OUs anidadas, todas las
OUs se encuentran al mismo nivel organizativo que la cuenta root de la
organización.

A nivel de OU se aplican Service Control Policies (SCPs) específicas que
definen los límites de permisos y comportamientos permitidos para todas
las cuentas que cuelgan de ella. Estas políticas no son necesariamente
iguales en todas las OUs: cada una puede tener un conjunto de SCPs
adaptado a sus necesidades particulares de seguridad, gobernanza,
restricciones regionales o requisitos regulatorios.

Este enfoque permite mantener un control centralizado y homogéneo en
aspectos críticos (como denegación de regiones no permitidas, bloqueo de
servicios de alto riesgo o imposición de etiquetado obligatorio), al
mismo tiempo que se otorga flexibilidad a las distintas áreas para
operar con las restricciones mínimas necesarias según su contexto.

A continuación, se muestra la estructura actual de la LZ de España con
sus cuentas (excepto las cuentas pertenecientes a proyectos, debido a su
número elevado de cuentas):

![](media/image1.png){width="5.754417104111986in"
height="8.373611111111112in"}

## Cuenta Root -- EMEAPayer796

Una Cuenta Root (también conocida como cuenta de facturación o
Management/Payer Account) es la cuenta raíz de la organización en AWS
Organizations. Es la única cuenta que recibe y gestiona la factura
consolidada de todos los servicios consumidos por el conjunto de cuentas
miembro de la organización.

Desde esta cuenta se centralizan aspectos clave de la gobernanza
financiera, como la aplicación de descuentos por volumen (Reserved
Instances, Savings Plans...); la visualización y análisis del coste
global y la definición de políticas de pago y límites de gasto a nivel
organizativo.

En la mayoría de las organizaciones AWS, la cuenta Payer concentra
también la administración principal de la organización: creación y
eliminación de cuentas, gestión de políticas (SCPs, Tag Policies, Backup
Policies...), delegación de roles y, en general, el control centralizado
de la estructura.

Sin embargo, en la LZ de España la cuenta Payer se configura de forma
distinta, se ha optado por delegar de manera intencionada varias de
estas funciones de administración y gobernanza a otras cuentas
especializadas dentro de la propia organización. De esta forma, se
reduce la superficie de riesgo asociada a la cuenta raíz, se mejora la
separación de responsabilidades y se facilita la operativa diaria sin
depender continuamente de credenciales de alto privilegio en la cuenta
Payer.

Actualmente las funciones que realiza la cuenta EMEAPayer796 son las
siguientes:

- Administra el acceso (mediante IAM Identity Center) a ella misma
  mediante permission sets específicos a ella.

- Administra de forma global todos los aspectos financieros de la
  organización.

- Comparte datos financieros a herramientas de control de costes.

- Gestión de políticas (SCPs y Tag Policies).

- Gestíon de los servicios de Control Tower y AWS Organizations

# Preproduction

Es la OU destinada a alojar los entornos que simulan el comportamiento
de producción, pero que aún no están expuestos a usuarios finales
reales. Su objetivo principal es servir como capa intermedia entre
desarrollo y Producción, permitiendo:

- Realizar pruebas de rendimiento y de carga.

- Validar cambios de infraestructura, configuraciones y despliegues
  antes de pasar a producción.

- Minimizar riesgos al detectar problemas en un entorno lo más parecido
  posible a producción.

En estas cuentas se utilizan datos anónimos o no reales y tiene
despliegues automáticos mediante CI/CD.

Las cuentas que componen esta OU serán descritas en un documento
independiente a este.

## SCPs aplicadas

Esta OU tiene aplicadas las siguientes SCPs:

- Prioridad alta 1

- Prioridad alta 2

- Prioridad media 2

- Prioridad media 3

- Prioridad media 5

# Production

En esta OU residen las cuentas que soportan las aplicaciones que están
en funcionamiento real y son consumidas por usuarios finales o clientes.
Su objetivo es garantizar la máxima estabilidad, disponibilidad,
seguridad y cumplimiento normativo.

En estas cuentas al albergar el producto final, contienen datos reales y
todos los despliegues se realizan mediante aprobación manual.

Las cuentas que componen esta OU serán descritas en un documento
independiente a este.

## SCPs aplicadas

Esta OU tiene aplicadas las siguientes SCPs:

- Prioridad alta 1

- Prioridad alta 2

- Prioridad media 1

- Prioridad media 2

- Prioridad media 3

- Prioridad media 4

- Prioridad media 5

##  

# Decomissioning

Todas las cuentas que vayan a ser cerradas o hayan sido cerradas deberán
ser trasladadas a la OU de Decomissioning. El objetivo de esta OU es
contener aquellas cuentas que hayan sido cerradas durante el tiempo que
AWS las mantiene inactivas hasta que son eliminadas definitivamente. Una
cuenta que ha sido cerrada solamente genera gasto hasta el día que fue
cerrada y por lo tanto producirá una factura correspondiente al mes en
el que fue cerrada pero sólo conteniendo los gastos incurridos en los
días activos.

## SCPs aplicadas

Esta OU tiene aplicadas las siguientes SCPs:

- SCP Decomissioning

# Deuda Técnica

Esta OU se utiliza para albergar aquellas cuentas cuya calidad (en
ciertos aspectos como por ejemplo seguridad o que no ha sido
administrada inicialmente por el CCoE) no pueda ser asegurada. Esto
incluye cuentas que hayan sido heredadas de la antigua LZ. Estas cuentas
se encuentran totalmente aisladas del resto de cuentas de la LZ debido a
las siguientes medidas:

- [SCPs restrictivas a nivel de OU]{.underline}: Se aplican SCPs más
  estrictas que las de otras OUs que deniegan acciones de alto riesgo o
  que podrían propagar problemas.

- [Aislamiento de red]{.underline}: Las cuentas en esta OU tienen las
  VPCs desconectadas del Transit Gateway central / hub de la cuenta
  Networking.

- [Aislamiento de servicios compartidos]{.underline}: Otros servicios
  compartidos también son restringidos a estas cuentas.

## SCPs aplicadas

Esta OU tiene aplicadas las siguientes SCPs:

- Prioridad alta 1

- Prioridad alta 2

# Forensics

Su propósito principal es proporcionar un entorno aislado, controlado y
altamente restringido donde se lleva a cabo la recolección, examen,
análisis y reporting de evidencias tras un incidente de seguridad (tras
el que la cuenta/s afectada/s serán movidas a su interior), sin
contaminar ni comprometer el resto de la organización.

## SCPs aplicadas

Esta OU tiene aplicadas las siguientes SCPs:

- SCP Forensics

# Infraestructura

Esta OU contiene todas las cuentas que poseen servicios delegados de la
cuenta root y los servicios centralizados que luego serán compartidos al
resto de cuentas de la organización.

A continuación, se describirán todas las cuentas en su interior y que
función desempeñan:

![](media/image2.png){width="5.427083333333333in"
height="2.1979166666666665in"}

## SCPs aplicadas

Esta OU tiene aplicadas las siguientes SCPs:

- Prioridad alta 1

- Prioridad alta 2

## Aft

En esta cuenta se albergan todos los servicios y procesos de la
herramienta AFT, estos servicios incluyen CodePipelines, DynamoDB, S3,
Lambda...

AFT (Account Factory for Terraform), a grandes rasgos, es una solución
oficial de AWS integrada con AWS Control Tower que automatiza la
creación y personalización de cuentas AWS en entornos multi-cuenta de
forma gobernada y repetible utilizando Terraform.

## Backup

La cuenta Backup contiene de forma centralizada el servicio AWS Backup,
para recibir los Backups realizados en el resto de cuentas y
almacenarlos de manera centralizada. Para más información sobre los
Backups, consultar la documentación de AFT.

## backup-onprem

La cuenta backup-onprem (137097288561) es utilizada para albergar los
Backups procedentes de los servicios OnPrem (en premisas de AST).

## breakglass

La única función de la cuenta breakglass (828681843564) es dar acceso a
la LZ (mediante un usuario IAM albergado en ella) en el caso excepcional
de que las formas usuales de acceso hayan fallado y sea necesario
realizar las acciones relevantes al caso.

## DevOps

El objetivo de esta cuenta es albergar todos los servicios y
herramientas relacionados con las funciones usuales de DevOps, como por
ejemplo despliegues. Esta cuenta tiene los siguientes
servicios/herramientas:

- [Repositorios ECR]{.underline}: Estos repositorios poseen en su
  interior las imágenes que los runners de bitbucket utilizan para
  ejecutar las pipelines. Estas imágenes son controladas por el CCoE
  para que cumplan con los estándares de seguridad y proveer a las
  pipelines con funciones prediseñadas para estandarizar los
  despliegues.

- [EKS]{.underline}: Existe un clúster EKS (Kubernetes), que provee los
  runners que realizan las pipelines de Bitbucket. Además, también posee
  un stack de monitorización dedicado con programas como Prometheus o
  Grafana que recopila diversa información como por ejemplo el estado de
  las pipelines de Bitbucket.

- [Lambdas]{.underline}: Hay varias lambdas con diferentes funciones
  como por ejemplo realizar el ciclo de actualización y verificación de
  las imágenes que se utilizan en las pipelines.

## Marketplace

La cuenta Marketplace es configurada para gestionar de forma
centralizada y controlada todas las suscripciones, compras y despliegues
de productos de terceros disponibles en AWS Marketplace. Su propósito
principal es servir como punto único de control para el consumo de
software, datos, servicios gestionados, AMI, contenedores o soluciones
de partners (ISVs) en Marketplace.

## Monitoring

La cuenta Monitoring está dedicada específicamente a centralizar la
observabilidad, monitoreo y alertas de toda la organización. Actúa como
un hub unificado donde se agregan, visualizan y gestionan métricas,
logs, dashboards, alarmas y datos de telemetría provenientes de todas
las demás cuentas miembro, sin necesidad de acceder directamente a cada
una de ellas. Esta funcionalidad es aportada por el servicio de OAM
Sink, el cual, mediante Sink Policies y links hacia cada cuenta, permite
configurar que datos son transmitidos desde la cuenta original hacia
Monitoring.

## Networking

La cuenta Networking se utiliza para albergar y gestionar de forma
centralizada los recursos de conectividad y routing de toda la
organización. Funciona como hub central de red (hub-and-spoke) que
facilita la comunicación segura, controlada y escalable entre cuentas,
entornos on-premises, internet y otros servicios AWS, evitando que cada
cuenta gestione su propia conectividad de forma aislada y descontrolada.
Los recursos/servicios que se hayan en la cuenta son los siguientes:

- [AWS Transit Gateway]{.underline}: el \"hub\" principal (en el modelo
  hub-and-spoke) para enrutar tráfico entre VPCs, Direct Connect, VPN,
  peering, etc.

- [VPC Endpoints]{.underline}: Para acceso privado a servicios AWS.

- [NAT Gateways]{.underline}: Para salida a internet controlada.

- [VPNs]{.underline}: Las VPNs que se monten en esta LZ son creadas en
  esta cuenta.

- [Direct Connect]{.underline}: Este servicio permite realizar una
  conexión directa y privada entre la nube y entornos privados. La
  conexión entre la LZ y los entornos on-premise de AST se realiza a
  través de este servicio en esta cuenta.

# Sandbox

El propósito general de la OU de Sandbox es albergar cuentas dedicadas a
entornos de experimentación, aprendizaje, pruebas rápidas y pruebas de
concepto (POCs), donde los usuarios (desarrolladores, ingenieros,
arquitectos, etc.) pueden probar servicios AWS nuevos, arquitecturas
innovadoras, herramientas o configuraciones sin riesgo para el resto del
entorno productivo o regulado.

Actualmente, esta OU solamente contiene una cuenta dedicada a pruebas
del CCoE.

## SCPs aplicadas

Esta OU tiene aplicadas las siguientes SCPs:

- Prioridad alta 1

- Prioridad alta 2

- Prioridad media 4

## Ccoe-lab

Esta cuenta es utilizada por el CCoE para tener un entorno semejante al
de los proyectos en los que poder hacer pruebas de despliegues, nuevos
recursos/servicios, pruebas de carga... Sin riesgo de "contaminar" o
producir errores al resto de cuentas.

Actualmente la cuenta ccoe-lab tiene aplicadas las mismas SCPs que las
cuentas de Preproducción, con el objetivo de reproducir una cuenta usual
para realizar las pruebas.

# Security

El propósito principal de la OU de Security es agrupar de forma
centralizada todas las cuentas y servicios relacionados con seguridad,
gobernanza, monitoreo de amenazas, cumplimiento y auditoría, actuando
como el núcleo de las operaciones de seguridad de toda la organización.

## SCPs aplicadas

Esta OU tiene aplicadas las siguientes SCPs:

- Prioridad alta 1

- Prioridad alta 2

## Audit

Esta cuenta está diseñada para centralizar las actividades de auditoría,
cumplimiento normativo, revisión de seguridad y acceso de solo
lectura/escritura controlado a toda la organización. Su propósito
principal es servir como punto único y seguro desde donde los equipos de
seguridad, cumplimiento, auditores internos/externos y administradores
de riesgos pueden realizar revisiones exhaustivas, inspecciones y
monitoreo sin necesidad de acceder directamente a cuentas. La cuenta
Audit posee los siguientes servicios/recursos:

- [Servicio IAM Identity Center]{.underline}: Esta cuenta controla de
  manera centralizada todo el acceso al resto de cuentas de la LZ
  mediante SSO. La implementación actual de este control es a través de
  Terraform (en dónde se realizan la definición y asignación de los
  permisos) y Azure EntraID (en dónde se realiza la administración de
  usuarios y grupos).

- [Security Hub]{.underline}: Agrega, organiza y prioriza los findings
  de seguridad de la LZ, proporcionando una visión consolidada del
  estado de seguridad y cumplimiento de toda la organización.

- [GuardDuty]{.underline}: Es un servicio de detección de amenazas
  inteligente y gestionado por AWS que monitorea de forma continua los
  entornos en busca de actividad maliciosa o anómala. Cuando detecta
  algo sospechoso (por ejemplo, accesos desde IPs maliciosas, escalada
  de privilegios inusual, comunicación con dominios C2, malware en S3, o
  secuencias de ataque avanzadas), genera findings detallados con
  severidad, contexto, evidencia y recomendaciones de remediación.

## Log Archive

La cuenta Log Archive actúa como repositorio centralizado y seguro para
el almacenamiento a largo plazo de logs de toda la organización.
Destacan los logs centralizados de CloudTrail y los VPC Flow Logs que
capturan información detallada sobre el tráfico IP entrante y saliente
que pasa por las interfaces de red en las VPCs. Todos estos logs son
almacenados en S3 para mantener alta durabilidad.
