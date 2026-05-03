**Conexión Segura a recursos AWS**

Alternativas a exponer un servidor bastión a internet para el acceso a
recursos en AWS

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
| 1.0                | 11/06/2025         | Cristian Cabrejas  | Primera versión del documento  |
|                    |                    | /\                 |                                |
|                    |                    | Rubén Tejada       |                                |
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

2\. EC2 Instance Connect Endpoint [5](#ec2-instance-connect-endpoint)

2.1. Requisitos [6](#requisitos)

2.1.1. Software necesario en el PC del proveedor:
[6](#software-necesario-en-el-pc-del-proveedor)

2.1.2. Permisos IAM requeridos: [6](#permisos-iam-requeridos)

2.1.3. Infraestructura AWS necesaria:
[6](#infraestructura-aws-necesaria)

2.2. Paso a Paso [7](#paso-a-paso)

2.2.1. Opción1: AWS CLI [7](#opción1-aws-cli)

2.2.2. Opcion 2: Clave SSH [7](#opcion-2-clave-ssh)

2.2.3. Opcion 3: Multi conexión y cualquier cliente SSH/SFTP:
[7](#opcion-3-multi-conexión-y-cualquier-cliente-sshsftp)

2.2.4. Acceso a otros recursos privados
[8](#acceso-a-otros-recursos-privados)

3\. AWS Systems Manager (SSM) con Port Forwarding
[9](#aws-systems-manager-ssm-con-port-forwarding)

3.1. Requisitos [9](#requisitos-1)

3.1.1. Software necesario en el PC del proveedor:
[9](#software-necesario-en-el-pc-del-proveedor-1)

3.1.2. Software necesario en la instancia EC2:
[9](#software-necesario-en-la-instancia-ec2)

3.1.3. Permisos IAM requeridos: [10](#permisos-iam-requeridos-1)

3.1.4. Infraestructura AWS necesaria:
[10](#infraestructura-aws-necesaria-1)

3.2. Paso a Paso [10](#paso-a-paso-1)

3.2.1. SSH con AWS CLI [10](#ssh-con-aws-cli)

3.2.2. Acceso a recursos a otros recursos privados
[10](#acceso-a-recursos-a-otros-recursos-privados)

4\. Consideraciones adicionales [12](#consideraciones-adicionales)

4.1. Seguridad [12](#seguridad)

4.2. Precio [12](#precio)

5\. Conclusiones [13](#conclusiones)

5.1. Método de conexión. [13](#método-de-conexión.)

5.2. Despliegue del bastión [13](#despliegue-del-bastión)

5.3. Permisos del bastión [13](#permisos-del-bastión)

6\. Anexo: Formulario de solicitud de despliegue de bastión
[14](#anexo-formulario-de-solicitud-de-despliegue-de-bastión)

# Introducción

La publicación de un servidor bastión en internet, aunque puede parecer
una solución práctica para facilitar el acceso remoto a una red interna,
conlleva riesgos significativos que comprometen la seguridad de los
sistemas.

![Diagrama El contenido generado por IA puede ser
incorrecto.](media/image1.png){width="6.299305555555556in"
height="2.5368055555555555in"}

Un servidor bastión, diseñado como un punto de entrada controlado para
administrar redes privadas, se convierte en un objetivo prioritario para
atacantes cuando está expuesto públicamente. Su accesibilidad directa
desde internet lo hace vulnerable a ataques como fuerza bruta,
explotación de vulnerabilidades en software desactualizado o
configuraciones incorrectas, lo que puede derivar en accesos no
autorizados a toda la red interna. Esta exposición innecesaria amplía la
superficie de ataque, aumentando la probabilidad de brechas de seguridad
que podrían evitarse con enfoques más robustos.

En este documento describimos dos soluciones para facilitar el acceso a
recursos privados en AWS, sin necesidad de exponerlos a internet o
permitirles acceso directo.

# EC2 Instance Connect Endpoint

Amazon EC2 Instance Connect ofrece una forma segura de conectarse a tus
instancias de Linux mediante Secure Shell (SSH). Con EC2 Instance
Connect, utilizas políticas y principales de AWS Identity and Access
Management (IAM) para controlar el acceso SSH a tus instancias,
eliminando la necesidad de compartir y gestionar claves SSH. Todas las
solicitudes de conexión que utilizan EC2 Instance Connect se registran
en AWS CloudTrail para que puedas auditar las solicitudes de conexión.

Puedes usar EC2 Instance Connect para conectarte a tus instancias a
través de la consola de Amazon EC2 o el cliente SSH de tu elección.

![Diagrama El contenido generado por IA puede ser
incorrecto.](media/image2.png){width="6.299305555555556in"
height="4.388888888888889in"}

## Requisitos

### Software necesario en el PC del proveedor:

- AWS CLI v2 instalado y configurado

- Cliente SSH (o acceso a través de la consola de AWS)

### Permisos IAM requeridos:

- ec2-instance-connect:OpenTunnel para usar el endpoint

- Permisos para listar instancias EC2 y endpoints

### Infraestructura AWS necesaria:

- EC2 Instance Connect Endpoint creado en la VPC

- Instancia EC2

- Security groups configurados correctamente:

  - El security group de la instancia EC2 debe permitir tráfico SSH
    desde el EC2 Instance Connect Endpoint

## Paso a Paso

### Opción1: AWS CLI

La autenticación se hace mediante rol IAM:

*aws ec2-instance-connect ssh \--instance-id i-0478831224925333d*

![Pantalla de computadora con letras El contenido generado por IA puede
ser incorrecto.](media/image3.png){width="6.299305555555556in"
height="2.178472222222222in"}

### Opcion 2: Clave SSH

Se levanta túnel entre el EICE y la instancia EC2 y a través de él, se
establece la sesión SSH:

> *ssh -i my-key-pair.pem ec2-user@i-1234567890abcdef0 \\*
>
> *-o ProxyCommand=\'aws ec2-instance-connect open-tunnel \--instance-id
> i-1234567890abcdef0\'*

![Texto El contenido generado por IA puede ser
incorrecto.](media/image4.png){width="6.299305555555556in"
height="1.3534722222222222in"}

### Opcion 3: Multi conexión y cualquier cliente SSH/SFTP:

Se levanta un el túnel en la máquina del usuario y las conexiones desde
la aplicación se conectan a este túnel/proxy:\
**Paso1:** Levantar el túnel.

> *aws ec2-instance-connect open-tunnel \\*
>
> *\--instance-id i-1234567890abcdef0* \\
>
> *\--local-port 8888*

![Interfaz de usuario gráfica, Texto El contenido generado por IA puede
ser incorrecto.](media/image5.png){width="6.299305555555556in"
height="0.5680555555555555in"}

**Paso 2:** Iniciar la conexión SSH (tantas como se necesiten o desde el
cliente que se prefiera)

> *ssh -i my-key-pair.pem ec2-user@localhost -p 8888*

![Texto El contenido generado por IA puede ser
incorrecto.](media/image6.png){width="6.299305555555556in"
height="2.24375in"}

### Acceso a otros recursos privados

En este caso, para acceder a otros recursos privados, habría que
conectarse a la instancia EC2 y de ahí saltar al servicio final.

![Diagrama El contenido generado por IA puede ser
incorrecto.](media/image7.png){width="5.77583552055993in"
height="1.830617891513561in"}

# AWS Systems Manager (SSM) con Port Forwarding

De manera similar a como se hace con EC2 Interface Connector Endpoint
(EICE), con Systems Manager connector podemos acceder de manera segura a
instancias privadas Linux mediante SSH.

> ![Interfaz de usuario gráfica, Aplicación El contenido generado por IA
> puede ser incorrecto.](media/image8.png){width="6.299305555555556in"
> height="2.763888888888889in"}

En este caso, además de poder acceder a la propia instancia, existe un
documento de SSM que permite configurar una redirección de puertos para
acceder a terceros recursos (por ejemplo BBDD en RDS).

## Requisitos

### Software necesario en el PC del proveedor:

- AWS CLI instalado y configurado

- Plugin de Session Manager

- Windows PowerShell 5.1+ (para Windows) o bash (para Linux/Mac)

### Software necesario en la instancia EC2:

- Agente de Session Manager

### Permisos IAM requeridos:

- ssm:StartSession con condición para port forwarding

- ssm:TerminateSession

- ec2:DescribeInstances

### Infraestructura AWS necesaria:

- Instancia EC2 con rol IAM que incluya AmazonSSMManagedInstanceCore

- 3 VPC endpoints para Systems Manager (si la instancia está en subred
  privada)

- Security groups configurados:

  - EC2 debe tener acceso saliente/egress HTTPS (443) para VPC endpoints

## Paso a Paso

### SSH con AWS CLI

> *aws ssm start-session --target i-1234567890abcdef0*

![Texto El contenido generado por IA puede ser
incorrecto.](media/image9.png){width="5.573694225721785in"
height="1.2814293525809275in"}

### Acceso a recursos a otros recursos privados

Con SSM tenemos la posibilidad de ejecutar un Documento (script) en la
máquina EC2 que nos permite realizar una redirección de puertos hasta el
recurso deseado. Esto nos permite conectar directamente desde nuestra
máquina local hasta el recurso privado (por ejemplo, un RDS)

![Interfaz de usuario gráfica El contenido generado por IA puede ser
incorrecto.](media/image10.png){width="5.780274496937883in"
height="2.813989501312336in"}\
**Paso1:** Levantar el port fortwarding con el document
"AWS-StartPortForwardingSessionToRemoteHost) (ejemplo RDS MySQL -- TCP/
3306 - )

*aws ssm start-session \--target i-0478831224925333d \\*

*\--document-name AWS-StartPortForwardingSessionToRemoteHost \\*

*\--parameters
\'{\"host\":\[\"database1.che2a82yi8ux.eu-west-1.rds.amazonaws.com\"\],\"portNumber\":\[\"3306\"\],\"localPortNumber\":\[\"3306\"\]}\'\*
![Texto El contenido generado por IA puede ser
incorrecto.](media/image11.png){width="7.251265310586176in"
height="1.229461942257218in"}

**Paso2:** realizar la conexión hasta el servicio final (con cualquier
aplicación) utilizando el proxy levantado en local.

![Texto El contenido generado por IA puede ser
incorrecto.](media/image12.png){width="5.896431539807524in"
height="1.8688396762904638in"}

# Consideraciones adicionales

## Seguridad

La opción de EC2 Instance Connect Endpoint requiere configurar el grupo
de seguridad para permitir la conexión entrante desde el endpoint hacia
la instancia EC2 (lo que comúnmente se conoce como \"abrir un puerto\").
En cambio, con AWS Systems Manager (SSM) Session Manager, esto no es
necesario, ya que la conexión es saliente: la instancia EC2 inicia la
comunicación hacia el servicio SSM de forma segura.\
\
En ambos casos, tanto EC2 Instance Connect Endpoint como AWS Systems
Manager (SSM) Endpoint permiten conectar de forma segura a instancias
EC2 sin necesidad de exponerlas públicamente a internet ni
proporcionarles acceso directo a internet.

## Precio

**EC2 Instance Connect Endpoint:**

- Endpoint: Gratuito

- Tráfico: \$0.01/GB entre AZs, \$0.09/GB a internet en eu-south-2

**AWS Systems Manager (SSM) VPC Endpoints:**

- Endpoint: \~\$24/mes por 3 endpoints (\$0.011/hora cada uno)

- Tráfico: \$0.01/GB entre AZs, \$0.09/GB a internet en eu-south-2.

Nota: los VPC endpoints necesarios ya están desplegados en la cuenta
Networking por lo que no es necesario volver a desplegarlos para cada
una de las cuentas.

# Conclusiones

## Método de conexión.

Para simplificar al máximo las instrucciones para la conexión y que sea
fácil para el desarrollador el acceder a la BBDD se va proponer un único
método de acceso. Entre EICE y SSM se ha escogido la opción de SSM ya
que no genera nuevos costes (los VPC endpoints necesarios ya existen) y
permite funcionalidades avanzadas como el acceso a la instancia DB
utilizando el software instalado en el propio PC del cliente.

## Despliegue del bastión

Se ha desarrollado la infraestructura necesaria a través de IaC para
poder automatizar el despliegue y la destrucción de este servidor
bastión. El código de este bastión se encuentra en los repositorios
dedicados a la IaC de infraestructura, disponible desde el momento de
inicio de un proyecto. En caso de necesidad y dependiendo de los
requisitos del solicitante, podría programarse para levantarse y
destruirse en base a un calendario (cron).

Para ello, el usuario debería solicitar la creación de este bastión y,
una vez aprobada la solicitud, el CCoE programaría la tarea recurrente
de creación/destrucción de este bastión.

## Encendido y apagado del bastión

Una vez el bastión ha sido solicitado y creado mediante IaC, los
desarrolladores contarán con dos pipelines para encender y apagar el
bastión. En caso de no poder acceder a los pipelines, el rol
"partner_dev" permite encender directamente el bastión desde la consola
de AWS. Se recomienda solamente encender el bastión cuando sea necesario
y apagarlo cuando este ya ha cumplido su función. Todos los días, tras
la finalización del periodo de trabajo del proyecto se apagan los
recursos hasta el día siguiente con el objetivo de reducir los costes,
este apagado de recursos incluye al bastión en el caso de que este
siguiese encendido al finalizar la jornada.

### Procedimiento de encendido/apagado del bastión

Los procesos para ejecutar los pipelines de encendido y apagado del
bastión son idénticos. En primer lugar hay que navegar al repositorio de
infraestructura con nombre "proyecto-xxxx-**infra**" y usando el menú
interactivo a la izquierda entrar en el apartado de "Pipelines".
![](media/image13.png){width="0.8542104111986002in"
height="0.19445428696412947in"}

En la parte superior derecha de esta página se encuentra un botón con el
texto "Run pipeline", al interaccionar con él se abrirá un menú en el
que habrá que seleccionar la rama (siempre será "main") y la pipeline a
ejecutar. En el caso de querer encender el bastión esta tendrá de nombre
"start-bastion" y para apagarlo "stop-bastion".

![Interfaz de usuario gráfica, Aplicación El contenido generado por IA
puede ser incorrecto.](media/image14.png){width="6.299305555555556in"
height="1.525in"}\
\
Tras interaccionar con el botón "Run", se iniciará la pipeline deseada y
se podrá entrar dentro de esta para ver el progreso de la ejecución.

## Permisos del bastión

Idealmente el acceso ha de realizarse mediante el principio del mínimo
privilegio, pero dado que se busca que la solución sea universal (no
necesite adaptación por parte del CCoE) y es temporal, se prevé dar
permisos para que este EC2 inicialmente tenga permisos para conectar a
todas las BBDD.

Si la es necesario acotar la solicitud, debería personalizarse/adaptarse
el IaC para limitar el acceso estrictamente a los recursos necesarios.

# Anexo: Formulario de solicitud de despliegue de bastión

El responsable del proyecto de AST o del Gobierno de Aragón, ha de
ponerse en contacto con el CCoE (actualmente mediante E-mail) enviando
la siguiente solicitud rellenada:

+-----------------------------------------------------------+
| SOLICITUD                                                 |
+:===========================:+:===========================:+
| **Fecha de solicitud:**     | *\[YYYY-MM-DD\]*            |
+-----------------------------+-----------------------------+
| **Solicitante:**            | *\[Nombre\] - \[Cargo\]*    |
+-----------------------------+-----------------------------+
| **ID de la cuenta AWS:**    |                             |
+-----------------------------+-----------------------------+
| **Nombre de la cuenta:**    |                             |
+-----------------------------+-----------------------------+
| **Nombre del proyecto:**    |                             |
+-----------------------------+-----------------------------+
| **Personas autorizadas para |                             |
| el acceso:**                |                             |
+-----------------------------+-----------------------------+

+-----------------------------------------------------------------+
| JUSTIFICACIÓN                                                   |
+:===========================:+:=================================:+
| \[Descripción de la necesidad\]                                 |
+-----------------------------+-----------------------------------+
| **Motivo:**                 | Elija un elemento.                |
+-----------------------------+-----------------------------------+

Este bastión estará disponible únicamente para el entorno
de *preproducción*. No se autorizará acceso a entornos de producción
mediante esta solicitud.

+---------------------------------------------------------------+
| DURACIÓN Y REVISIÓN                                           |
+:===========================:+:===============================:+
| **Inicio:**                 | *\[YYYY-MM-DD\]*                |
+-----------------------------+---------------------------------+
| **Fin:**                    | *\[YYYY-MM-DD\]*                |
+-----------------------------+---------------------------------+
| **Duración total:**         | *\[XX\] días*                   |
+-----------------------------+---------------------------------+
| **Horario de disponibilidad | *Desde \[hh:mm\] -- \[hh:mm\]*  |
| del servicio:**             |                                 |
+-----------------------------+---------------------------------+
| **Otras condiciones:**      | *\[Especificar\]*               |
+-----------------------------+---------------------------------+

Esta solicitud deberá ser firmada electrónicamente por el solicitante,
como garantía de autenticidad y conformidad con las condiciones de
acceso.
