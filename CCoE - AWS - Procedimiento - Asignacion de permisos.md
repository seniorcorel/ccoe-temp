**Procedimiento de asignación de Permisos**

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

2\. Asignación [5](#asignación)

3\. Aplicar los permisos [6](#aplicar-los-permisos)

# Introducción

Este documento describe los pasos manuales a realizar para asignar
permisos en las cuentas de la Landing Zone de España de AWS.

# Asignación

Para asignar permisos en AWS hay que modificar en el repositorio
[aft-account-customizations](https://bitbucket.org/astbitbucketaragon/aft-account-customizations)
en la rama \"main\" el archivo /audit/terraform/main.tf

Para ello, al final del documento, en el módulo \"sso-assignments\" hay
que añadir lo siguiente:

\"id-cuenta\" = { \# nombre cuenta

\"permission-set1\" = \[\"NOMBRE-GRUPO1\",\"NOMBRE-GRUPO2\"\]

\"permission-set2\" = \[\"NOMBRE-GRUPO2\"\]

}

En todas las cuentas siempre debe haber los siguientes permisos mínimo:

- ast_admin: Siempre asignado al grupo \"AWS-AST-ADMIN\"

- ccoe_admin: Siempre asignado al grupo \"AWS-AST-CCOE-ADMIN\"

- partner_readonly: Son permisos readonly a todos los recursos, siempre
  asignado a los grupos de desarrolladores y opcionalmente al grupo
  admin del CCoE para hacer debugging.

**EJEMPLO COMPLETO**

\"536784880078\" = { \# inaem-ia-pre

\"ast_admin\" = \[\"AWS-AST-ADMIN\"\]

\"ccoe_admin\" = \[\"AWS-AST-CCOE-ADMIN\"\]

\"partner_readonly\" =
\[\"APP-AWS-INAEM-IA-GENERAL\",\"AWS-AST-CCOE-ADMIN\"\]

\"partner_dev\" =
\[\"APP-AWS-INAEM-IA-GENERAL\",\"AWS-AST-CCOE-ADMIN\"\]

}

# Aplicar los permisos

Para aplicar los permisos que hemos añadido en el repositorio, habrá que
entrar a la cuenta \"aft\" y navegar hasta el CodePipeline de nombre
\"512248046408-customizations-pipeline\" y pulsar el botón naranja que
dice \"Release change\":

![](media/image1.png){width="6.299305555555556in"
height="0.6354166666666666in"}
