**Requerimientos para arquitectura base en Azure**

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
| 1.0                | 15/05/2025         | CCoE               | Primera versión del documento  |
+--------------------+--------------------+--------------------+--------------------------------+
| 2.0                | 14/07/2025         | CCoE               | Segunda versión del documento  |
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

# Contenido {#contenido .TOC-Heading}

[1. Contexto [4](#contexto)](#contexto)

[2. Arquitectura [5](#arquitectura)](#arquitectura)

[2.1. Diagrama según entorno
[5](#diagrama-según-entorno)](#diagrama-según-entorno)

[2.2. Entornos requeridos
[5](#entornos-requeridos)](#entornos-requeridos)

[2.3. Recursos de la aplicación
[5](#recursos-de-la-aplicación)](#recursos-de-la-aplicación)

[2.4. Endpoints publicados
[6](#endpoints-publicados)](#endpoints-publicados)

[2.5. Servicios de contenedor
[6](#servicios-de-contenedor)](#servicios-de-contenedor)

[3. Flujos de datos [7](#flujos-de-datos)](#flujos-de-datos)

[3.1. Comunicaciones Externas
[7](#comunicaciones-externas)](#comunicaciones-externas)

[3.2. Comunicaciones Internas
[7](#comunicaciones-internas)](#comunicaciones-internas)

[3.3. Accesos servicios públicos
[7](#accesos-servicios-públicos)](#accesos-servicios-públicos)

[3.4. Detalle de flujos [7](#detalle-de-flujos)](#detalle-de-flujos)

[4. Dependencias [9](#dependencias)](#dependencias)

[4.1. Dependencias entre Recursos Azure
[9](#dependencias-entre-recursos-azure)](#dependencias-entre-recursos-azure)

[4.2. Orden de Despliegue
[9](#orden-de-despliegue)](#orden-de-despliegue)

[4.3. Requisitos de Configuración Previa
[9](#requisitos-de-configuración-previa)](#requisitos-de-configuración-previa)

[4.4. Requisitos de Redes
[9](#requisitos-de-redes)](#requisitos-de-redes)

[4.5. Variables de Entorno y Secretos
[10](#variables-de-entorno-y-secretos)](#variables-de-entorno-y-secretos)

[4.6. Monitorización y Alertas
[10](#monitorización-y-alertas)](#monitorización-y-alertas)

# Contexto

En este punto debe contemplarse el contexto de la aplicación que ayudará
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

## Diagrama según entorno

En este punto debe incluirse el esquema de aplicación que se quiere
desplegar teniendo en cuenta las variaciones por entorno que pueden
encontrarse.

Diagrama en preproducción

*\<insertar si aplica\>*

Diagrama en producción

*\<insertar si aplica\>*

## Entornos requeridos

  ---------------------------------------------------
  Entorno         Propósito   Requisitos   Usuarios
  --------------- ----------- ------------ ----------
  Desarrollo                                

  Preproducción                             

  Producción                                
  ---------------------------------------------------

*Rellenar los entornos necesarios. Si es necesario un entorno más,
ampliar tabla.*

## Recursos de la aplicación

  ------------------------------------------------------
  Recurso    Descripción   Público/Privado   Tipo (API,
                                             Web, Base
                                             de
                                             datos...)
  ---------- ------------- ----------------- -----------
                                              

                                              

                                              

                                              
  ------------------------------------------------------

## Endpoints publicados

  ------------------------------------------------------------------------------------------
  Entorno         Componente   Nombre     URL                              Acceso
                                                                           público/privado
  --------------- ------------ ---------- -------------------------------- -----------------
  Preproduccion   Api Gateway   API       <https://pre.dominio.com/api>    privado

  Preproducción   Load          Frontal   <https://pre.dominio.com/>       publico
                  Balancer                                                 

  Producción                                                               
  ------------------------------------------------------------------------------------------

## Servicios de contenedor

La tabla a continuación tiene como propósito recopilar los datos del
contenedor.\
Si la aplicación no trabaja con contenedores pasa al siguiente punto.

  ------------------------------------------------------------------
  Componente         Descripción                  Respuesta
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

El objetivo de rellenar el flujo de datos es entender el sentido de las
comunicaciones a nivel lógico, así como las consideraciones a tener en
cuenta.

## Comunicaciones Externas

  ----------------------------------------------------------------------------
  Origen              Destino Destino           Protocolo/Puerto    Dirección
  ------------------- ------------------------- ------------------ -----------
  Cliente/App         Public AppGW              HTTPS 443              IN
  (Internet)                                                       

  Servidor OnPrem     Public AppGW              HTTPS 443              IN
  (VPN)                                                            
  ----------------------------------------------------------------------------

## Comunicaciones Internas

  -----------------------------------------------------------------------
  Componente origen    Componente Destino              Protocolo/Puerto
  -------------------- ------------------------------- ------------------
  Public AppGW         Azure Container Service1        TCP 3000

  Azure Container      Postgres DB1                    TCP 5432
  Service1                                             
  -----------------------------------------------------------------------

## Accesos servicios públicos

  ----------------------------------------------------
  **Servicio**       **Origen**   **Descripción**
  ------------------ ------------ --------------------
  **Key Vault**      AppGW        Acceso a contraseñas

  **ACR**            ACI          Acceso a la imagen
                                  contenedor

  **Monitor**        ACI          Envío Logs
  ----------------------------------------------------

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

  ----------------------------------------------------------------------

# Dependencias

## Dependencias entre Recursos Azure 

Define las dependencias entre los recursos Azure que se utilizarán: 

  ------------------------------------------------------------------
  Recurso     Depende de       Tipo de Dependencia          Notas 
  ----------- ---------------- ---------------------------- --------
                                                             

                                                             

                                                             
  ------------------------------------------------------------------

## Orden de Despliegue 

Si es relevante, indica el orden en que los recursos deben ser
desplegados: 

1.   

<!-- -->

2.   

<!-- -->

3.   

## Requisitos de Configuración Previa 

Lista cualquier configuración que deba existir antes del despliegue: 

-  

<!-- -->

-  

<!-- -->

-  

## Requisitos de Redes 

Especifica los requisitos de red necesarios: 

Accesibilidad Externa: 

- Dominios requeridos: 

Conectividad Interna: 

- VNET peering: 

<!-- -->

- VPN/Azure ExpressRoute

<!-- -->

- Subredes específicas: 

Información Adicional 

## Variables de Entorno y Secretos 

Lista todas las variables de entorno y secretos necesarios (sin incluir
valores sensibles): 

  --------------------------------------------------------------------
  Nombre       Componente         Descripción       ¿Es Secreto? 
  ------------ ------------------ ----------------- ------------------
                                                     

                                                     

                                                     
  --------------------------------------------------------------------

 

## Monitorización y Alertas 

¿Qué endpoints deben monitorizarse? 

  ------------------------------------------------------------------------------------------------
  Entorno         Nombre     URL                              Criticidad   Notificación
  --------------- ---------- -------------------------------- ------------ -----------------------
  Preproduccion    API       <https://pre.dominio.com/api>    Baja         Contacto1@dominio.com

  Preproducción    Frontal   <https://pre.dominio.com/>       Alta         Contacto1@dominio.com

  Producción                                                               
  ------------------------------------------------------------------------------------------------

  --------------------------------------------------------------------
                                               
  -------------- -------------- ------------- ------------------------

  --------------------------------------------------------------------

 

Importancia de los contenedores (Si aplica) 

Indica que contenedor/es es/son más crítico/s 
