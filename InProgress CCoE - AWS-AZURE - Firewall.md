**Azure - Firewall centralizado**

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
| 1.0                | 01/12/2025         | Rubén Tejada       | Primera versión del documento  |
|                    |                    | (CCoE)             |                                |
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

1\. Contexto [4](#contexto)

2\. Topología de Red (HUB & SPOKE) [5](#topología-de-red-hub-spoke)

Transitividad y NVA [5](#transitividad-y-nva)

3\. Seguridad: Firewall vs WAF [6](#seguridad-firewall-vs-waf)

4\. Tráfico web entrada: WAF [7](#tráfico-web-entrada-waf)

5\. Trafico general: Firewall [8](#trafico-general-firewall)

6\. Azure Firewall [9](#azure-firewall)

Costes de referencia e información adicional
[9](#costes-de-referencia-e-información-adicional)

7\. Potenciales mejoras [10](#despliegue-y-configuración)

# Contexto 

En este documento se va a describir la topología de red implementada en
la infraestructura de Azure y los posibles flujos de entrada y salida
desde/hacia las aplicaciones. Con esta información se justifica la
elección de qué flujos han de pasar por el servicio de WAF y cuales por
el servicio de Firewall.

# Topología de Red (HUB & SPOKE)

En Azure hay desplegada una topología de red hub & spoke. Donde cada una
de aplicaciones/proyectos reside en una vnet propia (spoke) que está
interconectada únicamente con la suscripción de conectividad (hub).

El objetivo es centralizar las comunicaciones para que todos los flujos
pasen por este hub central y sea en este punto donde se controlen y
analicen las comunicaciones que entren/salgan/circulen por la
infraestructura de Azure.

## Transitividad y NVA

Por diseño, Azure no permite la transitividad de las VNETS. Es decir,
aunque las VNET de las aplicaciones (spokes) estén conectados con el
hub, no permite la conexión entre spokes. Para poder interconectar dos
spokes es necesario desplegar un NVA (network virtual appliance) que
hace las veces de router.

El funcionamiento es el siguiente: en cada vnet se configura la ruta por
defecto hacia el NVA y este es el encargado de redirigir el paquete
hacia el destino que corresponda.

Lo ideal es que este NVA incluya características de seguridad para poder
analizar/controlar el tráfico que fluye por él.

# Seguridad: Firewall vs WAF

Se va a desplegar un Firewall para controlar/securizar el tráfico
general de red y Web Application Firewall (WAF) para conexiones HTTPS.

El motivo de no usar un Firewall para controlar el tráfico HTTPS
entrante es el siguiente:

- El firewall no realiza "SSL Offloading" o "Deep packet Inspection" por
  lo que no puede inspeccionar el contenido (payload) de la conexión.
  Por lo que solo puede filtrar a nivel de red/puertos.

- Los puertos de las aplicaciones serán siempre los mismos (TCP80 y
  TCP443).

En cambio se usará WAF ya que está diseñado específicamente para
controlar este tráfico HTTP entrante.

- Termina la conexión SSL (SSL Offloading).

- Inspecciona el contenido de la conexión (payload).

- Aplica reglas contra vulnerabilidades web (OWASP)

- Ofrece protección contra bots, DDoS, geo-filtering, etc.

# Tráfico web entrada: WAF

El tráfico web de entrada hacia las aplicaciones se publicará desde un
Application Gateway centralizado en el hub que tendrá incorporado un Web
Application Firewall.

![Imagen que contiene Gráfico El contenido generado por IA puede ser
incorrecto.](media/image1.png){width="6.299305555555556in"
height="3.4833333333333334in"}

# Trafico general: Firewall

El Azure Firewall actuará como punto centralizado de salida (hacia
Internet, on-prem u otras aplicaciones). También se utilizará para
controlar el tráfico de entrada para conexiones no HTTP/S.

Este firewall permite filtrar a nivel de red (ip/puertos) y de
aplicación (FQDN para conexiones web). De esta manera se evita salida
descontrolada desde los spokes y se le añade una capa de seguridad
adicional.

![Gráfico, Gráfico de burbujas El contenido generado por IA puede ser
incorrecto.](media/image2.png){width="6.299305555555556in"
height="4.6722222222222225in"}

# Azure Firewall

Tras analizar diferentes opciones el firewall que mejor se adapta a las
necesidades de AST es Azure Firewall Standard. Este firewall
autogestionado, autoescala su capacidad (hasta 30 Gbps), tiene alta
disponibilidad de forma nativa, incluye reglas de filtrado de
aplicaciones, inteligencia sobre amenazas y comparativamente es más
económico que otras soluciones de terceros proveedores.

![Diagrama de arquitectura que ilustra la implementación estándar de
Azure Firewall con L3-L7 funcionalidades de filtrado e inteligencia
sobre amenazas.](media/image3.png){width="5.395833333333333in"
height="4.207333770778653in"}

## Costes de referencia e información adicional

  -----------------------------------------------------------------------
                    Coste fijo        Coste Variable    Total (1 TB)
                                      (GB)              
  ----------------- ----------------- ----------------- -----------------
  Azure Firewall\   912,50 USD        0,02 USD          932 USD
  Standard                                              

  -----------------------------------------------------------------------

Azure Standard:
<https://azure.microsoft.com/en-us/pricing/details/azure-firewall/>

# Despliegue y configuración

El despliegue del servicio firewall se hará mediante IaC (Terraform)
dentro del repositorio de infraestructura de la landing zone de Azure.

Una vez desplegado se trabajará en la automatización de despliegue de la
configuración a través de pipelines como el resto de la infraestructura.
Una vez finalizado el despliegue se realizará un nuevo documento con los
procedimientos CRUD de las politicas necesarias.

# Potenciales mejoras

Se puede hacer pasar el tráfico HTTPS de entrada a través del servicio
firewall pero la relación coste/beneficio no lo justifica.

Microsof recomienda el contratar protección DDoS para las IPs públicas
de la infraestructura (Application Gateway y Firewall si hace DNAT)
