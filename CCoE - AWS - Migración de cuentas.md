**Runbook para el procedimiento de migración de cuentas entre
organizaciones.**

Ficha de control documental

+---------------------------------------------------------------------------------------------+
| Información del documento                                                                   |
+=====================================+=======================================================+
| **Versión**                         | 1.1                                                   |
+-------------------------------------+-------------------------------------------------------+
| **Clasificación**                   | Uso Interno                                           |
+-------------------------------------+-------------------------------------------------------+
| **Autor/es**                        | Daniel Del Res                                        |
+-------------------------------------+-------------------------------------------------------+

+-----------------------------------------------------------------------------------------------+
| Registro de cambios                                                                           |
+:==================:+:==================:+:==================:+:==============================:+
| **Versión**        | **Fecha**          | **Autor**          | **Descripción**                |
+--------------------+--------------------+--------------------+--------------------------------+
| 1.1                | 30/09/2025         | Daniel Del Res     | Primera versión del documento  |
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
| 04/11/2025         | ALBERTO ARANDA     | AST - CCoE             |                    |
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

2\. Antes de la migración [5](#antes-de-la-migración)

2.1. Pre-requisitos [5](#pre-requisitos)

2.2. Consideraciones [5](#consideraciones)

3\. Migración [6](#migración)

3.1. Métodos de pago e información de contacto
[6](#métodos-de-pago-e-información-de-contacto)

3.2. Dejar la organización actual [8](#dejar-la-organización-actual)

3.3. Invitar a la cuenta a la nueva organización
[9](#invitar-a-la-cuenta-a-la-nueva-organización)

3.4. Aceptar la invitación de la nueva organización
[10](#aceptar-la-invitación-de-la-nueva-organización)

3.5. Comprobación [10](#comprobación)

4\. Inscribir la cuenta a Control Tower
[11](#inscribir-la-cuenta-a-control-tower)

4.1. Requisitos previos [11](#requisitos-previos)

4.1.1. Comprobar que existe el rol AWSControlTowerExecution.
[11](#comprobar-que-existe-el-rol-awscontroltowerexecution.)

4.1.2. Eliminar o modificar cualquierAWS Configregistrador de
configuración o canal de entrega
[12](#eliminar-o-modificar-cualquieraws-configregistrador-de-configuración-o-canal-de-entrega)

5\. Tipos de migración [13](#tipos-de-migración)

5.1. Cuenta en Irlanda no conectada
[13](#cuenta-en-irlanda-no-conectada)

5.2. Cuenta en Irlanda conectada [13](#cuenta-en-irlanda-conectada)

5.3. Cuenta en España no conectada [13](#cuenta-en-españa-no-conectada)

5.4. Cuenta en España conectada [14](#cuenta-en-españa-conectada)

# Introducción

> El objetivo de este documento es detallar los pasos necesarios para
> realizar la migración de una cuenta de AWS perteneciente a una
> organización a otra organización nueva

# Antes de la migración

## Pre-requisitos

Son necesarios los siguientes elementos para completar exitosamente el
procedimiento:

- Es necesario tener el usuario root de todas las cuentas, managed
  accounts y member account.

- Añadir o actualizar el método de pago y completar la información de
  contacto

- Considerar el número de cuentas de la nueva organización y solicitar
  un aumento del límite si es necesario.

## Consideraciones

Es importante tener en cuenta lo siguiente al cambiar de organización
una cuenta:

- Cuando una cuenta deja la organización, cualquier Stack de AWS
  CloudFormation creada mediante StackSets se elimina de la gestión de
  StackSets. Puede elegir entre eliminar o conservar los recursos
  gestionados por el stack.

- Si se utiliza la clave de condición aws:PrincipalOrgID en sus
  políticas basadas en recursos para restringir el acceso sólo a los
  principales de las cuentas de AWS en su organización, se debe cambiar
  estas políticas antes de mover la cuenta miembro a otra organización.

- Se perderá el histórico de facturación de la cuenta a migrar

# Migración

## Métodos de pago e información de contacto

Accedemos a la cuenta con el usuario root

Dentro de la cuenta a migrar debemos ir a las propiedades la de cuenta

![](media/image1.png){width="4.830580708661417in"
height="1.4298950131233596in"}

Actualizar todos los datos de contacto en Contact information y
Alternate Contacts![](media/image2.png){width="4.735658355205599in"
height="2.748467847769029in"}

Dentro de Payments methods añadir el método de pago preferido

![](media/image3.png){width="4.743944663167104in"
height="2.018543307086614in"}

En el caso de no poder añadir un método de pago se debe enviar un correo
al Account Manager y Solution arquitect desde la cuenta root o una de
las cuentas alternativas de contacto con la siguiente información:

I request a change in billing with the following details:

- AWS Account ID:

- Company Name:

- Contact Name:

- Contact Email:

- Address:

- City:

- State or Province:

- Zip:

- Country:

- Contact Phone:

Nota: Los datos se puede sacar de la cuenta management nueva

## Dejar la organización actual

Dentro del servicio de Organizations comprobamos que los datos son
correctos y hacemos click en Leave this Organization

![](media/image4.png){width="4.685317147856518in"
height="2.4517399387576555in"}

Si los datos de facturación no son correctos no aparecerá una pantalla
para completarlos

![](media/image5.png){width="3.1831977252843395in"
height="2.058844050743657in"}

## Invitar a la cuenta a la nueva organización

Acceder a la cuenta master de la nueva organización e ir al servicio de
organizations.

Hacemos click en Add an AWS Account

![](media/image6.png){width="6.263888888888889in" height="2.1in"}

Marcamos la opción Invite an existing AWS Account donde podremos poner
el ID de la cuenta que vamos a invitar.

Enviamos la invitación

![](media/image7.png){width="4.774356955380577in"
height="3.2594783464566928in"}

## Aceptar la invitación de la nueva organización

Accedemos a la cuenta con el usuario root y vamos al servicio de
organizations.

![](media/image8.png){width="5.247188320209974in"
height="0.8551410761154855in"}

Nos aparecerá que tenemos una invitación.

![](media/image9.png){width="4.687861986001749in"
height="2.219718941382327in"}

## Comprobación

En la cuenta maestra de la nueva organización, en el servicio
Organizations podemos ver la nueva cuenta y la fecha en la que se ha
unido

# Inscribir la cuenta a Control Tower

## Requisitos previos

### Comprobar que existe el rol AWSControlTowerExecution.

Si no existe se debe crear a mano:

- Dentro del servicio de IAM Elija Crear rol.\
  Cuando se le pida que seleccione para qué servicio es el rol,
  seleccione EC2y elige Next: Permissions.

- Cuando se le pida que adjunte políticas, elija AdministratorAccess y
  Elija Next

- Omita esta pantalla por ahora seleccionandoNext: Review

- En la página Review (Revisar), en Nombre poner:
  **AWSControlTowerExecution** y Elija (Crear rol).

- Vaya al rol que acaba de crear.

- Bajo Relaciones de confianza, elige Modificar relación de confianza.

- Copie el ejemplo de código que se muestra aquí y péguelo en el
  documento de política.

- Sustitución de la cadena Management Account ID con el ID de cuenta de
  administración real de su cuenta de administración. Esta es la
  política para pegar:

{

\"Version\": \"2012-10-17\",

\"Statement\": \[

{

\"Effect\": \"Allow\",

\"Principal\": {

\"AWS\": \"arn:aws:iam::Management Account ID:root\"

},

\"Action\": \"sts:AssumeRole\",

\"Condition\": {}

}

\]

}

### Eliminar o modificar cualquierAWS Configregistrador de configuración o canal de entrega

Se debe realizar desde CLI o CloudShell en cada una de las regiones:

**Comandos de visualización:**

- aws configservice describe-delivery-channels

- aws configservice describe-delivery-channel-status

- aws configservice describe-configuration-recorders

- The normal response is something like \"name\": \"default\"

**Comandos de eliminación:**

- aws configservice stop-configuration-recorder
  \--configuration-recorder-name NAME-FROM-DESCRIBE-OUTPUT

- aws configservice delete-delivery-channel
  \--delivery-channel-name NAME-FROM-DESCRIBE-OUTPUT

- aws configservice delete-configuration-recorder
  \--configuration-recorder-name NAME-FROM-DESCRIBE-OUTPUT

# Tipos de migración

## Cuenta en Irlanda no conectada

- Unirla a la organización

- Modificar el rol AWSControlTowerExecution

- Inscripción a control tower

- (Opcional) Añadir la cuenta a AFT sin account customization pero si se
  aplicarán los global customization.

## Cuenta en Irlanda conectada

- Unirla a la organización

- Modificar el rol AWSControlTowerExecution

- Inscripción a control tower

- (Opcional) Añadir la cuenta a AFT sin account customization pero si se
  aplicarán los global customization.

- Networking:

  - Opción 1:

    - Dejar VPN en la propia cuenta para la conectividad con on premises

  - Opción 2:

    - En la cuenta de networking crear un transit Gateway en la región
      de Irlanda

    - Hacer peering entre a los tgw de Irlanda y España

    - En la cuenta migrada hacer el attachment con el tgw y configurar
      las rutas necesarias

## Cuenta en España no conectada

- Unirla a la organización

- Modificar el rol AWSControlTowerExecution

- Inscripción a control tower

- (Opcional) Añadir la cuenta a AFT sin account customization pero si se
  aplicarán los global customization.

## Cuenta en España conectada

- Unirla a la organización

- Modificar el rol AWSControlTowerExecution

- Inscripción a control tower

- (Opcional) Añadir la cuenta a AFT sin account customization pero si se
  aplicarán los global customization.

- Networking:

  - En la cuenta migrada hacer el attachment con el tgw y configurar las
    rutas necesarias
