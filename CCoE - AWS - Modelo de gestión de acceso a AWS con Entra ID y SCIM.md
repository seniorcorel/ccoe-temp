**Modelo de gestión de acceso a AWS con Entra ID y SCIM**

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
| 1.0                | 12/06/2025         | David Madorran     | Primera versión del documento  |
+--------------------+--------------------+--------------------+--------------------------------+
| 1.1                | 13/06/2025         | Pablo Sebastián    | Agregado punto de Requisitos   |
|                    |                    | Volpe              | fundamentales                  |
+--------------------+--------------------+--------------------+--------------------------------+
| 1.2                | 13/06/2025         | Pablo Sebastián    | Agregado Flujo Operativo y     |
|                    |                    | Volpe              | Anexo                          |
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

[1. Introducción [4](#introducción)](#introducción)

[2. Requisitos fundamentales
[5](#requisitos-fundamentales)](#requisitos-fundamentales)

[2.1. Pertenencia al Tenant del Gobierno de Aragón
[5](#pertenencia-al-tenant-del-gobierno-de-aragón)](#pertenencia-al-tenant-del-gobierno-de-aragón)

[2.2. Formato de las Cuentas de Usuario
[5](#formato-de-las-cuentas-de-usuario)](#formato-de-las-cuentas-de-usuario)

[2.3. Creación de Objetos en Infraestructura On-Premise
[5](#creación-de-objetos-en-infraestructura-on-premise)](#creación-de-objetos-en-infraestructura-on-premise)

[2.4. Gestión de la Membresía de Grupos
[6](#gestión-de-la-membresía-de-grupos)](#gestión-de-la-membresía-de-grupos)

[2.4.1. Nomenclatura Estándar para Grupos
[6](#nomenclatura-estándar-para-grupos)](#nomenclatura-estándar-para-grupos)

[5.1. Añadir usuarios a un grupo ya existente
[11](#añadir-usuarios-a-un-grupo-ya-existente)](#añadir-usuarios-a-un-grupo-ya-existente)

[3. Provisionado del grupo a AWS Identity Center
[12](#provisionado-del-grupo-a-aws-identity-center)](#provisionado-del-grupo-a-aws-identity-center)

[4. Creación y asignación de Permission Sets
[14](#creación-y-asignación-de-permission-sets)](#creación-y-asignación-de-permission-sets)

[5.2. Clonar el Repositorio AFT-Account-Customizations
[14](#clonar-el-repositorio-aft-account-customizations)](#clonar-el-repositorio-aft-account-customizations)

[5.3. Crear una Nueva Rama para los Cambios
[14](#crear-una-nueva-rama-para-los-cambios)](#crear-una-nueva-rama-para-los-cambios)

[5.4. Permission Set Partner_Ejemplo_Dev
[14](#permission-set-partner_ejemplo_dev)](#permission-set-partner_ejemplo_dev)

[5.5. Actualizar las Asignaciones de Cuentas
[15](#actualizar-las-asignaciones-de-cuentas)](#actualizar-las-asignaciones-de-cuentas)

[5.6. Validar los Cambios
[15](#validar-los-cambios)](#validar-los-cambios)

[5.7. Commit y Push de los Cambios
[15](#commit-y-push-de-los-cambios)](#commit-y-push-de-los-cambios)

[5.8. Crear Pull Request [16](#crear-pull-request)](#crear-pull-request)

[5.9. Ejecutar el Pipeline de AFT
[16](#ejecutar-el-pipeline-de-aft)](#ejecutar-el-pipeline-de-aft)

[5. Flujo de operativo [17](#flujo-de-operativo)](#flujo-de-operativo)

[6. ANEXO: Solicitud para Gestión de accesos a AWS
[18](#anexo-solicitud-para-gestión-de-accesos-a-aws)](#anexo-solicitud-para-gestión-de-accesos-a-aws)

# Introducción

En el siguiente documento se va a tratar el procedimiento para crear y
provisionar grupos de AWS Identity Center a través de Entra ID de Azure.
En primer lugar, este proceso no describe cómo crear los usuarios en
Entra ID que formarán parte del grupo a crear en AWS.

Cada uno de los apartados de este documento tratará cada una de las
fases generales por las que pasará el proceso. Cada una de estas fases
estará subdividida en los pasos necesarios para que todo sea realizado
correctamente.

# Requisitos fundamentales

Antes de iniciar el proceso de creación y provisión de grupos en Entra
ID para su uso en AWS Identity Center, es imprescindible cumplir con una
serie de requisitos técnicos y organizativos que garantizan la
seguridad, trazabilidad y correcta integración con la infraestructura
del Gobierno de Aragón:

## Pertenencia al Tenant del Gobierno de Aragón

Todos los usuarios que formen parte de los grupos destinados a
integrarse con AWS Identity Center deben pertenecer exclusivamente al
tenant oficial del Gobierno de Aragón.\
**No está permitido el uso de cuentas de usuarios externos** ni
federaciones con identidades ajenas al dominio institucional.

##  Formato de las Cuentas de Usuario

Las cuentas deben cumplir con el siguiente formato:

- El dominio debe ser \***.aragon.es**, incluyendo cualquier subdominio
  autorizado (por ejemplo, ext.aragon.es, salud.aragon.es, etc.).

- No se admitirán cuentas con dominios genéricos
  (como gmail.com, hotmail.com, etc.) ni dominios corporativos externos.

## Creación de Objetos en Infraestructura On-Premise

Tanto las cuentas de usuario como los grupos deben ser creados
inicialmente en la infraestructura **on-premise** del Gobierno de
Aragón. Esta práctica asegura:

- La correcta sincronización con Entra ID mediante Azure AD Connect u
  otro mecanismo equivalente.

- El cumplimiento de las políticas de seguridad y control de identidades
  establecidas por el CCoE (Centro de Competencia en la Nube).

## Gestión de la Membresía de Grupos

La definición de la membresía de los grupos también debe realizarse en
el entorno on-premise. Esto permite:

- Mantener una trazabilidad clara de los cambios en la composición de
  los grupos.

- Facilitar auditorías y revisiones de acceso.

- Evitar inconsistencias entre el directorio local y Entra ID.

Una vez sincronizados, los grupos pueden ser vinculados desde Entra ID
con las aplicaciones empresariales, como se describe en este documento,
permitiendo su uso en AWS Identity Center.

### Nomenclatura Estándar para Grupos

Para facilitar la identificación, trazabilidad y gestión de los grupos
utilizados en la integración con AWS Identity Center, se establece una
convención de nombres que debe seguirse de forma obligatoria:

**Formato recomendado:**

app-aws-{solicitante}-{nombreproyecto}

**Donde:**

- **app:** indica que se trata de un grupo asociado a una aplicación
  empresarial (Enterprise Application).

- **aws:** especifica que el grupo está destinado a integrarse con AWS
  Identity Center.

- **{solicitante}:** identificador del área, unidad organizativa o
  responsable que solicita el grupo (por
  ejemplo, dga, siba, salud, tic).

- **{nombreproyecto}:** nombre corto y representativo del proyecto o
  entorno al que se vincula el grupo (por
  ejemplo, telemonitorizacion, siba, iotinfra).

**Ejemplos:**

- app-aws-dga-analytics

- app-aws-salud-telemonitorizacion

- app-aws-salud-iotinfra

Esta nomenclatura permite una gestión más eficiente de los grupos,
facilita su búsqueda en Entra ID y en AWS, y mejora la trazabilidad en
auditorías y revisiones de seguridad.

**\**

**Creación del grupo en Entra ID (Alternativa en caso de excepción)**

⚠️ Nota importante:

La creación de grupos directamente en Entra ID no es la vía recomendada.
La práctica preferente es crear los grupos en el Active Directory local
(on-premise) del Gobierno de Aragón, y permitir que estos se sincronicen
automáticamente con Entra ID mediante Azure AD Connect.

Sin embargo, en casos excepcionales donde no sea posible realizar la
creación en el entorno on-premise (por ejemplo, por motivos de urgencia
o limitaciones técnicas temporales), se podrá optar por la creación
directa en Entra ID, siguiendo los pasos descritos a continuación.

El punto inicial de esta fase es el menú de inicio de Azure, desde este
comenzaremos a realizar los siguientes pasos:

1.  Entrar al menú de Entra ID.

![Interfaz de usuario gráfica, Texto, Aplicación El contenido generado
por IA puede ser
incorrecto.](media/image1.png){width="5.354442257217848in"
height="1.2222845581802275in"}

2.  Entrar al apartado de "Groups" en el sub-menú "Manage".

![Interfaz de usuario gráfica, Texto, Aplicación El contenido generado
por IA puede ser
incorrecto.](media/image2.png){width="1.9584339457567803in"
height="3.791861329833771in"}

3.  Interaccionar con el botón "New Group".

![Interfaz de usuario gráfica, Aplicación El contenido generado por IA
puede ser incorrecto.](media/image3.png){width="4.937753718285214in"
height="1.1945056867891513in"}

4.  Rellenar los apartados "Group name" y "Group Description" con el
    nombre y descripción del grupo respectivamente. El resto de
    apartados rellenarlos como en la siguiente imagen.

![Interfaz de usuario gráfica, Texto, Aplicación, Correo electrónico El
contenido generado por IA puede ser
incorrecto.](media/image4.png){width="4.7783956692913385in"
height="3.506891951006124in"}

5.  En el apartado de "Members", añadir los usuarios que formarán parte
    del grupo.

6.  Darle al botón de Create.

> ![](media/image5.png){width="0.6736461067366579in"
> height="0.2986264216972878in"}

De esta manera se habrán creado exitosamente el grupo en Entra ID y
podremos pasar al siguiente paso.

⚠️ **Advertencia:**\
Los grupos creados directamente en Entra ID no estarán disponibles en el
entorno on-premise, lo que puede limitar su gestión centralizada y su
integración con otras herramientas corporativas. Se recomienda
documentar adecuadamente estos casos y planificar su migración al
entorno on-premise cuando sea posible.

## Añadir usuarios a un grupo ya existente

Para añadir usuarios adicionales a un grupo ya existente, realizaremos
hasta el paso 2 del anterior apatado.

1.  Entrar al sub-menú "All groups" y usar el buscador para encontrar el
    grupo en cuestión.

![Interfaz de usuario gráfica, Texto, Aplicación, Correo electrónico El
contenido generado por IA puede ser
incorrecto.](media/image6.png){width="6.299305555555556in"
height="2.0236111111111112in"}

2.  Entrar sub-menú "Members" e interactuar con el botón "Add members"

![Interfaz de usuario gráfica, Texto, Aplicación, Chat o mensaje de
texto El contenido generado por IA puede ser
incorrecto.](media/image7.png){width="1.6459175415573053in"
height="2.4792946194225722in"}![](media/image8.png){width="0.8194870953630796in"
height="0.22917869641294839in"}

3.  Añadir los usuarios a través del menú que se habrá desplegado.

# Provisionado del grupo a AWS Identity Center

El punto inicial de esta fase es el menú de inicio de Azure, desde este
comenzaremos a realizar los siguientes pasos:

1.  Entrar al menú de Entra ID.

![Interfaz de usuario gráfica, Texto, Aplicación El contenido generado
por IA puede ser
incorrecto.](media/image1.png){width="5.354442257217848in"
height="1.2222845581802275in"}

2.  Entrar al apartado de "Enterprise Applications" en el sub-menú
    "Manage".

> ![Interfaz de usuario gráfica, Texto, Aplicación El contenido generado
> por IA puede ser
> incorrecto.](media/image9.png){width="1.916765091863517in"
> height="3.50712489063867in"}

3.  Entrar en "AWS IAM Identity Center".

![Interfaz de usuario gráfica, Texto, Aplicación El contenido generado
por IA puede ser
incorrecto.](media/image10.png){width="6.299305555555556in"
height="1.6902777777777778in"}

4.  Entrar al apartado "Users and groups" en el sub-menú "Manage".

![Interfaz de usuario gráfica, Texto, Aplicación, Chat o mensaje de
texto El contenido generado por IA puede ser
incorrecto.](media/image11.png){width="1.6736975065616797in"
height="2.0903849518810147in"}

5.  Interacciónar con el botón "Add User/Group" y añadir el grupo que se
    ha creado en la fase anterior.

![Interfaz de usuario gráfica, Texto, Aplicación El contenido generado
por IA puede ser
incorrecto.](media/image12.png){width="2.8959820647419074in"
height="1.1320024059492564in"}

De esta manera el grupo y sus miembros aparecerán en el servicio AWS IAM
Identity Center. Estos pueden tardar unos cuantos minutos en aparecer,
así que si no aparecen inmediatamente no significa que haya fallado el
proceso.

⏳ **Nota importante:**\
La **provisión automática** de los grupos y usuarios puede tardar
hasta **30 minutos** en completarse.\
En caso de necesidad urgente, es posible realizar el **provisionamiento
manual** desde el portal de Entra ID.

# Creación y asignación de Permission Sets

Para poder realizar la última fase es necesario tener permisos al
repositorio "AFT-Account" en el proyecto de Bitbucket "AWS-LandingZone".

## Clonar el Repositorio AFT-Account-Customizations 

+----------------------------------------------------------------------+
| git clone \<URL_del_repositorio_AFT-Account-Customizations\>         |
|                                                                      |
| cd AFT-Account-Customizations                                        |
+======================================================================+

## Crear una Nueva Rama para los Cambios 

+----------------------------------------------------------------------+
| git clone \<URL_del_repositorio_AFT-Account-Customizations\>         |
|                                                                      |
| cd AFT-Account-Customizations                                        |
+======================================================================+

## Permission Set Partner_Ejemplo_Dev 

1.  Localice la sección module \"sso-permissionsets\" en el archivo
    main.tf. 

<!-- -->

2.  Verifique el permission set \"partner_dev\", a partir de este: 

<!-- -->

1.  

2.  1.  Usarlo como permission set (SUGERIDO), generando una nueva
        configuración de permission set. Tener en cuenta que no se están
        usando permission boundaries ya que solo se estará generando
        acceso a una cuenta o groupo de cuentas (pre y prod) por
        Partners. 

    2.  Sugerido usar la inline policy existente (dev_partner.json), la
        cual tiene una línea base de accesos en línea con el modelo
        operativo sugerido, donde el CCoE gestiona la Infraestructura
        como Código (IaC) y los partnes se encargarán de la aplicación
        como tal, reduciendo el nivel de privilegios de estos sobre
        cuentas de proyectos (workload). 

+----------------------------------------------------------------------+
| permissionsets = {                                                   |
|                                                                      |
| \# Permission sets existentes\...                                    |
|                                                                      |
| \"partner_ejemplo_dev\" = {                                          |
|                                                                      |
| description = \"Permite uso de servicios base para el desarrollo de  |
| aplicaciones y de visualización para t-shoot a Partner_Ejemplo\"     |
|                                                                      |
| inline_policy = \"\\\${path.root}/inline_policies/dev_partner.json\" |
|                                                                      |
| #boundary = {                                                        |
|                                                                      |
| \# policy_name= \"policyname\"                                       |
|                                                                      |
| #}                                                                   |
|                                                                      |
| }                                                                    |
|                                                                      |
| }                                                                    |
+======================================================================+

3.  [Usar]{.underline} o clonar y actualizar el archivo de política
    inline. Registrar toda variación de la política base en el ticket
    asociado. 

## Actualizar las Asignaciones de Cuentas 

1.  Localice el módulo sso-assignments en el archivo main.tf.

<!-- -->

2.  Añada o actualice la asignación para la cuenta de proyecto
    específica: 

+----------------------------------------------------------------------+
| > module \"sso-assignments\" {                                       |
| >                                                                    |
| > source =                                                           |
| > \"../../common/modules/iam/sso-permissionsets-assignments\"        |
| >                                                                    |
| > account_assignments = {                                            |
| >                                                                    |
| > \# Asignaciones existentes\...                                     |
| >                                                                    |
| > \"123456789012\" = { \# Reemplazar con el ID de la cuenta de       |
| > proyecto                                                           |
| >                                                                    |
| > \# Asignaciones existentes para esta cuenta\...                    |
| >                                                                    |
| > \"partner_dev\" = \[\"Partner_Ejemplo_Dev\"\]                      |
| >                                                                    |
| > }                                                                  |
| >                                                                    |
| > }                                                                  |
| >                                                                    |
| > depends_on = \[module.sso-permissionsets\]                         |
| >                                                                    |
| > }                                                                  |
+======================================================================+

## Validar los Cambios 

\# Verificar la sintaxis de los archivos Terraform

terraform fmt -check -recursive

\# Validar la configuración

terraform validate

## Commit y Push de los Cambios 

git add .

git commit -m \"Add Partner_Ejemplo_Dev user, group and permissions\"

git push origin feature/add-partner-ejemplo-dev 

## Crear Pull Request  

1.  Vaya al repositorio en Bitbucket y crear Pull Request. 

<!-- -->

2.  Cree un Pull Request desde su rama feature/add-partner-ejemplo-dev a
    la rama principal.

<!-- -->

3.  Proporcione una descripción detallada de los cambios realizados. 

<!-- -->

4.  Solicite revisión del equipo de seguridad del CCOE y aprobación de
    AST según sea necesario.

## Ejecutar el Pipeline de AFT 

Una vez que el Pull Request sea aprobado y fusionado: 

1.  El pipeline de AFT deberá iniciarse, desde la cuenta
    AFT (210327328807) y dirigirse al servicio AWS CodePipeline. 

<!-- -->

2.  Desde AWS CodePipeline, identificar la cuenta Audit (512248046408) y
    seleccionar *Release Change*s. Esto iniciará el proceso de
    despliegue/aprovisionamiento de identidades. 

<!-- -->

3.  Monitoree el progreso del pipeline para asegurarse de que se
    completa correctamente. 

<!-- -->

4.  Verifique los logs para detectar posibles errores.

# Flujo de operativo

  ---------------------------------------------------------------------------------------
  **Paso**   **Descripción**                          **Responsable**   **Notas**
  ---------- ---------------------------------------- ----------------- -----------------
  1          Envío del modelo de solicitud de accesos CCoE              

  2          Verificar si el usuario ya cuenta con    Departamento      Puede ser del
             una cuenta del dominio aragon.es         solicitante       dominio aragon.es
                                                                        o ext.aragon.es

  3          Cumplimentar el formulario de solicitud  Departamento      
             con los datos correspondientes y         solicitante       
             enviarlo al 4100                                           

  4          Si el usuario no existe, se debe crear   Departamento      Usuario externo:
             un usuario en el AD local                solicitante       \@ext.aragon.es

  5          Verificar si el grupo para el SCIM con   4100              
             el ID ya existe en el AD local                             

  6          Si el grupo no existe, crearlo siguiendo 4100              Creación en AD
             la nomenclatura, indicada en el                            on-premise para
             app-aws-{solicitante}-{nombreproyecto}                     sincronización
             indicado en el apartado X                                  con Entra ID

  7          Asignar el usuario al grupo              4100              Puede incluir
             correspondiente en AD                                      usuarios internos
                                                                        y externos

  8          Esperar sincronización automática del    Infraestructura   Sincronización
             grupo y sus miembros con Entra ID                          vía Azure AD
                                                                        Connect

  9          Asociar el grupo sincronizado a la       4100 / CCoE       
             aplicación empresarial AWS IAM Identity                    
             Center en Entra ID                                         

  10         Asignar los Permission Sets en AWS a     CCoE              Asignación
             través del repositorio AFT                                 gestionada
                                                                        mediante pipeline
  ---------------------------------------------------------------------------------------

# ANEXO: Solicitud para Gestión de accesos a AWS

+---------------------------------------------------------------------------------------------+
| Datos del proyecto                                                                          |
+=====================================+=======================================================+
| **Nombre del proyecto**             |                                                       |
+-------------------------------------+-------------------------------------------------------+
| **Grupo de seguridad**              | app-aws-{solicitante}-{nombreproyecto}                |
+-------------------------------------+-------------------------------------------------------+
| **Responsable**                     |                                                       |
+-------------------------------------+-------------------------------------------------------+

+---------------------------------------------------------------------------------------------+
| Datos del solicitante                                                                       |
+=====================================+=======================================================+
| **Nombre completo**                 |                                                       |
+-------------------------------------+-------------------------------------------------------+
| **Unidad / Área**                   |                                                       |
+-------------------------------------+-------------------------------------------------------+
| **Correo electrónico**              |                                                       |
+-------------------------------------+-------------------------------------------------------+
| **Teléfono de contacto**            |                                                       |
+-------------------------------------+-------------------------------------------------------+

+-----------------------------------------------------------------------------------------------------------+
| Lista de usuarios con necesidad de acceso a los recursos                                                  |
+================+================+================+================+=====================+=================+
| **Nombre**     | **Apellido**   | **DNI**        | **Empresa /    | **Correo            | **Posee cuenta  |
|                |                |                | Unidad**       | electrónico         | @\*aragon.es?** |
|                |                |                |                | actual**            |                 |
+----------------+----------------+----------------+----------------+---------------------+-----------------+
|                |                |                |                |                     | ☐               |
+----------------+----------------+----------------+----------------+---------------------+-----------------+
|                |                |                |                |                     | ☐               |
+----------------+----------------+----------------+----------------+---------------------+-----------------+
