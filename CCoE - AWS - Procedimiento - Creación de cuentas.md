**Procedimiento de Creación de Cuentas en AWS**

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
| 1.0                | 02/01/2026         | David Madorrán     | Primera versión del documento  |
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

2\. Solicitar la creación [5](#solicitar-la-creación)

2.1. Comprobar que ha finalizado correctamente
[6](#comprobar-que-ha-finalizado-correctamente)

3\. Después de la creación [7](#después-de-la-creación)

# Introducción

Este es un procedimiento que detalla todos los pasos manuales a realizar
durante el proceso de creación de una nueva cuenta en la Landing Zone de
España de AWS.

# Solicitar la creación

Para que empiece todo el proceso automático de creación de la cuenta,
hay que añadirla en la rama "main" del repositorio
[aft-account-request](https://bitbucket.org/astbitbucketaragon/aft-account-request).
Para ello hay que crear un archivo con el nombre de la cuenta
(nombre_cuenta.tf) que en su interior tenga el siguiente módulo:

module \"cuenta_ejempo\" {

  source = \"./modules/aft-account-request\"

  control_tower_parameters = {

    AccountEmail              =
\"ccoe+cuenta-ejemplo-entorno@aragon.es\" #ccoe+ita-boa-pre@aragon.es

    AccountName               = \"cuenta-ejemplo-entorno\" #ita-boa-pre

    ManagedOrganizationalUnit = \"ENTORNO\" #Preproduction or Production

    SSOUserEmail              = \"cuenta-ejemplo-entorno@aragon.es\"
#ita-boa-pre@aragon.es

    SSOUserFirstName          = \"John\"

    SSOUserLastName           = \"Doe\"

  }

  account_tags = {

    environment = \"entorno\" #pre or pro

  }

  custom_fields = {

    route53_profile_id = \"rp-f5e2e8aaa8ba4c8b\" #No modificar

    vpc = jsonencode({

      identifier  = \"cuenta-ejemplo-entorno\" #ita-boa-pre

      environment = \"entorno\" #pre or prod \<\-- Poner prod, no pro

      vpc_size    = \"25\" #Tamaño VPC, modificar

    })

    tags = jsonencode({

      env = \"pre\" #pre o pro

    })

    \# Bitbucket OIDC configuration

    \# repo_uuids tiene que estar siempre, en caso de ser el entorno
pre, tiene que estár vacío (jsonencode(\[\"\"\]))

   \# En el caso de pro hay que aportar los uuids de los repos de infra
y pipelines, si el proyecto no existe, hay que dejarlo en blanco como en
pre

    bitbucket_repo_uuids        =
jsonencode(\[\"uuid-repo-infra\",\"uuid-repo-pipelines\"\])

    bitbucket_role_name        =
\"cuenta-ejemplo-entorno-rol-bitbucketOIDC\" 
#ita-boa-pre-rol-bitbucketOIDC         

  }

  change_management_parameters = {

    change_requested_by = \"\"

    change_reason       = \"\"

  }

  account_customizations_name = \"app\"

}

Tras hacer commit y pushear los cambios, se iniciará automáticamente la
pipeline ct-aft-account-request en la cuenta "aft" de AWS.

## Comprobar que ha finalizado correctamente

Tras un mínimo de 20 minutos de la finalización de la pipeline
ct-aft-account-request, también en aft, se iniciará una pipeline llamada
\"ID-cuenta-nueva-customizations-pipeline\". Cuando esta pipeline haya
finalizado correctamente, se puede dar por finalizado el proceso
automático de creación de la cuenta.

Para comprobar que se ha creado todo correctamente, habrá que consultar
la pipeline y ver que no ha habido errores. Además acceder a Bitbucket y
comprobar que el proyecto y los tres repositorios (dual, infra y
pipelines) se han creado correctamente.

# Después de la creación

Tras haber comprobado que se han creado correctamente los repositorios
en Bitbucket, habrá que obtener los uuid de los repositorios de infra y
pipelines y añadirlos a la \"variable bitbucket_repo_uuids\" del archivo
de la cuenta que hemos creado en el repositorio aft-account-request.

El uuid se obtiene navegando al menú \"Repository details\", desplegando
la opción \"advanced\" y navegando hasta el final de la página.

![Interfaz de usuario gráfica, Aplicación El contenido generado por IA
puede ser incorrecto.](media/image1.png){width="6.299305555555556in"
height="3.3472222222222223in"}

Al hacer commit de los cambios, se iniciará automáticamente en la cuenta
aft de AWS, la pipeline \"ct-aft-account-request\", cuando esta finalice
de ejecutarse, habrá que ejecutar manualmente (pulsando el botón naranja
\"Release Change\") la pipeline cuyo nombre empieza con el ID de la
cuenta que se ha creado (ID-cuenta-nueva-customizations-pipeline) para
que se apliquen correctamente los uuids.
