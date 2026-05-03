**Conexión Segura a recursos AZURE**

Alternativas a exponer un servidor bastión a internet para el acceso a
recursos en AZURE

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
| 1.0                | 23/10/2025         | David Madorrán     | Primera versión del documento  |
|                    |                    | Torralba           |                                |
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
| 30/10/2025         | ALBERTO ARANDA     | CCoE - AST             |                    |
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

Contenido

1\. Introducción [4](#introducción)

2\. Azure Bastion [5](#azure-bastion)

2.1. Requisitos [6](#requisitos)

2.1.1. Software necesario en el PC del proveedor
[6](#software-necesario-en-el-pc-del-proveedor)

2.1.2. Permisos RBAC requeridos [6](#permisos-rbac-requeridos)

2.1.3. Infraestructura AZURE necesaria
[6](#infraestructura-azure-necesaria)

2.2. Paso a Paso [7](#paso-a-paso)

2.2.1. Opción 1: Conexión a través del portal de Azure
[7](#opción-1-conexión-a-través-del-portal-de-azure)

2.2.2. Opción 2: Conexión con cliente SSH
[8](#opción-2-conexión-con-cliente-ssh)

2.2.3. Acceso a otros recursos privados
[9](#acceso-a-otros-recursos-privados)

3\. Consideraciones adicionales [10](#consideraciones-adicionales)

3.1. Seguridad [10](#seguridad)

3.2. Precio [10](#precio)

4\. Conclusiones [11](#conclusiones)

4.1. Despliegue del servidor bastión (VM)
[11](#despliegue-del-servidor-bastión-vm)

4.2. Encendido y apagado del bastión (VM)
[11](#encendido-y-apagado-del-bastión-vm)

4.2.1. Procedimiento de encendido/apagado del bastión (VM)
[11](#procedimiento-de-encendidoapagado-del-bastión-vm)

4.3. Permisos del bastión [12](#permisos-del-bastión)

5\. Anexo: Formulario de solicitud de despliegue de bastión
[13](#anexo-formulario-de-solicitud-de-despliegue-de-bastión)

# Introducción

La publicación de un servidor bastión en internet, aunque puede parecer
una solución práctica para facilitar el acceso remoto a una red interna,
conlleva riesgos significativos que comprometen la seguridad de los
sistemas.

![Diagram shows a connection via native
client.](media/image1.png){width="6.299305555555556in"
height="1.6444444444444444in"}

Un servidor bastión, diseñado como un punto de entrada controlado para
administrar redes privadas, se convierte en un objetivo prioritario para
atacantes cuando está expuesto públicamente. Su accesibilidad directa
desde internet lo hace vulnerable a ataques como fuerza bruta,
explotación de vulnerabilidades en software desactualizado o
configuraciones incorrectas, lo que puede derivar en accesos no
autorizados a toda la red interna. Esta exposición innecesaria amplía la
superficie de ataque, aumentando la probabilidad de brechas de seguridad
que podrían evitarse con enfoques más robustos.

En este documento describimos una solución para facilitar el acceso a
recursos privados en Azure, sin necesidad de exponerlos a internet o
permitirles acceso directo.

# Azure Bastion

Azure Bastion es un servicio completamente administrado de PaaS que
proporciona conectividad RDP/SSH segura y fluida a máquinas virtuales
directamente a través de TLS desde el portal de Azure o mediante
clientes nativos SSH, utilizando la dirección IP privada de las VM sin
necesidad de direcciones IP públicas, agentes o software cliente
especial en las VM.

Con Azure Bastion, se utiliza Azure Active Directory (Azure AD) para la
autenticación y Control de Acceso Basado en Roles (RBAC) para controlar
el acceso a las VM, eliminando la necesidad de exponer puertos RDP/SSH
al mundo exterior y gestionando claves privadas de Linux en Azure Key
Vault (AKV) para evitar la gestión manual de claves en cada VM.

Se puede usar Azure Bastion para conectase a VM directamente desde el
portal de Azure con una experiencia de un solo clic, o mediante clientes
SSH/RDP nativos instalados en equipos locales.

\*Azure Bastion solo permite conexión directa a VMs, para conectarse a
otros recursos hay que acceder desde la VM o utilizarla para realizar un
túnel SSH.

![Diagram shows a connection via native
client.](media/image1.png){width="6.299305555555556in"
height="1.6444444444444444in"}

## Requisitos

### Software necesario en el PC del proveedor

1.  Azure CLI o PowerShell con el módulo Az instalados y configurados.

2.  Cliente SSH (o acceso a través de la consola de Azure).

### Permisos RBAC requeridos

Rol **READER** sobre los siguientes recursos:

- VNet en la que está el Azure Bastion y el recurso Azure Bastión.

- VM a conectarse y su interfaz de red (NIC).

### Infraestructura AZURE necesaria

1.  Recurso de Azure Bastion desplegado en una subnet llamada
    *AzureBastionSubnet.* Este recurso será utilizado de manera
    centralizada, así que solo es necesario desplegarlo una vez.

2.  VM (que actuará como servidor bastión) en una VNet conectada por
    peering a la VNet que contiene la anterior subnet. Este recurso será
    desplegado una vez por proyecto que lo solicite.

3.  Network security groups configurados correctamente si existen:

    - Permitir tráfico HTTPS (puerto 443) desde el cliente hacia Azure
      Bastion.

    - Permitir tráfico RDP (puerto 3389) o SSH (puerto 22) desde Azure
      Bastion hacia la VM.

## Paso a Paso

### Opción 1: Conexión a través del portal de Azure

1.  Inicia sesión en el Portal de Azure (portal.azure.com).

2.  Navega a la máquina virtual (VM) que deseas conectar.

3.  En la pestaña Conectar, selecciona Bastion.

4.  Ingresa las credenciales de la VM.

5.  Haz clic en Conectar para iniciar la sesión RDP o SSH directamente
    en el navegador.

![Interfaz de usuario gráfica, Texto, Aplicación, Correo electrónico El
contenido generado por IA puede ser
incorrecto.](media/image2.png){width="6.173928258967629in"
height="3.444621609798775in"}

### Opción 2: Conexión con cliente SSH

Usa el comando para iniciar una conexión SSH/RDP a través de Bastion:

az network bastion ssh \\

\--name \<nombre-bastion\> \\

\--resource-group \<grupo-recursos\> \\

\--target-resource-id \<id-vm\> \\

\--auth-type password \\

\--username \<username\>

![Texto El contenido generado por IA puede ser
incorrecto.](media/image3.png){width="5.903080708661418in"
height="3.7571380139982504in"}

### Acceso a otros recursos privados

Hay dos formas de acceder a otros recursos privados, en primer lugar,
conectándose a la VM y de ahí saltar al servicio final.

La segunda manera es configurar un túnel de puertos para conectar
directamente desde tu máquina local a recursos privados (por ejemplo,
una base de datos Azure SQL Database) a través de la VM:

1.  Configurar el túnel con el comando:

az network bastion tunnel \\

\--name \<nombre-bastion\> \\

\--resource-group \<grupo-recursos\> \\

\--target-resource-id \<id-vm\> \\

\--resource-port \<puerto-recurso\> \\

\--port \<puerto-local\>

2.  Desde tu máquina local, usa un cliente compatible (por ejemplo, SQL
    Server Management Studio) para conectarte al recurso privado a
    través de localhost:\<puerto-local\>

![Texto El contenido generado por IA puede ser
incorrecto.](media/image4.png){width="6.299305555555556in"
height="0.8083333333333333in"}

# Consideraciones adicionales

## Seguridad

Azure Bastion proporciona un acceso seguro a máquinas virtuales (VM) sin
necesidad de exponer puertos RDP o SSH públicamente, ya que todas las
conexiones se realizan a través de TLS (puerto 443) desde el cliente
hacia el servicio Bastion. A diferencia de otros métodos, no es
necesario \"abrir puertos\" en los Network Security Groups (NSG) de la
VM para conexiones entrantes desde Bastion, ya que la comunicación se
establece de forma segura a través de la red virtual (VNet).

- **Autenticación y autorización**: Azure Bastion utiliza Azure Active
  Directory (Azure AD) para autenticación y Control de Acceso Basado en
  Roles (RBAC) para controlar el acceso, lo que elimina la necesidad de
  gestionar claves SSH manualmente (aunque se pueden usar con Azure Key
  Vault si es necesario).

- **Auditoría**: Con el SKU Premium, las sesiones pueden grabarse para
  auditoría, lo que permite monitorear el cumplimiento y la seguridad.

- **Túnel de puertos**: Para acceder a recursos privados adicionales
  (por ejemplo, bases de datos), el túnel de puertos asegura que el
  tráfico permanezca dentro de la VNet, sin exposición a internet.

- **Ventaja de seguridad**: Azure Bastion no requiere agentes en las VM,
  lo que reduce la superficie de ataque en comparación con soluciones
  que dependen de software instalado en la VM.

## Precio

El servicio de Azure Bastion será desplegado de manera centralizada para
darle acceso a todas las suscripciones que lo necesiten, reduciendo los
gastos considerablemente. Los gastos según el plan recomendado son los
siguientes:

**Azure Bastion (SKU Estándar, región Spain Central):**

- Instancia básica: 0.249 €/hora (aprox. 179,28 €/mes, asumiendo 720
  horas/mes). Incluye 2 instancias base en el precio inicial (Cada una
  de las instancias soporta 50 sesiones concurrentes).

- Dirección IP pública estática: Azure Bastion necesita tener asignada
  una PIP estática, a 0.00308 €/hora (aprox. 2,22 €/mes, asumiendo 720
  horas/mes).

- Tráfico: Los primeros 5 GB mensuales de tráfico de datos en Bastion
  son gratuitos, independientemente del destino. A partir de 5 GB hasta
  10 TB, 0.0745 €/GB.

Nota: Azure Bastion se factura por hora desde el momento de la
implementación hasta su eliminación, independientemente del uso de datos
salientes.

# Conclusiones

## Despliegue del servidor bastión (VM)

Se ha desarrollado la infraestructura necesaria a través de IaC para
poder automatizar el despliegue y la destrucción de este servidor
bastión (VM) y por separado, la infraestructura del servicio de Azure
Bastión.

El servicio de Azure Bastión no permite ser apagado/desactivado, así que
estará desplegado durante todo el periodo en que haya como mínimo un
servidor bastión solicitado.

El código del servidor bastión se encuentra en los repositorios
dedicados a la IaC de infraestructura, disponible desde el momento de
inicio de un proyecto. En caso de necesidad y dependiendo de los
requisitos del solicitante, podría programarse para levantarse y
destruirse en base a un calendario (cron).

Para ello, el usuario debería solicitar la creación de este bastión y,
una vez aprobada la solicitud, el CCoE programaría la tarea recurrente
de creación/destrucción de este bastión.

## Encendido y apagado del bastión (VM)

Una vez el bastión ha sido solicitado y creado mediante IaC, los
desarrolladores contarán con dos pipelines para encender y apagar el
bastión. Se recomienda solamente encender el bastión cuando sea
necesario y apagarlo cuando este ya ha cumplido su función. Todos los
días, tras la finalización del periodo de trabajo del proyecto se apagan
los recursos hasta el día siguiente con el objetivo de reducir los
costes, este apagado de recursos incluye al bastión en el caso de que
este siguiese encendido al finalizar la jornada.

### Procedimiento de encendido/apagado del bastión (VM)

Los procesos para ejecutar los pipelines de encendido y apagado del
bastión son idénticos. En primer lugar hay que navegar al repositorio de
infraestructura con nombre "proyecto-xxxx-**infra**" y usando el menú
interactivo a la izquierda entrar en el apartado de "Pipelines".
![](media/image5.png){width="0.8542104111986002in"
height="0.19445428696412947in"}

En la parte superior derecha de esta página se encuentra un botón con el
texto "Run pipeline", al interaccionar con él se abrirá un menú en el
que habrá que seleccionar la rama (siempre será "main") y la pipeline a
ejecutar. En el caso de querer encender el bastión esta tendrá de nombre
"start-bastion" y para apagarlo "stop-bastion".

![Interfaz de usuario gráfica, Aplicación El contenido generado por IA
puede ser incorrecto.](media/image6.png){width="6.299305555555556in"
height="1.525in"}\
\
Tras interaccionar con el botón "Run", se iniciará la pipeline deseada y
se podrá entrar dentro de esta para ver el progreso de la ejecución.

## Permisos del bastión

Idealmente el acceso ha de realizarse mediante el principio del mínimo
privilegio, pero dado que se busca que la solución sea universal (no
necesite adaptación por parte del CCoE) y es temporal, se prevé dar
permisos para que esta VM inicialmente tenga permisos para conectar a
todas las BBDD de su suscripción.

Si es necesario acotar la solicitud, debería personalizarse/adaptarse el
IaC para limitar el acceso estrictamente a los recursos necesarios.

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
| **ID de la suscripción de   |                             |
| Azure:**                    |                             |
+-----------------------------+-----------------------------+
| **Nombre de la              |                             |
| suscripción:**              |                             |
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
