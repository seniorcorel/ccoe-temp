**Requerimientos para arquitectura base en Azure**

Nombre del proyecto

Organismo / Entidad / Departamento

Proveedor / Partner

Ficha de control documental

+---------------------------------------------------------------------------------------------+
| Información del documento                                                                   |
+=====================================+=======================================================+
| **Versión**                         | 2.0                                                   |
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
| 2.0                | 29/08/2025         | Pablo Sebastián    | Segunda versión del documento  |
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

# Contenido {#contenido .TOC-Heading}

[1. Contexto [4](#contexto)](#contexto)

[2. Arquitectura [5](#arquitectura)](#arquitectura)

[2.1. Diagrama según entorno
[5](#diagrama-según-entorno)](#diagrama-según-entorno)

[2.2. Entornos requeridos
[5](#entornos-requeridos)](#entornos-requeridos)

[2.3. Recursos de la aplicación
[6](#recursos-de-la-aplicación)](#recursos-de-la-aplicación)

[2.4. Endpoints publicados
[7](#endpoints-publicados)](#endpoints-publicados)

[2.5. Servicios de contenedor
[8](#servicios-de-contenedor)](#servicios-de-contenedor)

[3. Flujos de datos [9](#flujos-de-datos)](#flujos-de-datos)

[3.1. Comunicaciones Externas
[9](#comunicaciones-externas)](#comunicaciones-externas)

[3.2. Comunicaciones Internas
[10](#comunicaciones-internas)](#comunicaciones-internas)

[3.3. Accesos servicios públicos
[11](#accesos-servicios-públicos)](#accesos-servicios-públicos)

[3.4. Detalle de flujos [12](#detalle-de-flujos)](#detalle-de-flujos)

[4. Dependencias [13](#dependencias)](#dependencias)

[4.1. Dependencias entre Recursos Azure
[13](#dependencias-entre-recursos-azure)](#dependencias-entre-recursos-azure)

[4.2. Orden de Despliegue
[14](#orden-de-despliegue)](#orden-de-despliegue)

[4.3. Requisitos de Configuración Previa
[14](#requisitos-de-configuración-previa)](#requisitos-de-configuración-previa)

[4.4. Requisitos de Redes
[14](#requisitos-de-redes)](#requisitos-de-redes)

[4.5. Variables de Entorno y Secretos
[15](#variables-de-entorno-y-secretos)](#variables-de-entorno-y-secretos)

[4.6. Monitorización y Alertas
[16](#monitorización-y-alertas)](#monitorización-y-alertas)

# Contexto

En este punto debe contemplarse el contexto de la aplicación que ayudará
a comprender mejor su alcance y necesidades a la hora del despliegue en
la infraestructura en Microsoft Azure.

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

## Diagrama según entorno

En este punto debe incluirse el esquema de aplicación que se quiere
desplegar teniendo en cuenta las variaciones por entorno que pueden
encontrarse.

**Diagrama en preproducción**

*\<insertar si aplica\>*

**Diagrama en producción**

*\<insertar si aplica\>*

## Entornos requeridos

  --------------------------------------------------------------------------------
  **Entorno**     **Propósito**      **Requisitos**   **Usuarios**   **Versión**
  --------------- ------------------ ---------------- -------------- -------------
  Preproducción                                                      

  Producción                                                         
  --------------------------------------------------------------------------------

## Recursos de la aplicación

*Sustituir datos en cursiva por los de la aplicación*

  -------------------------------------------------------------------------------------
  **Recurso   **Descripción**   **Nombre         **Público/Privado**   **Tipo (API,
  Azure**                       elegido**                              Web, Base de
                                                                       datos...)**
  ----------- ----------------- ---------------- --------------------- ----------------
  * Azure SQL * Base de datos   *sql-usuarios*   * Privado*            * Base de datos*
  Database*   relacional para                                          
              almacenar datos                                          
              de usuarios                                              
              registrados.*                                            

                                                                        

                                                                        

                                                                        
  -------------------------------------------------------------------------------------

## Endpoints publicados

*Sustituir datos en cursiva por los de la aplicación*

  ------------------------------------------------------------------------------------------------------
  **Entorno**       **Componente**   **Nombre**   **URL**                            **Acceso
                                                                                     público/privado**
  ----------------- ---------------- ------------ ---------------------------------- -------------------
  *Preproduccion*   *Api Gateway*    * API*       *<https://pre.dominio.com/api> *   *privado*

  *Preproducción*   *Load Balancer*  * Frontal*   *<https://pre.dominio.com/> *      *publico*

  *Producción*                       * *          * *                                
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

*Sustituir datos en cursiva por los de la aplicación*

+-------------------------+--------------------+----------------------+---------------+
| **Origen**              | **Destino          | **Protocolo/Puerto** | **Dirección** |
|                         | Destino**          |                      |               |
+:========================+:===================+:=====================+:=============:+
| *Cliente/App            | *Azure Application | *HTTPS 443*          | *IN*          |
| (Internet)*             | Gateway*           |                      |               |
+-------------------------+--------------------+----------------------+---------------+
| *Servidor OnPrem (VPN)* | *Azure Function*   | *HTTPS 443*          | *IN*          |
|                         |                    |                      |               |
|                         | *(function-users)* |                      |               |
+-------------------------+--------------------+----------------------+---------------+

## Comunicaciones Internas

Comunicación entre componentes de la aplicación.

*Sustituir datos en cursiva por los de la aplicación*

  ---------------------------------------------------------------------------------
  **Componente origen**        **Componente Destino**        **Protocolo/Puerto**
  ---------------------------- ----------------------------- ----------------------
  *Azure API Management*       *Azure Function               *HTTP443*
                               (function-proc-data)*         

  *Azure Function              *Azure Database for           *TCP 5432*
  (function-proc-data)*        PostgreSQL (pg-db1)*          
  ---------------------------------------------------------------------------------

## Accesos servicios públicos

*Sustituir datos en cursiva por los de la aplicación*

  ------------------------------------------------------------------------
  **Servicio**       **Origen**           **Descripción**
  ------------------ -------------------- --------------------------------
  ***Key Vault***    *AppGW*              *Gestión de certificados SSL*

  ***Key Vault***    *Azure Container     *Acceso a variables de
                     Apps*                configuración*

  ***Azure Container *Azure Container     *Acceso a la imagen contenedor*
  Registry (ACR)***  Apps*                

  ***Azure Key       *Azure Container     *Acceso a secretos y
  Vault***           Apps*                contraseñas*

  ***Azure           *Azure Container     *Envío Logs*
  Monitor***         Apps*                
  ------------------------------------------------------------------------

## 

## Detalle de flujos

*Tabla de ejemplo. Sustituir datos en cursiva por los de la aplicación.*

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
  *El Azure Application Gateway dirige el tráfico y solo está permitido
  si es HTTPS*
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

  ----------------------------------------------------------------------

# Dependencias

## 4.1. Dependencias entre Recursos Azure 

*Sustituir datos en cursiva por los de la aplicación*

Define las dependencias entre los recursos Azure que se utilizarán: 

  ---------------------------------------------------------------------
  **Recurso **   **Depende de **  **Tipo de        **Notas **
                                  Dependencia **   
  -------------- ---------------- ---------------- --------------------
  * WAF*         * Azure          * Obligatorio*   *El WAF se configura
                 Application                       como parte del
                 Gateway*                          Application Gateway,
                                                   no funciona solo.*

                                                    

                                                    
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

-  Tablas de base de datos pobladas

<!-- -->

-  

## 4.4. Requisitos de Redes 

Especifica los requisitos de red necesarios: 

**Accesibilidad Externa: **

- Dominios requeridos: 

**Conectividad Interna (hacia entornos on-prem u otras redes
privadas): **

- VNET peerings: 

<!-- -->

- VPN/Express Route: 

<!-- -->

- Subredes específicas: 

## 4.5. Variables de Entorno y Secretos 

En base a estas tablas se crearán las variables de entorno y se mapearán
los permisos para acceder a ellas desde los diferentes componentes.

Si la variable es sensible, se almacenará como secreto en Azure Key
Vault.

Si no lo es, se almacenará como variable de configuración en Azure App
Configuration o como Application Setting en el recurso correspondiente
(por ejemplo, en una Function App o Web App).

En la primera tabla se listarán todas las variables de entorno y
secretos. En la segunda tabla se listará los componentes que pueden
acceder a cada una de las variables y secretos.

Lista todas las variables de entorno y secretos necesarios (sin incluir
valores sensibles): 

  ---------------------------------------------------------------------------
  **Nombre **      **Descripción **          **¿Es         **Valor por
                                             Secreto? **   defecto**
  ---------------- ------------------------- ------------- ------------------
  * DB_HOST*       * FQDN de la base de      * NO*         
                   datos "usuarios"*                       

  *DB_PORT*        *Puerto de la base de     * NO*         *5432*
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
  * DB_HOST*    *Azure Function*   *FunctionApp1,    
                                   FunctionApp2*     

  * DB_HOST*    *Azure Container   *ContainerApp1,   
                App*               ContainerApp2*    
  ---------------------------------------------------------------------

##  4.6. Monitorización y Alertas 

¿Qué endpoints deben monitorizarse? 

  ------------------------------------------------------------------------------------------------------
  **Entorno**     **Nombre**   **URL**                          **Criticidad**   **Notificación**
  --------------- ------------ -------------------------------- ---------------- -----------------------
  Preproduccion    API         <https://pre.dominio.com/api>    Baja             Contacto1@dominio.com

  Preproducción    Frontal     <https://pre.dominio.com/>       Alta             Contacto1@dominio.com

  Producción                                                                     
  ------------------------------------------------------------------------------------------------------

 

Importancia de los contenedores (Si aplica) 

Indica que contenedor/es es/son más crítico/s 
