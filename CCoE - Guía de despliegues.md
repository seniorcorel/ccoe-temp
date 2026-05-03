**Guía de despliegues**

Guía operativa CI/CD. Cubre los flujos de despliegue en AWS y Azure
usando las pipelines centralizadas de Bitbucket.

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
| 1.0                | DD/MM/AAAA         | Pedro Aibar        | Primera versión del documento  |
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

# Contenido {#contenido .TOC-Heading}

[1. Introducción [6](#introducción)](#introducción)

[2. Descripción general [7](#descripción-general)](#descripción-general)

[1.1. Flujo general CI/CD [7](#flujo-general-cicd)](#flujo-general-cicd)

[1.2. Mecanismo de trigger remoto
[7](#mecanismo-de-trigger-remoto)](#mecanismo-de-trigger-remoto)

[1.3. Inicio de los pipelines
[8](#inicio-de-los-pipelines)](#inicio-de-los-pipelines)

[1.4. Logs de los pipelines
[8](#logs-de-los-pipelines)](#logs-de-los-pipelines)

[3. Monitorización con Grafana
[9](#monitorización-con-grafana)](#monitorización-con-grafana)

[1.5. Panel Overview [9](#panel-overview)](#panel-overview)

[1.6. Análisis de fallos [10](#análisis-de-fallos)](#análisis-de-fallos)

[4. Integración Continua (CI)
[11](#integración-continua-ci)](#integración-continua-ci)

[5. Despliegue Continuo (CD)
[12](#despliegue-continuo-cd)](#despliegue-continuo-cd)

[6. Imágenes Docker CI/CD
[13](#imágenes-docker-cicd)](#imágenes-docker-cicd)

[1.7. Versionado [13](#versionado)](#versionado)

[7. Pipelines custom disponibles
[14](#pipelines-custom-disponibles)](#pipelines-custom-disponibles)

[1.8. AWS [14](#aws)](#aws)

[1.9. Azure [14](#azure)](#azure)

[8. Despliegues AWS -- Lambda
[16](#despliegues-aws-lambda)](#despliegues-aws-lambda)

[1.10. Flujo completo [16](#flujo-completo)](#flujo-completo)

[1.11. Qué ver en los logs
[16](#qué-ver-en-los-logs)](#qué-ver-en-los-logs)

[1.12. Variables específicas
[16](#variables-específicas)](#variables-específicas)

[1.13. Migración Zip → Image
[17](#migración-zip-image)](#migración-zip-image)

[9. Despliegues AWS -- ECS
[18](#despliegues-aws-ecs)](#despliegues-aws-ecs)

[1.14. Flujo completo [18](#flujo-completo-1)](#flujo-completo-1)

[1.15. Qué ver en los logs
[18](#qué-ver-en-los-logs-1)](#qué-ver-en-los-logs-1)

[1.16. Estrategias de despliegue
[19](#estrategias-de-despliegue)](#estrategias-de-despliegue)

[1.17. Timeouts configurables
[19](#timeouts-configurables)](#timeouts-configurables)

[1.18. Variables específicas
[19](#variables-específicas-1)](#variables-específicas-1)

[10. Despliegues Azure -- Container Apps
[20](#despliegues-azure-container-apps)](#despliegues-azure-container-apps)

[1.19. Flujo completo [20](#flujo-completo-2)](#flujo-completo-2)

[1.20. Qué ver en los logs
[20](#qué-ver-en-los-logs-2)](#qué-ver-en-los-logs-2)

[1.21. Variables específicas
[20](#variables-específicas-2)](#variables-específicas-2)

[11. Despliegues Azure -- Functions
[22](#despliegues-azure-functions)](#despliegues-azure-functions)

[1.22. Flujo completo [22](#flujo-completo-3)](#flujo-completo-3)

[1.23. Variables específicas
[22](#variables-específicas-3)](#variables-específicas-3)

[12. Despliegues Azure -- Static Web Apps (Frontend)
[23](#despliegues-azure-static-web-apps-frontend)](#despliegues-azure-static-web-apps-frontend)

[1.24. Flujo SWA [23](#flujo-swa)](#flujo-swa)

[1.25. Detección automática del build
[23](#detección-automática-del-build)](#detección-automática-del-build)

[1.26. Pipelines y PRs [24](#pipelines-y-prs)](#pipelines-y-prs)

[1.27. Si falla [24](#si-falla)](#si-falla)

[13. Despliegues AWS -- Frontend (S3 + CloudFront)
[25](#despliegues-aws-frontend-s3-cloudfront)](#despliegues-aws-frontend-s3-cloudfront)

[1.28. Flujo [25](#flujo)](#flujo)

[1.29. Detección automática
[25](#detección-automática)](#detección-automática)

[1.30. Resolución del bucket S3
[25](#resolución-del-bucket-s3)](#resolución-del-bucket-s3)

[1.31. Pipelines [25](#pipelines)](#pipelines)

[1.32. Si falla [26](#si-falla-1)](#si-falla-1)

[14. Health checks por tipo de servicio
[27](#health-checks-por-tipo-de-servicio)](#health-checks-por-tipo-de-servicio)

[1.33. Health check en Lambda: events/health-check.json
[27](#health-check-en-lambda-eventshealth-check.json)](#health-check-en-lambda-eventshealth-check.json)

[15. Escaneo de seguridad (Lacework)
[28](#escaneo-de-seguridad-lacework)](#escaneo-de-seguridad-lacework)

[1.34. Cuándo se puede desactivar un escaneo
[28](#cuándo-se-puede-desactivar-un-escaneo)](#cuándo-se-puede-desactivar-un-escaneo)

[1.35. Diferencias PRE vs PRO
[28](#diferencias-pre-vs-pro)](#diferencias-pre-vs-pro)

[16. Códigos de error [30](#códigos-de-error)](#códigos-de-error)

[1.36. Códigos más comunes
[30](#códigos-más-comunes)](#códigos-más-comunes)

[17. Troubleshooting [31](#troubleshooting)](#troubleshooting)

[1.37. Problemas generales
[31](#problemas-generales)](#problemas-generales)

[1.37.1. La pipeline no arranca
[31](#la-pipeline-no-arranca)](#la-pipeline-no-arranca)

[1.37.2. El trigger remoto falla
[31](#el-trigger-remoto-falla)](#el-trigger-remoto-falla)

[1.37.3. Error «toomanyrequests» de DockerHub
[31](#error-toomanyrequests-de-dockerhub)](#error-toomanyrequests-de-dockerhub)

[1.38. Lambda / ECS / Container Apps / Functions
[31](#lambda-ecs-container-apps-functions)](#lambda-ecs-container-apps-functions)

[18. Variables de entorno
[32](#variables-de-entorno)](#variables-de-entorno)

[1.39. Qué es una «pipe» de Bitbucket
[32](#qué-es-una-pipe-de-bitbucket)](#qué-es-una-pipe-de-bitbucket)

[1.40. DockerHub: por qué se necesitan credenciales
[32](#dockerhub-por-qué-se-necesitan-credenciales)](#dockerhub-por-qué-se-necesitan-credenciales)

[1.41. Jerarquía de variables
[32](#jerarquía-de-variables)](#jerarquía-de-variables)

[1.42. Variables de workspace compartidas
[33](#variables-de-workspace-compartidas)](#variables-de-workspace-compartidas)

[1.43. Naming automático [33](#naming-automático)](#naming-automático)

[19. Checklist operativo
[34](#checklist-operativo)](#checklist-operativo)

[1.44. Antes [34](#antes)](#antes)

[1.45. Durante [34](#durante)](#durante)

[1.46. Después [34](#después)](#después)

[1.47. Timeouts [34](#timeouts)](#timeouts)

[1.48. Cómo re-lanzar solo CD PRO
[34](#cómo-re-lanzar-solo-cd-pro)](#cómo-re-lanzar-solo-cd-pro)

[20. ANEXO: Utilización de Bitbucket
[35](#anexo-utilización-de-bitbucket)](#anexo-utilización-de-bitbucket)

[1.49. Escrutinio y descarga de logs
[35](#escrutinio-y-descarga-de-logs)](#escrutinio-y-descarga-de-logs)

[1.50. Inicio manual de un pipeline
[35](#inicio-manual-de-un-pipeline)](#inicio-manual-de-un-pipeline)

# Introducción

Este documento tiene como objetivo informar sobre la implementación del
ciclo CI/CD. Los repositorios de código están alojados en Bitbucket, y
el proceso de CI/CD se gestiona mediante los pipelines de Bitbucket para
automatizar las pruebas, la integración y el despliegue.

# Descripción general

El ciclo CI/CD se encuentra dividido en los entornos de preproducción
(pre) y producción (pro). Cada aplicación tendrá su propio repositorio
de Bitbucket desde el que se dispararán los pipelines necesarios.

**Los repositorios de aplicación NO ejecutan el CI/CD directamente.** En
su lugar, disparan pipelines en un repositorio centralizado
(xxxx-pipelines) usando una pipe de Bitbucket. Los desarrolladores solo
tienen acceso de lectura al repositorio centralizado.

## Flujo general CI/CD

![](media/image1.png){width="6.0in" height="2.0in"}

El flujo se compone de 4 pasos secuenciales. Los 3 primeros son
automáticos; el último (PRO CD) requiere aprobación manual. Cada paso se
ejecuta en dos pipelines: un trigger en el repo de la app y la ejecución
real en el repo centralizado.

## Mecanismo de trigger remoto

![](media/image2.png){width="6.0in" height="1.6666666666666667in"}

La pipe atlassian/trigger-pipeline es una imagen Docker que Bitbucket
descarga de DockerHub. Por eso se necesitan credenciales de DockerHub
(DOCKERHUB_USERNAME/PASSWORD) para evitar el rate limiting. La pipe
obtiene un token OAuth temporal con APP_ID/APP_SECRET y lo usa para
disparar la pipeline remota.

## Inicio de los pipelines

1.  Commit en rama «main»: PRE CI se inicia automáticamente.

2.  Tras otra pipeline: PRE CD se ejecuta tras PRE CI, PRO CI tras PRE
    CD.

3.  Manual: PRO CD se inicia manualmente desde Bitbucket.

## Logs de los pipelines

Los logs del repo de app solo muestran que el trigger se lanzó. Los logs
reales están en el repo de pipelines (\*-pipelines) en Bitbucket.

# Monitorización con Grafana

Para tener una visión global del estado de todas las pipelines CI/CD, se
ha desplegado un dashboard de Grafana accesible en:

https://eks-ccoe.apli.aragon.es

## Panel Overview

  -----------------------------------------------------------------------
  Métrica                             Descripción
  ----------------------------------- -----------------------------------
  Running                             Pipelines en ejecución

  Pending                             Pipelines en cola

  System Errors (24h)                 Errores de infraestructura EKS

  Build/Test Errors (24h)             Fallos de build o tests

  Success Rate                        \% pipelines exitosas

  Active Repos                        Repos con actividad

  Error Types                         Distribución Exit Code / System
                                      Error
  -----------------------------------------------------------------------

![](media/image3.png){width="5.5in" height="2.046220472440945in"}

## Análisis de fallos

  -----------------------------------------------------------------------
  Panel                               Qué muestra
  ----------------------------------- -----------------------------------
  Pipeline Activity Over Time         Gráfica temporal running/pending

  Top 10 Repos Failures               Repos con más fallos 24h

  Pipeline Duration p50/p95           Percentiles de duración

  Failed Pipelines Detail             Detalle por repo, pipeline, branch,
                                      razón
  -----------------------------------------------------------------------

![](media/image4.png){width="5.5in" height="1.8616163604549432in"}

Consejo: revisar Grafana antes de desplegar a PRO permite detectar
problemas sistémicos.

# Integración Continua (CI)

El CI se ejecuta en el repositorio centralizado de pipelines. Los pasos
son: setup del pipeline, login cloud (OIDC/Service Principal), build
imagen Docker, security scan con Lacework, push a ECR/ACR, y
almacenamiento de metadatos en SSM/Key Vault.

# Despliegue Continuo (CD)

El CD recupera los metadatos del artefacto generado en CI, despliega la
nueva imagen, ejecuta health checks, y realiza rollback automático si la
verificación falla.

# Imágenes Docker CI/CD

630763372446.dkr.ecr.eu-south-2.amazonaws.com/bitbucket-pipelines/\
├── ci-aws \# CI Lambda, ECS, SAM\
├── cd-aws \# CD deploys AWS\
├── ci-azure \# CI Container Apps, Functions\
├── cd-azure \# CD deploys Azure\
├── ci-azure-frontend \# CI/CD Static Web Apps\
└── ci-frontend \# CI/CD Frontend S3+CloudFront

  -----------------------------------------------------------------------
  Servicio                Imagen CI               Imagen CD
  ----------------------- ----------------------- -----------------------
  Lambda (AWS)            ci-aws                  cd-aws

  ECS/Fargate (AWS)       ci-aws                  cd-aws

  Container Apps (Azure)  ci-azure                cd-azure

  Functions (Azure)       ci-azure                cd-azure

  Frontend SWA (Azure)    ci-azure-frontend       (integrado)

  Frontend S3+CF (AWS)    ci-frontend             (integrado)
  -----------------------------------------------------------------------

## Versionado

Las imágenes usan semver. Los tags se publican como variables de
workspace en Bitbucket (CI_AWS_VERSION, CD_AWS_VERSION,
CI_AZURE_VERSION, CD_AZURE_VERSION).

# Pipelines custom disponibles

  -----------------------------------------------------------------------
  Proyecto                Repo pipelines          Tipo
  ----------------------- ----------------------- -----------------------
  IAA-AECUA               iaa-aecua-pipelines     AWS (Lambda/ECS)

  Autcom-IA               autcom-ia-pipelines     Azure
                                                  (CA/Functions/SWA)

  INAEM                   inaem-ia-pipelines      AWS (Lambda/Frontend)
  -----------------------------------------------------------------------

## AWS

  -----------------------------------------------------------------------
  Pipeline                            Qué hace
  ----------------------------------- -----------------------------------
  ci-lambda-pre/pro                   Build + scan + push Lambda a ECR

  cd-lambda-pre/pro                   Deploy Lambda

  ci-ecs-pre                          Build + push ECS a ECR

  cd-ecs-pre                          Deploy servicio ECS

  ci-frontend-pre/pro                 Build + scan frontend + subir a S3

  cd-frontend-pre/pro                 Deploy a S3 + invalidar CloudFront
  -----------------------------------------------------------------------

## Azure

  -----------------------------------------------------------------------
  Pipeline                            Qué hace
  ----------------------------------- -----------------------------------
  ci-containerapp-pre/pro             Build + push a ACR

  cd-containerapp-pre/pro             Deploy Container App

  ci-function-pre / cd-function-pre   Build + deploy Function

  deploy-swa-pre/pro                  Build + deploy Static Web App
  -----------------------------------------------------------------------

# Despliegues AWS -- Lambda

![](media/image5.png){width="6.0in" height="1.5in"}

## Flujo completo

El script deploy-lambda.sh: obtiene info desde SSM, actualiza el código
con la nueva imagen, crea una versión inmutable (publish-version),
apunta el alias «staging» a la nueva versión, ejecuta health check
invocando events/health-check.json, y si pasa promociona el alias
«live». Limpia versiones antiguas manteniendo las últimas 5.

## Qué ver en los logs

✅ Lambda function updated successfully\
✅ Published version: 42\
✅ Staging alias updated to version 42\
✅ Health check passed\
✅ Live alias promoted to version 42

Si falla el health check:

❌ Health check failed on staging\
⚠️ Rolling back: restoring live alias to version 41

## Variables específicas

  -----------------------------------------------------------------------
  Variable                Descripción             Default
  ----------------------- ----------------------- -----------------------
  IMAGE_URI               URI imagen ECR          (requerido)

  LAMBDA_FUNCTION_NAME    Nombre función          (auto-derivado)

  RUN_HEALTH_CHECK        Ejecutar health check   true

  AUTO_PROMOTE            Promocionar             true
                          staging→live            

  ENVIRONMENT             pre o pro               (requerido)
  -----------------------------------------------------------------------

## Migración Zip → Image

Si una Lambda estaba en modo Zip, el script lo detecta automáticamente,
elimina la función antigua, crea una nueva con PackageType: Image, y
continúa el flujo normal.

# Despliegues AWS -- ECS

![](media/image6.png){width="6.0in" height="1.5in"}

## Flujo completo

El script deploy-ecs.sh: registra nueva task definition con la imagen
actualizada, actualiza el servicio ECS, espera estabilización (máximo 10
min, comprobando cada 30s con fail-fast a los 3 fallos consecutivos),
verifica salud del target group del ALB, y limpia task definitions
antiguas manteniendo las últimas 10.

## Qué ver en los logs

✅ New task definition registered: myapp:42\
✅ ECS service updated\
🔍 Waiting for deployment to stabilize\...\
✅ Deployment stabilized\
✅ Target group healthy\
✅ ECS deployment completed successfully

Si falla:

⚠️ Task failure detected (3/3)\
❌ Fail-fast: 3 consecutive task failures detected\
❌ ECS deployment failed and rolled back (exit code 45)

## Estrategias de despliegue

  -----------------------------------------------------------------------
  Estrategia              Entorno                 Comportamiento
  ----------------------- ----------------------- -----------------------
  blue-green              PRO                     Despliega en paralelo,
                                                  luego switch

  rolling                 PRE                     Actualiza tareas
                                                  gradualmente
  -----------------------------------------------------------------------

## Timeouts configurables

  ---------------------------------------------------------------------------
  Variable                    Default                 Descripción
  --------------------------- ----------------------- -----------------------
  ECS_DEPLOY_MAX_ATTEMPTS     20                      Intentos máx (20×30s =
                                                      10 min)

  ECS_DEPLOY_SLEEP_INTERVAL   30 seg                  Segundos entre
                                                      comprobaciones
  ---------------------------------------------------------------------------

Si un servicio tarda más, aumentar ECS_DEPLOY_MAX_ATTEMPTS. Ej: 30
intentos = 15 min.

## Variables específicas

  -----------------------------------------------------------------------
  Variable                Descripción             Default
  ----------------------- ----------------------- -----------------------
  CLUSTER_NAME            Nombre del cluster      (requerido)

  SERVICE_NAME            Nombre del servicio     (requerido)

  IMAGE_URI               URI imagen ECR          (requerido)

  MIN_HEALTHY_PERCENT     \% mínimo sanas         100

  MAX_PERCENT             \% máximo deploy        200
  -----------------------------------------------------------------------

# Despliegues Azure -- Container Apps

![](media/image7.png){width="6.0in" height="1.3333333333333333in"}

## Flujo completo

El script deploy-containers.sh: obtiene la URI desde Key Vault o App
Configuration, crea/actualiza la Container App, crea revisión nueva con
10% del tráfico (canary), ejecuta health check en /health, promociona a
100% si pasa o rollback al 100% en la revisión anterior si falla.

## Qué ver en los logs

✅ Container App created/updated\
🔍 Canary deployment: 10% traffic to new revision\
✅ Health check passed on /health\
✅ Promoting to 100% traffic\
✅ Container Apps deployment completed successfully

## Variables específicas

  -----------------------------------------------------------------------
  Variable                Descripción             Default
  ----------------------- ----------------------- -----------------------
  AZURE_RESOURCE_GROUP    Resource group          (requerido)

  AZURE_CONTAINER_ENV     Container Apps          (requerido)
                          Environment             

  AZURE_REGISTRY_NAME     Nombre del ACR          (requerido)

  CONTAINER_PORT          Puerto del contenedor   80

  MIN_REPLICAS /          Réplicas                1 / 3
  MAX_REPLICAS                                    

  CPU_CORES / MEMORY_GB   Recursos por réplica    0.5 / 1.0
  -----------------------------------------------------------------------

# Despliegues Azure -- Functions

![](media/image8.png){width="4.666666666666667in"
height="1.1666666666666667in"}

## Flujo completo

El script deploy-functions.sh: obtiene la URI desde Key Vault, crea slot
de staging si no existe, despliega la imagen Docker, health check en
/api/health, swap de slots (staging → production) si pasa, y verifica
salud en producción. El swap es atómico: tiempo de inactividad cero.

## Variables específicas

  -----------------------------------------------------------------------
  Variable                Descripción             Default
  ----------------------- ----------------------- -----------------------
  FUNCTION_APP_NAME       Nombre Function App     (auto-derivado)

  AUTO_PROMOTE            Swap automático de      true
                          slots                   

  ENVIRONMENT             pre o pro               (requerido)
  -----------------------------------------------------------------------

# Despliegues Azure -- Static Web Apps (Frontend)

Azure Static Web Apps (SWA) es el servicio para frontends (Angular,
React, etc). No usa contenedores: se sube directamente el build
estático. Usa la imagen ci-azure-frontend:1.0 con Node.js, Azure CLI y
StaticSitesClient.

![](media/image9.png){width="6.0in" height="1.2666666666666666in"}

## Flujo SWA

Step 1 (CI): clona repo, npm audit, npm install + npm run build, detecta
directorio de salida, pasa artefactos. Step 2 (CD): login Azure,
despliega con StaticSitesClient, copia staticwebapp.config.json si
existe.

## Detección automática del build

  -----------------------------------------------------------------------
  Tipo proyecto                       Directorio de salida
  ----------------------------------- -----------------------------------
  Angular 17+                         dist/\<proyecto\>/browser/

  Angular clásico / React             dist/ o build/

  Next.js                             out/

  Fallback                            Primer directorio existente
  -----------------------------------------------------------------------

## Pipelines y PRs

  -----------------------------------------------------------------------
  Pipeline                            Trigger
  ----------------------------------- -----------------------------------
  deploy-swa-pre                      Automático (push develop/main)

  deploy-swa-pro                      CI automático, CD manual
  -----------------------------------------------------------------------

Las PRs disparan deploy-swa-pre con IS_PULL_REQUEST=true (solo build +
scan, sin deploy real).

## Si falla

  -----------------------------------------------------------------------
  Problema                            Qué mirar
  ----------------------------------- -----------------------------------
  No build output directory found     npm run build falló

  STATIC_WEB_APP_NAME is required     Falta variable en trigger

  No build artifacts found            Step CI no generó artefactos

  Error login Azure                   Verificar CLIENT_ID/SECRET
  -----------------------------------------------------------------------

# Despliegues AWS -- Frontend (S3 + CloudFront)

Frontends AWS se despliegan como sitios estáticos en S3 con CloudFront
como CDN. Usa la imagen ci-frontend:2.0 con Node.js y AWS CLI.

## Flujo

CI: detecta tipo proyecto, npm install + npm run build, sube a
s3://bucket/\_build/. CD: descarga artefactos, sync a raíz del bucket,
invalida caché CloudFront, limpia \_build/.

## Detección automática

  -----------------------------------------------------------------------
  Tipo                                Se detecta por
  ----------------------------------- -----------------------------------
  Angular                             angular.json

  React                               react-scripts en deps

  Vue                                 \@vue/cli-service en deps

  Next.js / Vite                      next o vite en deps
  -----------------------------------------------------------------------

## Resolución del bucket S3

Orden: 1) S3_BUCKET_NAME, 2) S3_BUCKET_PREFIX+env, 3) SSM, 4) Convención
\${AWS_ACCOUNT_ID}-\${REPO}-frontend-\${ENV}.

## Pipelines

  -----------------------------------------------------------------------
  Pipeline                            Trigger
  ----------------------------------- -----------------------------------
  ci-frontend-pre / cd-frontend-pre   Automático

  ci-frontend-pro                     Automático (tras CD PRE)

  cd-frontend-pro                     Manual
  -----------------------------------------------------------------------

## Si falla

  -----------------------------------------------------------------------
  Problema                            Qué mirar
  ----------------------------------- -----------------------------------
  Build artifacts not found           CI no subió artefactos

  S3 bucket not found                 Bucket no existe

  Access Denied                       Rol OIDC sin s3:PutObject

  CloudFront no actualiza             Invalidación tarda minutos
  -----------------------------------------------------------------------

# Health checks por tipo de servicio

  --------------------------------------------------------------------------------
  Servicio                Cómo se verifica           Configurable
  ----------------------- -------------------------- -----------------------------
  Lambda                  Invoca                     RUN_HEALTH_CHECK=true/false
                          events/health-check.json   

  ECS                     Target group ALB           Automático

  Container Apps          Endpoint /health           Automático

  Functions               Endpoint /api/health       Automático

  SWA                     No aplica (estático)       ---

  Frontend S3             No aplica (estático)       ---
  --------------------------------------------------------------------------------

Si el health check falla, el pipeline realiza rollback automático a la
versión anterior.

## Health check en Lambda: events/health-check.json

Cada repo Lambda debe contener events/health-check.json en la raíz. Si
no existe, el health check fallará.

mi-funcion-lambda/\
├── src/\
│ └── handler.py\
├── events/\
│ └── health-check.json ← Requerido\
├── Dockerfile\
└── bitbucket-pipelines.yml

# Escaneo de seguridad (Lacework)

  -----------------------------------------------------------------------
  Variable                Valores                 Descripción
  ----------------------- ----------------------- -----------------------
  SCAN_TYPE               none / all              Deshabilita/activa
                                                  todos

  INFRA_SCAN              true/false              IaC / Terraform

  APP_SCAN                true/false              Código aplicación

  SCA_SCAN                true/false              Dependencias (SCA)

  IMAGE_SCAN              true/false              Imagen Docker

  BLOCK_ON_SCAN           true/false              Bloquear si
                                                  vulnerabilidades

  FAIL_ON_HIGH            true/false              Fallar en HIGH

  FAIL_ON_CRITICAL        true/false              Fallar en CRITICAL

  IGNORE_NO_FIX           true/false              Ignorar sin fix

  DEBUG_SCAN              true/false              Debug escaneo
  -----------------------------------------------------------------------

## Cuándo se puede desactivar un escaneo

IMPORTANTE: Desactivar escaneos es una operación peligrosa. Solo debe
hacerse en PRE, nunca en PRO, y siempre con autorización explícita del
responsable de seguridad.

Situaciones válidas: 1) CVE sin fix bloquea despliegue →
IGNORE_NO_FIX=true temporal. 2) Imagen base con vulnerabilidades en
mitigación → BLOCK_ON_SCAN=false solo en PRE. 3) Falsos positivos →
DEBUG_SCAN=true para investigar.

Nunca desactivar FAIL_ON_CRITICAL en producción. Si PRO se bloquea por
CRITICAL, escalar a DevOps + Seguridad, no desactivar el control.

## Diferencias PRE vs PRO

  -----------------------------------------------------------------------
  Comportamiento          PRE                     PRO
  ----------------------- ----------------------- -----------------------
  FAIL_ON_CRITICAL        true                    true (siempre)

  FAIL_ON_HIGH            false (solo avisa)      true (bloquea)

  BLOCK_ON_SCAN           Configurable            Siempre true

  Desactivar escaneos     Solo con autorización   Nunca
  -----------------------------------------------------------------------

# Códigos de error

  -----------------------------------------------------------------------
  Rango                   Categoría               Significado
  ----------------------- ----------------------- -----------------------
  0                       Éxito                   Todo bien

  10--19                  Autenticación           Credenciales
                                                  inválidas/expiradas

  20--29                  Build                   Error compilación

  30--39                  Tests                   Tests fallando

  40--49                  Deploy AWS              Error despliegue AWS

  50--59                  Infraestructura         Timeout, recurso no
                                                  encontrado

  60--69                  Seguridad               CVE detectado por
                                                  Lacework

  70--79                  Deploy Azure            Error despliegue Azure
  -----------------------------------------------------------------------

## Códigos más comunes

  -----------------------------------------------------------------------
  Código                  Descripción             Qué hacer
  ----------------------- ----------------------- -----------------------
  10                      AWS auth failed         Verificar AWS_ROLE_ARN
                                                  y OIDC

  12                      Azure auth failed       Verificar CLIENT_ID,
                                                  SECRET

  20                      Docker build failed     Revisar Dockerfile

  45                      ECS deploy failed       Ver Troubleshooting

  50                      Timeout                 Despliegue tardó
                                                  demasiado

  56                      Resource not found      Verificar naming

  60                      Vulnerabilidad crítica  Escalar a Seguridad

  70                      Container Apps failed   Ver Troubleshooting
  -----------------------------------------------------------------------

# Troubleshooting

## Problemas generales

### La pipeline no arranca

Verificar runner EKS disponible. Verificar cuota de pipelines en cola.

### El trigger remoto falla

Verificar APP_ID/APP_SECRET. Comprobar permisos OAuth. Verificar nombre
del repo y CUSTOM_PIPELINE_NAME.

### Error «toomanyrequests» de DockerHub

La pipe de trigger es una imagen de DockerHub. Sin autenticación hay
rate limiting (100 pulls/6h). Verificar DOCKERHUB_USERNAME/PASSWORD en
las variables del repo.

## Lambda / ECS / Container Apps / Functions

Lambda: verificar events/health-check.json y CloudWatch. ECS: ir a
consola AWS → ECS → Events (image pull error, container exit 1, out of
memory). Container Apps: verificar /health y CONTAINER_PORT. Functions:
verificar /api/health y slots.

# Variables de entorno

## Qué es una «pipe» de Bitbucket

Una pipe es una imagen Docker reutilizable que ejecuta una acción dentro
de un step. La pipe atlassian/trigger-pipeline permite disparar una
pipeline en otro repositorio. Necesita autenticarse con
APP_ID/APP_SECRET (OAuth consumer con tokens temporales, más seguro que
credenciales estáticas).

## DockerHub: por qué se necesitan credenciales

La pipe es una imagen Docker de DockerHub. Sin auth, DockerHub aplica
rate limiting (100 pulls/6h). Con DOCKERHUB_USERNAME/PASSWORD (token) se
autentican los pulls y el límite sube a 5000/día.

## Jerarquía de variables

![](media/image10.png){width="5.5in" height="1.71875in"}

  ----------------------------------------------------------------------------
  Nivel             Alcance           Precedencia       Ejemplo
  ----------------- ----------------- ----------------- ----------------------
  1\. Workspace     Todos los repos   Más baja          CI_AWS_VERSION,
                                                        APP_ID, DOCKERHUB\_\*

  2\. Repository    Solo ese repo     Media             AWS_ROLE_ARN_PRE,
                                                        AZURE_CLIENT_SECRET

  3\. Deployment    Solo ese entorno  Alta              Variables específicas
                                                        entorno

  4\. Pipeline      Solo esa          Más alta          BITBUCKET_REPO_NAME,
  variables         ejecución                           COMMIT_SHA
  ----------------------------------------------------------------------------

## Variables de workspace compartidas

  -----------------------------------------------------------------------
  Variable                            Descripción
  ----------------------------------- -----------------------------------
  CI_AWS_VERSION / CD_AWS_VERSION     Tags imágenes AWS

  CI_AZURE_VERSION / CD_AZURE_VERSION Tags imágenes Azure

  APP_ID / APP_SECRET                 OAuth consumer (secured)

  DOCKERHUB_USERNAME /                Pulls autenticados (secured)
  DOCKERHUB_PASSWORD                  
  -----------------------------------------------------------------------

Las variables «secured» no se muestran en logs ni se pueden leer una vez
guardadas.

## Naming automático

Repo: inaem-ia-cv Entorno: pre\
→ Lambda: inaem-ia-pre-spn-lbda-cv\
→ ECR: inaem-ia-pre-spn-ecr-cv\
→ SSM: /inaem-ia/pre/cv/image_sha

# Checklist operativo

## Antes

Verificar rama main. CI pasó correctamente. Variables configuradas. Para
PRO: PRE exitoso.

## Durante

Monitorizar logs. Buscar ✅/❌/⚠️. Si rollback, NO relanzar sin
investigar.

## Después

Lambda: alias live. ECS: tareas RUNNING. Container Apps: tráfico 100%.
Functions: slot producción. Frontend: verificar URL.

## Timeouts

  -----------------------------------------------------------------------
  Servicio                Timeout                 Intervalo
  ----------------------- ----------------------- -----------------------
  Lambda                  60s                     Variable

  ECS                     10 min                  30s × 20

  Container Apps          10 min                  20s × 30

  Azure Functions         10 min                  10s × 60
  -----------------------------------------------------------------------

## Cómo re-lanzar solo CD PRO

Bitbucket → Repo app → Pipelines → Run pipeline → rama main → pipeline
custom cd-pro. No repite CI.

Verificar siempre que CI PRO terminó correctamente antes de lanzar CD
PRO.

# ANEXO: Utilización de Bitbucket

## Escrutinio y descarga de logs

Bitbucket ofrece un buscador (icono lupa) y descarga de log (icono nube)
en la parte superior derecha.

![Texto El contenido generado por IA puede ser
incorrecto.](media/image11.png){width="6.299305555555556in"
height="2.06875in"}

## Inicio manual de un pipeline

Pipelines → Run pipeline → seleccionar rama y pipeline custom. Para PRO
CD: siempre desde el repo de la aplicación, NUNCA desde el centralizado.

![](media/image12.png){width="6.299305555555556in"
height="0.4444444444444444in"}
