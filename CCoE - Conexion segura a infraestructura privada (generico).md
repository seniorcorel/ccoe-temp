**Conexión Segura a recursos AWS**

Acceso a bases de datos RDS en AWS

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
| 1.0                | 29/07/2025         | Cristian Cabrejas  | Primera versión del documento  |
|                    |                    | /\                 |                                |
|                    |                    | Rubén Tejada       |                                |
+--------------------+--------------------+--------------------+--------------------------------+
| 2.0                | 04/09/2025         | Rubén Tejada       | Generalización                 |
+--------------------+--------------------+--------------------+--------------------------------+
| 2.1                | 15/09/2025         | Rubén Tejada       | IAM user y master user.        |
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

2\. Máquina bastión [5](#máquina-bastión)

2.1 Consola AWS [5](#consola-aws)

2.2 AWS CLI + SSM bastión [6](#aws-cli-ssm-bastión)

2.2.1 Login [6](#login)

2.2.2 Acceso Bastión [7](#acceso-bastión)

2.3 AWS CLI - PortForwarding SSM [8](#aws-cli---portforwarding-ssm)

2.3.1 Login [8](#login-aws)

2.3.2 Crear túnel [9](#crear-túnel)

3\. Acceso a RDS [11](#acceso-a-rds)

3.1 Listar instancias RDS [11](#listar-instancias)

3.2 Credenciales [11](#credenciales)

3.2.1 Opción A: Usuario IAM [11](#opción-a-usuario-iam)

3.2.2 Opcion B: Usuario master [12](#opcion-b-usuario-master)

3.3 Ejemplo MySQL desde Bastión
[12](#ejemplo-mysql-desde-bastión-usuario-iam)

3.4 Ejemplo PostgreSQL desde Bastión
[13](#ejemplo-postgresql-desde-bastión-usuario-iam)

3.5 Ejemplo MySQL con túnel SSM
[14](#ejemplo-mysql-con-túnel-ssm-usuario-iam)

\# OPCION A: cliente MySQL [14](#_Toc207883868)

\# OPCION B: otro cliente [15](#_Toc207883869)

4\. Anexo: Datos de recursos en RDS del proyecto IIAA-PECUA [¡Error!
Marcador no definido.](#_Toc207883870)

4.1 URL acceso AWS [**¡Error! Marcador no definido.**](#_Toc207883871)

4.2 Listado RDS [**¡Error! Marcador no definido.**](#_Toc207883872)

4.3 Usuario y contraseña acceso RDS [**¡Error! Marcador no
definido.**](#_Toc207883873)

4.4 Identificador Instancia EC2 [**¡Error! Marcador no
definido.**](#_Toc207883874)

# Introducción

En este documento se ofrecen varias opciones para acceder de forma
segura a una instancia RDS conectando a través de AWS Systems Manager
(SSM), un EC2 Bastión y autenticación IAM.

![Interfaz de usuario gráfica El contenido generado por IA puede ser
incorrecto.](media/image1.png){width="5.780274496937883in"
height="2.813989501312336in"}

- **Método 1: Utilizar máquina de salto (bastión)**

La conexión a este bastión se realiza mediante SSM a través de la
consola de AWS o a través de AWS CLI instalado en el equipo cliente.

Una vez conectado al bastión se puede acceder a la instancia RDS
mediante autenticación IAM o con el usuario master.

- **Método 2: Conexión directa mediante túnel**

La conexión al RDS se realiza mediante un túnel entre el equipo cliente
y la instancia EC2 bastión. Dentro de este túnel se realiza una
redirección de puertos que permite la interacción directa entre el
equipo cliente y la instancia RDS.

La autenticación, al igual que en el método anterior se realiza mediante
IAM o el usuario master.

# Máquina bastión

Para conectar a esta máquina de salto o bastión se puede realizar de dos
maneras, a través de la consola de AWS que en cuyo caso accederemos
mediante un navegador web o mediante línea de comandos (CLI).

Una vez conectados al bastión, se podrá acceder al RDS (punto 4).

1.  
2.  

## Consola AWS

Tras autenticarse en la consola de AWS y en la cuenta donde están los
RDS, hay que acceder al servidor bastion a través de SSM. Los pasos son
los siguientes:

1.  Seleccionar la región de Europe (Spain)

2.  En la caja de búsqueda escribimos "EC2"

3.  Seleccionamos al instancia bastión y le damos a "Connect"

![Interfaz de usuario gráfica, Texto, Aplicación El contenido generado
por IA puede ser
incorrecto.](media/image2.png){width="6.081629483814523in"
height="1.3985531496062993in"}

4.  En la nueva ventana, en la pestaña "Session Manager" seleccionamos
    "Connect"![Interfaz de usuario gráfica, Texto, Aplicación, Correo
    electrónico El contenido generado por IA puede ser
    incorrecto.](media/image3.png){width="6.115583989501312in"
    height="2.9347517497812774in"}Una vez conectados pasamos al punto
    "Conexión RDS".

## AWS CLI + SSM bastión

Para conectar por CLI a la instancia Bastión es necesario tener
instalados los siguientes componentes en la máquina cliente:

- AWS CLI instalado y configurado

- Plugin de Session Manager

- Windows PowerShell 5.1+ (para Windows) o bash (para Linux/Mac)

### Login

En linea de comandos se ejecuta el comando "aws configure sso" y
rellenan con los siguientes datos (en negrita los importantes).

> SSO session name (Recommended): AWSAragon

SSO start URL \[None\]: **https://d-9367a1aef1.awsapps.com/start/**

SSO region \[None\]: **eu-west-1**

SSO registration scopes \[sso:account:access\]:

El Sistema facilita una URL que se ha de abrir en un navegador web para
autorizar la sesión.

![Interfaz de usuario gráfica, Aplicación El contenido generado por IA
puede ser incorrecto.](media/image4.png){width="2.757730752405949in"
height="3.335437445319335in"}

Una vez autorizado, hay que seleccionar la cuenta y el rol con los que
se va a trabajar (habitualmente solo habrá una opción disponible). En el
ejemplo la cuenta 056200464281 y el rol partner_readonly o partner_dev.

![Texto El contenido generado por IA puede ser
incorrecto.](media/image5.png){width="6.299305555555556in"
height="2.15625in"}

### Acceso Bastión

Para acceder al bastión es necesario conocer el ID de instancia. Para
listar las instancias existentes en la cuenta se puede realizar con el
comando:

aws ec2 \--profile aragon \--region eu-south-2 describe-instances \\

\--filters \"Name=instance-state-name,Values=running\" \\

\--query
\'Reservations\[\*\].Instances\[\*\].\[Tags\[?Key==\`Name\`\].Value\|\[0\],InstanceId\]\'
\\

\--output table

![Texto El contenido generado por IA puede ser
incorrecto.](media/image6.png){width="6.299305555555556in"
height="1.3277777777777777in"}

Una vez identificado el bastión, hay que ejecutar el siguiente comando
donde indicamos el ID de instancia en el parámetro "target".

*aws \--profile aragon \--region eu-south-2 ssm start-session \--target
i-XXXXXXXXX*

![](media/image7.png){width="6.299305555555556in"
height="0.7263888888888889in"}

Una vez conectados pasamos al punto del documento "Conexión RDS"

## AWS CLI - PortForwarding SSM 

Esta opción permite la conexión directa entre el equipo del cliente y la
instancia RDS. Para ello, se levanta un túnel entre la máquina local y
un servidor EC2 que redirige las conexiones hasta la instancia RDS. Una
vez levantado el túnel, las conexiones hacia la máquina local se
redirigen a través del túnel hasta la instancia remota.

El método de conexión es muy similar al de AWS CLI, simplemente difiere
en la última parte, en vez de conectar al servidor bastión se levanta el
túnel.

Para utilizar este método es necesario tener instalados los siguientes
componentes en la máquina cliente:

- AWS CLI instalado y configurado

- Plugin de Session Manager

- Windows PowerShell 5.1+ (para Windows) o bash (para Linux/Mac)

### Login AWS

En linea de comandos se ejecuta el comando "aws configure sso" y
rellenan con los siguientes datos (en negrita los importantes).

> SSO session name (Recommended): AWSAragon

SSO start URL \[None\]: **https://d-9367a1aef1.awsapps.com/start/**

SSO region \[None\]: **eu-south-2**

SSO registration scopes \[sso:account:access\]:

El Sistema facilita una URL que se ha de abrir en un navegador web para
autorizar la sesión.

![Interfaz de usuario gráfica, Aplicación El contenido generado por IA
puede ser incorrecto.](media/image4.png){width="2.757730752405949in"
height="3.335437445319335in"}

Una vez autorizado, hay que seleccionar la cuenta y el rol con los que
se va a trabajar (habitualmente solo habrá una opción disponible).

![Texto El contenido generado por IA puede ser
incorrecto.](media/image5.png){width="6.299305555555556in"
height="2.15625in"}

### Crear túnel

Para levantar este túnel, es necesario conocer el FQDN de la instancia
RDS (ver punto 3.1) y el ID de la instancia EC2 (ver punto 2.2.2).
También se necesita especificar el puerto de la instancia RDS
(MySQL=3306 y PostgreSQL=5432).

*\# RDSHOST=\"XXXXXX.eu-south-2.rds.amazonaws.com\"*

*\# aws ssm start-session \--region eu-south-2 \\\
\--target i-XXXXXXXXX\\\
\--document-name AWS-StartPortForwardingSessionToRemoteHost \\\
\--parameters
\'{\"host\":\[\"\'\"\$RDSHOST\"\'\"\],\"portNumber\":\[\"5432\"\],\"localPortNumber\":\[\"5432\"\]}\'*

![Texto El contenido generado por IA puede ser
incorrecto.](media/image8.png){width="6.299305555555556in"
height="1.4861111111111112in"}

Este túnel establece un puerto (localPortNumber) en la máquina local
(127.0.0.1) que redirige la conexión hacia la instancia RDS.\
Una vez configurado el túnel, podremos establecer conexiones directas
con la instancia RDS conectándonos a "127.0.0.1" (el equipo local donde
se ejecuta el comando).

**Requisito adicional:**\
Dado que la conexión utiliza SSL, pero la conexión se realiza al equipo
local (donde el túnel está escuchando), es necesario añadir una entrada
en el archivo hosts para asociar el hostname de la instancia RDS
(RDSHOST) con la IP 127.0.0.1.\
Esto garantiza que la negociación SSL se realice correctamente sin
errores.

![](media/image9.png){width="6.299305555555556in"
height="0.4965277777777778in"}

Una vez establecido el túnel y modificado el fichero hosts, se puede
proceder a la conexión con la base de datos. Punto "Conexión RDS" del
documento.

# Acceso a RDS

El acceso RDS, dependiendo de la opción escogida, se realiza desde la
máquina bastión o directamente a través del túnel establecido. Si la
conexión se realiza usando la opción del túnel, existe la posibilidad de
utilizar como cliente prácticamente cualquier aplicación que se utilice
habitualmente.

## Listar instancias 

Para listar las instancias RDS existentes hay que ejecutar el siguiente
comando:

*aws rds \--region eu-south-2 describe-db-instances \--query
\'DBInstances\[\*\].\[DBInstanceIdentifier,Endpoint.Address,Endpoint.Port,DBName\]\'
\--output table*

![](media/image10.png){width="6.299305555555556in"
height="0.6201388888888889in"}

1.  

## Credenciales

Para acceder a estas bases de datos, se pueden usar usuarios "locales"
de la propia instancia o bien utilizar un usuario preconfigurado que
utiliza autenticación IAM. Por favor, confirmad con el CCoE si el
usuario IAM está disponible en vuestro entorno.

### Opción A: Usuario IAM

El usuario preconfigurado para acceder es el usuario llamado: "iamuser"
(confirmar con CCoE)

La contraseña de este usuario es un token temporal (válido durante 15
minutos) que se genera con el siguiente comando, donde RDSHOST es el
FQDN obtenido en el punto 3.1

*\[root@ip-172-21-130-145 \~\]# TOKEN=\$(aws rds generate-db-auth-token
\\\
\--hostname \"\$RDSHOST\" \\\
\--port **5432** \\\
\--region eu-south-2 \\\
\--username iamuser)*

Con estos datos (usuario IAM y Token) podemos conectarnos desde
cualquier aplicación que tenga acceso a la instancia de la base de
datos.

### Opcion B: Usuario master

El usuario y contraseña se pueden consultar en secrets manager.
Dependiendo del proyecto el secreto puede estar almacenado de diferentes
maneras. En caso de duda es necesario consultar con el CCoE.

## Ejemplo MySQL desde Bastión (usuario IAM)

Datos necesarios:\
- FQDN de la BD: XXXXX.eu-south-2.rds.amazonaws.com\
- Usuario de la BD: iamuser

**Prerrequisito:**

**Paso1:** Definir el host al que se va a conectar\
*\[root@ip-172-21-130-145 \~\]#
RDSHOST=\"XXXXXX.eu-south-2.rds.amazonaws.com\"*

**Paso2:** Generar un token de acceso\
*\[root@ip-172-21-130-145 \~\]# TOKEN=\$(aws rds generate-db-auth-token
\\\
\--hostname \"\$RDSHOST\" \\\
\--port **3306** \\\
\--region eu-south-2 \\\
\--username iamuser)*

**Paso3:** Conectar a la BD con el usuario IAM "iamuser"

*\[root@ip-172-21-130-145 \~\]# mysql -h \"\$RDSHOST\" \\\
-P 3306 \\\
-u iamuser \\\
-p\"\$TOKEN\" \\\
\--ssl*

![Texto El contenido generado por IA puede ser
incorrecto.](media/image11.png){width="6.299305555555556in"
height="2.8006944444444444in"}

## Ejemplo PostgreSQL desde Bastión (usuario IAM)

Datos necesarios:\
- FQDN de la BD: XXXXX.eu-south-2.rds.amazonaws.com\
- Usuario de la BD: iamuser

**Paso1:** Definir el host al que se va a conectar\
*\[root@ip-172-21-130-145 \~\]#
RDSHOST=\"XXXXXX.eu-south-2.rds.amazonaws.com\"*

**Paso2:** Generar un token de acceso\
*\[root@ip-172-21-130-145 \~\]# TOKEN=\$(aws rds generate-db-auth-token
\\\
\--hostname \"\$RDSHOST\" \\\
\--port **5432** \\\
\--region eu-south-2 \\\
\--username iamuser)*

**Paso3:** Conectar a la BD con el usuario IAM "iamuser" y especificar
la BD de datos a conectar.

*\[root@ip-172-21-130-145 \~\]# psql \"host=\$RDSHOST port=5432
dbname=**grafana** user=iamuser password=\$TOKEN\"*

![Texto El contenido generado por IA puede ser
incorrecto.](media/image12.png){width="6.299305555555556in"
height="1.8055555555555556in"}

## Ejemplo MySQL con túnel SSM (Usuario IAM)

**root@COMPUTER:\~#**RDSHOST=\"XXXXXXXX.eu-south-2.rds.amazonaws.com\"

**root@COMPUTER:\~#** echo \"127.0.0.1 \$RDSHOST\" \>\> /etc/hosts

**root@COMPUTER:\~#** TOKEN=\$(aws rds generate-db-auth-token \\
\--hostname \"\$RDSHOST\" \\\
\--port 3306 \\\
\--region eu-south-2 \\\
\--username iamuser)

**root@COMPUTER:\~#** aws ssm start-session \--region eu-south-2
\--target i-XXXXXXX \--document-name
AWS-StartPortForwardingSessionToRemoteHost \--parameters
\'{\"host\":\[\"\'\"\$RDSHOST\"\'\"\],\"portNumber\":\[\"3306\"\],\"localPortNumber\":\[\"3306\"\]}\'
&

[]{#_Toc207883868 .anchor}**\# OPCION A: cliente MySQL\
root@COMPUTER:\~#** mysql \--host=\$RDSHOST \--port=3306 \--ssl
\--user=iamuser \--password=\$TOKEN\
Welcome to the MariaDB monitor. Commands end with ; or \\g.\
Your MySQL connection id is 962\
Server version: 8.0.40 Source distribution\
Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.\
Type \'help;\' or \'\\h\' for help. Type \'\\c\' to clear the current
input statement.\
MySQL \[(none)\]\>

**\**

[]{#_Toc207883869 .anchor}**\# OPCION B: otro cliente**

![Interfaz de usuario gráfica, Texto, Aplicación El contenido generado
por IA puede ser
incorrecto.](media/image13.png){width="4.617015529308836in"
height="3.4723064304461944in"}
