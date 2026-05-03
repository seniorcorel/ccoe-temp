**Requerimientos para arquitectura base en AWS**

Nombre del proyecto

Organismo / Entidad / Departamento

Proveedor / Partner

Ficha de control documental

+---------------------------------------------------------------------------------------------+
| Información del documento                                                                   |
+=====================================+=======================================================+
| **Versión**                         | 3.0                                                   |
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
| 1.0                | 30/04/2025         | Cristian Cabrejas  | Primera versión del documento  |
|                    |                    | Julián y Pedro     |                                |
|                    |                    | Aibar Marco        |                                |
+--------------------+--------------------+--------------------+--------------------------------+
| 2.0                | 27/06/2025         | Rubén Tejada       | Segunda versión del documento  |
+--------------------+--------------------+--------------------+--------------------------------+
| 3.0                | 05/09/2025         | Rubén Tejada       | Añadido contexto y modificadas |
|                    |                    |                    | tablas                         |
+--------------------+--------------------+--------------------+--------------------------------+
|                    |                    |                    |                                |
+--------------------+--------------------+--------------------+--------------------------------+

+---------------------------------------------------------------------------------------+
| Control de revisiones                                                                 |
+:==================:+:==================:+:======================:+:==================:+
| **Fecha**          | **Revisado por**   | **Área**               | **Próxima          |
|                    |                    |                        | revisión**         |
+--------------------+--------------------+------------------------+--------------------+
| 30/10/2025         | ALBERTO ARANDA     | AST - CCoE             |                    |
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

# Contenido {#contenido .TOC-Heading}

[1. Contexto [4](#_Toc203391454)](#_Toc203391454)

[2. Arquitectura [5](#arquitectura)](#arquitectura)

[2.1.1. Diagrama según entorno
[5](#diagrama-según-entorno)](#diagrama-según-entorno)

[2.2. Entornos requeridos
[5](#entornos-requeridos)](#entornos-requeridos)

[2.3. Recursos de la aplicación [5](#_Toc203391458)](#_Toc203391458)

[2.4. Endpoints publicados [6](#section)](#section)

[2.5. Servicios de contenedor
[6](#servicios-de-contenedor)](#servicios-de-contenedor)

[3. Flujos de datos [7](#flujos-de-datos)](#flujos-de-datos)

[1.1. Comunicaciones Externas
[7](#comunicaciones-externas)](#comunicaciones-externas)

[1.2. Comunicaciones Internas [7](#section-1)](#section-1)

[1.3. Accesos servicios públicos [7](#section-2)](#section-2)

[1.4. Detalle de flujos [7](#section-3)](#section-3)

[4. Dependencias [9](#dependencias)](#dependencias)

[4.1. Dependencias entre Recursos AWS
[9](#dependencias-entre-recursos-aws)](#dependencias-entre-recursos-aws)

[4.2. Orden de Despliegue [9](#section-4)](#section-4)

[4.3. Requisitos de Configuración Previa
[9](#requisitos-de-configuración-previa)](#requisitos-de-configuración-previa)

[4.4. Requisitos de Redes
[9](#requisitos-de-redes)](#requisitos-de-redes)

[4.5. Variables de Entorno y Secretos
[10](#_Toc203391471)](#_Toc203391471)

[4.6. Monitorización y Alertas
[10](#monitorización-y-alertas)](#monitorización-y-alertas)

[5. Anexo CICD [11](#_Toc203391473)](#_Toc203391473)

[6. Anexo Redes [12](#_Toc203391474)](#_Toc203391474)

# Objetivo

En este punto debe contemplarse el objetivo de la aplicación que ayudará
a comprender mejor su alcance y necesidades a la hora del despliegue en
la infraestructura en AWS.

En este punto deben tratarse temas como los siguientes:

- ¿Cuál es la finalidad principal de la aplicación?

- ¿Quiénes son los usuarios finales?

- ¿Cómo interactúan los usuarios finales con la aplicación?

- ¿Qué tipo de información se maneja?

- Otra información destacada

# Arquitectura

En este punto se pretende definir claramente el modelo de arquitectura
que seguirá la aplicación, los entornos necesarios, clasificación de
recursos según su función y comunicaciones a nivel de red.

## Contexto

La aplicación se va a integrar en una infraestructura existente del
Gobierno de Aragón. La estructura base (vpc, subredes, etc) y las
comunicaciones con el exterior (salientes o contra on-prem) ya están
definidas.

*Esquema de integración de cuenta de aplicación en LandingZone;*

![Interfaz de usuario gráfica, Aplicación El contenido generado por IA
puede ser incorrecto.](media/image1.png){width="6.299305555555556in"
height="3.0701388888888888in"}

**Puntos clave:**

**Centralización de VPC Endpoints:** Los VPC Endpoints se gestionan de
forma centralizada en una cuenta de recursos compartidos, eliminando la
necesidad de recrearlos en la cuenta de la aplicación.

**Conectividad centralizada:** La comunicación desde la aplicación hacia
recursos externos, como los privados del Gobierno de Aragón o servicios
de terceros en Internet, se realizará a través de la infraestructura de
red existente en la Landing Zone. No será necesario configurar
componentes adicionales como NAT Gateways o firewalls.

**Acceso a la aplicación:** Para aplicaciones públicas, la conectividad
se establecerá directamente desde Internet mediante Application Load
Balancers públicos en la propia cuenta sin atravesar la Landing Zone. En
el caso de aplicaciones o componentes privados (accesibles únicamente
desde el Gobierno de Aragón), las conexiones se enrutarán a través de la
Landing Zone, que cuenta con una conexión dedicada entre la
infraestructura on-premises y la nube.

## Entornos requeridos

Se permiten hasta dos entornos en la nube por aplicación: preproducción
y producción.

El entorno de preproducción está diseñado exclusivamente para realizar
pruebas necesarias, no para funcionar como un entorno de desarrollo.

El despliegue de la infraestructura en ambos entornos es gestionado
exclusivamente por el CCoE. Utilizar el entorno de preproducción como
entorno de desarrollo puede generar inestabilidad y retrasos en el
proceso de desarrollo.

  --------------------------------------------------------------------------------
  **Entorno**     **Propósito**      **Requisitos**   **Usuarios**   **Versión**
  --------------- ------------------ ---------------- -------------- -------------
  Preproducción                                                      

  Producción                                                         
  --------------------------------------------------------------------------------

## Diagrama según entorno

En este apartado debe definirse el esquema de la aplicación a desplegar,
considerando las variaciones específicas por entorno. Es común limitar
la alta disponibilidad y el escalado en los entornos de preproducción,
ya que no son críticos y no están diseñados para soportar cargas de
trabajo elevadas.\
\
Ejemplo de arquitectura:

![Diagrama ](media/image2.png){width="6.299305555555556in"
height="5.2652777777777775in"}

Nota: es posible integrar los servicios públicos (S3, Bedrock, Lambdas,
etc) como componentes dentro de la arquitectura para facilitar la
compresión de los flujos de la aplicación. También, cuando la
infraestructura se vuelve compleja, es posible obviar del diagrama la
alta disponibilidad y mencionar qué componentes estarán redundados.

**Diagrama en preproducción**

*\<insertar si aplica\>*

**Diagrama en producción**

*\<insertar si aplica\>*[]{#_Toc203391458 .anchor}

## Listado de componentes de la aplicación

Este listado es muy importante para validar el documento. Deben aparecer
todos los componentes que va a utilizar la aplicación (Ej: ALB, Servicio
ECS1, Lambda1, Lamba2, Lambda3, S3, RDS Postgre, etc). Es recomendable
utilizar nombres descriptivos.

*Sustituir datos en cursiva por los de la aplicación o eliminarlos si no
corresponden*

  ------------------------------------------------------------------------------
  **Tipo**   **Nombre**         **Descripción**            **Público/Privado**
  ---------- ------------------ -------------------------- ---------------------
  *Lambda*   *BuscaElemento*    *Lambda para buscar        * Privado*
                                elementos en S3*           

  *ECS       *FrontalWeb*       *Servicio ECS con el       * Público*
  Service*                      frontal web*               

  *ApiGW*    *ApiGW*            * ApiGW para servicios     * Privado*
                                on-prem*                   

                                                           
  ------------------------------------------------------------------------------

## 

[\
]{.mark}

## Endpoints publicados

Sustituir datos en cursiva por los de la aplicación o eliminarlos si no
corresponden. Los textos en gris no serán tomados en cuenta dado que son
datos de ejemplo

  ------------------------------------------------------------------------------------------------------
  **Entorno**       **Componente**   **Nombre**   **URL**                            **Acceso
                                                                                     público/privado**
  ----------------- ---------------- ------------ ---------------------------------- -------------------
  *Preproduccion*   *Api Gateway*    * API*       *<https://pre.dominio.com/api> *   *privado*

  *Preproducción*   *Load Balancer*  * Frontal*   *<https://pre.dominio.com/> *      *publico*

  Producción                                                                         
  ------------------------------------------------------------------------------------------------------

## Servicios de contenedor

La tabla a continuación tiene como propósito recopilar los datos del
contenedor.\
Si la aplicación no trabaja con contenedores pasa al siguiente punto.

  ------------------------------------------------------------------
  **Componente**     **Descripción**              **Respuesta**
  ------------------ ---------------------------- ------------------
  Nombre contenedor  Identificador del contenedor  

  Propósito          Función principal             

  Imagen base        Imagen base (alpine,          
                     ubuntu...)                   

  Puerto interno     Puerto expuesto del           
                     contenedor                   

  Volúmenes          Volúmenes de datos            
                     requeridos                   

  Recursos Mínimos   CPU/Memoria mínima requerida  

  Recursos           CPU/Memoria recomendada       
  Recomendados                                    

  Escalabilidad      Puede escalar                 
                     horizontalmente Sí/No        

  Healthcheck        Endpoint o comando para       
                     verificar salud              
  ------------------------------------------------------------------

*Duplicar la tabla las veces que sea necesario hasta tener una tabla por
contenedor.*

# Flujos de datos

El objetivo de rellenar el flujo de datos es entender el sentido de las
comunicaciones a nivel lógico, así como las consideraciones a tener en
cuenta.

## Comunicaciones Externas

Sustituir datos en cursiva por los de la aplicación o eliminarlos si no
corresponden. Los textos en gris no serán tomados en cuenta dado que son
datos de ejemplo

  -------------------------------------------------------------------------------------
  **Origen**                 **Destino Destino** **Protocolo/Puerto**    **Dirección**
  -------------------------- ------------------- ---------------------- ---------------
  *Cliente/App (Internet)*   *Public ALB*        *HTTPS 443*                 *IN*

  *Servidor OnPrem (VPN)*    *Public ALB*        *HTTPS 443*                 *IN*

                                                                        
  -------------------------------------------------------------------------------------

## 

[\
]{.mark}

### Comunicaciones Internas

Comunicación entre componentes de la aplicación.

Sustituir datos en cursiva por los de la aplicación o eliminarlos si no
corresponden. Los textos en gris no serán tomados en cuenta dado que son
datos de ejemplo

  ---------------------------------------------------------------------------------
  **Componente origen**        **Componente Destino**        **Protocolo/Puerto**
  ---------------------------- ----------------------------- ----------------------
  *Public ALB*                 *ECS Service1*                *TCP 3000*

  *ECS Service1*               *RDS Postgres DB1*            *TCP 5432*

                                                             
  ---------------------------------------------------------------------------------

## 

[\
]{.mark}

### Accesos servicios públicos

Sustituir datos en cursiva por los de la aplicación o eliminarlos si no
corresponden. Los textos en gris no serán tomados en cuenta dado que son
datos de ejemplo

  ------------------------------------------------------------------------------
  **Servicio**       **Origen**   **Descripción**
  ------------------ ------------ ----------------------------------------------
  ***ACM***          *ALB*        *Gestión de certificados SSL*

  ***SSM Parameter   *ECS*        *Acceso variables*
  Store***                        

  ***SSM***          *ECS*        

  ***ECR***          *ECS*        *Acceso a la imagen contenedor*

  ***Secrets         *ECS*        *Acceso a contraseñas*
  Manager***                      

  ***CloudWatch***   *ECS*        *Envío Logs*

                                  
  ------------------------------------------------------------------------------

## 

[\
]{.mark}

### Detalle de flujos

En este apartado es necesario explicar todos los flujos de datos de la
aplicación. Sirve de base para configurar los permisos y reglas de
acceso de la infraestructura.

Sustituir datos en cursiva por los de la aplicación o eliminarlos si no
corresponden. Los textos en gris no serán tomados en cuenta dado que son
datos de ejemplo

  ----------------------------------------------------------------------
  **Flujo 1**: *Acceso de Usuario Externo a la Capa Web\*
  \
  **Ruta:** *Usuario → Balanceador de Carga de Aplicación → Capa web
  aplicación*\
  \
  **Consideraciones de Seguridad:**\
  \
  *Tráfico en tránsito cifrado*\
  \
  **Detalles:**\
  \
  *El ALB dirige el tráfico y solo está permitido si es HTTPS*
  ----------------------------------------------------------------------
  **Flujo 2:** *Capa Web a Capa de Aplicación*\
  \
  **Ruta:** *Instancia de Capa Web → Instancia de Capa de Aplicación\*
  \
  **Consideraciones de Seguridad:**\
  \
  *Tráfico en tránsito cifrado\*
  \
  **Detalles:**\
  \
  *El tráfico se realiza internamente, sin atravesar redes públicas.*

  **Flujo 1:**\
  \
  **Ruta:**\
  **Consideraciones de Seguridad:**\
  **Detalles:**
  ----------------------------------------------------------------------

# Dependencias

## 4.1. Dependencias entre Recursos AWS 

Sustituir datos en cursiva por los de la aplicación o eliminarlos si no
corresponden. Los textos en gris no serán tomados en cuenta dado que son
datos de ejemplo

Define las dependencias entre los recursos AWS que se utilizarán: 

  ---------------------------------------------------------------------
  **Recurso **   **Depende de **  **Tipo de        **Notas **
                                  Dependencia **   
  -------------- ---------------- ---------------- --------------------
  * WAF*         * CloudFront*    * Obligatorio*   * Necesidad de
                                                   Cloudfront para
                                                   poner delante del
                                                   WAF*

                                                   

                                                    

                                                    
  ---------------------------------------------------------------------

## 

## 4.2. Orden de Despliegue 

Si es relevante, indica el orden en que los recursos deben ser
desplegados: 

1.   

<!-- -->

2.   

<!-- -->

3.   

## 4.3. Requisitos de Configuración Previa 

Lista cualquier configuración que deba existir antes del despliegue: 

- * Tablas de base de datos pobladas*

<!-- -->

-  

## 4.4. Requisitos de Redes 

Especifica los requisitos de red necesarios: 

**Accesibilidad Externa: **

- Dominios requeridos: 

**Conectividad Interna (hacia entronos on-prem u otras redes
privadas): **

- VPC peerings: 

<!-- -->

- VPN/Direct Connect: 

<!-- -->

- Subredes específicas: 

**Información Adicional **

[]{#_Toc203391471 .anchor}

## 4.5. Variables de Entorno y Secretos 

En base a estas tablas se crearán las variables de entorno y se mapearán
los permisos para acceder a ellas desde los diferentes componentes.

Si la variable es sensible, se creará como secreto (AWS Secrets Manager)
si no lo es, se creará como parámetro (SSM Parameter Store).

En la primera tabla se listarán todas las variables de entorno y
secretos. En la segunda tabla se listará los componentes que pueden
acceder a cada una de las variables y secretos.

Lista todas las variables de entorno y secretos necesarios (sin incluir
valores sensibles): 

Sustituir datos en cursiva por los de la aplicación o eliminarlos si no
corresponden. Los textos en gris no serán tomados en cuenta dado que son
datos de ejemplo

  ---------------------------------------------------------------------------
  **Nombre **      **Descripción **          **¿Es         **Valor por
                                             Secreto? **   defecto**
  ---------------- ------------------------- ------------- ------------------
  * RDS_HOST*      * FQDN de la base de      * NO*         
                   datos "usuarios"*                       

  * RDS_PORT*      *Puerto de la base de     * NO*         *5432*
                   datos "usuarios" *                      

  * API_KEY_ABC*   *Key de la API del        *SI *         
                   servicio ABAC *                         

  *DB_PASSWD*      *Contraseña de la base de *SI*          
                   datos*                                  

                                                           
  ---------------------------------------------------------------------------

 

Listado de componentes agrupados por tipo con acceso a las variables.

  ---------------------------------------------------------------------
  **Nombre **   **Tipo             **Componente **   **Comentarios **
                Componente**                         
  ------------- ------------------ ----------------- ------------------
  * RDS_HOST*   *LAMBDA*           * Lambda1,        
                                   Lambda2*          

  * RDS_HOST*   *ECS*              * ECS1, ECS2*     

                                                     
  ---------------------------------------------------------------------

## 4.6. Monitorización y Alertas 

¿Qué endpoints deben monitorizarse? 

  ------------------------------------------------------------------------------------------------------
  **Entorno**     **Nombre**   **URL**                          **Criticidad**   **Notificación**
  --------------- ------------ -------------------------------- ---------------- -----------------------
  Preproduccion    API         <https://pre.dominio.com/api>    Baja             Contacto1@dominio.com

  Preproducción    Frontal     <https://pre.dominio.com/>       Alta             Contacto1@dominio.com

  Producción                                                                     
  ------------------------------------------------------------------------------------------------------

  --------------------------------------------------------------------
                                               
  -------------- -------------- ------------- ------------------------

  --------------------------------------------------------------------

 

Importancia de los contenedores (Si aplica):

Indica que contenedor/es es/son más crítico/s:
