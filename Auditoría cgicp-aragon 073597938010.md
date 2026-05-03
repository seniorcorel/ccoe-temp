**Auditoría cuenta cgipc-aragon (ID: 073597938010)**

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
| 1.0                | 29/12/2025         | David Madorrán     | Primera versión del documento  |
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

2\. Servicios y recursos activos [5](#servicios-y-recursos-activos)

3\. Acceso a la cuenta [6](#acceso-a-la-cuenta)

3.1. IAM Identity Center [6](#iam-identity-center)

3.2. IAM [6](#iam)

4\. Análisis de los gastos (últimos tres meses)
[7](#análisis-de-los-gastos-últimos-tres-meses)

4.1. Observaciones iniciales [8](#observaciones-iniciales)

5\. Análisis de uso [9](#análisis-de-uso)

5.1. QuickSight [9](#quicksight)

# Introducción

Este documento contiene los resultados de la auditoría realizada sobre
la cuenta de AWS "cgipc-aragon" con ID 073597938010. Dicha auditoría ha
sido orientada hacia realizar un análisis de los costes y el uso de los
componentes en el interior de esta, con el objetivo de identificar
posibles puntos en los que reducir los gastos generados.

Todos los datos tratados en esta auditoría han sido recopilados y
ordenados en un documento tipo Excel de nombre "Auditoría cgpic-aragon"
que habrá sido entregado en conjunto a este documento.

# Servicios y recursos activos

A día 29 de diciembre de 2025, se han detectado que existen los
siguientes recursos y servicios en la cuenta "cgipc-aragon" con ID
073597938010.

- Servicio de Quicksight con 27 usuarios, más 1 usuario adicional
  necesario para realizar la auditoría.

- Un bucket S3 de nombre "quicksight-cgipc" que es utilizado para subir
  archivos y datos que se usan para generar los análisis y dashboards
  del servicio de Quicksight. Se siguen subiendo archivos en el último
  mes, aunque existen archivos con más de 4 años de antigüedad. En el
  documento Excel complementario hay datos adicionales de los archivos
  que hay en este bucket S3.

# Acceso a la cuenta

## IAM Identity Center

A través de los permisos asignados por Identity Center, solamente tienen
acceso a la cuenta los grupos destinados a usuarios, como
"AWS-Full-Admins" y "APSER-Admin".

## IAM

En la cuenta de cgipc-aragon existen 28 usuarios IAM creados:

Cgipc-aragon-quicksight, jpenren, qs_ccl, qs_cgipc... El resto de
usuarios corresponden con los usuarios de Quicksight de IAM, que están
listados en el documento Excel complementario.

# Análisis de los gastos (últimos tres meses)

Se han extraído todos los gastos (sin tasas) agrupados por servicio que
superan los 0.02\$ al mes de los meses Octubre, Noviembre y Diciembre
(hasta el día 29/12/2025)

  ------------------------------------------------------------------
  **Servicio**     **Octubre**   **Noviembre**   **Diciembre\***
  ---------------- ------------- --------------- -------------------
  **QuickSight**   \$ 165,00     \$ 165,00       \$ 138,87

  **Security Hub** \$ 6,41       \$ 6,27         \$ 5,49

  **CloudWatch**   \$ 5,21       \$ 5,20         \$ 3,39

  **Inspector**    \$ 0,31       \$ 0,30         \$ 0,26

  **S3**           \$ 0,21       \$ 0,21         \$ 0,18

  **GuardDuty**    \$ 0,16       \$ 0,15         \$ 0,14

  **Config**       \$ 0,14       \$ 0,02         \$ 0,10

  **Total costs**  \$ 177,46     \$ 177,19       \$ 148,43
  ------------------------------------------------------------------

  : Ya que las tendencias y proporciones de los gastos se mantienen
  regulares entre los meses, durante el resto del documento, los datos
  utilizados serán siempre pertenecientes al mes de Noviembre ya que es
  el mes completo más reciente.

## Observaciones iniciales

El único servicio con gastos notables que es independiente a aquellos
necesarios para que la cuenta forme parte de la Landing Zone (como
Security Hub o CloudWatch), es QuickSight.

Usando el desglose mes por mes de la consola y la calculadora de precios
de AWS, se puede determinar que el gasto generado por QuickSight se
puede dividir en dos tipos, por usuario aprovisionado de tipo reader y
por usuario tipo Author o Admin.

  ----------------------------------------------------------------
                          **Usuarios tipo **Coste por  **Total**
                                 Reader** mes**        
  ----------------- --------------------- ------------ -----------
  **Octubre**                          23 \$ 3,00      \$ 69,00

  **Noviembre**                        23 \$ 3,00      \$ 69,00

  **Diciembre**                        23 \$ 3,00      \$ 69,00

                                                       

                          **Usuarios tipo **Coste por  **Total**
                           Author/Admin** mes**        

  **Octubre**                           4 \$ 24,00     \$ 96,00

  **Noviembre**                         4 \$ 24,00     \$ 96,00

  **Diciembre\***                       5 \$ 24,00     \$ 120,00

                                                       

                       **Total Previsto**              

  **Octubre**                   \$ 165,00              

  **Noviembre**                 \$ 165,00              

  **Diciembre\***               \$ 189,00              
  ----------------------------------------------------------------

  : \*En diciembre figura un usuario de tipo Author/Admin adicional
  debido a que ha sido necesario habilitar un usuario para el CCoE para
  poder realizar la auditoría.

# Análisis de uso

El análisis de uso será centrado sobre el servicio de QuickSight y el
bucket S3 "quicksight-cgipc".

## QuickSight

En el interior del servicio de QuickSight existen 57 análisis, 34
dashboards, 47 datasets y 28 usuarios (27 hasta el momento de la
auditoría, ahora 1 extra necesario para realizarla).

Debido a que los costes de QuickSight solamente dependen de la cantidad
de usuarios existentes, se centrará el análisis en estos.

En el interior del documento Excel complementario se encuentran todos
los datos relevantes disponibles de los usuarios de este servicio.
Usando estos datos podemos determinar los siguientes hechos:

- Del total de 27 usuarios solamente 7 usuarios han tenido actividad en
  este año, de los cuales 2 son Autores o Administradores.

- En el último mes, diciembre, ha habido 3 usuarios activos, de los
  cuales 2 son Autores o Administradores.

- Al menos la mitad de los usuarios poseen una última fecha de último
  acceso del 06/06/2024 separados por minutos entre ellos, esto sugiere
  que fueron creados ese día y que desde la creación no se han
  utilizado.

Con esto se puede concluir que la cantidad de usuarios provisionados en
este servicio es mucho mayor al que realmente es utilizado. Si se
redujese la cantidad de usuarios a solamente los activos, los gastos se
rebajarían de la siguiente manera:

  ---------------------------------------------------------------------------------------
                           **Total   **Usuarios **Usuarios en **Gasto      **Gasto
                        Usuarios**    en 2025**   Diciembre** usuarios     usuarios
                                                              activos      activos
                                                              año**        diciembre**
  ------------------- ------------ ------------ ------------- ------------ --------------
  **Total**                     27            7             3 \$ 63,00     \$ 51,00

  **Autores/Admin**              4            2             2 \$ 48,00     \$ 48,00
  ---------------------------------------------------------------------------------------
