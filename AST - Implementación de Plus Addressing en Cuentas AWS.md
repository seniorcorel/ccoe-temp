**Implementación de Plus Addressing en la Creación de Cuentas AWS**

CCoE

Ficha de control documental

+---------------------------------------------------------------------------------------------+
| Información del documento                                                                   |
+=====================================+=======================================================+
| **Versión**                         | 1.0                                                   |
+-------------------------------------+-------------------------------------------------------+
| **Clasificación**                   | Uso Interno                                           |
+-------------------------------------+-------------------------------------------------------+
| **Autor/es**                        | CCoE                                                  |
+-------------------------------------+-------------------------------------------------------+

+-----------------------------------------------------------------------------------------------+
| Registro de cambios                                                                           |
+:==================:+:==================:+:==================:+:==============================:+
| **Versión**        | **Fecha**          | **Autor**          | **Descripción**                |
+--------------------+--------------------+--------------------+--------------------------------+
| 1.0                | 02/04/2025         | CCoE               | Primera versión del documento  |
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

1\. Resumen Ejecutivo [4](#resumen-ejecutivo)

2\. Plus Addressing [5](#plus-addressing)

2.1. Objetivo [5](#objetivo)

2.2. Descripción de la Solución [5](#descripción-de-la-solución)

2.2.1. Listas de distribución [6](#listas-de-distribución)

2.2.2. Beneficios [6](#beneficios)

2.2.3. Implementación [6](#implementación)

2.2.4. Nomenclatura [7](#nomenclatura)

3\. Apéndice A: Glosario de Términos
[8](#apéndice-a-glosario-de-términos)

4\. Apéndice B: Referencias [9](#apéndice-b-referencias)

# Resumen Ejecutivo

> En el marco de la optimización de la administración de cuentas en AWS
> del Gobierno de Aragón, se propone la utilización de la funcionalidad
> de **plus addressing**, una característica nativa de Microsoft 365 que
> permite generar variaciones de una dirección de correo electrónico sin
> la necesidad de crear cuentas adicionales.

# Plus Addressing

## Objetivo

Implementar plus addressing para simplificar la gestión de cuentas AWS
del Gobierno de Aragón, reduciendo la creación de direcciones de correo
electrónico individuales y mejorando la organización y control de
accesos.

## Descripción de la Solución

El plus addressing permite agregar un identificador a una dirección de
correo electrónico principal, permitiendo la creación de direcciones
únicas por cuenta de AWS sin necesidad de configurar nuevos buzones.
Ejemplo:

Dirección principal:

- **usuario@aragon.es**

Variaciones:

- **usuario+account1@ aragon.es**

- **usuario+account2@ aragon.es**

Estos correos siguen siendo recibidos en la misma bandeja de entrada
(usuario@empresa.com), lo que facilita la organización y el filtrado de
notificaciones.

### Listas de distribución

Esta funcionalidad también se puede habilitar para listas de
distribución, permitiendo una mejor organización y filtrado de correos
en grupos de usuarios. Se propone el uso de una lista de distribución a
la cual se aplique el plus addressing, de esta manera todos los
integrantes de dicha lista de distribución recibirán mails asociados a
todas las cuentas de AWS en un único punto.

Ejemplo:

- **ccoe@aragon.es**

Variaciones:

- **ccoe+account1@aragon.es**

- **ccoe+account2@aragon.es**

### Beneficios

Los principales beneficios del uso de plus addressing:

- Eficiencia en la gestión de cuentas: Elimina la necesidad de solicitar
  nuevas cuentas de correo para cada cuenta de AWS, lo que puede
  ralentizar el proceso.

- Mayor control: Facilita la gestión de correos informativos de AWS
  recibidos en las cuentas. Estos correos pueden ser alertas de nuevas
  funcionalidades, alertas de seguridad, fin de mantenimiento de
  servicios/productos, etc.

### Implementación

La funcionalidad de plus addressing está habilitada por defecto M365. En
las pruebas realizadas, se comprueba que la funcionalidad está activa
para los buzones de los integrantes de CCoE.

Se puede comprobar también el estado de la funcionalidad de la siguiente
manera:

- Acceder a <https://admin.exchange.microsoft.com/>

- Acceder a Settings 🡪 Mail Flow

- Verificar el estado de plus addressing

### Nomenclatura

Se sugiere seguir la nomenclatura elegida para las cuentas de AWS en la
nueva organización, y utilizar el nombre de la cuenta como alias.
Ejemplo:

- Cuenta: **DevOps**

- Mail: **ccoe+devops@arangon.es**

Si el nombre de la cuenta es compuesto, se puede hacer uso de guion
medio o bajo, o puntos para la separación de palabras. Ejemplo:

- Cuenta: **AST AWS SIBA**

- Opciones:

  - **ccoe+ast-aws-siba@aragon.es**

  - **ccoe+ast.aws.siba@aragon.es**

  - **ccoe+ast_aws_siba@aragon.es**

Se sugiere elegir una opción y utilizar la misma para todas las cuentas
de AWS.

# Apéndice A: Glosario de Términos

# Apéndice B: Referencias

- [Obtain Email Addresses for New AWS
  Accounts](https://getstarted.awsworkshop.io/01-up-front-tasks/04-address-prereqs/02-obtain-email-addresses.html#use-of--style-email-addresses)

- [Plus Addressing in
  M365](https://learn.microsoft.com/en-us/exchange/recipients-in-exchange-online/plus-addressing-in-exchange-online)
