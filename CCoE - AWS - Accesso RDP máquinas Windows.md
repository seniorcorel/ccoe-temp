**Guía de Acceso Seguro a Instancias Windows en Subredes Privadas vía
AWS SSM**

Acceso via consola o por RDP a máquinas Windows desplegadas en AWS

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
| 1.0                | 30/03/2026         | CCoE               | Primera versión del documento  |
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

2\. Requisitos [5](#requisitos)

2.1. Requisitos en AWS (Infraestructura)
[5](#requisitos-en-aws-infraestructura)

2.1.1. Configuración de IAM [5](#configuración-de-iam)

2.1.2. Conectividad de Red [5](#conectividad-de-red)

2.2. Requisitos en el Cliente [5](#requisitos-en-el-cliente)

2.2.1. AWS CLI [5](#aws-cli)

2.2.2. Session Manager Plugin [5](#session-manager-plugin)

2.2.3. Cliente RDP [6](#cliente-rdp)

3\. Aprovisionamiento de Credenciales (SSM Document)
[7](#aprovisionamiento-de-credenciales-ssm-document)

3.1. Crear el Documento SSM [7](#crear-el-documento-ssm)

3.1.1. Definición del documento (JSON)
[7](#definición-del-documento-json)

3.1.2. Se crea el documento en AWS [7](#se-crea-el-documento-en-aws)

3.1.3. Crear el usuario en la instancia
[8](#crear-el-usuario-en-la-instancia)

4\. Métodos de Conexión [9](#métodos-de-conexión)

4.1. Opción A: Fleet Manager (Acceso vía Navegador)
[9](#opción-a-fleet-manager-acceso-vía-navegador)

4.2. Opción B: Túnel SSM (Port Forwarding)
[9](#opción-b-túnel-ssm-port-forwarding)

5\. Troubleshooting Comunes [10](#troubleshooting-comunes)

# Introducción

> Breve descripción del objetivo: Establecer una conexión RDP (Remote
> Desktop Protocol) a una instancia Windows situada en una red privada
> sin exposición pública, garantizando la seguridad mediante el uso de
> AWS Systems Manager (SSM).
>
> Con este enfoque **no es necesario abrir el puerto 3389 (RDP)** en el
> Security Group de la instancia.

- No se requiere IP pública

- No se necesita bastión host

- Todo el tráfico viaja cifrado a través de SSM

# Requisitos 

Para que SSM pueda comunicarse con la instancia, esta debe cumplir con
ciertos requisitos durante su despliegue con **Terraform**.

## Requisitos en AWS (Infraestructura)

### Configuración de IAM

La instancia debe tener asociado un **IAM Instance Profile** que incluya
la política gestionada:

- AmazonSSMManagedInstanceCore

###  Conectividad de Red

- La VPC debe tener habilitados los **DNS Hostnames** y **DNS Support**.

- **Endpoints de VPC (Opcional pero recomendado):** Si la subred no
  tiene salida a internet (NAT Gateway), es necesario configurar los
  endpoints para ssm, ssmmessages y ec2messages.

## Requisitos en el Cliente

Requisitos que ha de cumplir el cliente si se opta por conectar a la
instancia con cliente RDP nativo.\
No son necesarios si se va a conectar el usuario a través de la consola
de AWS.

### AWS CLI

Debe estar instalado y configurado:

- AWS CLI v2 recomendado

- Credenciales configuradas (aws configure o SSO)

### Session Manager Plugin

Necesario para el uso de túneles SSM:

Instalación:\
<https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-install-plugin.html>

### Cliente RDP

Se necesita un cliente RDP:

- Windows: mstsc

- Linux: remmina, xfreerdp

- macOS: Microsoft Remote Desktop

# Aprovisionamiento de Credenciales (SSM Document)

Dado que las instancias en redes privadas no permiten recuperar la
contraseña de administrador vía consola (si no hay acceso a la API de
metadatos), utilizaremos un **SSM Document** para crear un usuario
local.

## Crear el Documento SSM

### Definición del documento (JSON)

{

  \"schemaVersion\": \"2.2\",

  \"description\": \"Crea un usuario administrador para RDP en
Windows.\",

  \"parameters\": {

    \"UserName\": {

      \"type\": \"String\",

      \"description\": \"Nombre del nuevo usuario\"

    },

    \"Password\": {

      \"type\": \"String\",

      \"description\": \"Contraseña segura\"

    }

  },

  \"mainSteps\": \[

    {

      \"action\": \"aws:runPowerShellScript\",

      \"name\": \"createUser\",

      \"inputs\": {

        \"runCommand\": \[

          \"\$pass = ConvertTo-SecureString \'{{Password}}\'
-AsPlainText -Force\",

          \"New-LocalUser -Name \'{{UserName}}\' -Password \$pass\",

          \"Add-LocalGroupMember -Group \'Remote Desktop Users\' -Member
\'{{UserName}}\'\",

          \"Add-LocalGroupMember -Group \'Administrators\' -Member
\'{{UserName}}\'\"

        \]

      }

    }

  \]

}

### Se crea el documento en AWS

aws ssm create-document \\

\--content \"file://crear-usuario-rdp.json\" \\

\--name \"ConfigurarUsuarioRDP\" \\

\--document-type \"Command\" \\\
\--document-format JSON

### Crear el usuario en la instancia

Para crear el usuario se ha de ejecutar el siguiente comando:

aws ssm send-command \\

    \--instance-ids \"\$INSTANCE_ID\" \\

    \--document-name \"ConfigurarUsuarioRDP\" \\

    \--parameters
\"{\\\"UserName\\\":\[\\\"\$USERNAME\\\"\],\\\"Password\\\":\[\\\"\$PASSWORD\\\"\]}\"

# Métodos de Conexión

Una vez configurado el acceso, existen dos vías principales para
interactuar con el servidor:

## Opción A: Fleet Manager (Acceso vía Navegador)

Ideal para tareas rápidas o cuando no tienes un cliente RDP instalado.

1.  En la consola de AWS, ve a **Systems Manager \> Fleet Manager**.

2.  Selecciona la instancia y elige **Node Actions \> Connect with
    Remote Desktop**.

3.  Introduce las credenciales creadas en el paso anterior.

## Opción B: Túnel SSM (Port Forwarding)

Este método permite usar tu cliente RDP nativo redirigiendo el tráfico a
través de un túnel seguro.

**Comando para levantar el túnel:**

aws ssm start-session \--target \"\$INSTANCE_ID\" \\

\--document-name AWS-StartPortForwardingSession \\

\--parameters
\'{\"portNumber\":\[\"3389\"\],\"localPortNumber\":\[\"33389\"\]}\'

**Pasos para conectar:**

1.  Mantén la terminal abierta con el túnel activo.

2.  Abre tu cliente RDP.

3.  En el campo de dirección, escribe: localhost:33389.

4.  Usa el usuario y contraseña creados previamente.

# Troubleshooting Comunes

- **La instancia no aparece en SSM:** Revisar si el agente de SSM está
  corriendo y si el rol de IAM es correcto.

- **Error de autenticación:** Verificar que el usuario fue añadido
  correctamente al grupo \"Remote Desktop Users\".

- **Timeout en el túnel:** Comprobar que el AWS CLI tiene instalada la
  extensión **Session Manager Plugin**.
