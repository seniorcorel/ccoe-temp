**Auditoría cuenta AST.Produccion (ID: 917975677143)**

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
| 1.0                | 18/12/2025         | David Madorran     | Primera versión del documento  |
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

2.1. Supuestos errores en el funcionamiento
[5](#supuestos-errores-en-el-funcionamiento)

3\. Acceso a la cuenta [6](#acceso-a-la-cuenta)

3.1. IAM Identity Center [6](#iam-identity-center)

3.2. IAM [6](#iam)

4\. Análisis de los gastos (últimos tres meses)
[7](#análisis-de-los-gastos-últimos-tres-meses)

4.1. Observaciones iniciales [8](#observaciones-iniciales)

5\. Análisis de Workspaces [9](#análisis-de-workspaces)

5.1. Desglose de los gastos [9](#desglose-de-los-gastos)

5.2. Análisis de uso [10](#análisis-de-uso)

6\. Análisis de RDS [11](#análisis-de-rds)

6.1. Desglose de los gastos [11](#desglose-de-los-gastos-1)

6.2. Extended Support [11](#extended-support)

6.3. Análisis de uso [12](#análisis-de-uso-1)

7\. Sugerencias de reducción de gastos
[13](#sugerencias-de-reducción-de-gastos)

8\. Conclusiones [14](#conclusiones)

# Introducción

> Este documento contiene los resultados de la auditoría realizada sobre
> la cuenta de AWS "AST.Produccion" con ID 917975677143. Dicha auditoría
> ha sido orientada hacia realizar un análisis de los costes y el uso de
> los componentes en el interior de esta, con el objetivo de identificar
> posibles puntos en los que reducir los gastos generados.
>
> Todos los datos tratados en esta auditoría han sido recopilados y
> ordenados en un documento tipo Excel de nombre "Análisis AST
> Produccion" que habrá sido entregado en conjunto a este documento.

# Servicios y recursos activos

A día 18 de diciembre de 2025, se han detectado que existen los
siguientes recursos y servicios en la cuenta "AST.Produccion" con ID
917975677143.

- 73 Personal Workspaces en la región de Frankfurt y 4 en la región de
  Irlanda.

- Una base de datos RDS de Mysql versión 5.7.44 en la región de
  Frankfurt dedicada a almacenar datos referentes al acceso a los
  Workspaces.

- 8 Lambdas en la región de Frankfurt dedicadas al generar los datos que
  se almacenarán en la instancia RDS.

- 2 S3 Buckets en la región de Frankfurt vacíos.

- Una VPN usada para acceder a los workspaces compuesta por 2 Customer
  Gateways en Frankfurt, 2 en Irlanda y 2 Virtual Private gateways en
  ambas regiones.

- Un NAT Gateway en la región de Irlanda.

- El servicio de QuickSight utilizado para supervisar el funcionamiento
  de la cuenta.

- Otros servicios y recursos necesarios para el funcionamiento de la
  cuenta en el interior de la Landing Zone, como el servicio de Security
  Hub.

## Supuestos errores en el funcionamiento

Durante el análisis del funcionamiento y uso de los diferentes recursos
en la cuenta, se han detectado ciertas irregularidades que podrían ser
debidas a un funcionamiento incorrecto de los procesos que se llevan a
cabo.

1.  Existen 2 S3 Buckets (registros-logs-trails y test-proxy-bk-logs)
    creados en 2020 y 2021 respectivamente que en el momento de la
    auditoría no contienen ningún objeto en su interior.

2.  Realizando un análisis de los datos almacenados en el interior de la
    base de datos (con el objetivo de obtener datos de uso de los
    Workspaces), se ha detectado que, de todas las entradas, la más
    reciente es del día 8 de septiembre del año pasado (2024).

3.  Ya que supuestamente la base de datos no ha recibido datos en un
    tiempo considerable y que las lambdas siguen ejecutándose (la lambda
    save-workspaces-status-records-to-rds se ejecuta cada hora), ha
    debido de ocurrir algún tipo de desconfiguración que ha provocado
    que no se guarde ningún dato en la base de datos.

# Acceso a la cuenta

## IAM Identity Center

A través de los permisos asignados por Identity Center, solamente tienen
acceso a la cuenta los grupos destinados a usuarios, como
"AWS-Full-Admins" y "APSER-Admin".

## IAM

En la cuenta de AST.Produccion existen 3 usuarios IAM creados:

- [qsuser]{.underline}: Usuario con permisos completos sobre el servicio
  de QuickSight y cuya última actividad ha sido aproximadamente hace 650
  días.

- [soporte@apser.es]{.underline}: Usuario con acceso limitado sobre el
  servicio de Workspaces cuya última actividad ha sido aproximadamente
  hace 480 días.

- [test-proxy-bk]{.underline}: Usuario con control completo sobre el
  servicio de S3 que accede a diario. La única acción que realiza es
  "List Buckets" con un patrón irregular (en la imagen a continuación se
  puede apreciar este dato). La única información que se puede deducir
  es que fue creado para testear algo en conjunto con el bucket S3
  test-proxy-bk-logs y que esta prueba no fue desactivada tras su
  finalización.

> ![Interfaz de usuario gráfica, Texto, Aplicación, Correo electrónico
> El contenido generado por IA puede ser
> incorrecto.](media/image1.png){width="6.299305555555556in"
> height="2.4819444444444443in"}

# Análisis de los gastos (últimos tres meses)

Se han extraído todos los gastos (sin tasas) agrupados por servicio que
superan los 2\$ al mes de los meses Octubre, Noviembre y Diciembre
(hasta el día 16/12/2025).

  --------------------------------------------------------------------------------------------------------------------
  **Octubre**                                                                                             
  -------------- ---------------- --------------- --------- --------------- ---------------- ------------ ------------
                                                                                                          

  **Servicio**   **WorkSpaces**   **Relational    **VPC**   **EC2-Other**   **QuickSight**   **Security   **Total**
                                  Database                                                   Hub**        
                                  Service**                                                               

  **Total del    \$ 989,54        \$ 214,17       \$ 186,11 \$ 71,42        \$ 7,29          \$ 3,81      \$1.473,63
  servicio**                                                                                              
  --------------------------------------------------------------------------------------------------------------------

  -------------------------------------------------------------------------------------------------------------------
  **Noviembre**                                                                                           
  --------------- ---------------- -------------- --------- --------------- ---------------- ------------ -----------
                                                                                                          

  **Servicio**    **WorkSpaces**   **Relational   **VPC**   **EC2-Other**   **QuickSight**   **Security   **Total**
                                   Database                                                  Hub**        
                                   Service**                                                              

  **Total del     \$ 1.013,80      \$ 207,36      \$ 180,60 \$ 69,12        \$ 7,29          \$ 3,74      \$ 1.482,99
  servicio**                                                                                              
  -------------------------------------------------------------------------------------------------------------------

  ------------------------------------------------------------------------------------------------------------------
  **Diciembre                                                                                            
  hasta el                                                                                               
  16/12**                                                                                                
  -------------- ---------------- -------------- --------- --------------- ---------------- ------------ -----------
                                                                                                         

  **Servicio**   **WorkSpaces**   **Relational   **VPC**   **EC2-Other**   **QuickSight**   **Security   **Total**
                                  Database                                                  Hub**        
                                  Service**                                                              

  **Total del    \$ 903,22        \$ 116,54      \$ 101,25 \$ 38,88        \$ 5,71          \$ 2,26      \$ 1.168,46
  servicio**                                                                                             
  ------------------------------------------------------------------------------------------------------------------

Ya que las tendencias y proporciones de los gastos se mantienen
regulares entre los meses, durante el resto del documento, los datos
utilizados serán siempre pertenecientes al mes de Noviembre ya que es el
mes completo más reciente.

## Observaciones iniciales

En orden, los servicios que generan los mayores gastos notables cada mes
son:

- **Workspaces**: Debido a que el gasto generado es considerablemente
  mayor comparado con el resto de los servicios, se le ha dedicado un
  apartado individual en este documento.

- **RDS**: Debido a que el gasto generado es considerablemente mayor
  comparado con el resto de los servicios, se le ha dedicado un apartado
  individual en este documento.

- **VPC**: Observando los gastos que hay en el documento Excel, los
  gastos generados día a día se mantienen constantes, esto es debido a
  que los gastos bajo el servicio VPC son debidos a tener activos pero
  con uso mínimo los siguientes componentes. Cuatro "Customer Gateways"
  relacionados con el servicio de VPN y cinco VPC endpoints repartidos
  entre las regiones de Frankfurt e Irlanda. Estos servicios son
  necesarios para el funcionamiento de los workspaces desplegados en la
  cuenta y debido a una falta de una descripción concreta de la
  infraestructura interna resulta difícil precisar alguna manera de
  reducir los gastos, ya que el uso de estos componentes ya está al
  mínimo y una reducción de los costos solo se conseguiría retirando
  recursos, los cuales no podemos valorar actualmente su necesidad y
  dependencias con el resto de la infraestructura.

- **EC2-Other**: Observando los gastos que hay en el documento Excel,
  los gastos generados día a día se mantienen constantes, esto es debido
  a que los gastos bajo el servicio EC2-Other son debidos a tener activo
  constantemente un NAT Gateway. Similarmente con los gastos de los
  servicios relacionados con VPC, sus gastos por uso ya se encuentran en
  un estado mínimo, pero en este caso no sería posible bajar los gastos
  mediante reducción de recursos ya que solamente hay un NAT Gateway.

- **QuickSight**: Utilizado para supervisar el funcionamiento de la
  cuenta mediante dashboards. Su única función es proporcionar una más
  fácil supervisión de lo que ocurre en los procesos de la cuenta. En
  este momento no tenemos conocimiento de que se haga uso de dicho
  servicio actualmente.

- **Security Hub**: Este servicio forma parte de aquellos necesarios
  para el correcto funcionamiento de la Landing Zone.

# Análisis de Workspaces

En el momento de redacción de este documento existen 73 Workspaces en la
región de Frankfurt y 4 en la región de Irlanda. Debido a que la mayoría
de Workspaces se encuentran en la región de Frankurt, el siguiente
análisis será realizado sobre los datos de esta región, aunque las
conclusiones también pueden ser aplicadas sobre la región de Irlanda.

## Desglose de los gastos

Los gastos pueden ser de dos tipos, gastos por usuario que usa los
recursos y gastos por el uso que reciben dichos recursos:

  ---------------------------------------------------------------------
  Por usuario                                             
  --------------------- ----------- --------- ----------- -------------
                        Coste por   Octubre   Noviembre   Diciembre\*
                        mes                               

  Instancia 2vCPU y 4GB \$ 9,00     \$ 9,00   \$ 9,00     \$ 9,00

  Instancia 1vCPU y 2GB \$ 9,00     \$ 666,00 \$ 662,51   \$ 648,00
  ---------------------------------------------------------------------

  : \* Los datos de diciembre son hasta el día 16/12

  ----------------------------------------------------------------
  Por uso                                            
  ---------------- ----------- --------- ----------- -------------
                   Coste por   Octubre   Noviembre   Diciembre\*
                   hora                              

  Instancia 2vCPU  \$ 0,34     \$ 0,34   \$ 0,34     \$ -
  y 4GB                                              

  Instancia 1vCPU  \$ 0,25     \$ 272,75 \$ 300,50   \$ 205,00
  y 2GB                                              
  ----------------------------------------------------------------

Gracias a los datos aportados por los costes podemos extraer cierta
información como el número de usuarios que cada instancia tiene, el
número total de horas de uso que ha recibido cada tipo de instancia y la
media de horas de uso que ha tenido cada usuario en cada mes.

Para observar cómo han sido obtenidos estos datos hay que consultar el
documento Excel que habrá sido entregado en conjunto a este documento.

## Análisis de uso

Partiendo de los datos del apartado anterior y usando como ejemplo el
mes de diciembre, se pueden deducir los siguientes datos de uso:

- Solo hay un usuario de tipo de instancia de 2 vCPUs.

- Al saber que como mínimo AWS cobra 1 hora de uso por instancia, aunque
  no haya recibido uso, este anterior usuario y aquellos que disponen de
  workspace y no lo usan generar un mínimo de una hora de gastos por
  mes.

- Usando el número de Workspaces y que hay uno por usuario, podemos
  calcular la media de horas que usa cada usuario los Workspaces al mes.
  En el caso de noviembre la media es aproximadamente 16 horas al mes.
  Esto sugiere que hay un gran número de usuarios que no utilizan el
  servicio y provocan que la media de horas de utilización disminuya
  considerablemente.

Por otra parte, utilizando consultas sobre los logs de AWS hemos
conseguido extraer datos de utilización (Hoja "Datos de uso" en el
Excel) sobre los Workspaces:

De 72 usuarios obtenidos, 24 usuarios no se han conectado en los últimos
365 días, 21 se han conectado en el último mes y 16 en la última semana.
Usando los datos de diciembre, podemos sacar los siguientes datos de
uso:

  ---------------------------------------------------------
                                     Usuarios      Usuarios
                                    inactivos       activos
  --------------------------- --------------- -------------
                                           52            21

  Horas de uso                             52           768

  Media de horas por usuario                1   36,57142857

  Porcentaje de horas sobre                6%           94%
  el total                                    

  Porcentaje de usuarios                  71%           29%
  sobre el total                              

  Gasto generado por tipo de        \$ 461,59     \$ 186,41
  usuario                                     
  ---------------------------------------------------------

De esta manera obtenemos una media de uso más acertada de 36 horas y
media y que solamente el 29% de usuarios realizan un 94% de las horas
generadas.

Tomando un valor algo superior de el 35% de usuarios que son
medianamente activos y teniendo en cuenta que entre los gastos por
usuario y por uso, los generados por usuario son bastante mayores que
por uso, si se eliminasen los workspaces/usuarios que no reciben un uso
activo, podría pasar el gasto de 648\$ a 226,8\$ o a 186,41\$ si tomamos
el dato estimado del 29% de uso.

# Análisis de RDS

## Desglose de los gastos

Los gastos generados por RDS se pueden dividir en cuatro tipos, por GB
provisionados, por GB extras necesitados al mes, por horas que está
activa la instancia RDS y por horas por vCPUs que hay activos en
Extended Support.

  ----------------------------------------------------------------------
                      Coste por    Octubre     Noviembre   Diciembre\*
                      mes                                  
  ------------------- ------------ ----------- ----------- -------------
  \$ por GB           \$ 0,10      \$ 0,14     \$ 0,14     \$ 0,08
  adicionales                                              

  \$ por GB           \$ 0,14      \$ 2,74     \$ 2,74     \$ 1,51
  provisionados                                            

  \$ por hora de la   \$ 0,04      \$ 29,76    \$ 28,80    \$ 16,44
  instancia                                                

  \$ por hora por     \$ 0,12      \$ 181,54   \$ 175,68   \$ 100,28
  vCPU                                                     

  en Extended Support                                      
  ----------------------------------------------------------------------

  ------------------------------------------
                           \% Sobre el total
                                 (Noviembre)
  ------------------- ----------------------
  \$ por GB                               0%
  adicionales         

  \$ por GB                               1%
  provisionados       

  \$ por hora de la                      14%
  instancia           

  \$ por hora por                        85%
  vCPU                

  en Extended Support 
  ------------------------------------------

## Extended Support

En el anterior apartado se puede apreciar que el 85% de los gastos
generados por RDS es por Extended Support. Esto es por el hecho que la
versión de MySQL que tiene la base de datos es suficientemente antigua
(5.7.44) que AWS la ha puesto en la categoría de [Extended
Support](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/MySQL.Concepts.VersionMgmt.html#MySQL.Concepts.VersionMgmt.ReleaseCalendar).
Cuando la base de datos se encuentra en esta categoría, incurre unos
gastos mayores. Adicionalmente en Marzo de 2026, la base de datos pasará
a la siguiente categoría de Extended Support, que incurrirá gastos aún
más elevados:

  -----------------------------------------------------
  Coste del extended    Por hora   Total en un   Subida
  support                                  mes 
  --------------------- -------- ------------- --------
  a partir de Marzo de     0,244        363,08     200%
  2026                                         

  -----------------------------------------------------

## Análisis de uso

Como ya se ha tratado en otras partes del documento, actualmente en la
base de datos, el dato más reciente es del día 8 de septiembre de 2024.
Debido a que no se han reportado problemas con el uso de los servicios
de Workspaces, un estudio de la estructura interior de la base de datos
y haciendo uso de la información que ha sido aportada, podemos llegar a
la conclusión que los datos que se almacenan en esta base de datos no
poseen gran importancia en el funcionamiento de los Workspaces y que
tienen un carácter de registro del uso de estos.

# Sugerencias de reducción de gastos

(Pendiente de redacción)

# Conclusiones

(Pendiente de redacción)
