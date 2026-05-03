**Especificaciones Técnicas de Networking AWS**

Ficha de control documental

+---------------------------------------------------------------------------------------------+
| Información del documento                                                                   |
+=====================================+=======================================================+
| **Versión**                         | 1.0                                                   |
+-------------------------------------+-------------------------------------------------------+
| **Clasificación**                   | Uso Interno                                           |
+-------------------------------------+-------------------------------------------------------+
| **Autor/es**                        | David Madorran Torralba                               |
+-------------------------------------+-------------------------------------------------------+

+-----------------------------------------------------------------------------------------------+
| Registro de cambios                                                                           |
+:==================:+:==================:+:==================:+:==============================:+
| **Versión**        | **Fecha**          | **Autor**          | **Descripción**                |
+--------------------+--------------------+--------------------+--------------------------------+
| 1.0                | 07/07/2027         | David Madorran     | Primera versión del documento  |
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

2\. Diagrama informativo [5](#diagrama-informativo)

3\. Subredes [6](#subredes)

3.1. Subnet pública [6](#subnet-pública)

3.1.1. Configuración de red [6](#configuración-de-red)

3.2. Subnet privada [7](#subnet-privada)

3.2.1. Configuración de red [7](#configuración-de-red-1)

3.3. Subnet data [7](#subnet-data)

3.4. Tamaño de las subredes [7](#tamaño-de-las-subredes)

4\. Gestión de tráfico [8](#gestión-de-tráfico)

4.1. Tráfico de Entrada (Ingress) [8](#tráfico-de-entrada-ingress)

4.2. Tráfico de Salida (Egress) [8](#tráfico-de-salida-egress)

5\. Endpoints Centralizados y DNS [9](#endpoints-centralizados-y-dns)

# Introducción

Este documento tiene como objetivo informar de diferentes
especificaciones técnicas referentes a networking que sea más fácil
comprender el funcionamiento y diseño de la infraestructura que se hará
para las diferentes aplicaciones y proyectos.

# Diagrama informativo

A continuación tenemos un diagrama informativo que muestra un ejemplo de
cómo se podría realizar el networking en el interior de una cuenta para
una app.

![Interfaz de usuario gráfica, Aplicación El contenido generado por IA
puede ser incorrecto.](media/image1.png){width="6.299305555555556in"
height="2.847916666666667in"}

# Subredes

Se utilizan tres tipos de subredes en el diseño de la infraestructura:

## Subnet pública

La subred pública está diseñada específicamente para gestionar el
tráfico de entrada (ingress) hacia la aplicación dentro de la
arquitectura de la VPC, mientras que el tráfico de salida (egress) no
saldrá desde esta subred. Esta subred desempeña un papel clave en
proporcionar un punto de acceso controlado y seguro para el tráfico
externo, garantizando la separación de los recursos privados y la
optimización de la conectividad.

### Configuración de red

- [Enrutamiento]{.underline}: La subred pública está configurada con una
  ruta predeterminada (0.0.0.0/0) que dirige todo el tráfico saliente
  hacia el Internet Gateway (IGW). Esto permite que los recursos en la
  subred pública se comuniquen directamente con internet, facilitando el
  acceso externo a la aplicación.

- [Acceso a Internet]{.underline}: Al estar asociada al IGW, la subred
  pública permite la recepción de tráfico entrante y la emisión de
  respuestas hacia internet, garantizando una conectividad bidireccional
  para los servicios expuestos.

## Subnet privada

La subred privada, incluida en la personalización de aplicaciones
desplegada mediante AWS Account Factory for Terraform (AFT), está
diseñada para alojar recursos que no requieren exposición directa a
internet, como instancias privadas de aplicaciones, funciones AWS Lambda
y otros servicios internos. Esta subred desempeña un papel crucial en
garantizar la seguridad, el aislamiento y la conectividad eficiente
dentro de la arquitectura de la VPC, conectando los recursos internos
con servicios compartidos a través del Transit Gateway (TGW).

### Configuración de red

- [Enrutamiento]{.underline}: Todo el tráfico saliente de la subred
  privada (0.0.0.0/0) se enruta a través del Transit Gateway (TGW). Esto
  permite que los recursos en la subred privada se comuniquen de manera
  segura con servicios compartidos, otras VPCs o redes externas, con el
  tráfico inspeccionado centralmente según las políticas definidas.

- [Aislamiento]{.underline}: La subred privada no tiene acceso directo
  al Internet Gateway (IGW), haciendo que los recursos alojados en ella
  no estén expuestos a internet.

## Subnet data

La subred de datos está dedicada exclusivamente a los servicios de bases
de datos, como Amazon RDS, Aurora, DocumentDB u otros sistemas de
almacenamiento de datos compatibles con AWS. Su objetivo es proporcionar
un entorno aislado y seguro para los datos críticos de la aplicación,
minimizando la exposición a tráfico externo y optimizando la
conectividad interna.

Todo el tráfico saliente de la subred de datos (0.0.0.0/0) se enruta a
través del Transit Gateway (TGW). Esto asegura que las bases de datos
puedan comunicarse de manera segura con otros servicios dentro de la
infraestructura.

## Tamaño de las subredes

  ---------------------------------------------------------------
  **Tamaño     **Azs** **T. Subnet    **T. Subnet    **T. Subnet
  VPC**                Pública**      Privada**      Data**
  ---------- --------- -------------- -------------- ------------
  /25                2 /28            /27            /28

  /24                2 /27            /26            /27

  /23                2 /26            /25            /26

  /22                2 /25            /24            /25
  ---------------------------------------------------------------

# Gestión de tráfico

## Tráfico de Entrada (Ingress)

El tráfico entrante se gestiona de manera descentralizada, con previsión
de implementar AWS Firewall Manager para su gobierno en el futuro.

## Tráfico de Salida (Egress)

Se implementa un modelo de egress centralizado donde todo el tráfico
saliente de AWS se canaliza a través de dos IPs fijas, facilitando el
control y la monitorización del tráfico saliente. Este tráfico es
inspeccionado antes de su salida, por lo que nos da la posibilidad de
bloquear IPs o dominios maliciosos de forma explícita, o incluso
restringir el acceso a internet de una cuenta.

+-------------------------------------------------------------------------+
| IPs de salida                                                           |
+:==================================:+:==================================:+
| 51.95.22.110                       | 51.92.244.21                       |
+------------------------------------+------------------------------------+

# Endpoints Centralizados y DNS

Los endpoints centralizados permiten a las aplicaciones acceder a
servicios críticos de AWS (como SSM, S3, KMS, entre otros) sin necesidad
de atravesar internet, reduciendo latencia, mejorando la seguridad y
minimizando costes. Al centralizar estos endpoints, se evita la
duplicación de configuraciones en cada cuenta de aplicación, lo que
simplifica la gestión y asegura una arquitectura consistente en toda la
infraestructura.

Al centralizar los endpoints en una VPC de servicios compartidos, se
reduce la necesidad de desplegar endpoints individuales en cada cuenta
de aplicación. Esto optimiza el uso de recursos de red y reduce el
consumo de direcciones IP, ya que el TGW actúa como un punto de conexión
único para múltiples cuentas.

Los profiles de Route 53 se usan en la resolución de nombres para los
endpoints centralizados, asegurando que las aplicaciones puedan acceder
a estos servicios utilizando nombres de dominio estandarizados y
gestionados de forma centralizada a nivel de toda la organización. Los
private hosted zones de Route53 deben seguir el siguiente patrón:
{aplicación}.{entorno}.aws.aragon.local . Los endpoints de interfaz
(como SSM, logs o KMS) se resuelven mediante nombres de dominio privados
gestionados por Route 53.

Los endpoints actualmente centralizados son: *\"ssm\", \"ssmmessages\",
\"ec2messages\", \"logs\" y \"kms\".*
