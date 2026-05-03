**Requisitos de Información para el Traspaso de Infraestructura y
Servicios**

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
| 1.0                | 26/01/2026         | CCoE               | Primera versión del documento  |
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

1\. Escriba aquí su título 1 [4](#_Toc189638791)

# Introducción

## Proposito

Este documento define los **requisitos de información** que deben
recopilarse y entregarse para permitir el traspaso completo de una
infraestructura basada en Kubernetes (AWS EKS / Azure AKS / cualquier
distribución) a un nuevo equipo de operación y mantenimiento.ento.

El foco principal es **todo lo relativo al clúster de Kubernetes, sus
workloads y la operación diaria**. La infraestructura cloud subyacente
(redes, cuentas, suscripciones) se trata como contexto complementario.

## Alcance

El documento es **agnóstico respecto al proveedor cloud** y aplicable a
proyectos desplegados sobre:

- **Azure Kubernetes Service (AKS)**

- **Amazon Elastic Kubernetes Service (EKS)**

## Criterio de completidud

El traspaso se considerará completo cuando el equipo receptor pueda, de
forma autónoma:

- Desplegar una nueva versión de la aplicación.

- Resolver incidencias de infraestructura de severidad media.

- Ejecutar los procedimientos de backup y restauración.

- Escalar los servicios según demanda.

- Acceder a todos los entornos y herramientas necesarias.

**Este documento cubre un amplio abanico de aspectos relacionados con la
operación de un proyecto Kubernetes. Es esperable que no todos los
apartados apliquen a todos los proyectos; cada equipo deberá identificar
las secciones relevantes según las características y complejidad de su
caso concreto, descartando aquellas que no sean de aplicación.**

# Contexto del Proyecto

  -----------------------------------------------------------------------
  **Elemento**                      **Descripción**
  --------------------------------- -------------------------------------
  Descripción funcional del         Qué hace el sistema a nivel de
  proyecto                          negocio (1-2 párrafos)

  Diagrama de arquitectura          Referencia al documento de
                                    arquitectura existente

  Stack tecnológico                 Lenguajes, frameworks y versiones de
                                    runtime por microservicio

  Entornos disponibles              dev / pre / pro (y sus diferencias
                                    principales)
  -----------------------------------------------------------------------

# Mapeo de Workloads a Repositorios

Es fundamental tener documentada la relación entre cada workload
desplegado en el clúster y el repositorio de código fuente del que
procede. Esto permite identificar rápidamente dónde está el código ante
una incidencia o un cambio.

## Tabla de mapeo Workload → Repositorio

  ----------------------------------------------------------------------------------------------
  **Workload                   **Namespace**   **Repositorio**   **Ruta del        **Rama
  (Deployment/StatefulSet)**                                     Dockerfile**      principal**
  ---------------------------- --------------- ----------------- ----------------- -------------
  api-server                   app-backend     repo-api          /Dockerfile       main

  worker-ocr                   app-backend     repo-ocr-worker   /src/Dockerfile   main

  \...                         \...            \...              \...              \...
  ----------------------------------------------------------------------------------------------

Para cada entrada:

> \- Nombre del workload en K8s
>
> \- Repositorio de código fuente (URL)
>
> \- Ruta del Dockerfile dentro del repo
>
> \- Rama principal de la que se genera la imagen
>
> \- Si usa imagen oficial de terceros (sin repo propio), indicarlo

## Workloads con imágenes oficiales / de terceros

Listar los workloads que no tienen repositorio propio y usan imágenes
públicas directamente:

> \- Nombre del workload
>
> \- Imagen utilizada (e.g., redis:7.2, rabbitmq:3.13-management)
>
> \- Configuración custom aplicada (ConfigMaps, argumentos, etc.)
>
> \- Criterio de actualización de versión (quién decide cuándo subir de
> versión)

# Clúster de Kubernetes

## Datos generales del clúster

  -----------------------------------------------------------------------
  **Elemento**            **Descripción**         **Ejemplo**
  ----------------------- ----------------------- -----------------------
  Tipo de clúster         Servicio managed o      AKS / EKS / kubeadm
                          self-hosted             

  Versión de Kubernetes   Control plane y nodos   1.33.x

  SKU / Tier              Nivel del servicio      Free / Standard /
                          managed                 Premium

  Alta disponibilidad     Zonas de                Zone Redundant, Zonas 1
                          disponibilidad,         y 2
                          redundancia             

  CNI                     Plugin de red           Azure CNI, Cilium,
                                                  Calico, AWS VPC CNI

  Método de acceso        Cómo se obtiene         az aks get-credentials
                          kubeconfig              / aws eks
                                                  update-kubeconfig
  -----------------------------------------------------------------------

## Node Pools

Para cada node pool del clúster:

> \- Nombre del pool
>
> \- Tipo de instancia / VM
>
> \- Nodos: mínimo, máximo, actual
>
> \- Auto-scaling habilitado (sí/no)
>
> \- Tamaño de disco por nodo
>
> \- Sistema operativo
>
> \- Labels asignados
>
> \- Taints configurados
>
> \- Zonas de disponibilidad

**Plantilla de ejemplo:**

  --------------------------------------------------------------------------------------------------------------------------------------
  **Pool**   **VM Type**        **Min**   **Max**   **Auto-scale**   **Disk**   **Labels**      **Taints**                   **Zonas**
  ---------- ------------------ --------- --------- ---------------- ---------- --------------- ---------------------------- -----------
  system     Standard_D4s_v5    2         4         Sí               128GB      ---             ---                          1, 2

  worker     Standard_D8as_v5   2         10        Sí               150GB      workload=apps   ---                          1, 2

  gpu        Standard_NC6s_v3   0         2         Sí               256GB      gpu=true        nvidia.com/gpu=:NoSchedule   1
  --------------------------------------------------------------------------------------------------------------------------------------

## Addons y componentes instalados en el clúster

Listar todos los componentes adicionales instalados:

> \- Ingress Controller (tipo, versión, namespace)
>
> \- Cert-manager (versión, ClusterIssuers configurados)
>
> \- External-DNS (versión, proveedor DNS)
>
> \- Metrics Server
>
> \- KEDA (si se usa)
>
> \- Service Mesh (Istio, Linkerd, o ninguno)
>
> \- CSI Drivers (secrets-store, blob, file, etc.)
>
> \- Operadores instalados (RabbitMQ, Redis, PostgreSQL, etc.)
>
> \- Agentes de monitorización (Prometheus, Datadog agent, etc.)
>
> \- Herramientas de seguridad (OPA/Gatekeeper, Kyverno, Falco)

Para cada addon:

> \- Método de instalación (Helm, kubectl apply, addon managed del
> cloud)
>
> \- Namespace donde se despliega
>
> \- Versión actual
>
> \- Configuración relevante (values.yaml si es Helm)
>
> \- Dependencias con otros addons

# Namespaces y Organización

## Inventario de namespaces

Listar todos los namespaces del clúster con su propósito:

  -----------------------------------------------------------------------
  **Namespace**           **Propósito**           **Servicios que
                                                  contiene**
  ----------------------- ----------------------- -----------------------
  default                 ---                     ---

  kube-system             Componentes del sistema CoreDNS, kube-proxy,
                          K8s                     etc.

  \...                    \...                    \...
  -----------------------------------------------------------------------

## Configuración por namespace

Para cada namespace documentar si tiene:

> \- Resource Quotas (límites de CPU/memoria totales del namespace)
>
> \- Limit Ranges (límites por defecto para pods que no especifican)
>
> \- Network Policies asociadas
>
> \- Labels y anotaciones relevantes

# Workloads: Deployments, StatefulSets y DaemonSets

## Inventario de workloads

Este es el **núcleo del traspaso**. Se debe entregar una tabla completa
de todos los workloads desplegados:

  --------------------------------------------------------------------------------------------------------------------
  **Nombre**   **Namespace**   **Tipo**     **Imagen**            **Réplicas   **Réplicas   **CPU        **Mem
                                                                  (PRE)**      (PRO)**      req/lim**    req/lim**
  ------------ --------------- ------------ --------------------- ------------ ------------ ------------ -------------
  api-server   app-backend     Deployment   registry/api:v1.2.3   1            3            250m/500m    256Mi/512Mi

  worker-ocr   app-backend     Deployment   registry/ocr:v2.0.0   1            5            500m/1000m   512Mi/1Gi

  \...         \...            \...         \...                  \...         \...         \...         \...
  --------------------------------------------------------------------------------------------------------------------

## Detalle por workload (YAML o Helm)

Se debe entregar el manifiesto YAML (o Helm chart) de cada workload. Un
manifiesto versionado y aplicable directamente es imprescindible; una
descripción textual no sustituye al YAML, ya que introduce una capa
adicional de interpretación y posibles errores. El manifiesto debe
incluir, como mínimo, la siguiente información:

> Información requerida:
>
> \- Nombre y namespace
>
> \- Tipo de controlador (Deployment / StatefulSet / DaemonSet)
>
> \- Imagen de contenedor (registry + repo + tag)
>
> \- Política de pull de imagen (Always / IfNotPresent)
>
> \- Réplicas deseadas por entorno
>
> \- Recursos:
>
> requests: { cpu: \"XXXm\", memory: \"XXXMi\" }
>
> limits: { cpu: \"XXXm\", memory: \"XXXMi\" }
>
> \- Variables de entorno:
>
> \- Literales (nombre: valor)
>
> \- Desde ConfigMap (configMapKeyRef)
>
> \- Desde Secret (secretKeyRef)
>
> \- Volúmenes montados:
>
> \- PVC (nombre, mountPath)
>
> \- ConfigMap (nombre, mountPath)
>
> \- Secret (nombre, mountPath)
>
> \- EmptyDir (mountPath, sizeLimit)
>
> \- Probes:
>
> livenessProbe: { tipo, path, port, periodos }
>
> readinessProbe: { tipo, path, port, periodos }
>
> startupProbe: { tipo, path, port, periodos }
>
> \- Puertos del contenedor (containerPort, protocol)
>
> \- Estrategia de actualización (RollingUpdate / Recreate)
>
> maxSurge, maxUnavailable (si RollingUpdate)
>
> \- Service Account asociado
>
> \- Security Context:
>
> runAsUser, runAsNonRoot, readOnlyRootFilesystem, capabilities
>
> \- Node affinity / tolerations / topology spread constraints
>
> \- Init containers (si los hay)

## Entrega de manifiestos

Indicar cómo se gestionan y dónde están los manifiestos:

> \- ¿YAML planos o Helm charts?
>
> \- Ubicación en el repositorio (ruta exacta)
>
> \- Si es Helm: nombre del chart, versión, ubicación del values.yaml
> por entorno
>
> \- Si es Kustomize: estructura de bases y overlays
>
> \- ¿Se aplican manualmente (kubectl apply) o mediante pipeline?
>
> \- Orden de aplicación (si hay dependencias entre workloads)

# Services y Exposición de Servicios

## Inventario de Services

  -------------------------------------------------------------------------------------
  **Nombre**   **Namespace**   **Tipo**    **Puerto(s)**   **Target    **Selector**
                                                           Port**      
  ------------ --------------- ----------- --------------- ----------- ----------------
  api-svc      app-backend     ClusterIP   80              8080        app=api-server

  redis-svc    data            ClusterIP   6379            6379        app=redis

  \...         \...            \...        \...            \...        \...
  -------------------------------------------------------------------------------------

## Detalle por Service

> Para cada Service:
>
> \- Nombre y namespace
>
> \- Tipo: ClusterIP / NodePort / LoadBalancer / ExternalName / Headless
>
> \- Puertos (port → targetPort, protocol)
>
> \- Selectores (labels)
>
> \- Anotaciones relevantes:
>
> \- Load Balancer (internal/external, IP fija, health check)
>
> \- Cloud-specific (Azure LB, AWS NLB/ALB annotations)
>
> \- Session affinity (si aplica)
>
> \- ExternalTrafficPolicy (Cluster / Local)

# Ingress y Enrutamiento

## Ingress Controller

> \- Tipo de Ingress Controller (Nginx, Traefik, ALB Ingress, AGIC)
>
> \- Versión
>
> \- Namespace donde está desplegado
>
> \- Configuración global (timeouts, body size, rate limiting)
>
> \- Tipo de Service del controller (LoadBalancer, NodePort)
>
> \- IP pública o privada asignada
>
> \- Certificados TLS: cómo se gestionan (cert-manager, secreto manual,
> cloud-managed)

## Inventario de Ingress Resources

  ------------------------------------------------------------------------------------
  **Host**          **Path**    **Backend      **Port**    **TLS**     **Namespace**
                                Service**                              
  ----------------- ----------- -------------- ----------- ----------- ---------------
  app.ejemplo.com   /           frontend-svc   80          Sí          app-frontend

  app.ejemplo.com   /api        api-svc        8080        Sí          app-backend

  \...              \...        \...           \...        \...        \...
  ------------------------------------------------------------------------------------

## Detalle por Ingress

> Para cada Ingress:
>
> \- Nombre y namespace
>
> \- IngressClass utilizada
>
> \- Host(s)
>
> \- Rutas (paths) con tipo de match (Prefix / Exact /
> ImplementationSpecific)
>
> \- Backend service y puerto por ruta
>
> \- TLS:
>
> \- Nombre del Secret con el certificado
>
> \- Redirect HTTP → HTTPS (sí/no)
>
> \- Anotaciones relevantes:
>
> \- nginx.ingress.kubernetes.io/rewrite-target
>
> \- nginx.ingress.kubernetes.io/proxy-body-size
>
> \- nginx.ingress.kubernetes.io/ssl-redirect
>
> \- nginx.ingress.kubernetes.io/proxy-read-timeout
>
> \- nginx.ingress.kubernetes.io/proxy-send-timeout
>
> \- nginx.ingress.kubernetes.io/use-regex
>
> \- Otras custom annotations

# ConfigMaps y Secrets

## Inventario de ConfigMaps

  ------------------------------------------------------------------------
  **Nombre**        **Namespace**     **Consumido por**  **Tipo de uso**
  ----------------- ----------------- ------------------ -----------------
  app-config        app-backend       api-server, worker envFrom

  nginx-config      ingress-nginx     nginx-controller   volume mount

  \...              \...              \...               \...
  ------------------------------------------------------------------------

Para cada ConfigMap:

> \- Nombre y namespace
>
> \- Claves que contiene (listar todas)
>
> \- Qué workload(s) lo consumen
>
> \- Cómo lo consumen (envFrom, env valueFrom, volume mount)
>
> \- Cómo se crea/actualiza (manual, pipeline, IaC)

## Inventario de Secrets (de Kubernetes)

  ----------------------------------------------------------------------------------
  **Nombre**       **Namespace**   **Tipo**            **Consumido    **Método de
                                                       por**          creación**
  ---------------- --------------- ------------------- -------------- --------------
  db-credentials   app-backend     Opaque              api-server     External
                                                                      Secrets

  tls-cert         ingress-nginx   kubernetes.io/tls   ingress        cert-manager

  \...             \...            \...                \...           \...
  ----------------------------------------------------------------------------------

Para cada Secret:

> \- Nombre y namespace
>
> \- Tipo (Opaque, kubernetes.io/tls, kubernetes.io/dockerconfigjson,
> etc.)
>
> \- Claves que contiene (SIN valores)
>
> \- Qué workload(s) lo consumen
>
> \- Cómo se crea:
>
> \- Manual (kubectl create secret)
>
> \- IaC (Terraform)
>
> \- External Secrets Operator (desde Key Vault, Secrets Manager, etc.)
>
> \- Sealed Secrets
>
> \- Cert-manager (certificados TLS)
>
> \- Política de rotación

# Almacenamiento Persistente (PV / PVC)

## Storage Classes disponibles

  -------------------------------------------------------------------------------------
  **Nombre**    **Provisioner**      **Reclaim     **Volume Binding**     **Notas**
                                     Policy**                             
  ------------- -------------------- ------------- ---------------------- -------------
  default       disk.csi.azure.com   Delete        WaitForFirstConsumer   Standard SSD

  gp3           ebs.csi.aws.com      Delete        WaitForFirstConsumer   GP3 EBS (AWS)

  \...          \...                 \...          \...                   \...
  -------------------------------------------------------------------------------------

## Inventario de PVC

  -----------------------------------------------------------------------------------------------------------
  **PVC**        **Namespace**     **Storage Class** **Tamaño**   **Access   **Montado    **Mount Path**
                                                                  Mode**     por**        
  -------------- ----------------- ----------------- ------------ ---------- ------------ -------------------
  data-redis-0   data              managed-premium   10Gi         RWO        redis-0      /data

  rabbit-data    rabbitmq-system   default           20Gi         RWO        rabbitmq-0   /var/lib/rabbitmq

  \...           \...              \...              \...         \...       \...         \...
  -----------------------------------------------------------------------------------------------------------

# Escalado (HPA / VPA / KEDA)

## Inventario de autoscalers

  ---------------------------------------------------------------------------------------------
  **Nombre**   **Namespace**   **Target     **Métrica**   **Min**    **Max**    **Threshold**
                               Workload**                                       
  ------------ --------------- ------------ ------------- ---------- ---------- ---------------
  api-hpa      app-backend     api-server   CPU           2          10         70%

  worker-hpa   app-backend     worker-ocr   Memory        1          8          80%

  \...         \...            \...         \...          \...       \...       \...
  ---------------------------------------------------------------------------------------------

## Detalle por autoscaler

> Para cada HPA / VPA / KEDA ScaledObject:
>
> \- Nombre y namespace
>
> \- Workload target (Deployment/StatefulSet)
>
> \- Tipo de métrica (CPU, memoria, custom, external)
>
> \- Réplicas mínimas y máximas
>
> \- Umbral de escalado
>
> \- Comportamiento de scale-up:
>
> stabilizationWindowSeconds, policies
>
> \- Comportamiento de scale-down:
>
> stabilizationWindowSeconds, policies
>
> \- Si es KEDA:
>
> \- Trigger type (rabbitmq, kafka, azure-queue, prometheus, cron, etc.)
>
> \- Metadata del trigger

# Jobs y CronJobs

## Inventario

  ----------------------------------------------------------------------------
  **Nombre**     **Namespace**   **Tipo**       **Schedule**   **Propósito**
  -------------- --------------- -------------- -------------- ---------------
  db-backup      data            CronJob        0 2 \* \* \*   Backup lógico
                                                               de BD

  cleanup-tmp    app-backend     CronJob        0 4 \* \* 0    Limpieza de
                                                               ficheros
                                                               temporales

  \...           \...            \...           \...           \...
  ----------------------------------------------------------------------------

## Detalle por Job/CronJob

> Para cada CronJob/Job:
>
> \- Nombre y namespace
>
> \- Propósito funcional
>
> \- Schedule (expresión cron, solo CronJob)
>
> \- Imagen utilizada
>
> \- Comando / args ejecutados
>
> \- Política de concurrencia (Allow / Forbid / Replace)
>
> \- Histórico a mantener (successfulJobsHistoryLimit,
> failedJobsHistoryLimit)
>
> \- activeDeadlineSeconds (timeout)
>
> \- backoffLimit (reintentos)
>
> \- Secretos / ConfigMaps consumidos
>
> \- Volúmenes montados
>
> \- Restart policy (Never / OnFailure)

# RBAC y Service Accounts

## Service Accounts

  -----------------------------------------------------------------------
  **Service         **Namespace**     **Usado por**     **Vinculado a
  Account**                                             identidad cloud**
  ----------------- ----------------- ----------------- -----------------
  default           ---               Pods sin SA       No
                                      explícito         

  api-sa            app-backend       api-server        Sí (Workload
                                                        Identity / IRSA)

  \...              \...              \...              \...
  -----------------------------------------------------------------------

Para cada Service Account con permisos especiales:

> \- Nombre y namespace
>
> \- Workload(s) que lo usan
>
> \- Roles/ClusterRoles vinculados (ver 13.2)
>
> \- Federación con identidad cloud:
>
> \- Azure: Workload Identity (client-id, tenant-id, federated
> credential)
>
> \- AWS: IRSA (IAM Role ARN, OIDC provider)
>
> \- Recursos cloud a los que tiene acceso mediante la federación
>
> \- automountServiceAccountToken (true/false)

## Roles y ClusterRoles

  -------------------------------------------------------------------------------------
  **Role/ClusterRole**   **Tipo**       **Namespace**   **Vinculado a** **Permisos
                                                                        principales**
  ---------------------- -------------- --------------- --------------- ---------------
  namespace-admin        Role           app-backend     grupo-devs      \*.\* en el
                                                                        namespace

  pod-reader             ClusterRole    ---             monitoring-sa   get,list pods

  \...                   \...           \...            \...            \...
  -------------------------------------------------------------------------------------

## Acceso de personas al clúster

> \- Método de autenticación (Azure AD, AWS IAM, OIDC, certificados)
>
> \- Grupos de administradores (object IDs, ARNs)
>
> \- Roles asignados a cada grupo (cluster-admin, namespace-scoped,
> read-only)
>
> \- Procedimiento para dar/revocar acceso a una persona
>
> \- Procedimiento para obtener kubeconfig

# Network Policies

## Inventario

  ----------------------------------------------------------------------------------------------------
  **Nombre**               **Namespace**   **Tipo**    **Desde/Hacia**   **Puertos**   **Propósito**
  ------------------------ --------------- ----------- ----------------- ------------- ---------------
  deny-all-ingress         app-backend     Ingress     ---               ---           Denegar todo
                                                                                       tráfico
                                                                                       entrante por
                                                                                       defecto

  allow-api-from-ingress   app-backend     Ingress     ingress-nginx     8080/TCP      Permitir
                                                                                       tráfico del
                                                                                       ingress al API

  \...                     \...            \...        \...              \...          \...
  ----------------------------------------------------------------------------------------------------

## Detalle por Network Policy

> Para cada NetworkPolicy:
>
> \- Nombre y namespace
>
> \- Pod selector (a qué pods aplica)
>
> \- Policy types (Ingress / Egress / ambos)
>
> \- Reglas de ingress:
>
> \- From: namespaceSelector, podSelector, ipBlock
>
> \- Ports permitidos
>
> \- Reglas de egress:
>
> \- To: namespaceSelector, podSelector, ipBlock
>
> \- Ports permitidos
>
> \- Justificación / propósito de la regla

# Gestión de Secretos Externos

## Gestor de secretos

> \- Herramienta utilizada (Azure Key Vault, AWS Secrets Manager,
> HashiCorp Vault)
>
> \- Nombre / ID del recurso por entorno
>
> \- Método de integración con K8s:
>
> \- External Secrets Operator (ESO)
>
> \- Secrets Store CSI Driver
>
> \- Inyección manual desde pipeline
>
> \- Sealed Secrets

## Inventario de secretos en el gestor externo

Para cada secreto almacenado fuera del clúster (sin incluir valores):

  --------------------------------------------------------------------------------
  **Nombre del        **Tipo**       **Propósito**   **Consumido    **Rotación**
  secreto**                                          por**          
  ------------------- -------------- --------------- -------------- --------------
  POSTGRES-PASSWORD   Contraseña     Acceso a BD     api-server,    Anual
                                     principal       worker         

  OPENAI-API-KEY      API Key        Servicio de IA  gpt-app        Según
                                                                    proveedor

  \...                \...           \...            \...           \...
  --------------------------------------------------------------------------------

## Procedimiento de rotación de secretos

> \- Frecuencia de rotación por tipo de secreto
>
> \- Pasos para rotar un secreto:
>
> 1\. Actualizar valor en el gestor externo
>
> 2\. Sincronizar con K8s (ESO sync, CSI refresh, recrear secret)
>
> 3\. Reiniciar pods afectados (si no hay hot-reload)
>
> 4\. Verificar que los servicios funcionan
>
> \- Impacto de un secreto expirado o inválido por servicio

# Container Registry e Imágenes

## Inventario de imágenes

  --------------------------------------------------------------------------------------------
  **Imagen (repo)**     **Tag actual   **Tag actual   **Base image**     **Dockerfile**
                        PRE**          PRO**                             
  --------------------- -------------- -------------- ------------------ ---------------------
  registry/api-server   v1.3.0-rc1     v1.2.3         python:3.11-slim   /src/api/Dockerfile

  registry/worker-ocr   v2.1.0-rc2     v2.0.0         python:3.11-slim   /src/ocr/Dockerfile

  \...                  \...           \...           \...               \...
  --------------------------------------------------------------------------------------------

# Procedimientos Operativos

## Despliegue de una nueva versión de un microservicio

> Paso 1: El partner sube el código al repositorio
>
> Paso 2: La pipeline construye la imagen y la sube al registry
>
> Paso 3: Se actualiza el tag en el manifiesto / values del entorno
> destino
>
> Paso 4: Se aplica el manifiesto (pipeline o manual)
>
> Paso 5: Se verifica que los pods nuevos estén Running y Ready
>
> Paso 6: Se ejecutan smoke tests / verificación funcional

## Rollback de un despliegue

> Opción A: kubectl rollout undo deployment/\<nombre\> -n \<namespace\>
>
> Opción B: Redesplegar el tag anterior vía pipeline
>
> Opción C: git revert del commit + pipeline automática
>
> \- Cómo verificar que el rollback fue exitoso
>
> \- A quién notificar

## Escalado manual de un servicio

> \- kubectl scale deployment/\<nombre\> \--replicas=N -n \<namespace\>
>
> \- O modificar el HPA (min/max)
>
> \- Consideraciones: capacidad del node pool, costes, dependencias
> downstream

## Reinicio de un servicio

> \- kubectl rollout restart deployment/\<nombre\> -n \<namespace\>
>
> \- Cuándo es necesario (cambio de secret, leak de memoria, estado
> corrupto)
>
> \- Impacto durante el reinicio (disponibilidad, pérdida de caché)

## Debugging de pods

> \- kubectl get pods -n \<namespace\> (estado de los pods)
>
> \- kubectl describe pod \<nombre\> -n \<namespace\> (eventos y
> condiciones)
>
> \- kubectl logs \<pod\> -n \<namespace\> \[-c \<container\>\]
> \[\--previous\] (logs)
>
> \- kubectl exec -it \<pod\> -n \<namespace\> \-- /bin/sh (shell
> interactivo)
>
> \- kubectl top pods -n \<namespace\> (consumo de recursos)
>
> \- Problemas comunes:
>
> \- CrashLoopBackOff: revisar logs y previous logs
>
> \- ImagePullBackOff: verificar registry, tag, imagePullSecrets
>
> \- Pending: verificar recursos del nodo, PVC, node affinity
>
> \- OOMKilled: aumentar memory limits
>
> \- Evicted: nodo sin recursos, revisar node pressure

## Acceso al clúster

> \- Comando para obtener kubeconfig:
>
> Azure: az aks get-credentials \--resource-group \<rg\> \--name
> \<cluster\>
>
> AWS: aws eks update-kubeconfig \--name \<cluster\> \--region
> \<region\>
>
> \- Requisitos previos (CLI instalado, login al cloud, grupo de AD/IAM)
>
> \- Contextos de kubectl por entorno

# Backups y Recuperación

## Elementos a respaldar

  ---------------------------------------------------------------------------------
  **Elemento**   **Método**      **Frecuencia**   **Retención**   **Procedimiento
                                                                  de restauración**
  -------------- --------------- ---------------- --------------- -----------------
  Base de datos  Point-in-time   Continuo /       35 días / 90    Ver sección 17.5
                 (managed) +     Semanal          días            
                 pg_dump semanal                                  

  Estado de      Versionado en   Cada apply       Ilimitado       Restaurar versión
  Terraform      Storage Account                  (versionado)    anterior del blob
                 / S3                                             

  \...           \...            \...             \...            \...
  ---------------------------------------------------------------------------------

## Plan de recuperación ante desastres (DR)

> \- RPO y RTO comprometidos
>
> \- Región secundaria para failover (si aplica)
>
> \- Procedimiento de DR paso a paso
>
> \- Último test de DR realizado (fecha, resultado)
>
> \- Contactos de escalado durante un DR

# Gestión de Entornos

## Comparativa de entornos

  -----------------------------------------------------------------------
  **Aspecto**             **Pre-producción        **Producción (PRO)**
                          (PRE)**                 
  ----------------------- ----------------------- -----------------------
  Clúster K8s tier        Free / Dev              Standard / HA

  Nodos (min - max)       1 - 3                   2 - 10

  Tipo de VM nodos        Burstable (B-series)    General Purpose
                                                  (D-series)

  BD SKU                  Burstable               General Purpose con HA

  BD Backup retención     7 días                  35 días

  Réplicas por servicio   1                       2 - 5 (según servicio)

  Alta disponibilidad     No                      Sí (Zone Redundant)

  WAF                     No                      Sí

  Horario de servicio     12x5                    24x7

  Monitorización          Básica                  Completa con alertas

  Coste mensual estimado  €XXX                    €X,XXX
  -----------------------------------------------------------------------

## Diferencias de configuración entre entornos

> \- Qué ficheros de configuración difieren (tfvars, values.yaml,
> configmaps)
>
> \- Variables de entorno que cambian entre entornos
>
> \- Features habilitadas solo en PRO (WAF, HA, geo-replicación, etc.)
>
> \- Procedimiento para promover una versión de PRE a PRO

# Checklist de Traspaso

## Documentación entregada por el partner

> ☐ Manifiestos de Kubernetes (YAML / Helm charts) de TODOS los
> workloads
>
> ☐ Inventario de workloads con réplicas, recursos e imágenes por
> entorno
>
> ☐ Configuración de Ingress (hosts, paths, anotaciones, TLS)
>
> ☐ Inventario de ConfigMaps y Secrets (claves, sin valores sensibles)
>
> ☐ Inventario de secretos en el gestor externo (Key Vault / Secrets
> Manager)
>
> ☐ Configuración de HPA / KEDA / autoscalers
>
> ☐ Network Policies aplicadas
>
> ☐ RBAC: Service Accounts, Roles, Bindings
>
> ☐ Esquema de base de datos y scripts de migración
>
> ☐ Roles y permisos de base de datos
>
> ☐ Documentación de CI/CD (pipelines, variables, estrategia de
> despliegue)
>
> ☐ Procedimientos operativos (despliegue, rollback, escalado,
> debugging)
>
> ☐ Inventario de dependencias externas al clúster
>
> ☐ Plan de backups y procedimiento de restauración
>
> ☐ Alertas configuradas y runbooks asociados
>
> ☐ Comparativa de entornos (PRE vs PRO)

## Accesos verificados

> ☐ Acceso al clúster de Kubernetes (kubeconfig funcional) para cada
> entorno
>
> ☐ Acceso a la consola del proveedor cloud (suscripción/cuenta)
>
> ☐ Acceso a los repositorios (Bitbucket/GitHub/GitLab)
>
> ☐ Acceso al Container Registry (push y pull)
>
> ☐ Acceso al gestor de secretos (Key Vault / Secrets Manager)
>
> ☐ Acceso a la base de datos (credenciales de admin y de aplicación)
>
> ☐ Acceso a la plataforma de CI/CD (ejecución de pipelines)
>
> ☐ Acceso a monitorización y dashboards
>
> ☐ Acceso a logs
>
> ☐ Acceso a canales de notificación de alertas

## Sesiones de transferencia de conocimiento

> ☐ Sesión 1: Visión general del proyecto y arquitectura (breve)
>
> ☐ Sesión 2: Workloads de Kubernetes: deployments, services, ingress
>
> ☐ Sesión 3: CI/CD: pipelines, despliegue y rollback
>
> ☐ Sesión 4: Base de datos: esquema, migraciones, backups y
> restauración
>
> ☐ Sesión 5: Secretos, RBAC y seguridad
>
> ☐ Sesión 6: Monitorización, alertas y resolución de incidencias
>
> ☐ Sesión 7: Shadowing --- resolver una incidencia real/simulada juntos

## Validación del traspaso

> ☐ El equipo receptor ha desplegado una nueva versión de forma autónoma
>
> ☐ El equipo receptor ha ejecutado un rollback
>
> ☐ El equipo receptor ha diagnosticado y resuelto un pod en
> CrashLoopBackOff
>
> ☐ El equipo receptor ha restaurado un backup de base de datos
>
> ☐ El equipo receptor ha escalado un servicio
>
> ☐ El equipo receptor ha rotado un secreto
>
> ☐ Periodo de soporte compartido (shadow) completado

# Anexo A: Herramientas necesarias

  -----------------------------------------------------------------------
  **Herramienta**                     **Propósito**
  ----------------------------------- -----------------------------------
  kubectl                             Gestión del clúster K8s

  helm                                Gestión de charts (si aplica)

  terraform                           Gestión de IaC

  az cli / aws cli                    Interacción con el proveedor cloud

  kubelogin / aws-iam-authenticator   Autenticación al clúster

  docker                              Construcción de imágenes (local)

  git                                 Control de versiones

  k9s / lens                          UI para K8s (opcional pero
                                      recomendado)

  jq                                  Procesamiento de JSON en scripts

  psql / mysql                        Cliente de base de datos
  -----------------------------------------------------------------------

# Anexo B: Glosario

  -----------------------------------------------------------------------
  **Término**                         **Definición**
  ----------------------------------- -----------------------------------
  AKS                                 Azure Kubernetes Service

  EKS                                 Amazon Elastic Kubernetes Service

  CNI                                 Container Network Interface ---
                                      plugin de red del clúster

  CRI                                 Container Runtime Interface ---
                                      runtime de contenedores
                                      (containerd, CRI-O)

  HPA                                 Horizontal Pod Autoscaler

  VPA                                 Vertical Pod Autoscaler

  KEDA                                Kubernetes Event-Driven Autoscaling

  PV / PVC                            Persistent Volume / Persistent
                                      Volume Claim

  RBAC                                Role-Based Access Control

  SA                                  Service Account

  NS                                  Namespace

  CRD                                 Custom Resource Definition

  CSI                                 Container Storage Interface

  ESO                                 External Secrets Operator

  IRSA                                IAM Roles for Service Accounts
                                      (AWS)

  IaC                                 Infrastructure as Code

  DR                                  Disaster Recovery

  RPO                                 Recovery Point Objective ---
                                      pérdida máxima de datos aceptable

  RTO                                 Recovery Time Objective --- tiempo
                                      máximo de recuperación

  CI/CD                               Continuous Integration / Continuous
                                      Deployment

  OIDC                                OpenID Connect
  -----------------------------------------------------------------------

# Anexo C: Servicios y operaciones complementarias

*Los siguientes apartados cubren servicios y operaciones que, aunque no
son exclusivos del clúster de Kubernetes, son necesarios para el
funcionamiento completo del proyecto y deben ser incluidos en el
traspaso cuando aplique.*

## Gestión de Base de Datos

*La gestión de la base de datos, aunque relevante para la operación,
queda fuera del alcance estricto de un traspaso de infraestructura
Kubernetes. Se incluye como anexo y puede tratarse en un documento
independiente si se requiere mayor detalle.*

## Servidor de base de datos

  -----------------------------------------------------------------------
  **Elemento**                        **Descripción**
  ----------------------------------- -----------------------------------
  Motor                               PostgreSQL / MySQL / SQL Server /
                                      MongoDB

  Versión                             Versión exacta (e.g., PostgreSQL
                                      16.9)

  Tipo de servicio                    Managed (Azure DB, RDS) o
                                      self-hosted en K8s

  SKU / instancia                     Tipo de VM, vCPUs, RAM

  Almacenamiento                      Tamaño, tipo de disco, IOPS

  Alta disponibilidad                 Mode HA (zone redundant, multi-AZ,
                                      réplicas)

  Conexión desde K8s                  Private endpoint, subred dedicada,
                                      host:port

  Autenticación                       Password, Managed Identity, IAM
                                      Auth

  SSL/TLS                             Requerido sí/no, versión mínima
  -----------------------------------------------------------------------

## Bases de datos

  ------------------------------------------------------------------------------
  **BD**         **Propósito**   **Tamaño       **Servicios    **Extensiones**
                                 actual**       que la usan**  
  -------------- --------------- -------------- -------------- -----------------
  app_main       Datos           \~2 GB         api-server,    pgcrypto
                 principales de                 worker         
                 la aplicación                                 

  keycloak       Datos de        \~500 MB       keycloak-app   ---
                 autenticación y                               
                 usuarios                                      

  \...           \...            \...           \...           \...
  ------------------------------------------------------------------------------

## Esquema y migraciones

> \- Ubicación de los scripts DDL / migraciones en el repositorio
>
> \- Herramienta de migraciones (Flyway, Liquibase, Alembic, ORM
> migrations)
>
> \- Orden de ejecución de los scripts (si es manual)
>
> \- Diagrama Entidad-Relación (ER) o referencia al documento
>
> \- Procedimiento para aplicar migraciones en cada entorno

## Roles y permisos de base de datos

  -----------------------------------------------------------------------
  **Rol/Usuario**         **Permisos**            **Usado por**
  ----------------------- ----------------------- -----------------------
  admin                   ALL                     Operaciones,
                                                  migraciones

  api_user                SELECT, INSERT, UPDATE, api-server
                          DELETE en tablas de app 

  \...                    \...                    \...
  -----------------------------------------------------------------------

> \- Procedimiento para crear un nuevo usuario/rol
>
> \- Procedimiento para revocar acceso

## Backups de base de datos

> \- Tipo de backup:
>
> \- Automático del servicio managed (point-in-time restore)
>
> \- Lógico manual (pg_dump / mysqldump)
>
> \- Ambos
>
> \- Frecuencia de backup
>
> \- Retención (días)
>
> \- Geo-redundancia (sí/no)
>
> \- RPO comprometido
>
> \- RTO comprometido
>
> \- Procedimiento de restauración paso a paso
>
> \- Último test de restauración (fecha y resultado)

## Mantenimiento

> \- Ventana de mantenimiento configurada
>
> \- Procedimiento de upgrade de versión del motor
>
> \- Monitorización de rendimiento (slow queries, conexiones, locks)
>
> \- Procedimiento de escalado (vertical / horizontal / read replicas)
>
> \- Política de limpieza / archivado de datos históricos

## Dependencias Externas al Clúster

*Al igual que la base de datos, las dependencias externas al clúster
pueden documentarse en un entregable independiente. Se incluyen como
anexo a título de referencia.*

## Servicios PaaS / SaaS consumidos

  ---------------------------------------------------------------------------
  **Servicio**      **Tipo**          **Propósito**     **Acceso
                                                        (público/privado)**
  ----------------- ----------------- ----------------- ---------------------
  Azure OpenAI      IA                Procesamiento de  Private Endpoint
                                      documentos        

  Amazon OpenSearch Búsqueda          Indexación y RAG  VPC Endpoint

  \...              \...              \...              \...
  ---------------------------------------------------------------------------

## Detalle y clasificación de dependencias

Es importante clasificar cada dependencia en una de estas dos
categorías:

> Clasificación de dependencias:
>
> 1\. CRÍTICAS (impiden el arranque del entorno):
>
> \- Sin ellas los pods fallan, quedan en CrashLoopBackOff o no arrancan
>
> \- Ejemplo: base de datos, gestor de secretos, container registry
>
> \- Deben estar operativas ANTES de desplegar los workloads
>
> 2\. FUNCIONALES (necesarias para el servicio en producción):
>
> \- El pod arranca, pero funcionalidades de negocio no están
> disponibles
>
> \- Ejemplo: servicio de IA, motor de búsqueda, SMTP, APIs de terceros
>
> \- Su ausencia degrada el servicio pero no impide el arranque
>
> \- Nombre del servicio
>
> \- Propósito funcional
>
> \- URL / endpoint
>
> \- Credenciales (referencia al secreto en Key Vault / Secrets Manager)
>
> \- Impacto si no está disponible (degradación parcial / caída total)
>
> \- Contacto de soporte del proveedor
>
> \- Licencia/contrato (fecha de expiración, si aplica)

## Servicios de IA / ML (si aplica)

> \- Modelos desplegados (nombre, versión, tipo: GPT-4, text-embedding,
> etc.)
>
> \- Endpoints de inferencia
>
> \- Quotas y rate limits (TPM, RPM)
>
> \- Costes por uso
>
> \- Región y restricciones de residencia de datos
