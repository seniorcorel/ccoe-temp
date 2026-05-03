**Procedimiento de creación de VPC Endpoints Centralizados**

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
| 1.0                | 02/01/2026         | David Madorrán     | Primera versión del documento  |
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

1\. Introducción [4](#introducción)

2\. Comprobaciones previas [5](#comprobaciones-previas)

3\. Procedimiento [6](#procedimiento)

# Introducción

Este documento describe el procedimiento para crear VPC Endpoints
centralizados.

# Comprobaciones previas

Los endpoints de tipo Interface en AWS se tienen que crear en la cuenta
de Networking de manera centralizada, por lo que serán accesibles desde
la cuenta de aplicación a través del Transit Gateway.

Antes de crear el endpoint necesitamos asegurarnos de que el recurso que
necesita acceder al endpoint en cuestión, tiene que estar en una vpc que
tenga en su tabla de rutas una ruta por defecto hacia el Transit
Gateway.

# Procedimiento

Una vez nos hayamos asegurado de que la ruta esté creada, tenemos que ir
al repositorio de AFT "aft-account-customizations" y ubicar el archivo
que tenemos que modificar para crear un endpoint:

aft-account-customizations \> networking \> terraform \>
variables.auto.tfvars

Este archivo variables.auto.tfvars tiene un bloque de código de
definición de endpoints:

![Texto El contenido generado por IA puede ser
incorrecto.](media/image1.png){width="2.7083333333333335in"
height="2.7708333333333335in"}

Si necesitamos un endpoint que no se encuentre en la lista, como por
ejemplo un endpoint del servicio Lambda, tenemos que buscar en la
documentación de AWS cuál es el nombre del endpoint:

![Interfaz de usuario gráfica El contenido generado por IA puede ser
incorrecto.](media/image2.png){width="6.299305555555556in"
height="1.211111111111111in"}

Podemos observar que, el endpoint que necesitamos crear será
com.amazonaws.eu-south-2.lambda. Los endpoints tienen normalmente la
misma estructura, pero solamente necesitaremos quedarnos con la parte
que está después de la región, en este caso lambda.

Una vez tengamos localizado el nombre del endpoint que deseamos añadir,
lo incluiremos en la lista de aws_vpc_endpoint_services:

![Texto El contenido generado por IA puede ser
incorrecto.](media/image3.png){width="2.4305555555555554in"
height="2.8680555555555554in"}

Guardaremos los cambios y los subiremos al repositorio.

En la cuenta de aft, iremos a Codepipeline y buscaremos la pipeline que
corresponde al repositorio de la cuenta de networking:
[891062949477-customizations-pipeline](https://eu-west-1.console.aws.amazon.com/codesuite/codepipeline/pipelines/891062949477-customizations-pipeline/view?region=eu-west-1)

Necesitaremos realizar un release manual de la pipeline para aplicar
definitivamente los cambios.

Una vez realizado el cambio, faltará un último paso para que el endpoint
sea accesible desde cada cuenta de aplicación.

Entraremos en la cuenta de **Networking** e iremos al servicio de
**Route 53**, donde seleccionaremos la opción de P**rofile**, elegiremos
el profile **common** y después iremos al apartado de **VPC Endpoints**:

Una vez situados en este apartado, buscaremos el vpc endpoint que hemos
creado y seleccionaremos la opción de **Associate:**

![Interfaz de usuario gráfica, Aplicación El contenido generado por IA
puede ser incorrecto.](media/image4.png){width="6.299305555555556in"
height="2.051388888888889in"}

Una vez asociado, ya deberíamos poder acceder al endpoint de manera
interna desde cualquier cuenta de aplicación.
