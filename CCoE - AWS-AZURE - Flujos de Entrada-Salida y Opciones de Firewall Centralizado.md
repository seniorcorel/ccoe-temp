**Flujos de Entrada/Salida y Opciones de Firewall Centralizado en AWS y
Azure**

CCoE

Ficha de control documental

+---------------------------------------------------------------------------------------------+
| Información del documento                                                                   |
+=====================================+=======================================================+
| **Versión**                         | 1.1                                                   |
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
|                    |                    | González           |                                |
+--------------------+--------------------+--------------------+--------------------------------+
| 1.1                | 03/12/2025         | Pablo Sebastián    | Cambios estilísticos y         |
|                    |                    | Volpe da Silva     |                                |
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
| 03/12/2025         | ALBERTO ARANDA     | AST- CCoE              |                    |
|                    | CABRERIZO          |                        |                    |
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

2\. Despliegue de recursos en la nube
[5](#despliegue-de-recursos-en-la-nube)

2.1. Recursos integrados en la red privada del cliente (privados por
defecto)
[5](#recursos-integrados-en-la-red-privada-del-cliente-privados-por-defecto)

2.2. Recursos independientes o fuera de la red privada (públicos por
naturaleza)
[5](#recursos-independientes-o-fuera-de-la-red-privada-públicos-por-naturaleza)

2.3. Problemas y limitaciones [6](#problemas-y-limitaciones)

2.3.1. Dirección on-premise → servicio cloud
[7](#dirección-on-premise-servicio-cloud)

2.3.2. Dirección servicio cloud → on-premise
[8](#dirección-servicio-cloud-on-premise)

2.3.3. Resumen de limitaciones [8](#resumen-de-limitaciones)

3\. Flujos entrada [9](#flujos-entrada)

3.1. Entrada directa a la nube (escenario actual)
[9](#entrada-directa-a-la-nube-escenario-actual)

3.2. Entrada a través de On-Prem (Escenario hipotético)
[10](#entrada-a-través-de-on-prem-escenario-hipotético)

3.2.1. Limitaciones técnicas. [12](#limitaciones-técnicas.)

4\. Flujos salida [14](#flujos-salida)

4.1. Salida independiente por aplicación o cuenta (modelo
descentralizado)
[14](#salida-independiente-por-aplicación-o-cuenta-modelo-descentralizado)

4.1.1. Características técnicas [15](#características-técnicas)

4.2. Salida centralizada a través del Hub cloud
[16](#salida-centralizada-a-través-del-hub-cloud)

4.2.1. Características [16](#características)

5.1. Salida centralizada a través de On-Premises (forzar todo el egress
por el CPD)
[17](#salida-centralizada-a-través-de-on-premises-forzar-todo-el-egress-por-el-cpd)

5.1.1. Características técnicas [18](#características-técnicas-1)

6\. Trafico Este-Oeste [20](#trafico-este-oeste)

6.1. Conectividad Este-Oeste [20](#conectividad-este-oeste)

6.2. Seguridad del tráfico Este-Oeste
[20](#seguridad-del-tráfico-este-oeste)

7\. Conclusiones [22](#conclusiones)

7.1. Flujos de entrada (acceso a las aplicaciones)
[22](#flujos-de-entrada-acceso-a-las-aplicaciones)

7.2. Flujos de salida (egress desde la nube)
[22](#flujos-de-salida-egress-desde-la-nube)

7.3. Trafico Este-Oeste: [23](#trafico-este-oeste-1)

8\. Tipos de FW que se pueden desplegar en la nube.
[24](#opciones-de-firewall-centralizado-en-la-nube.)

# Contexto 

Este documento describe los tipos de servicios desplegados en entornos
de nube pública y las implicaciones técnicas que tienen a la hora de
definir los flujos de entrada y salida de red hacia dichos entornos.

En resumen:

- Existen recursos que el cliente despliega dentro de su propia red
  virtual privada (VPC o equivalente) en el proveedor cloud. En estos
  casos, el cliente tiene control total sobre la configuración de red:
  direcciones IP, tablas de rutas, subredes, gateways, etc.

- Por otro lado, existen servicios gestionados por el proveedor (PaaS,
  bases de datos gestionadas, servicios de almacenamiento de objetos,
  colas, funciones serverless, etc.) que suelen ser multi-tenant y
  compartidos por miles de clientes. Estos servicios se ejecutan en
  infraestructura y redes públicas del proveedor, utilizando
  direccionamiento IP público, y el cliente no tiene capacidad de
  controlar ni modificar su comportamiento a nivel de red (rutas, NAT,
  firewalls internos, etc.).

Esta distinción es clave a la hora de diseñar arquitecturas seguras y
definir correctamente las políticas de conectividad, firewalls,
PrivateLink/Endpoint privados, Proxy, etc.

# Despliegue de recursos en la nube

Dependiendo del tipo de recurso desplegado y su modelo de exposición de
red, se pueden clasificar en dos grandes categorías:

## Recursos integrados en la red privada del cliente (privados por defecto)

Estos recursos se despliegan dentro de una red virtual propia del
cliente (VNET en Azure o VPC en AWS y solo son accesibles mediante
direccionamiento privado o a través de conectividad privada).

**Características:**

- Solo alcanzables mediante conexiones privadas (AWS Direct Connect,
  Azure ExpressRoute, VPN Site-to-Site, etc.) o desde recursos dentro de
  la misma VNet/VPC.

- No tienen IP pública por defecto (aunque se les puede asignar en
  algunos casos).

**Ejemplos populares de servicios desplegados en red privada:**

- Máquinas virtuales (EC2 en AWS, Azure Virtual Machines)

- Contenedores orquestados (Amazon ECS/EKS con Fargate en VPC, Azure
  Container Apps, Azure Kubernetes Service - AKS)

- Funciones serverless privadas (AWS Lambda dentro de VPC, Azure
  Functions con VNet Integration o Premium Plan)

- Bases de datos gestionadas privadas (Amazon RDS, Aurora, PostgreSQL)

- Bases de datos NoSQL/cache en VPC (Redis Labs → ElastiCache,
  Memcached, etc.)

## Recursos independientes o fuera de la red privada (públicos por naturaleza)

Son servicios multi-tenant diseñados para ser accesibles directamente
desde internet. No se despliegan dentro de la VNet/VPC del cliente,
aunque muchos permiten acceso privado mediante mecanismos como
PrivateLink o VPC Endpoints.

**Características:**

- Accesibles directamente mediante endpoints públicos (HTTPS/DNS
  público).

- Opcionalmente se pueden alcanzar de forma privada usando AWS
  PrivateLink, Azure Private Link.

**Ejemplos populares de servicios fuera de la red privada (públicos):**

- Almacenamiento de objetos (Amazon S3, Azure Blob Storage / Storage
  Accounts)

- CDN y distribución de contenido (Amazon CloudFront, Azure Front Door,
  Azure CDN)

- Colas y mensajería (Amazon SQS, SNS, Azure Service Bus -nivel
  estándar-, Azure Queue Storage)

- API Gateway y gestión de APIs (Amazon API Gateway, Azure API
  Management)

- Servicios de autenticación (Amazon Cognito -user pools públicos-,
  Azure AD B2C)

- Servicios de notificaciones y email (Amazon SES, SNS móvil, Azure
  Communication Services -email/SMS-)

- DNS público (Amazon Route 53 hosted zones públicas, Azure DNS zonas
  públicas)

**Nota importante:**

Muchos de los servicios "públicos" hoy en día ofrecen la opción de
exponer un endpoint privado dentro de tu VNet/VPC mediante:

- AWS → Interface VPC Endpoints (para S3, SNS, SQS, etc.) o PrivateLink

- Azure → Private Link / Private Endpoints

Por eso, aunque tradicionalmente se consideran "fuera de la red
privada", en arquitecturas modernas es muy común acceder a ellos sin
salir a internet.

## Problemas y limitaciones

Los recursos desplegados dentro de la VPC/VNet (EC2, VM, RDS privado,
EKS, Lambda en VPC, etc.) disponen de direccionamiento privado y se
conectan con on-premise de forma natural: basta con añadir rutas en las
tablas correspondientes (Transit Gateway, Virtual Network Gateway,
etc.). El tráfico es bidireccional y completamente privado sin
complicaciones adicionales.

Sin embargo**, los servicios gestionados que no se despliegan dentro de
la VPC/VNet** del cliente (S3, CloudFront, DynamoDB, API Gateway, SNS,
SES, Azure Storage, Front Door, Cosmos DB público, etc.) presentan
limitaciones técnicas muy importantes cuando se exige que el tráfico se
realice por conexiones privadas.

### Dirección on-premise → servicio cloud

Aunque técnicamente existen mecanismos para crear endpoints privados
(Interface VPC Endpoints / PrivateLink en AWS y Private Endpoints /
Private Link en Azure), la realidad operativa es la siguiente:

1.  **Obligatoriedad de modificar el DNS corporativo** Los nombres
    originales del servicio (ej. micuenta.blob.core.windows.net,
    logs-prod.s3.amazonaws.com, d111.cloudfront.net) siguen resolviendo
    a direcciones IP públicas si no se interviene. Para que resuelvan a
    las IPs privadas del endpoint privado es imprescindible tocar la
    resolución DNS en on-premise (split-DNS, forwarders condicionales,
    Route 53 Inbound Resolver, Private DNS Zone + Resolver, etc.). Sin
    ese cambio, todo el tráfico sale por Internet aunque el endpoint
    privado esté perfectamente creado y configurado.

2.  **Falta de granularidad: el cambio afecta a todo el servicio, no
    solo al recurso propio** La mayoría de estos servicios comparten
    dominios wildcard o dominios regionales:

+------------+----------------------------------+----------------------------+
| > Servicio | > Dominio que hay que modificar  | > Consecuencia práctica    |
+============+==================================+============================+
| Amazon S3  | \*.s3.amazonaws.com o            | Todo el tráfico S3 de la   |
|            | \*.s3.eu-west-1.amazonaws.com    | organización pasa por la   |
|            |                                  | conexión privada           |
+------------+----------------------------------+----------------------------+
| Azure      | micuenta.blob.core.windows.net o | Todo el tráfico de esa     |
| Storage    | micuenta.file.core.windows.net   | cuenta de almacenamiento   |
|            |                                  | pasa por ExpressRoute      |
+------------+----------------------------------+----------------------------+
| DynamoDB   | dynamodb.eu-west-1.amazonaws.com | Todo el tráfico DynamoDB   |
|            |                                  | de la región pasa por la   |
|            |                                  | conexión privada           |
+------------+----------------------------------+----------------------------+
| CloudFront | d123.cloudfront.net (o           | Puede afectar a cualquier  |
|            | \*.cloudfront.net sin CNAME      | distribución CloudFront    |
|            | propio)                          | que se use internamente    |
+------------+----------------------------------+----------------------------+
| Azure      | midominio.azurefd.net            | Si no se usa CNAME propio, |
| Front Door |                                  | afecta a todo el dominio   |
|            |                                  | Front Door                 |
+------------+----------------------------------+----------------------------+

### Dirección servicio cloud → on-premise

> La mayoría de estos servicios están fuera del plano de
> direccionamiento privado del cliente y, por tanto, **no conocen los
> rangos IP privados on-premise**.
>
> Casos típicos donde esto rompe la conectividad 100 % privada:

- CloudFront / Azure Front Door llamando a un origen on-premise con IP
  privada → no sabe llegar.

- SNS / Event Grid enviando webhooks a un endpoint HTTP/S on-premise con
  IP privada → no sabe llegar.

- Cualquier notificación, callback o evento que el servicio gestionado
  deba entregar a un sistema on-premise.

> En estos escenarios, aunque el tráfico de ida sea privado, la vuelta
> no lo es y la funcionalidad falla o requiere exponer una IP pública,
> NAT o proxy inverso.

### Resumen de limitaciones

  ------------------------------------------------------------------------
  Escenario            ¿Posible   Comentario clave
                       privado?   
  -------------------- ---------- ----------------------------------------
  Recursos dentro de   Sí         Solo rutas. Funciona perfectamente
  VPC/VNet ↔                      
  on-premise                      

  On-premise →         Sí,        Obliga a modificar DNS corporativo y
  servicio fuera de    pero...    normalmente afecta a todo el servicio,
  VPC/VNet                        no solo al recurso propio

  Servicio fuera de    Casi nunca El servicio no conoce los rangos
  VPC/VNet →                      privados on-premise. Requiere NAT o
  on-premise                      exposición pública
  ------------------------------------------------------------------------

#  Flujos entrada

A continuación se enumeran varias opciones para los flujos de
entrada/salida y se analizan los detalles de cada uno.

## Entrada directa a la nube (escenario actual)

El usuario de la aplicación accede directamente al servicio expuesto
(sea servicio público o integrado en la red privada a través de un
servicio con IP pública).

**AWS Situación Actual:**

![Diagrama El contenido generado por IA puede ser
incorrecto.](media/image1.png){width="5.243902012248469in"
height="4.05244750656168in"}

**AZURE Situación Actual:**\
![Imagen que contiene Gráfico El contenido generado por IA puede ser
incorrecto.](media/image2.png){width="6.299305555555556in"
height="3.4833333333333334in"}

En ambos proveedores hay un WAF en los puntos de entrada desde el
exterior.

- Si es un servicio público (CloudFront o FrontDoor) lo tiene asociado
  el propio servicio.

- Si es un servicio en la VPC/VNET:

  - Azure: un AppGW centralizado en la cuenta HUB.

  - AWS: un ALB/ApiGW en cada una de las cuentas.

No hay desplegado un Nework Firewall delante de los servicios en la red
privada ya que la mayoría de tráfico es HTTPS (cifrado y con puerto
estándar).

## Entrada a través de On-Prem (Escenario hipotético)

En este escenario, las aplicaciones o servicios en la nube se acceden
exclusivamente a través de un punto de entrada centralizado ubicado en
la infraestructura on-premises del cliente. El tráfico externo llega
primero al entorno on-prem y desde allí se reenvía hacia los recursos en
la nube (AWS, Azure).

**AWS: Situación Hipotética**\
![Gráfico El contenido generado por IA puede ser
incorrecto.](media/image3.png){width="5.420468066491688in"
height="3.6953116797900263in"}

**Azure: Situación Hipotética.**\
![Imagen que contiene Escala de tiempo El contenido generado por IA
puede ser incorrecto.](media/image4.png){width="5.842954943132108in"
height="3.3978160542432194in"}

### Limitaciones técnicas.

Este modelo presenta restricciones importantes dependiendo del tipo de
servicio cloud al que se quiera acceder.

**1. Servicios públicos (PaaS gestionados y servicios con endpoint
público)** La gran mayoría de servicios gestionados multi-tenant no
permiten forzar el tráfico de entrada a través de la infraestructura
on-premises, debido a:

- Los endpoints utilizan nombres DNS públicos controlados por el
  proveedor (ej.: \*.s3.amazonaws.com, \*.blob.core.windows.net,
  \*.queue.core.windows.net, \*.database.windows.net, etc.).

- Estos dominios resuelven siempre a IPs públicas del proveedor, incluso
  desde redes internas del cliente, salvo que se implemente un override
  DNS muy agresivo (no recomendado ni escalable).

**Conclusión:** No es viable ni soportado rutar tráfico hacia servicios
públicos cloud a través de on-prem de forma limpia y escalable.

**2. Servicios desplegados en red privada del cliente (IaaS o
privados)** Sí es técnicamente posible, pero requiere cambios
importantes en la arquitectura:

- En AWS:

  - Los recursos expuestos a Internet (ALB, NLB, API Gateway REST/HTTP,
    EC2 públicas, etc.) deben reconfigurarse para que solo escuchen en
    interfaces privadas dentro de la VPC.

  - Si el balanceador o proxy on-prem no es capaz de resolver o enrutar
    hacia FQDN (solo acepta IPs estáticas), será necesario desplegar un
    Network Load Balancer (NLB) interno en AWS que actúe como destino
    estático y reenvíe al ALB/API Gateway real.

  - Se pierde la IP origen real del cliente (source IP) en la aplicación
    final, ya que el tráfico llega desde el proxy/reverse-proxy on-prem
    o desde el NLB.

- En Azure:

  - Similar: Application Gateway, Azure Load Balancer o Front Door deben
    configurarse en modo interno (private).

  - Si se necesita IP estática como destino, usar Azure Private Link +
    Load Balancer interno o directamente un Private Endpoint con IP
    privada estática.

**Conclusión del escenario:** Aunque técnicamente factible para recursos
privados (IaaS), este modelo es altamente desaconsejable en la práctica
por sus múltiples inconvenientes operativos, de rendimiento, coste y
seguridad.

En la mayoría de los casos reales, se prefieren soluciones como AWS
PrivateLink, Azure Private Link, Cloud NGFW o arquitecturas de ingreso
directo con WAF + políticas centralizadas.

# Flujos salida

Los servicios cloud se dividen, como ya se explicó, en dos grandes
categorías que determinan completamente cómo pueden salir a Internet o
hacia on-premises:

- **Servicios públicos (PaaS gestionados multi-tenant):** S3, Azure
  Storage Accounts (blobs/queues/tables), Cosmos DB, DynamoDB, API
  Gateway, Azure Functions, etc. → Su tráfico de salida **siempre** sale
  por la red pública del proveedor. No es posible forzar que utilicen
  una conexión privada (DirectConnect, ExpressRoute o VPN) ni redirigir
  su ruta.

- **Servicios desplegados en red privada del cliente (IaaS o PaaS con
  Private Endpoint):** EC2, VMs, AKS/EKS con PrivateLink, RDS/Aurora con
  PrivateLink, etc. → El cliente sí controla completamente su ruta de
  salida.

Por tanto, para los recursos en red privada existen tres modelos
principales de salida a Internet:

## Salida independiente por aplicación o cuenta (modelo descentralizado)

Esta opción es la que actualmente está configurada en Azure.

**AZURE:**\
![Diagrama El contenido generado por IA puede ser
incorrecto.](media/image5.png){width="5.851147200349956in"
height="3.2432556867891513in"}

### Características técnicas

Cada VNet o cada aplicación dispone de su propio NAT Gateway (o conjunto
de Public IP + NAT en UDR 0.0.0.0/0).

Los servicios públicos (Storage, Cosmos DB, etc.) siguen saliendo
directamente por Internet, sin posibilidad de control privado

**Pros**

- Ruta más corta y menor latencia hacia Internet → menor latencia.

- No depende de otros componentes centrales.

**Contras**

- Alto coste acumulado: cada NAT Gateway ≈ 32 €/mes + 0,09 €/GB de
  egress

- Imposible o extremadamente caro inspeccionar todo el tráfico de salida
  con Azure Firewall por aplicación (el coste se multiplica
  rápidamente).

- Dispersión de IPs públicas de salida → dificulta whitelisting en
  terceros.

- Complejidad de gobernanza y auditoría.

## Salida centralizada a través del Hub cloud

Es el modelo actualmente implantado en AWS y que se está extendiendo
como referencia en la
organización.![](media/image6.png){width="5.6499770341207345in"
height="4.522070209973753in"}

### Características

- Todas las VPCs spoke envían su ruta 0.0.0.0/0 hacia TGW del Hub.

- En el hub se puede desplegar un appliance central de inspección
  (actualmente AWS Network Firewall) y dos NAT Gateways centralizados en
  la cuenta de inspección.

- El tráfico saliente a Internet, tras pasar por el firewall ubicado en
  la subred privada, sale hacia los NAT Gateways desplegados en subredes
  públicas, que son los que proporcionan la salida hacia el Internet
  Gateway (IGW). Las IPs públicas asociadas a estos NAT Gateways son
  51.95.22.110 y 51.92.244.21. (Firewall → NAT GW → IGW)

- Los servicios públicos siguen saliendo directamente por Internet.

**Pros**

- Única batería de NAT Gateway → importante ahorro económico.

- IPs de salida conocidas y estáticas (Elastic IP o Public IP del NAT
  GW/NLB).

- Inspección centralizada de todo el tráfico este-oeste y norte-sur
  mediante Network

- Facilidad de auditoría, logging y aplicación de políticas comunes.

- La salida se hace de manera centralizada en el HUB.

- Evita tener que duplicar los NatGW evitando multiplicar los costes de
  estos componentes.

- Toda la infraestructura sale hacia internet con unas IPs fijas
  conocidas.

- Permite incorporar un Network Firewall para controlar las conexiones
  salientes.

1.  **Contras**

- Todo el tráfico de egress pasa por la zona Hub

- coste de procesamiento de datos en Network Firewall (≈ 0,015--0,045
  USD/GB según reglas) y posible cuello de botella.

## Salida centralizada a través de On-Premises (forzar todo el egress por el CPD)

Modelo que fuerza todo el tráfico de salida a Internet de la nube a
pasar por los firewalls/proxy del datacenter local a través de
DirectConnect/ExpressRoute.

![Imagen que contiene Diagrama El contenido generado por IA puede ser
incorrecto.](media/image7.png){width="6.299305555555556in"
height="4.876388888888889in"}

### Características técnicas

- Ruta por defecto 0.0.0.0/0 en las VPCs/VNets apunta al Virtual Private
  Gateway / Virtual Network Gateway (o VPN como fallback).

- Los servicios públicos siguen sin poder usar esta ruta → siguen
  saliendo directamente por Internet.

- Solo afecta al tráfico originado desde recursos en red privada (EC2,
  VMs, contenedores, etc.).

**Pros**

- Reutilización de inversiones existentes: firewalls, proxy, DLP, CASB,
  etc. on-prem.

- Ahorro significativo en costes de egress:

  - Cloud -\> Internet: 0,045 USD/GB de NatGW + 0,09 USD/GB de salida a
    internet.

  - Cloud -\> On-prem -\> Internet: 0,02 USD/GB por tráfico a través de
    Direct Connect (DX)

- IP pública de salida única y conocida (la del CPD).

**Contras**:

- Exceso de saltos: tráfico puede dar vueltas absurdas (Trafico de
  internet a AST, nube-hub, nube-app y la vuelta)

- Latencia más elevada (decenas o cientos de ms adicionales).

- Cuello de botella y posible saturación de la conectividad privada
  (DX/ExpressRoute).

- Punto único de fallo crítico (si cae DX, fallback a VPN suele ser
  insuficiente para tráfico Internet masivo).

- Problema de control este-oeste: ¿se mantiene inspección en cloud o se
  confía ciegamente en el tráfico que viene de on-prem?

- Complejidad operativa alta (gestión de rutas asimétricas, MTU, etc

- 

# Trafico Este-Oeste

Hasta la fecha no existe ningún requisito de negocio que obligue a que
dos aplicaciones desplegadas en diferentes cuentas, proyectos o spokes
se comuniquen directamente mediante direccionamiento privado. No
obstante, es previsible que esta necesidad aparezca en el futuro, por lo
que conviene definir desde ya el modelo objetivo y sus implicaciones.

## Conectividad Este-Oeste

- **No existe transitividad automática entre VPC/VNet peering**. Aunque
  todas las spokes estén conectadas al Hub, una spoke NO puede llegar
  directamente a otra spoke si solo se utilizan peerings bilaterales o
  conexiones individuales al Hub.

- Modelos necesarios para habilitar la comunicación spoke-to-spoke con
  IPs privadas:

  --------------------------------------------------------------------------
  Proveedor   Componente requerido   Comentario
  ----------- ---------------------- ---------------------------------------
  AWS         Transit Gateway (TGW)  Nativo, escalable y recomendado.
              desplegado en el Hub   Permite transitividad completa y
                                     segmentación por Route Tables.

  Azure       Virtual Network        Azure no ofrece transitividad nativa
              Gateway + NVA (o Azure con simples VNet peerings. Se necesita
              Route Server + NVA)    un router/NVA en el Hub que haga
                                     forwarding.
  --------------------------------------------------------------------------

**Conclusión de conectividad:** Sin uno de estos componentes centrales
(TGW en AWS o Virtual WAN/NVA en Azure) es imposible la comunicación
privada spoke-to-spoke. Por tanto, si en el futuro se requiere este
tráfico, deberá desplegarse previamente dicho componente en el Hub.

## Seguridad del tráfico Este-Oeste

Una vez habilitada la conectividad privada entre aplicaciones:

- Es obligatorio poder controlar y auditar qué flujos están permitidos.

- La única forma efectiva y escalable de aplicar políticas granulares es
  mediante un **firewall de red centralizado** en el Hub que inspeccione
  todo el tráfico Este-Oeste (y también Norte-Sur si se desea).

  - AWS → AWS Network Firewall o NVA de terceros sobre TGW.

  - Azure → Azure Firewall (o NVA) integrado en Virtual WAN o en una
    VNet Hub.

- Alternativa: mantener las aplicaciones completamente aisladas (denegar
  spoke-to-spoke por diseño). Esta opción es válida mientras no exista
  necesidad real de comunicación, pero cambiarla cuando ya haya decenas
  o cientos de cargas en producción resulta extremadamente costoso y
  arriesgado.

# Conclusiones

## Flujos de entrada (acceso a las aplicaciones)

- **No se recomienda forzar el tráfico de entrada a través de
  on-premises** ni realizar modificaciones profundas en la arquitectura
  actual. Este cambio introduce complejidad significativa, obliga a
  rediseñar componentes ya en producción y, en todo caso, **no es
  aplicable a servicios públicos (PaaS)** que por diseño solo son
  accesibles mediante endpoints públicos del proveedor.

- Las aplicaciones quedarán expuestas exclusivamente por puertos web
  (443/HTTPS y, en casos puntuales, 80/HTTP redirect). Dado que el
  tráfico viaja cifrado de extremo a extremo, la inspección profunda
  (deep packet inspection) a nivel de red aporta un valor muy limitado.

- La protección de las aplicaciones recae correctamente en **Web
  Application Firewalls (WAF)** gestionados (AWS WAF, Azure Front Door
  WAF, Cloudflare, etc.), que sí son capaces de analizar el contenido
  descifrado de las peticiones HTTPS y bloquear ataques de capa 7 (OWASP
  Top 10, SQLi, XSS, RCE, etc.).

**Riesgo residual**: ataques de denegación de servicio (DoS/DDoS) de
capa 3/4 y de capa 7 a gran escala. Aunque los WAF incluyen mecanismos
de rate-limiting y mitigación gestionada, un ataque sostenido puede
generar costes adicionales importantes. Las soluciones de protección
DDoS dedicada del proveedor (AWS Shield Advanced, Azure DDoS Protection
Standard/Enterprise, etc.) son efectivas pero tienen un coste elevado y
solo se justificarían en aplicaciones críticas o con alto riesgo
reputacional.

**Recomendación final de ingreso**: mantener la arquitectura actual:
exposición directa con WAF obligatorio en todas las aplicaciones.

## Flujos de salida (egress desde la nube)

- **Debe abandonarse progresivamente el modelo de salida independiente
  por aplicación/cuenta**, ya que genera una multiplicación inaceptable
  de NAT Gateways y la imposibilidad económica de inspeccionar todo el
  tráfico de salida.

- Se plantean dos opciones viables de centralización: Si se centralizan
  en el HUB, se recomienda el instalar un Nework Firewall para tener
  control y visibilidad del tráfico saliente.

+--------------+--------------------------------+----------------------+
| Opción       | Ventajas principales           | Inconvenientes       |
|              |                                | principales          |
+==============+================================+======================+
| Centralizada | \- Inspección y control total  | \- Coste de          |
| en Hub cloud | con Network Firewall           | procesamiento en     |
|              |                                | Firewall             |
|              | \- IPs de salida conocidas y   | (\~0,015-0,045       |
|              | estáticas                      | \$/GB)               |
|              |                                |                      |
|              | \- Buen equilibrio             | \- Ligero aumento de |
|              | coste/rendimiento/seguridad    | latencia             |
+--------------+--------------------------------+----------------------+
| Centralizada | \- Reutilización de            | \- Latencia muy      |
| en           | firewalls/proxy/DLP ya         | elevada y tromboneo  |
| on-premises  | existentes                     |                      |
|              |                                | \- Cuello de botella |
|              | \- Ahorro significativo en     | en conectividad      |
|              | egress (\~0,02 \$/GB vía DX/ER | privada              |
|              | vs \~0,09 \$/GB directo)       |                      |
|              |                                | \- Punto único de    |
|              | \- IP pública única de salida  | fallo crítico        |
|              |                                |                      |
|              |                                | \- Duda sobre cómo   |
|              |                                | tratar tráfico       |
|              |                                | este-oeste           |
+--------------+--------------------------------+----------------------+

## Trafico Este-Oeste: 

Aunque hoy no sea obligatorio, el modelo de referencia debe incluir
Transit Gateway (AWS) o Firewall central de red desde el principio. Esto
evita complejos rediseños posteriores y garantiza que, cuando aparezca
la necesidad legítima de comunicación [entre]{.underline} aplicaciones,
se pueda habilitar de forma segura, controlada y auditable.

# Opciones de firewall centralizado en la nube.

Para poder inspeccionar y controlar el tráfico que pasa por el Hub
(salida a Internet y futura comunicación Este-Oeste entre aplicaciones)
es necesario desplegar un firewall de red centralizado. En la actualidad
existen **tres enfoques claramente diferenciados**:

- **Firewalls cloud-native** Soluciones desarrolladas y gestionadas
  directamente por el proveedor de nube (AWS Network Firewall, Azure
  Firewall). Están diseñadas desde su origen para integrarse de forma
  nativa con los servicios de tránsito (Transit Gateway, Virtual WAN,
  etc.) y ofrecen alta disponibilidad y autoescalado completamente
  automáticos, sin intervención del cliente.

- **Firewalls third-party gestionados (Firewall-as-a-Service / FWaaS)**
  Servicios NGFW ofrecidos directamente por fabricantes de seguridad
  líderes (Palo Alto Cloud NGFW, Fortinet FortiGate-VM Cloud, Check
  Point CloudGuard, Cisco Secure Firewall Cloud, etc.) y desplegados
  como servicio gestionado dentro del Marketplace del proveedor cloud.
  El fabricante se encarga del ciclo de vida, alta disponibilidad
  automática y autoescalado elástico (normalmente a través de Gateway
  Load Balancer en AWS o mecanismos equivalentes en Azure/GCP). El
  cliente solo define políticas y consume el servicio.

- **Firewalls third-party tradicionales (NVA -- Network Virtual
  Appliance)** Productos de los mismos fabricantes de seguridad (Palo
  Alto VM-Series, Fortinet FortiGate-VM, Check Point CloudGuard VM,
  etc.) que se despliegan como máquinas virtuales o contenedores dentro
  de la nube. Funcionan de manera similar a los appliances físicos
  on-premises, por lo que la alta disponibilidad, el escalado y el ciclo
  de vida del software deben ser gestionados por los equipos del cliente
  (pares HA, autoscaling groups, upgrades manuales, etc.).

  --------------------------------------------------------------------------------
  Característica    Cloud-Native   Third-Party Gestionado        Third-Party
                    (proveedor)    (FWaaS)                       Tradicional (NVA)
  ----------------- -------------- ----------------------------- -----------------
  Ejemplos          AWS Network    Palo Alto Cloud NGFW\         Palo Alto
                    Firewall Azure Fortinet FortiGate Cloud\     VM-Series
                                   Check Point CloudGuard        Fortinet
                                   managed Cisco Secure Firewall FortiGate-VM
                                   Cloud                         Check Point VM\
                                                                 Cisco FTDv

  Quién gestiona la Proveedor      Fabricante de seguridad       Cliente
  infraestructura   cloud                                        

  Alta              Automática     Automática (gestionada por el Manual o
  disponibilidad    (99,99 % SLA   fabricante)                   semi-automática
                    del proveedor)                               (pares HA,
                                                                 scripts)

  Autoescalado      Automático e   Automático e ilimitado (GWLB, Manual o con
                    ilimitado      Virtual WAN, etc.)            autoscaling
                                                                 groups
                                                                 personalizados

  Tiempo de         Minutos        Minutos                       Horas / días
  despliegue                                                     

  Integración con   Nativa al 100  Nativa (diseñada para ello)   Requiere
  Transit Gateway / %                                            configuración
  Virtual WAN                                                    adicional

  Madurez de threat Buena, pero    Muy alta (ML, zero-day,       Muy alta (igual
  intelligence y    generalmente   sandboxes propias)            que on-prem)
  reglas            menos madura                                 

  Consistencia con  Baja           Alta (misma consola           Muy alta
  políticas on-prem (políticas     Panorama/FortiManager/etc.)   
                    distintas)                                   

  Modelo de coste   Por hora + GB  Licencia del fabricante + GB  Licencia + coste
  típico            procesado      procesado                     de VMs +
                                                                 operaciones

  Complejidad       Muy baja       Baja                          Alta
  operativa                                                      
  --------------------------------------------------------------------------------

**En resumen:**

- **Soluciones cloud-native** (AWS Network Firewall, Azure Firewall) y
  **third-party gestionadas** (Palo Alto Cloud NGFW, FortiGate CNF,
  etc.) simplifican enormemente el despliegue y la operación: el
  proveedor o el fabricante se encarga de la infraestructura, la alta
  disponibilidad y el autoescalado. El cliente solo debe definir y
  mantener las reglas de seguridad. Modelo de pago: **coste fijo de
  despliegue** + **variable por GB de tráfico procesado**.

- **Soluciones third-party tradicionales** (VM-Series, FortiGate-VM,
  Check Point VM, etc.) requieren despliegue, configuración y
  mantenimiento manual de las instancias (parejas HA, autoscaling
  groups, upgrades, monitoreo, etc.), lo que aumenta significativamente
  la complejidad operativa. Modelo de pago: **licencia del fabricante**
  (normalmente anual o PAYG) + **coste de las máquinas virtuales**
  subyacentes.

En la práctica, las dos primeras categorías ofrecen el menor esfuerzo
operativo y mayor agilidad, mientras que la tercera solo se justifica
cuando se necesita continuidad exacta con políticas y equipos
on-premises o cuando hay requisitos regulatorios/compliance que obligan
a un fabricante concreto.

## Costes de referencia

**Azure (730h/mes)**

  -----------------------------------------------------------------------
                    Coste fijo        Coste Variable    Total (1 TB)
  ----------------- ----------------- ----------------- -----------------
  Azure Firewall\   912,50 USD        0,02 USD          932 USD
  Standard                                              

  PaloAlto NGWF     1642 USD          0,03 USD          1671,30 USD
  (cloud)                                               

  Palo Alto VM-300\ 2799 USD          \-                2799 USD
  (2 instancias +                                       
  LB)                                                   

  Fortigate Cloud\  Consultar         Consultar         Consultar
  (Managed                                              
  Fortigate                                             
  Service)                                              

  FortiGate VM-4 (2 Consultar         \-                Consultar
  instancias)                                           
  -----------------------------------------------------------------------

- Azure Standard:
  <https://azure.microsoft.com/en-us/pricing/details/azure-firewall/>

- Palo Alto NGFW con addons "Advanced Threat Prevention", "Advanced URL
  Filtering" y "Centralized Manament (panorama)":\
  <https://docs.paloaltonetworks.com/cloud-ngfw-azure/reference/cloud-ngfw-for-azure-pricing>
  y
  <https://www.paloaltonetworks.com/resources/tools/ngfw-for-aws-azure-estimator>

- Fortine MFGS:
  <https://www.fortinet.com/content/dam/fortinet/assets/data-sheets/og-mfgs.pdf>

- Fortinet VM04:
  <https://www.fortinet.com/products/private-cloud-security/fortigate-virtual-appliances>

Se recomienda contactar con los fabricantes para precios ya que no son
públicos.
