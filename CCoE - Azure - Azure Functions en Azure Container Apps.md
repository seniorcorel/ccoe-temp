**Despliegue de Azure Functions en Azure Container Apps**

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
| 1.0                | 24/10/2025         | Pedro Aibar Marco  | Primera versión del documento  |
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
| 18/11/2025         | ALBERTO ARANDA     | AST - CCoE             |                    |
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

Resumen ejecutivo

Azure Functions en Container Apps es la solución recomendada por
Microsoft para desplegar aplicaciones serverless en contenedores,
combinando la simplicidad del modelo Functions con la flexibilidad de
Kubernetes (KEDA) sin gestionar clusters.

La principal ventaja es que el código permanece exactamente igual, solo
cambia la infraestructura de despliegue, permitiendo containerizar las
aplicaciones mediante Docker y desplegarlas en Azure Container Apps
Environment con escalado automático a cero y auto-scaling basado en
eventos. Soporta completamente Durable Functions (con MSSQL o DTS para
auto-scaling), todos los triggers y bindings estándar, integración
nativa con VNet sin costos de Premium Plan, y CI/CD automatizado con
GitHub Actions.

Microsoft recomienda esta arquitectura para microservicios, aplicaciones
que requieren integración VNet sin sobrecostos, control avanzado de
escalado con KEDA, y portabilidad entre entornos, siendo ideal para
modernización cloud-native y preparación multi-cloud.

Contenido

# Contenido {#contenido .TOC-Heading}

[1. Contexto [5](#contexto)](#contexto)

[2. ¿Qué es Azure Container Apps?
[6](#qué-es-azure-container-apps)](#qué-es-azure-container-apps)

[3. Arquitectura de Despliegue
[7](#arquitectura-de-despliegue)](#arquitectura-de-despliegue)

[4. Proceso de despliegue
[8](#proceso-de-despliegue)](#proceso-de-despliegue)

[4.1. Crear Recursos de Azure con Terraform
[8](#crear-recursos-de-azure-con-terraform)](#crear-recursos-de-azure-con-terraform)

[4.2. Crear dockerfile [11](#crear-dockerfile)](#crear-dockerfile)

[5. Comparación: Functions vs Container Apps
[12](#comparación-functions-vs-container-apps)](#comparación-functions-vs-container-apps)

[6. Comparación: Flex Consumption Plan vs Container Apps
[13](#comparación-flex-consumption-plan-vs-container-apps)](#comparación-flex-consumption-plan-vs-container-apps)

[7. Conclusiones [14](#conclusiones)](#conclusiones)

[4.3. Ventajas Principales
[14](#ventajas-principales)](#ventajas-principales)

[4.4. Consideraciones [14](#consideraciones)](#consideraciones)

[8. Referencias Oficiales
[15](#referencias-oficiales)](#referencias-oficiales)

[7.1 Documentación Principal
[15](#documentación-principal)](#documentación-principal)

[7.2 Durable Functions [15](#durable-functions)](#durable-functions)

[7.4 Repositorio Oficial
[15](#repositorio-oficial)](#repositorio-oficial)

# Contexto

Azure Functions ahora ofrece integración nativa con Azure Container
Apps, proporcionando una solución moderna y flexible para desplegar
aplicaciones serverless en contenedores. Esta guía explica cómo realizar
el despliegue y configurar CI/CD

# ¿Qué es Azure Container Apps?

En este punto se pretende definir claramente el modelo de arquitectura
que seguirá la aplicación, los entornos necesarios, clasificación de
recursos según su función y comunicaciones a nivel de red.

Azure Container Apps es un servicio serverless que permite ejecutar
aplicaciones en contenedores con las siguientes características:

- Auto-escalado basado en eventos usando KEDA (Kubernetes Event-driven
  Autoscaling)

- Escalado a cero para ahorrar costos

- Integración con redes virtuales (VNet)

- Soporte para múltiples contenedores y sidecars

- Basado en Kubernetes sin la complejidad de gestionarlo

Azure Functions en Container Apps soporta:

- **Todos los triggers y bindings estándar** (con algunas excepciones
  menores)

- HTTP triggers, Timer triggers, Service Bus, Event Hubs, y más

- **Durable Functions** con proveedores MSSQL y DTS

- Managed Identity para autenticación

- **El mismo código** que en Azure Functions tradicional

**Nota Importante:** El código de tus Azure Functions permanece
exactamente igual. Solo cambia la infraestructura donde se despliega y
algunas configuraciones específicas.

![Escenarios de ejemplo para Azure Container
Apps.](media/image1.png){width="4.981594488188977in"
height="2.8540780839895015in"}

# Arquitectura de Despliegue

![Diagrama El contenido generado por IA puede ser
incorrecto.](media/image2.png){width="6.143999343832021in"
height="4.444015748031496in"}

La arquitectura típica incluye los siguientes componentes de Azure:

+-------------------------------------------------------------------------------+
|                                                                               |
+:================================:+:==========================================:+
| **Componente**                   | **Descripción**                            |
+----------------------------------+--------------------------------------------+
| **Container Registry**           | Azure Container Registry (ACR) para        |
|                                  | almacenar imágenes Docker                  |
+----------------------------------+--------------------------------------------+
| **Container Apps Environment**   | Entorno que hospeda las Container Apps con |
|                                  | red y configuración compartida             |
+----------------------------------+--------------------------------------------+
| **Container App**                | La aplicación de Azure Functions           |
|                                  | ejecutándose en contenedor con             |
|                                  | kind=functionapp                           |
+----------------------------------+--------------------------------------------+
| **Storage Account**              | Almacenamiento para logs, estado de        |
|                                  | triggers y bindings de Functions           |
+----------------------------------+--------------------------------------------+

# Proceso de despliegue

## Crear Recursos de Azure con Terraform

\# ==================== CONTAINER APP (Azure Functions)
====================

resource \"azurerm_container_app\" \"function_app\" {

name = \"mi-function-app\"

container_app_environment_id = azurerm_container_app_environment.env.id

resource_group_name = azurerm_resource_group.functions.name

revision_mode = \"Single\"

\# ==================== SECRETS ====================

\# Obligatorio para autenticarse con ACR

secret {

name = \"acr-password\"

value = azurerm_container_registry.acr.admin_password

}

\# CRÍTICO: AzureWebJobsStorage como secret

secret {

name = \"storage-connection-string\"

value = azurerm_storage_account.functions.primary_connection_string

}

\# ==================== REGISTRY CONFIG ====================

registry {

server = azurerm_container_registry.acr.login_server

username = azurerm_container_registry.acr.admin_username

password_secret_name = \"acr-password\"

}

\# ==================== TEMPLATE ====================

template {

min_replicas = 0 \# ✅ Scale to zero

max_replicas = 10

container {

name = \"mifuncion\"

image = \"\${azurerm_container_registry.acr.login_server}/mifuncion:v1\"

cpu = 0.5

memory = \"1Gi\"

\# ==================== VARIABLES DE ENTORNO OBLIGATORIAS
====================

\# ✅ OBLIGATORIA: Azure Storage connection

env {

name = \"AzureWebJobsStorage\"

secret_name = \"storage-connection-string\"

}

\# ✅ OBLIGATORIA: Runtime del worker (python, dotnet, node, etc.)

env {

name = \"FUNCTIONS_WORKER_RUNTIME\"

value = \"python\" \# Cambia según tu runtime: python, dotnet, node,
java, powershell

}

\# ✅ RECOMENDADA: Root de scripts

env {

name = \"AzureWebJobsScriptRoot\"

value = \"/home/site/wwwroot\"

}

\# ✅ RECOMENDADA: Logging habilitado

env {

name = \"AzureFunctionsJobHost\_\_Logging\_\_Console\_\_IsEnabled\"

value = \"true\"

}

\# Opcional: Application Insights (recomendado para monitoreo)

\# env {

\# name = \"APPLICATIONINSIGHTS_CONNECTION_STRING\"

\# value = azurerm_application_insights.insights.connection_string

\# }

}

}

\# ==================== INGRESS ====================

ingress {

external_enabled = true

target_port = 80

traffic_weight {

percentage = 100

latest_revision = true

}

}

\# ==================== TAGS ====================

\# ⚠️ IMPORTANTE: Los tags NO configuran funcionalidad

\# Son solo metadata informativa

tags = {

\"app-type\" = \"azure-functions\"

\"environment\" = \"dev\"

\"managed-by\" = \"terraform\"

}

}

![Texto El contenido generado por IA puede ser
incorrecto.](media/image3.png){width="4.122247375328084in"
height="8.307765748031496in"}

## Crear dockerfile

![Texto El contenido generado por IA puede ser
incorrecto.](media/image4.png){width="5.199279308836395in"
height="2.958161636045494in"}

![Diagrama El contenido generado por IA puede ser
incorrecto.](media/image5.png){width="5.111999125109361in"
height="2.6411986001749783in"}

# Comparación: Functions vs Container Apps

+-----------------------------------------------------------------------------+
| Tabla comparativa                                                           |
+:=======================:+:=======================:+:=======================:+
| **Aspecto**             | **Functions             | **Container Apps**      |
|                         | Tradicional**           |                         |
+-------------------------+-------------------------+-------------------------+
| **Código**              | Mismo código            | Mismo código            |
+-------------------------+-------------------------+-------------------------+
| **Triggers/Bindings**   | Todos soportados        | Todos soportados\*      |
+-------------------------+-------------------------+-------------------------+
| **Durable Functions**   | Sí, con cualquier       | Sí, con MSSQL/DTS       |
|                         | storage                 |                         |
+-------------------------+-------------------------+-------------------------+
| **Escalado**            | Automático nativo       | KEDA (más flexible)     |
+-------------------------+-------------------------+-------------------------+
| **Contenedores**        | Opcional                | Requerido               |
+-------------------------+-------------------------+-------------------------+
| **VNet**                | Requiere Premium        | Nativo                  |
+-------------------------+-------------------------+-------------------------+
| **Deployment Slots**    | Sí                      | No (usar blue-green)    |
+-------------------------+-------------------------+-------------------------+

\* Excepciones menores: Blob Storage Trigger requiere Event Grid, y
algunas funcionalidades del portal no están disponibles.

# Comparación: Flex Consumption Plan vs Container Apps

+-----------------------------------------------------------------------------+
| Tabla comparativa                                                           |
+:=======================:+:=======================:+:=======================:+
| **Feature**             | **Container Apps**      | **Flex Consumption      |
|                         |                         | Plan**                  |
+-------------------------+-------------------------+-------------------------+
| Scale to zero           | ✅ Yes (via KEDA)       | ✅ Yes                  |
+-------------------------+-------------------------+-------------------------+
| Max scale-out           | 1,000 (default 10,      | 1,000                   |
|                         | configurable)           |                         |
+-------------------------+-------------------------+-------------------------+
| Always-on instances     | ✅ Yes                  | ✅ Yes (via             |
|                         | (via *minReplicas*)     | always-ready instances) |
+-------------------------+-------------------------+-------------------------+
| VNet integration        | ✅ Yes                  | ✅ Yes                  |
+-------------------------+-------------------------+-------------------------+
| Custom container        | ✅ Yes (bring your own  | ❌ Limited (no bring    |
| support                 | image)                  | your own container)     |
+-------------------------+-------------------------+-------------------------+
| GPU support             | ✅ Yes (via serverless  | ❌ No                   |
|                         | GPU dedicated workload  |                         |
|                         | profile)                |                         |
+-------------------------+-------------------------+-------------------------+
| Built-in features       | Container Apps feature  | Functions-only features |
|                         | support (KEDA, Dapr,    |                         |
|                         | multi-revisions, mTLS,  |                         |
|                         | sidecars, ingress       |                         |
|                         | control, etc.)          |                         |
+-------------------------+-------------------------+-------------------------+
| Billing model           | Container Apps pricing: | Execution-time +        |
|                         | Consumption plan (vCPU, | always-ready instances  |
|                         | memory, requests) &     |                         |
|                         | Dedicated plan          |                         |
|                         | (workload profile       |                         |
|                         | based)                  |                         |
+-------------------------+-------------------------+-------------------------+

# Conclusiones 

Azure Functions en Container Apps representa una evolución natural del
modelo serverless, ofreciendo mayor flexibilidad sin sacrificar la
simplicidad del modelo de programación de Azure Functions.

## Ventajas Principales

- **Mismo código:** No requiere cambios en la lógica de negocio

- **Portabilidad:** Las aplicaciones en contenedores son más portables
  entre entornos

- **Flexibilidad:** Mayor control sobre el escalado con KEDA

- **Networking:** Integración nativa con VNet sin costos adicionales

- **Microservicios:** Puede ejecutarse junto a otras aplicaciones
  containerizadas

## Consideraciones

- Para Durable Functions con auto-scaling completo, usar MSSQL o DTS
  como storage provider

- No hay deployment slots nativos (usar estrategias blue-green)

- Algunas funcionalidades del portal de Functions no están disponibles

- Blob Storage Trigger requiere Event Grid para auto-scaling

# Referencias Oficiales

Toda la información de este documento está basada en la documentación
oficial de Microsoft:

## 7.1 Documentación Principal

**Azure Functions on Azure Container Apps overview** - Documentación
completa sobre cómo Azure Functions funciona en Container Apps,
incluyendo triggers, bindings y limitaciones.

<https://learn.microsoft.com/en-us/azure/container-apps/functions-overview>

**Azure Container Apps hosting of Azure Functions** - Guía sobre cómo
hospedar Function Apps en Container Apps con soporte completo para
triggers y bindings.

<https://learn.microsoft.com/en-us/azure/azure-functions/functions-container-apps-hosting>

## 7.2 Durable Functions

**Host a Durable Functions app in Azure Container Apps** - Tutorial
completo para hospedar Durable Functions con el backend MSSQL.

<https://learn.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-mssql-container-apps-hosting>

**Quickstart: Create Durable Functions with MSSQL** - Guía rápida para
crear y configurar Durable Functions con SQL Server.

<https://learn.microsoft.com/en-us/azure/azure-functions/durable/quickstart-mssql>

<https://github.com/Azure/container-apps-deploy-action>

## 7.4 Repositorio Oficial

**Azure Functions on Container Apps - GitHub Repository** - Repositorio
oficial con samples, documentación y issues.

<https://github.com/Azure/azure-functions-on-container-apps>
