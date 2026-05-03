**\[GUÍA\] Usar Azure EntraID como identity provider para asumir AWS IAM
Roles**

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
| 1.0                | 31/10/2025         | David Madorran     | Primera versión del documento  |
|                    |                    | Torralba           |                                |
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

2\. Recursos a crear / configurar [5](#recursos-a-crear-configurar)

2.1. Entra ID App registration [5](#entra-id-app-registration)

2.1.1. Paso a paso [6](#paso-a-paso)

2.2. Configurar Identity provider en IAM
[9](#configurar-identity-provider-en-iam)

2.2.1. Paso a paso [10](#paso-a-paso-1)

2.3. IAM Role con AssumeRoleWithWebIdentity Trust Policy
[11](#iam-role-con-assumerolewithwebidentity-trust-policy)

# Introducción

Este documento los pasos a realizar para permitir que aplicaciones
externas al entorno de AWS asuman roles de IAM utilizando Azure Entra ID
como proveedor de identidad.\
El objetivo es habilitar un mecanismo seguro y escalable para la
autenticación federada, evitando el uso de credenciales estáticas y
reduciendo riesgos asociados a la gestión manual de claves.

# Recursos a crear / configurar

Para usar Azure EntraID como identity provider en el IAM de AWS para que
la aplicación pueda usar un token generado por EntraID para asumir un
rol de IAM como Web Identity, se necesita realizar lo siguiente, crear
un app registration en Azure Entra ID, configurar en el servicio IAM, de
la cuenta en concreto, ese app registration como Identity Provider y por
último, un rol con una Trust Policy que permita que pueda ser asumido
por identidades web.

## Entra ID App registration

Es necesario crear una **App registration** en Azure Entra ID para que
la aplicación pueda autenticarse y obtener un token que se usará para
asumir el rol de AWS.

![Interfaz de usuario gráfica, Texto, Aplicación El contenido generado
por IA puede ser
incorrecto.](media/image1.png){width="4.986805555555556in"
height="1.7708333333333333in"}Será necesario aportar a los
desarrolladores ciertos datos de esta app registration, el *ClientID*,
el *TenantID* y el valor de un secreto generado en esta app
registration. Estos datos son sensibles y deberán ser transmitidos a los
desarrolladores de una manera segura ya que son los datos necesarios
para autenticarse.

![Interfaz de usuario gráfica, Texto, Aplicación, Correo electrónico El
contenido generado por IA puede ser
incorrecto.](media/image2.png){width="4.825694444444444in"
height="1.8541666666666667in"}

### Paso a paso

1º Navega hasta EntraID y entra al menú de App registrations:

![](media/image3.png){width="1.5000765529308837in"
height="0.3194608486439195in"}

2º Interaccionar con el botón "New registration":

![](media/image4.png){width="1.3334022309711286in"
height="0.2777919947506562in"}

3º Se crea la App registration rellenando los campos como en la
siguiente imagen:

![Interfaz de usuario gráfica, Texto, Aplicación, Correo electrónico El
contenido generado por IA puede ser
incorrecto.](media/image5.png){width="6.299305555555556in"
height="3.9243055555555557in"}

El nombre del recurso será el que haya sido solicitado.

4º Tras crear el recurso, en el menú Overview de este, se encuentran 2
de los 3 datos que habrá que aportar a los desarrolladores, el Client ID
y el Tenant ID:

![\* Estos dos datos también son necesarios para realizar la
configuración de
AWS](media/image6.png){alt="Imagen que contiene Rectángulo El contenido generado por IA puede ser incorrecto."
width="3.4793460192475942in" height="0.6736461067366579in"}

5º Navegar al menú Certificates & secrets y crear un nuevo client secret
que caduque en 24 meses, cómo en la imagen:

![Interfaz de usuario gráfica, Texto, Aplicación El contenido generado
por IA puede ser
incorrecto.](media/image7.png){width="3.1251607611548557in"
height="0.7778182414698163in"}

El valor de la columna "Value" tendrá que ser transmitido a los
desarrolladores como el tercer valor sensible, el Client Secret.

6º Navegar al menú Token configuration y añadir las optional claims que
aparecen en la siguiente imagen:

![Interfaz de usuario gráfica, Texto, Aplicación, Correo electrónico El
contenido generado por IA puede ser
incorrecto.](media/image8.png){width="6.299305555555556in"
height="2.4763888888888888in"}

7º Navegar al menú API permissions, interaccionar con el botón Add a
permission, interaccionar con Microsoft Graph y en "Delegated
permissions" seleccionar "openid", las demás opciones no se cambian.

![Interfaz de usuario gráfica, Texto, Aplicación, Correo electrónico El
contenido generado por IA puede ser
incorrecto.](media/image9.png){width="4.569679571303587in"
height="1.8195384951881015in"} ![Interfaz de usuario gráfica, Texto,
Aplicación, Correo electrónico El contenido generado por IA puede ser
incorrecto.](media/image10.png){width="4.653017279090114in"
height="3.7293580489938756in"}

8º En el menú de Expose an API, interaccionaremos con el bottón de Add
Aplication ID URI en la parte superior y crearlo sin modificar el URL
generado automáticamente.

![](media/image11.png){width="6.299305555555556in"
height="0.48819444444444443in"}

## Configurar Identity provider en IAM

En la cuenta deseada de AWS será necesario añadir el **App
registration** como **Identity provider** en el servicio de IAM. Se
configura a través de OpenID Connect.

![Interfaz de usuario gráfica, Texto, Aplicación El contenido generado
por IA puede ser
incorrecto.](media/image12.png){width="6.299305555555556in"
height="2.410416666666667in"}

![Interfaz de usuario gráfica, Texto, Aplicación, Correo electrónico El
contenido generado por IA puede ser
incorrecto.](media/image13.png){width="6.299305555555556in"
height="3.3680555555555554in"}

### Paso a paso

1º En la cuenta correspondiente, navegar hasta el servicio de IAM,
navegar al menú "Identity providers" e interactuar con el botón Add
provider:

![](media/image14.png){width="6.299305555555556in"
height="0.4895833333333333in"}

2º Hay que seleccionar la opción de OpenID Connect, rellenando el
Provider URL con "https:// sts.windows.net/\<TENANT ID\>/" y en audience
el ClientID, ambos datos que se obtienen durante la [creación de la App
registration](#paso-a-paso).

![Interfaz de usuario gráfica, Texto, Aplicación El contenido generado
por IA puede ser
incorrecto.](media/image15.png){width="6.299305555555556in"
height="2.13125in"}

## IAM Role con AssumeRoleWithWebIdentity Trust Policy

Por último, para que el rol deseado pueda ser asumido a través de este
método, hay que permitir en la **Trust Policy** la acción
\"*sts:AssumeRoleWithWebIdentity*\" por parte del identity provider que
se ha configurado anteriormente.

El ARN de este rol tendrá que ser aportado a los desarrolladores.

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

\"sts.windows.net/TENANT_ID/:aud\": \"CLIENT_ID\"

}

},

\"IpAddress\": {

\"aws:SourceIp\": \[\"IP-RANGE-CORPORATIVO\"\]

}

}

\]

}
