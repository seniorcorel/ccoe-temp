**Usar Azure EntraID como identity provider para asumir AWS IAM Roles**

Ficha de control documental

+---------------------------------------------------------------------------------------------+
| Información del documento                                                                   |
+=====================================+=======================================================+
| **Versión**                         | 1.1                                                   |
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
| 1.0                | 27/08/2025         | David Madorran     | Primera versión del documento  |
|                    |                    | Torralba           |                                |
+--------------------+--------------------+--------------------+--------------------------------+
| 1.1                | 04/09/2025         | Pablo Sebastián    | Revisión, enfoque en la        |
|                    |                    | Volpe da Silva     | securización de secretos       |
+--------------------+--------------------+--------------------+--------------------------------+
| 1.2                | 05/09/2025         | Pablo Sebastián    | Modificación de la trust       |
|                    |                    | Volpe da Silva     | policy para controlar client   |
|                    |                    |                    | (aud y sub) y source           |
+--------------------+--------------------+--------------------+--------------------------------+
|                    |                    |                    |                                |
+--------------------+--------------------+--------------------+--------------------------------+

+---------------------------------------------------------------------------------------+
| Control de revisiones                                                                 |
+:==================:+:==================:+:======================:+:==================:+
| **Fecha**          | **Revisado por**   | **Área**               | **Próxima          |
|                    |                    |                        | revisión**         |
+--------------------+--------------------+------------------------+--------------------+
| 03/09/2025         | Alberto Aranda     | CCoE - AST             |                    |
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

1\. Introducción [5](#introducción)

2\. Recursos necesarios [6](#recursos-necesarios)

2.1. Entra ID App registration [6](#entra-id-app-registration)

2.2. Configurar Identity provider en IAM
[7](#configurar-identity-provider-en-iam)

2.3. IAM Role con AssumeRoleWithWebIdentity Trust Policy
[8](#iam-role-con-assumerolewithwebidentity-trust-policy)

3\. Ejemplo de una aplicación [9](#ejemplo-de-una-aplicación)

# Introducción

Este documento presenta la solución propuesta por el CCoE para permitir
que aplicaciones externas al entorno de AWS asuman roles de IAM
utilizando Azure Entra ID como proveedor de identidad.\
El objetivo es habilitar un mecanismo seguro y escalable para la
autenticación federada, evitando el uso de credenciales estáticas y
reduciendo riesgos asociados a la gestión manual de claves.

Este procedimiento implica el uso de credenciales y secretos
sensibles. En ninguna circunstancia deben incluirse secretos, tokens o
credenciales en el código fuente ni en repositorios. Se deben aplicar
las siguientes prácticas obligatorias:

- Uso de variables de entorno o servicios de gestión de secretos.

- Rotación periódica y automatizada de secretos.

- Aplicación del principio de privilegios mínimos en roles y permisos.

- Monitorización y alertas ante accesos no autorizados.

# Recursos necesarios

Para que una aplicación pueda asumir un rol del IAM si esta se encuentra
fuera del entorno de AWS hay varias opciones, de las cuales desde el
CCoE se presenta la siguiente, usar Azure EntraID como identity provider
en el IAM de AWS para que la aplicación pueda usar un token generado por
EntraID para asumir un rol de IAM como Web Identity.

Para que esto funcione se necesita realizar lo siguiente, crear un app
registration en Azure Entra ID, configurar en IAM ese app registration
como Identity Provider y por último, un rol con una Trust Policy que
permita que pueda ser asumido por identidades web.

## Entra ID App registration

Es necesario crear una **App registration** en Azure Entra ID para que
la aplicación pueda autenticarse y obtener un token que se usará para
asumir el rol de AWS.

![Interfaz de usuario gráfica, Texto, Aplicación El contenido generado
por IA puede ser
incorrecto.](media/image1.png){width="4.986805555555556in"
height="1.7708333333333333in"}Será necesario aportar a la aplicación
ciertos datos de esta app registration, el *ClientID*, el *TenantID* y
el valor de un secreto generado en esta app registration, obtenido desde
el secreto un almacén seguro. Nunca deben incluirse estos valores en el
código ni en archivos de configuración sin cifrado. Los secretos deben
tener rotación automática configurada y un tiempo de vida mínimo
necesario.

![Interfaz de usuario gráfica, Texto, Aplicación, Correo electrónico El
contenido generado por IA puede ser
incorrecto.](media/image2.png){width="4.825694444444444in"
height="1.8541666666666667in"}

## Configurar Identity provider en IAM

En la cuenta deseada de AWS será necesario añadir el **App
registration** como **Identity provider** en el servicio de IAM. Esto
será a través de OpenID Connect. El Proveedor tiene que ser
sts.windows.net/\<TENANT_ID/. El público tiene que ser
api://\<CLIENT_ID\>. Es importe añadir el prefijo api:// porque si no
funcionará.

![Interfaz de usuario gráfica, Texto, Aplicación, Correo electrónico El
contenido generado por IA puede ser
incorrecto.](media/image3.png){width="6.299305555555556in"
height="2.566666666666667in"}

## IAM Role con AssumeRoleWithWebIdentity Trust Policy

Por último, para que el rol deseado pueda ser asumido a través de este
método, hay que permitir en la **Trust Policy** la acción
\"*sts:AssumeRoleWithWebIdentity*\" por parte del identity provider que
se ha configurado anteriormente. La audiencia tiene que ser
"api://\<CLIENT_ID\>\".

A esta esta Trust Policy se le pueden añadir condiciones adicionales
cómo IP de origen, por ejemplo.

{

\"Version\": \"2012-10-17\",

\"Statement\": \[

{

\"Effect\": \"Allow\",

\"Principal\": {

\"Federated\":
\"arn:aws:iam::ID_CUENTA:oidc-provider/sts.windows.net/TENANT_ID/\"

},

\"Action\": \"sts:AssumeRoleWithWebIdentity\",

\"Condition\": {

\"StringEquals\": {

\"sts.windows.net/TENANT_ID/:aud\": "api://\<CLIENT_ID\>\"

}

},

\"IpAddress\": {

\"aws:SourceIp\": \[\"IP-RANGE-CORPORATIVO\"\]

}

}

\]

}

# Ejemplo de una aplicación

Para que una aplicación pueda autenticarse a través de EntraID para
obtener un token que pueda usar para asumir un rol de IAM necesitará que
le sean aportados 3 datos:

- El client id de la app registration

- El tenant id del tenant al que pertenece la app registration.

- El valor de un secreto creado dentro de la app registration.

Por parte del CCoE se ha creado una aplicación de ejemplo en Python que
usa los módulos *msal* y *boto3* para obtener un token de
autentificación de Azure y asumir el rol en AWS, respectivamente. Esta
aplicación de ejemplo realiza las siguientes acciones:

1.  Obtiene el token de Azure.

2.  Utiliza el token para asumir el rol como web identity.

3.  Muestra por pantalla las credenciales temporales obtenidas (para
    mostrar que ha funcionado).

4.  Listar los Buckets S3 que hay en la cuenta a la que pertenece el rol
    (para esto el rol debería tener permisos para listar buckets s3).

import boto3

import msal

import os

from botocore.exceptions import ClientError

\# Datos necesarios para autentificación

\# **Prohibido hardcodear credenciales en el código.** Usar variables de
entorno o servicios de gestión de secretos.

TENANT_ID = os.getenv(\"TENANT_ID\")

CLIENT_ID = os.getenv(\"CLIENT_ID\")

CLIENT_SECRET = os.getenv(\"CLIENT_SECRET\")

\# Configuración de Entra ID

AUTHORITY = f\"https://login.microsoftonline.com/{TENANT_ID}\"

SCOPES = \[f\"{CLIENT_ID}/.default\"\]

\# Rol a asumir en AWS

ROLE_ARN = \"arn-del-rol-a-asumir\"

def get_azure_ad_token():

app = msal.ConfidentialClientApplication(

CLIENT_ID,

authority=AUTHORITY,

client_credential=CLIENT_SECRET

)

result = app.acquire_token_for_client(scopes=SCOPES)

if \"access_token\" in result:

return result\[\"access_token\"\]

else:

raise Exception(f\"Error al obtener el token:
{result.get(\'error_description\')}\")

def assume_aws_role(token):

sts_client = boto3.client(\"sts\")

response = sts_client.assume_role_with_web_identity(

RoleArn=ROLE_ARN,

RoleSessionName=\"EntraIDSession\",

WebIdentityToken=token,

)

return response\[\"Credentials\"\]

def list_s3_buckets(credentials):

try:

s3_client = boto3.client(

\'s3\',

aws_access_key_id=credentials\[\'AccessKeyId\'\],

aws_secret_access_key=credentials\[\'SecretAccessKey\'\],

aws_session_token=credentials\[\'SessionToken\'\],

)

response = s3_client.list_buckets()

bucket_names = \[bucket\[\'Name\'\] for bucket in
response.get(\'Buckets\', \[\])\]

return bucket_names

except ClientError as e:

print(f\"Error listando los buckets: {e}\")

return \[\]

except Exception as e:

print(f\"Unexpected error: {e}\")

return \[\]

def main():

try:

\# Obtener token de EntraID

print(\"Obteniendo token de Entra ID\...\")

token = get_azure_ad_token()

\# Asumir rol en AWS usando el token de EntraID

print(\"Asumiendo rol en AWS\...\")

credentials = assume_aws_role(token)

\# Mostrar las credenciales obtenidas

print(\"Credenciales obtenidas:\")

print(f\"Access Key: {credentials\[\'AccessKeyId\'\]}\")

print(f\"Secret Key: {credentials\[\'SecretAccessKey\'\]}\")

print(f\"Session Token: {credentials\[\'SessionToken\'\]}\")

print(f\"Expiration: {credentials\[\'Expiration\'\]}\")

\# (Ejemplo) Listar los buckets s3 que existen en la cuenta a la que nos
hemos unido

buckets = list_s3_buckets(credentials)

if buckets:

print(\"Buckets S3 en la cuenta:\")

for bucket in buckets:

print(f\"- {bucket}\")

else:

print(\"No se han encontrado buckets\")

except Exception as e:

print(f\"Error: {str(e)}\")

if \_\_name\_\_ == \"\_\_main\_\_\":

main()
