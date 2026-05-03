**Repositorio de backups on-premise en cuenta dedicada AWS**

Modelo de provisión para necesidades de almacenamiento de copias de
seguridad de sistemas on-premise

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

1\. Introducción [4](#introducción)

2\. Cuenta dedicada para backups on-premise
[5](#cuenta-dedicada-para-backups-on-premise)

3\. Ventajas del modelo adoptado [6](#ventajas-del-modelo-adoptado)

3.1. Separación de responsabilidades
[6](#separación-de-responsabilidades)

3.2. Escalabilidad del modelo [6](#escalabilidad-del-modelo)

3.3. Gobierno y control de seguridad
[6](#gobierno-y-control-de-seguridad)

3.4. Gestión y trazabilidad de costes
[7](#gestión-y-trazabilidad-de-costes)

4\. Modelo de provisión de infraestructura
[8](#modelo-de-provisión-de-infraestructura)

5\. Modelo de acceso y consideraciones de integración
[9](#modelo-de-acceso-y-consideraciones-de-integración)

5.1. Modelo de autenticación preferente
[9](#modelo-de-autenticación-preferente)

5.2. Limitaciones de integración con herramientas de backup
[9](#limitaciones-de-integración-con-herramientas-de-backup)

5.3. Excepción aplicada al modelo de provisión de infraestructura
[10](#excepción-aplicada-al-modelo-de-provisión-de-infraestructura)

6\. Consideraciones de seguridad [11](#consideraciones-de-seguridad)

7\. Conclusión [12](#conclusión)

# Introducción

Se ha definido un modelo de provisión que permita dar respuesta a las
necesidades de almacenamiento de copias de seguridad generadas por
sistemas desplegados en infraestructura on-premise.

El objetivo de este modelo es evitar la proliferación de soluciones
ad-hoc por aplicación y establecer un patrón reutilizable que permita a
distintos equipos almacenar backups en AWS sin comprometer el modelo de
gobierno, seguridad y escalabilidad definido por el CCoE.

Para ello, se ha creado una **cuenta dedicada en AWS orientada
específicamente al almacenamiento de backups procedentes de entornos
on-premise**.

Esta cuenta actúa como repositorio centralizado de almacenamiento,
manteniendo al mismo tiempo la separación organizativa y operativa entre
los servicios cloud y los sistemas on-premise.

# Cuenta dedicada para backups on-premise

Se ha habilitado una cuenta específica denominada **backups-onprem**,
cuyo propósito exclusivo es alojar repositorios de backup procedentes de
sistemas que se ejecutan fuera de la infraestructura cloud corporativa.

El uso de una cuenta dedicada permite aplicar controles específicos y
establecer un marco homogéneo para todas las futuras integraciones de
backups on-premise.

En este modelo:

- Los **equipos responsables de cada aplicación** continúan siendo
  responsables de:

  - Generación del backup.

  - Integración con el repositorio S3.

  - Definición de retenciones.

  - Validación de restauraciones.

- La cuenta AWS proporciona **capacidad de almacenamiento y controles de
  seguridad**, pero **no asume la operación del proceso de backup**.

# Ventajas del modelo adoptado

La utilización de una cuenta dedicada introduce varias ventajas respecto
a modelos basados en recursos distribuidos en distintas cuentas o
gestionados de forma individual por aplicación.

## Separación de responsabilidades

El modelo mantiene la separación entre:

- Backups de infraestructura cloud.

- Backups de sistemas on-premise.

Esto permite:

- Evitar interferencias entre ámbitos operativos.

- Mantener trazabilidad organizativa.

- Facilitar auditorías y controles de cumplimiento.

## Escalabilidad del modelo

El uso de una cuenta común permite que múltiples aplicaciones puedan
utilizar el mismo entorno de almacenamiento sin necesidad de crear
nuevas cuentas o excepciones arquitectónicas para cada solicitud.

Esto facilita:

- Aplicar patrones repetibles de integración.

- Definir políticas de acceso homogéneas.

- Simplificar el crecimiento del modelo a futuro.

## Gobierno y control de seguridad

Centralizar este tipo de repositorios en una cuenta dedicada permite
aplicar controles específicos como:

- Políticas de acceso restringidas.

- Políticas de cifrado homogéneas.

- Auditoría de accesos.

Además, se reduce la superficie de exposición al evitar la dispersión de
repositorios de backup en múltiples cuentas o entornos.

## Gestión y trazabilidad de costes

El uso de una cuenta dedicada permite aislar los costes asociados al
almacenamiento de backups on-premise.

Esto facilita:

- Identificar el coste agregado de esta tipología de uso.

- Aplicar mecanismos de imputación por aplicación o departamento.

- Mantener transparencia en el consumo de recursos cloud.

# Modelo de provisión de infraestructura

La provisión de la infraestructura necesaria dentro de la cuenta
backups-onprem debe realizarse siguiendo el modelo corporativo de
Infrastructure as Code (IaC).

Esto permite garantizar:

- Trazabilidad de los cambios realizados en la infraestructura.

- Reproducibilidad de los despliegues.

- Control mediante procesos de revisión y aprobación.

- Integración con los mecanismos corporativos de control de seguridad y
  cumplimiento.

[La responsabilidad de la creación y mantenimiento de estos recursos
recaerá preferentemente en el departamento de Operaciones, que actuará
como responsable de la provisión de la infraestructura asociada a los
repositorios de backup.]{.mark}

[En aquellos casos en los que el área de Operaciones no disponga de la
capacidad necesaria para realizar dicha provisión, el CCoE podrá apoyar
o ejecutar la provisión inicial de la infraestructura, manteniendo en
todo momento el modelo de despliegue basado en IaC y respetando los
principios de gobierno definidos para el entorno cloud.]{.mark}

Los recursos típicamente gestionados mediante este modelo incluyen,
entre otros:

- Buckets de almacenamiento S3 destinados a backups.

- Políticas de acceso asociadas.

- Configuración de cifrado y políticas de retención.

- Configuración de logging y auditoría.

- Roles o identidades necesarias para el acceso a los repositorios.

El uso de IaC permite además mantener coherencia entre las distintas
implementaciones, facilitando la reutilización de plantillas y patrones
de despliegue cuando nuevas aplicaciones on-premise requieran integrarse
con este modelo de almacenamiento.

# Modelo de acceso y consideraciones de integración

## Modelo de autenticación preferente

El modelo de autenticación preferente continúa siendo el definido por el
CCoE para integraciones aplicación--AWS, basado en **federación de
identidades y asunción de roles IAM mediante OIDC**.

El flujo estándar es el siguiente:

1.  La aplicación se autentica contra Entra ID corporativo mediante una
    App Registration.

2.  AWS confía en dicha identidad a través de un proveedor OIDC
    configurado en la cuenta.

3.  La identidad autenticada puede asumir un rol IAM específico.

4.  El acceso a los recursos se realiza mediante credenciales temporales
    derivadas de dicha asunción de rol.

Este modelo constituye la solución preferente para cualquier integración
aplicación--AWS y permite:

- Eliminación de credenciales persistentes.

- Uso exclusivo de credenciales temporales con caducidad.

- Control centralizado del ciclo de vida de identidades.

- Trazabilidad completa de accesos.

- Aplicación homogénea de controles de seguridad corporativos.

Siempre que sea posible, este mecanismo debe ser el utilizado para
acceder al almacenamiento S3.

## Limitaciones de integración con herramientas de backup

Durante el análisis de integración con determinadas herramientas de
backup utilizadas en entornos on-premise se ha identificado una
limitación relevante.

Algunas de estas herramientas **no soportan mecanismos de autenticación
federada mediante OIDC o App Registration**, y únicamente permiten
autenticarse contra S3 mediante **Access Keys de AWS**.

Esta limitación técnica impide aplicar directamente el modelo de
autenticación preferente definido por el CCoE, generando la necesidad de
evaluar mecanismos alternativos de acceso para permitir la integración
con dichas herramientas.

## Excepción aplicada al modelo de provisión de infraestructura

El modelo corporativo de provisión de infraestructura establece que **la
creación de usuarios IAM está restringida en los pipelines de CI/CD de
infraestructura**, dado que esta práctica no se alinea con el modelo
basado en identidades federadas y roles temporales.

Como consecuencia, para permitir la integración con herramientas que
únicamente soportan autenticación mediante Access Keys, ha sido
necesario introducir una excepción puntual en esta cuenta.

En concreto:

- Se ha **desactivado el análisis automático de IaC** dentro del
  pipeline de provisión para este caso concreto.

- Esto ha permitido **crear usuarios IAM con Access Keys** destinados
  exclusivamente al acceso al repositorio de backups.

Esta excepción se ha aplicado de forma limitada y controlada, únicamente
para habilitar la compatibilidad con herramientas que no soportan el
modelo de autenticación recomendado.

Esta situación debe considerarse una limitación técnica del ecosistema
de herramientas actual, y no un cambio en el modelo de autenticación
promovido por el CCoE.

# Consideraciones de seguridad

Dado que el uso de Access Keys introduce riesgos adicionales frente al
modelo basado en credenciales temporales, se recomienda aplicar medidas
de mitigación siempre que sea posible:

- Aplicar el principio de mínimo privilegio en los permisos asignados.

- Limitar el acceso exclusivamente al bucket o prefijo correspondiente.

- Rotar las Access Keys de forma periódica.

- Registrar y monitorizar los accesos al bucket.

- Revisar periódicamente los permisos asociados.

- Evaluar la migración futura hacia herramientas que soporten
  autenticación federada.

# Conclusión

La creación de una cuenta dedicada para backups on-premise permite
ofrecer una solución reutilizable y gobernable para almacenar copias de
seguridad de sistemas externos a la infraestructura cloud.

Este enfoque:

- Evita la proliferación de soluciones ad-hoc.

- Mantiene la separación organizativa entre cloud y on-premise.

- Facilita la escalabilidad del modelo.

- Permite aplicar controles de seguridad homogéneos.

No obstante, se ha identificado una limitación técnica relacionada con
la autenticación de determinadas herramientas de backup, que ha
requerido introducir una excepción controlada al modelo estándar de
acceso y al análisis automatizado de IaC.

Esta excepción debe considerarse transitoria y limitada a los casos en
los que no exista alternativa técnica viable, manteniendo como objetivo
a medio plazo la convergencia hacia el modelo de autenticación federada
definido por el CCoE.
