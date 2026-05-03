**Creación de parameters y secrets en la infraestructura de INAEM-IA**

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
| 1.0                | 12/01/2026         | David Madorrán     | Primera versión del documento  |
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

2\. Crear Secrets/Parameters [5](#crear-secretsparameters)

3\. Asignar los Secrets/Parameters a Lambda
[6](#asignar-los-secretsparameters-a-lambda)

3.1. Localizar dónde añadir los parámetros
[6](#localizar-dónde-añadir-los-parámetros)

3.2. Cómo añadir los parámetros [7](#cómo-añadir-los-parámetros)

4\. Subir cambios a Bitbucket [9](#subir-cambios-a-bitbucket)

# Introducción

> Este documento muestra el proceso de cómo configurar los archivos de
> terraform alojados en el repositorio de infraestructura de INAEM-IA
> para crear nuevos secretos y parámetros para las lambdas. Estos
> cambios deberán ser subidos a Bitbucket en una rama distinta a main y
> luego realizar una pull request.

# Crear Secrets/Parameters

Para crear los parámetros habrá que editar el archivo
**/env/pre/secrets-infra/secrets-resources.tf** y añadir el siguiente
código al final del archivo por cada parámetro que se desee añadir:

\# Parameter: NOMBRE_PARAMETRO_EN_MAYUSCULAS

resource \"aws_ssm_parameter\" \"nombre_en_minusculas\" {

name =
\"/\${var.project_name}-\${var.environment}/spn/general/NOMBRE_EN_MAYUSCULAS\"

description = \"Descripcion del parametro\"

type = \"String\"

value = \"PLACEHOLDER\"

key_id = aws_kms_key.inaem_ia_key.key_id

tags = merge(var.default_tags, {

servicio = \"NOMBRE_EN_MAYUSCULAS\"

})

lifecycle {

ignore_changes = \[value\]

}

}

Dejamos aquí un ejemplo de cómo se vería un parámetro relleno:

\# Parameter: DOCUMENTDB_SSL_CA_BUNDLE_URL

resource \"aws_ssm_parameter\" \"documentdb_ssl_ca_bundle_url\" {

name =
\"/\${var.project_name}-\${var.environment}/spn/general/DOCUMENTDB_SSL_CA_BUNDLE_URL\"

description = \"URL del certificado SSL CA para DocumentDB\"

type = \"String\"

value =
\"https://truststore.pki.rds.amazonaws.com/global/global-bundle.pem\"

key_id = aws_kms_key.inaem_ia_key.key_id

tags = merge(var.default_tags, {

servicio = \"DOCUMENTDB_SSL_CA_BUNDLE_URL\"

})

lifecycle {

ignore_changes = \[value\]

}

}

# Asignar los Secrets/Parameters a Lambda

## Localizar dónde añadir los parámetros

Para asignar los parámetros como variables de entorno a una Lambda habrá
que editar el archivo **/modules/compute/lambdas.tf**

Habrá que identificar la lambda que se va a editar, para ello habrá que
buscar el nombre del bloque "module" que corresponda con el nombre de la
lambda. Por ejemplo, para la lambda "authorizer" habrá que buscar el
siguiente módulo: ***module \"authorizer\".***

Una vez identificado el módulo correspondiente a la lambda, habrá que
buscar el siguiente bloque: ***environment_variables_with_permissions =
\[*** , en el que se añadirán los parámetros/variables de entorno.

Ejemplo de cómo se ven:

![Texto El contenido generado por IA puede ser
incorrecto.](media/image1.png){width="6.299305555555556in"
height="3.05625in"}

## Cómo añadir los parámetros

Para añadir los parámetros habrá que insertar el código correspondiente
después del último parámetro añadido. Para ello habrá que añadir una
coma "," después de la llave "}" que cierra el último parámetro y
después insertar el código *bien tabulado* (Si se tiene instalado
terraform, se puede hacer el comando "terraform fmt /ruta_al_archivo"
para que terraform automáticamente revise y arregle supuestas
tabulaciones incorrectas). Ejemplo de cómo debería verse si se ha
añadido correctamente:

![Texto El contenido generado por IA puede ser
incorrecto.](media/image2.jpg){width="6.063829833770779in"
height="2.5175185914260716in"}

El código que hay que añadir es el siguiente:

{

name = \"NOMBRE_DEL_PARAMETRO_EN_MAYUSCULAS\"

arn =
\"arn:aws:ssm:\${data.aws_region.current.name}:\${data.aws_caller_identity.current.account_id}:parameter/TERRAFORM_NAME_DEL_PARAMETRO\"

permissions = \[\]

}

Cómo rellenar cada apartado:

- En el **name** hay que añadir sólo el nombre del parámetro en
  mayúsculas. Ejemplo: MAX_LONG_POLLING_TIME

- En el **arn** hay que sustituir "TERRAFORM_NAME_DEL_PARAMETRO" por el
  **name** entero (sin la barra "/") que se le ha asignado en el paso de
  creación. Por ejemplo (en ***negrita*** la parte que se añadiría):

> name =
>
> \"/ ***\${var.project_name}-\${var.environment}/spn/general/**
> **NOMBRE_EN_MAYUSCULAS*** \"

- El apartado de **permissions** sólo se rellenará si la lambda necesita
  algún permiso específico para consultar dicho valor. Para parámetros
  creados siguiendo los pasos de este documento no es necesario
  especificar ningún permiso.

Ejemplo de un parámetro rellenado correctamente:

{

name = \"DOCUMENTDB_ASYNC_REQUESTS_COLLECTION_NAME\"

arn =
\"arn:aws:ssm:\${data.aws_region.current.name}:\${data.aws_caller_identity.current.account_id}:parameter/\${var.project_name}-\${var.environment}/spn/general/DOCUMENTDB_ASYNC_REQUESTS_COLLECTION_NAME\"

permissions = \[\]

},

# Subir cambios a Bitbucket

Una vez que se han añadido correctamente los cambios, habrá que subir
estos a Bitbucket siguiendo los siguientes pasos (si ocurre algún
problema con estos pasos, contactad con el CCoE):

- [Crear una nueva "branch"]{.underline}: Habrá que crear una nueva
  branch diferente a main para subir los cambios a remoto, ya que no
  está permitido hacer commit en la rama main. Para ello se utilizará el
  siguiente comando:

git checkout -b nombre_nueva_branch

- [Hacer commit y subir los cambios a Bitbucket]{.underline}: Habrá que
  realizar los siguientes comandos en el orden en el que están escritos
  para poder subir los cambios a Bitbucket (cambiar XXXX por las
  variables/parámetros añadidos):

git add .

git commit -m "Add new env variables XXXXXXXXXXXXXX"

git push origin nombre_nueva_branch

- [Crear una pull request en Bitbucket]{.underline}: Una vez subidos los
  cambios a Bitbucket, habrá que crear una pull request, para ello habrá
  que ir al [repositorio de
  infra](https://bitbucket.org/astbitbucketaragon/inaem-ia-infra/pull-requests/),
  navegar al apartado "Pull requests" e interaccionar con el botón
  "Create pull request".

> En el menú de creación de la pull request, solamente habrá que hacer
> dos cosas, asegurarse que en "Source Branch" está seleccionada la
> branch recién creada y en "Destination Branch" está seleccionada main,
> y que la casilla "Delete new_branch after the pull request is merged"
> está seleccionada. Tras realizar esta configuración habrá que pulsar
> el botón azul "Create pull request" y avisar al CCoE para que pueda
> revisar y mergear los cambios a la rama main.
>
> (Imágenes explicativas en la siguiente página).

![Interfaz de usuario gráfica, Aplicación El contenido generado por IA
puede ser incorrecto.](media/image3.png){width="6.299305555555556in"
height="1.475in"} ![Interfaz de usuario gráfica, Texto, Aplicación,
Correo electrónico El contenido generado por IA puede ser
incorrecto.](media/image4.png){width="6.299305555555556in"
height="4.040972222222222in"}
