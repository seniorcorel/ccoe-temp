**Azure - Private Endpoints**

Despliegue de endpoints privados en spokes con zonas privadas DNS en el
hub.

Ficha de control documental

+---------------------------------------------------------------------------------------------+
| Información del documento                                                                   |
+=====================================+=======================================================+
| Versión                             | 1.0                                                   |
+-------------------------------------+-------------------------------------------------------+
| Clasificación                       | Uso Interno                                           |
+-------------------------------------+-------------------------------------------------------+
| Autor/es                            | Administrador                                         |
+-------------------------------------+-------------------------------------------------------+

+-----------------------------------------------------------------------------------------------+
| Registro de cambios                                                                           |
+:==================:+:==================:+:==================:+:==============================:+
| Versión            | Fecha              | Autor              | Descripción                    |
+--------------------+--------------------+--------------------+--------------------------------+
| 1.0                | 31/10/2025         | Rubén Tejada,      | Primera versión del documento  |
|                    |                    | David Madorrán     |                                |
|                    |                    | Torralba (CCoE)    |                                |
+--------------------+--------------------+--------------------+--------------------------------+
| 2.0                | 21/11/2025         | Rubén Tejada       | Cambios código endpoints.      |
|                    |                    | (CCoE)             |                                |
+--------------------+--------------------+--------------------+--------------------------------+
|                    |                    |                    |                                |
+--------------------+--------------------+--------------------+--------------------------------+
|                    |                    |                    |                                |
+--------------------+--------------------+--------------------+--------------------------------+

+---------------------------------------------------------------------------------------+
| Control de revisiones                                                                 |
+:==================:+:==================:+:======================:+:==================:+
| Fecha              | Revisado por       | Área                   | Próxima revisión   |
+--------------------+--------------------+------------------------+--------------------+
| 17/11/2025         | ALBERTO ARANDA     | CCoE                   |                    |
|                    | CABRERIZO          |                        |                    |
+--------------------+--------------------+------------------------+--------------------+
| 26/11/2025         | ALBERTO ARANDA     | CCoE                   |                    |
|                    | CABRERIZO          |                        |                    |
+--------------------+--------------------+------------------------+--------------------+
|                    |                    |                        |                    |
+--------------------+--------------------+------------------------+--------------------+
|                    |                    |                        |                    |
+--------------------+--------------------+------------------------+--------------------+

+-----------------------------------------------------------------------------+
| Distribución                                                                |
+:=======================:+:=======================:+:=======================:+
| Nombre                  | Área                    | Entidad                 |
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

2\. Motivo [6](#motivo)

3\. Explicación Técnica [7](#explicación-técnica)

3.1. Componentes Clave [7](#componentes-clave)

3.2. Flujo de Resolución DNS [7](#flujo-de-resolución-dns)

3.3. Naming de los Endpoints [8](#naming-de-los-endpoints)

4\. Código Terraform a Utilizar [9](#ejemplo-terraform)

5\. Ejemplo Completo [11](#ejemplo-completo)

5.1. Creacion Recurso + Endpoint [**¡Error! Marcador no
definido.**](#_Toc212802416)

5.2. Creación registro DNS [**¡Error! Marcador no
definido.**](#_Toc212802417)

# Introducción

> En el contexto de la arquitectura de red hub-and-spoke en Azure, esta
> guía explica la estrategia para desplegar Private Endpoints en cada
> spoke (redes virtuales dedicadas a workloads específicas) mientras se
> mantiene el DNS centralizado en el hub (la red virtual central que
> gestiona servicios compartidos como firewalls y DNS). Esta
> aproximación asegura conectividad privada segura a servicios PaaS
> (como OpenAI, Azure Storage o SQL Database) sin exponerlos a internet
> público, al tiempo que simplifica la gestión de la resolución de
> nombres.

![Diagrama El contenido generado por IA puede ser
incorrecto.](media/image1.png){width="6.299305555555556in"
height="4.517361111111111in"}

# Motivo

La arquitectura hub-and-spoke es ideal para entornos empresariales
escalables, donde el hub actúa como punto central de conectividad
(incluyendo peering con on-premises vía VPN o ExpressRoute) y los spokes
aíslan workloads para mejorar la seguridad y el cumplimiento normativo.

- **Despliegue de Private Endpoints en spokes:** Permite que cada
  workload acceda a servicios PaaS de manera privada y dedicada,
  minimizando la latencia y evitando el paso por el hub para tráfico
  intra-spoke. Esto reduce la complejidad en el hub y evita límites de
  rutas (hasta 400 en VNets). Si un solo spoke necesita acceso, es
  eficiente crearlo allí; solo para accesos multi-spoke, se
  centralizarían en el hub.

- **DNS centralizado en el hub:** Centraliza la gestión de Azure Private
  DNS Zones para evitar duplicación y overhead administrativo. En
  escenarios multi-subscripción o multi-región, un solo conjunto de
  zonas en el hub permite enlazar todos los spokes (y el hub) a las
  mismas zonas, asegurando resolución consistente. Esto facilita la
  integración híbrida (on-premises) mediante forwarders DNS en el hub y
  soporta escalabilidad (hasta miles de enlaces por zona).

# Explicación Técnica

## Componentes Clave

**Private Endpoint:** Un interfaz de red privado en una subred del spoke
que asigna una IP privada del VNet al servicio PaaS, permitiendo acceso
vía Azure Private Link sin gateways públicos.

**Azure Private DNS Zone:** Zona DNS privada en el hub que resuelve
FQDNs públicos (e.g., mystorage.blob.core.windows.net) a IPs privadas de
los endpoints. Se enlaza al VNet del hub y a todos los spokes vía
virtual network links.

**DNS Resolution:** Los VNets de spokes configuran servidores DNS
personalizados apuntando al Azure DNS Private Resolver (o forwarders) en
el hub (IP e.g., 10.0.0.4). Esto resuelve consultas hacia las zonas
privadas sin necesidad de enlazar cada spoke directamente (evitando
overhead en entornos con cientos de spokes).

## Flujo de Resolución DNS

1.  Una VM en un spoke resuelve un FQDN PaaS (e.g.,
    storage.blob.core.windows.net).

2.  El DNS del spoke reenvía al resolver en el hub.

3.  El resolver consulta la Private DNS Zone enlazada al hub,
    devolviendo la IP privada del endpoint en ese spoke.

4.  El tráfico fluye privadamente vía VNet peering (hub-spoke) o
    directamente si es intra-spoke.

## Naming de los Endpoints

> El naming en la landing zone de Azure sigue el siguiente formato:

- Naming: {recurso}-{proyecto}-{entorno}-{descriptor}

- \<recurso\>: Abreviación del tipo de recurso/servicio, en concreto
  para Private Enpoints es "pep".

- \<proyecto\>: Nombre identificativo del proyecto.

- \<entorno\>: pre o pro (Preproducción y Producción respectivamente).

- \<descriptor\>: Nombre identificativo del recurso, sólo debe contener
  letras y guiones.

# Ejemplo Terraform

Ejemplo de configuración de un private endpoint de una cuenta de
almacenamiento (incluye registro en la zona DNS en el hub). Información
necesaria:

- ID de la suscripción HUB

- Nombre del resource group donde está la zona en el HUB

- Nombre de la zona DNS (ej: "privatelink.blob.core.windows.net")

- Nombre del registro DNS (ej: "custom_domain")

## Recuperar información del HUB

Es necesario recuperar la zona DNS privada de la suscripción del HUB,
para ello, configuramos el proveedor y con un data, conseguimos la zona.

![Texto El contenido generado por IA puede ser
incorrecto.](media/image2.png){width="4.109662073490814in"
height="2.190179352580927in"}

## Crear endpoint privado

En el recuadro amarillo se indica el nombre del registro DNS a crear y
la referencia a la zona donde he ha de crear (extraída del punto
anterior)

![Texto El contenido generado por IA puede ser
incorrecto.](media/image3.png){width="4.791046587926509in"
height="3.4109339457567804in"}

##   

# Ejemplo Completo

Creación de Document Intelligence + Private Endpoint.

Resaltado en rojo la parte que afecta al DNS.

\### PROVIDER HUB \####

**provider \"azurerm\"** {

  alias           = \"hub\"

  subscription_id = \"3bf8fef8-3120-4cbe-95f0-31b871609a35\"

  features {}

}

\# Data source para zona DNS privada del Hub

**data \"azurerm_private_dns_zone\" \"hub_cognitive\"** {

  provider            = azurerm.hub

  name                = \"privatelink.cognitiveservices.azure.com\"

  resource_group_name = \"lz-ss-spn-rg-private-zones-hub\"

}

\# Document Intelligence Service - FormRecognizer en West Europe

\# Naming: cog-{proyecto}-{entorno}-{descriptor}

**resource \"azurerm_cognitive_account\" \"document_intelligence\"** {

  name                  = \"cog-PROYECTO-\${var.entorno}-docint\"

  location              = \"West Europe\" \# Región donde está
disponible

  resource_group_name   = var.resource_group_name

  kind                  = \"FormRecognizer\"

  sku_name              = \"S0\"

  custom_subdomain_name = \"docint-PROYECTO-\${var.entorno}\"

  \# Configuración de red privada

  public_network_access_enabled = false

  \# Configuración de identidad administrada

  identity {

    type = \"SystemAssigned\"

  }

  \# Tags para gestión y monitoreo

  tags = merge(var.default_tags, {

    servicio = \"Document Intelligence Service\"

  })

  lifecycle {

    ignore_changes = \[tags\[\"fecha-modificacion\"\]\]

  }

}

\### private endpoint \####

\# Naming: pe-{proyecto}-{entorno}-{descriptor}

**resource \"azurerm_private_endpoint\" \"docint_private_endpoint\"** {

  name = \"pe-PROYECTO-\${var.entorno}-docint\"

  location            = \"spaincentral\"

  resource_group_name = var.resource_group_name

  subnet_id           = var.private_endpoints_subnet_id \# Subnet ID
where the private endpoint will be deployed

  private_service_connection {

    name                           =
\"pec-PROYECTO-\${var.entorno}-docint\"

    private_connection_resource_id =
azurerm_cognitive_account.document_intelligence.id

    subresource_names              = \[\"account\"\] \# Subresource for
Cognitive Services

    is_manual_connection           = false

  }

  private_dns_zone_group {

    name                 =
azurerm_cognitive_account.document_intelligence.custom_subdomain_name

    private_dns_zone_ids =
\[data.azurerm_private_dns_zone.hub_cognitive.id\]

  }

  tags = merge(var.default_tags, {

    servicio = \"Document Intelligence Private Endpoint\"

  })

  lifecycle {

    ignore_changes = \[tags\[\"fecha-modificacion\"\]\]

  }

}
