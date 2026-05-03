**Solicitud infraestructura (VM) en entornos cloud del Gobierno de
Aragón.**

Procedimiento para solicitar infraestructura (máquinas virtuales) en
entornos cloud del Gobierno de Aragón.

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
| 1.0                | 27/04/2026         | Rubén Tejada       | Adaptación documento de        |
|                    |                    |                    | on-prem.                       |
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

1.1. Fechas y prioridad [4](#fechas-y-prioridad)

2\. Roles y responsabilidades [5](#roles-y-responsabilidades)

2.1. Responsabilidades [5](#responsabilidades)

2.2. Nivel de servicio [5](#nivel-de-servicio)

3\. Arquitectura [6](#arquitectura)

3.1. Diseño [6](#diseño)

3.2. Recursos Cloud [6](#disponibilidad-del-servicio)

3.2.1. Software [6](#software)

3.3. Conectividad y redes [6](#conectividad-y-redes)

3.3.1. Comunicaciones internas [7](#comunicaciones-internas)

3.3.2. Salida a internet [7](#salida-a-internet)

3.3.3. Presencia en internet [7](#presencia-en-internet)

4\. Accesos y Dependencias con otros servicios
[8](#accesos-y-dependencias-con-otros-servicios)

4.1. Acceso al servicio [8](#acceso-al-servicio)

4.2. Servicios necesarios para el correcto funcionamiento (dependencias)
[8](#servicios-necesarios-para-el-correcto-funcionamiento-dependencias)

5\. Backup / restore del servicio [9](#backup-restore-del-servicio)

5.1. Contingencia [9](#contingencia)

5.2. Política de backup [9](#política-de-backup)

6\. Monitorización [10](#monitorización)

7\. Seguridad [11](#seguridad)

7.1. Actualizaciones [11](#actualizaciones)

7.2. Antivirus [11](#antivirus)

8\. Gestión de usuarios [12](#gestión-de-usuarios)

9\. Categorización para SERVICE NOW
[13](#categorización-para-service-now)

10\. Gestión de calidad [14](#gestión-de-calidad)

11\. Checklist [15](#checklist)

# Introducción

El presente documento define los requisitos técnicos, operativos y de
seguridad necesarios para la implantación del servicio en un entorno
cloud público (AWS o Azure). La infraestructura requerida se basa
**exclusivamente en máquinas virtuales**, sin uso de contenedores,
servicios PaaS, bases de datos gestionadas ni funciones serverless.

El alcance incluye:

- Creación de los entornos **PRE / PRO** en cuentas o suscripciones
  independientes.

- Provisión de máquinas virtuales para la capa de aplicación.

- Configuración de redes, comunicaciones, seguridad y monitorización.

- Integración con servicios corporativos existentes.

El implantador del servicio será la empresa externa designada para el
proyecto.

## Fechas y prioridad

Prioridad gerencial:

Fecha requerida de implantación:

- PRE: dd/mm/aaaa

- PRO: dd/mm/aaaa

# Roles y responsabilidades

## Responsabilidades

Definición de los responsables asociados al proyecto y el servicio,
detalle de los roles y modos de contacto con cada uno de los grupos
implicados en el proyecto

  -----------------------------------------------------------------------
  CONTACTOS               Contacto                Modo de contacto
                                                  (email-ext)
  ----------------------- ----------------------- -----------------------
  Solicitante origen del  xxxxx                   xxx@aragon.es
  proyecto                                        

  Responsable del         xxxxx                   xxx@aragon.es
  servicio afectado                               

  Responsable del         xxxxx                   xxx@aragon.es
  proyecto                                        

  Responsable funcional   xxxxxx                  xxx@aragon.es
  por parte del GA                                
  -----------------------------------------------------------------------

## Nivel de servicio

El servicio puede ofrecerse en modalidad 24x7 o con un horario
personalizado, según las necesidades del departamento o del tipo de
aplicación. Esto coincide con los modelos habituales de disponibilidad
descritos en servicios TI, donde se definen ventanas horarias como 8x5,
12x5 o 24x7 según el nivel de criticidad

  -----------------------------------------------------------------------
  Uso del servicio                    8x5
  ----------------------------------- -----------------------------------

  -----------------------------------------------------------------------

SLA -- Nivel de servicio requerido por los grupos de soporte internos
(debe cuadrar con el horario de uso del servicio)

  -------------------------------------------------------------------------
  RESPONSABILIDADES   Grupo             Modo de           Nivel de servicio
                                        comunicación      
  ------------------- ----------------- ----------------- -----------------
  Definición de IaC y Lote1 (con        SERVICENOW        
  despliegue\         plantillas de                       
  (Terraform)         Terraform) o CCoE                   

  Soporte             Lote1             SERVICENOW        
  Infraestructura                                         
  (VM)                                                    

  Administración SO   Lote1             SERVICE NOW       

  Administración de   AMS               SERVICE NOW       
  aplicativo                                              
  -------------------------------------------------------------------------

# Arquitectura

## Diseño

Esquema lógico de la solución en el proveedor Cloud (VPC/VNet, Subredes,
Gateways).

Idealmente adjuntar un diagrama de los componentes.

## Disponibilidad del servicio

En este apartado se recogerán, de forma clara, los horarios de operación
y las condiciones de disponibilidad del servicio, distinguiendo entre
los diferentes horarios de disponibilidad y bajo demanda, según aplique.

+---------+----------------+---------------+--------------------------+
| Entorno | Tipo de        | Ventana de    | Observaciones            |
|         | disponibilidad | servicio      |                          |
+=========+================+===============+==========================+
| PRE     | ☐ Horario      | Indicar       | Activación puntual bajo  |
|         | productivo     | franja        | solicitud, salvo         |
|         |                | horaria (ej.  | indicación contraria     |
|         | ☐ Bajo demanda | L--V          |                          |
|         |                | 08:00--18:00) |                          |
|         | ☐ 24x7         |               |                          |
+---------+----------------+---------------+--------------------------+
| PRO     | ☐ Horario      | Indicar si    | Disponibilidad conforme  |
|         | productivo     | aplica alguna | a SLA                    |
|         |                | excepción     |                          |
|         | ☐ Bajo demanda |               |                          |
|         |                |               |                          |
|         | ☐ 24x7         |               |                          |
|         |                |               |                          |
|         | ☐ Otro         |               |                          |
+---------+----------------+---------------+--------------------------+

## Recursos Cloud

Definición de la infraestructura a utilizar en cada entorno. Datos de
ejemplo:

  ----------------------------------------------------------------------------------
  Entorno    Nombre de máquina SO         vCPU       RAM           Instancia /
                                                                   Familia (si se
                                                                   conoce)
  ---------- ----------------- ---------- ---------- ------------- -----------------
  *PRE*      *MEC-Servidor1*   *Windows   *4 vCPU*   *16 GB*       *t3.xlarge*
                               2025 /*                             

  *PRO*      *MOC-Servidor2*   *Ubuntu    *4 vCPU*   *16 GB*       *Standard_B4ms*
                               26.04 LTS*                          
  ----------------------------------------------------------------------------------

### Software

Elementos software que intervienen.

Datos de ejemplo:

- *BB.DD: PostgreSQL 16*

- *Servidor web: Apache 2*

- *Licencias aportadas y/o requeridas: \--*

- *Software aplicación 1: app1*

## Conectividad y redes

Requerimientos a nivel de comunicaciones (esquema de red)

### Comunicaciones internas

¿El servidor necesita comunicarse con otro servidor interno para dar
servicio?

¿Con qué finalidad?

¿Con qué otro servidor y a qué puertos?

### Salida a internet

¿El servidor necesita salir a internet?

¿Con qué finalidad?

¿A qué IPs y puertos?

### Presencia en internet

a\) ¿El servidor necesita recibir tráfico desde internet?

b\) ¿Con qué finalidad?

c\) ¿Qué tipo de tráfico va a recibir y a qué puertos?

# Accesos y Dependencias con otros servicios

## Acceso al servicio

- De forma directa por protocolo http a través de IP pública vía
  navegador (http://servicio.aragon.es) y mediante balanceo se redirigen
  esas peticiones a la capa frontal del servicio

- El acceso sólo se lleva a cabo desde otros servicios de la casa (en
  concreto desde los servidores de aplicaciones\...)

## Servicios necesarios para el correcto funcionamiento (dependencias)

- Requiere acceso al ldap corporativo para autenticación de usuarios en
  rama aragon.es (protocolo ldap)

- Requiere hacer peticiones a la infraestructura de los OAS
  (servicios.aragon.es) por protocolo http

# Backup / restore del servicio

No requiere backup específico ni retenciones específicas

## Contingencia

Necesidad de contingencia (disaster recovery) para el entorno de
producción

## Política de backup

Exclusivamente es necesario hacer backup a nivel global de toda la
máquina virtual.

# Monitorización

Descripción de los procedimientos de monitorización necesarios,
definiendo umbrales, alertas y grupos de soporte receptores de las
alarmas definidas

- Monitorización de comunicaciones

- Monitorización de infraestructura (cpu, memoria, filesystems,...)

- Monitorización de aplicaciones (URLs, bases de datos, ...)

- Otros

# Seguridad

## Actualizaciones

El grupo responsable de administrar cada capa deberá hacerse cargo de la
revisión de nuevos parches de seguridad publicados que afecten al
producto instalado, así como de aplicarlos según su plan de parcheos
establecido.

En caso de que la administración recaiga sobre Lote1, se aplicarán los
planes de parcheos establecidos en cada grupo.

## Antivirus

Existe la posibilidad de instalar un agente EDR en el servidor,
dependiendo del propósito de este.

Si alguna o varias de estas condiciones se cumpliera, la recomendación
por parte del departamento de ciberseguridad sería instalarlo:

El servidor va a tener puertos abiertos en internet

El servidor va a alojar páginas web

El servidor podrá recibir archivos subidos desde internet

¿Hay que instalar un antivirus en el servidor? Si/No

#  Gestión de usuarios

Los sistemas por provisionar tienen algún tipo de gestión de usuarios.

En caso afirmativo, ¿Quién tiene que provisionar dichos usuarios?

- CAU: Necesario adjuntar una pequeña guía o instrucciones para el CAU

- Otros: Indicar quien/es y forma de contacto para que el CAU pueda
  derivar las peticiones.

# Categorización para SERVICE NOW

Categorización para SERVICE NOW en caso de incidencia o petición de
servicio relacionadas con el sistema o servicio que se implanta, según
la plantilla de Excel "CategorizacionSM.xlt

Ejemplo:

  ----------------------------------------------------------------------------------------
  Tipología      Categoría   Subcategoría   Producto   Problema          Grupo asignación
  -------------- ----------- -------------- ---------- ----------------- -----------------
  *Petición de   *02.7 VPN*  *VPN*          *VPN*      *Altas/Bajas*     *COMUNICACIONES
  servicio*                                                              DATOS*

  *Petición de   *02.7 VPN*  *VPN*          *VPN*      *Gestión usuarios *SOPORTE A
  servicio*                                            de vpn*           USUARIO*

  *Petición de   *02.7 VPN*  *VPN*          *VPN*      *Otros*           *GESTION
  servicio*                                                              SERVICIOS*

  *Petición de   *02.7 VPN*  *VPN*          *VPN*      *Consulta*        *COMUNICACIONES
  servicio*                                                              DATOS*

  *Incidencia*   *02.7 VPN*  *VPN*          *VPN*      *Mal              *COMUNICACIONES
                                                       funcionamiento*   DATOS*

  *Incidencia*   *02.7 VPN*  *VPN*          *VPN*      *Error            *SOPORTE A
                                                       contraseña*       USUARIO*
  ----------------------------------------------------------------------------------------

# Gestión de calidad

  -----------------------------------------------------------------------
  PRUEBAS                 Requerido               Responsable
  ----------------------- ----------------------- -----------------------
  Pruebas funcionales del SI                      Implantador
  servicio                                        

  Pruebas de carga a      NO                      Implantador
  realizar                                        

  Pruebas de              SI                      Implantador/Lote1
  parada/arranque del                             
  sistema                                         

  Pruebas de              SI                      Implantador
  parada/arranque del                             
  servicio                                        

  Pruebas de restore del  SI                      Implantador/Lote1
  servicio                                        
  -----------------------------------------------------------------------

Detalle de las distintas pruebas a realizar para una correcta
implantación del servicio y puesta en producción del mismo.

# Checklist

Responsabilidades (AST) Elija un elemento.

Software solicitado (Lote 1) Elija un elemento.

Backup (Lote 1) Elija un elemento.

DNS y Reverse DNS (Lote 1) Elija un elemento.

Monitorización (AST) Elija un elemento.

Gestión de usuarios (AST) Elija un elemento.
