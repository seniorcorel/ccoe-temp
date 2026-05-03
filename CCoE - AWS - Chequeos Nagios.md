**Chequeos Nagios en AWS**

CCoE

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
| 1.0                | 05/12/2025         | Rubén Tejada       | Primera versión del documento  |
|                    |                    | González           |                                |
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

1.1. Premisas [4](#premisas)

1.2. Conclusion [4](#conclusion)

2\. Chequeos útiles (ejemplos) [5](#chequeos-útiles-ejemplos)

2.1. Chequeos ECS [5](#chequeos-ecs)

2.2. Chequeos ALB [6](#chequeos-alb)

2.3. RDS [8](#rds)

3\. Costes [9](#costes)

3.1. Nagios local vs Nagios en AWS [9](#nagios-local-vs-nagios-en-aws)

3.1.1. Costes [9](#costes-1)

# Introducción

## Premisas

1.  En AWS todas las métricas de los servicios se almacenan de forma
    centralizada en la cuenta "monitoring"

2.  Desde monitoring AST nos indican que utilizan el script
    "check_cloudwatch" de Nagios para consultar las métricas de los
    servicios y poder comprobar el estado de estos.\
    \
    Este script utiliza internamente el comando de cli "aws cloudwatch
    get-metric-statistics".

3.  El comando "aws cloudwatch get-metric-statistics" no es capaz de
    consultar las métricas centralizadas ya que no permite indicar el ID
    de la cuenta de origen, requisito necesario para realizar la
    consulta.

4.  Para poder recuperar las métricas en la cuenta hay que utilizar el
    comando más moderno "aws cloudwatch get-metric-data"

## Conclusion

1.  No es viable el lanzar consultas de manera individual a cada una de
    las cuentas ya que habría que administrar permisos, hacer login
    previo por cada chequeo, etc.

2.  Desconocemos si hay algun script de nagios que utilice internamente
    el comando "cloudwatch get-metric-data"

# Chequeos útiles (ejemplos)

## Chequeos ECS 

Se necesita conocer: AccountID, ClusterName y ServiceName.

1.  Número máximo de tareas en ejecución (RunningTaskCount)

aws cloudwatch get-metric-data \\

\--metric-data-queries \'\[

{

\"Id\": \"maximo\",

\"MetricStat\": {

\"Metric\": {

\"Namespace\": \"ECS/ContainerInsights\",

\"MetricName\": \"**[RunningTaskCount]{.mark}**\",

\"Dimensions\": \[

{\"Name\": \"ServiceName\", \"Value\": \"grafana-service\"},

{\"Name\": \"ClusterName\", \"Value\":
\"iaa-aecua-pre-spn-ecs-iaa-aecua\"}

\]

},

\"Period\": 300,

\"Stat\": \"Maximum\"

},

\"AccountId\": \"056200464281\",

\"ReturnData\": true

}

\]\' \\

\--start-time \$START_TIME \\

\--end-time \$END_TIME \\

\--region eu-south-2 \\

\--query \'MetricDataResults\[0\].Values \| max(@)\'

**[1.0]{.mark}**

2.  Uso medio de recursos de CPU.

aws cloudwatch get-metric-data \\

\--metric-data-queries \'\[{

\"Id\": \"cpu\",

\"MetricStat\": {

\"Metric\": {

\"Namespace\": \"ECS/ContainerInsights\",

\"MetricName\": \"**[CpuUtilized]{.mark}**\",

\"Dimensions\": \[

{\"Name\": \"ServiceName\", \"Value\": \"grafana-service\"},

{\"Name\": \"ClusterName\", \"Value\":
\"iaa-aecua-pre-spn-ecs-iaa-aecua\"}

\]

},

\"Period\": 300,

\"Stat\": \"Average\"

},

\"AccountId\": \"056200464281\",

\"ReturnData\": true

}\]\' \\

\--start-time \$START_TIME \\

\--end-time \$END_TIME \\

\--region eu-south-2 \\

\--output json \| \\

jq \'\[.MetricDataResults\[0\].Values\[\]\] \| add / length \| round\'

[15]{.mark}

3.  Uso de RAM.

aws cloudwatch get-metric-data \\

\--metric-data-queries \'\[{

\"Id\": \"mem_pct\",

\"MetricStat\": {

\"Metric\": {

\"Namespace\": \"ECS/ContainerInsights\",

\"MetricName\": \"**[MemoryUtilized]{.mark}**\",

\"Dimensions\": \[

{\"Name\": \"ServiceName\", \"Value\": \"grafana-service\"},

{\"Name\": \"ClusterName\", \"Value\":
\"iaa-aecua-pre-spn-ecs-iaa-aecua\"}

\]

},

\"Period\": 300,

\"Stat\": \"Average\"

},

\"AccountId\": \"056200464281\",

\"ReturnData\": true

}\]\' \\

\--start-time \$START_TIME \\

\--end-time \$END_TIME \\

\--region eu-south-2 \\

\--output json \| \\

jq \'(\[.MetricDataResults\[0\].Values\[\]\] \| add / length) \* 100 \|
round / 100\'

[157.3]{.mark}

## Chequeos ALB

1.  Máximo de conexiones activas.

aws cloudwatch get-metric-data \\

\--metric-data-queries \'\[{

\"Id\": \"misc\",

\"MetricStat\": {

\"Metric\": {

\"Namespace\": \"AWS/ApplicationELB\",

\"MetricName\": \"ActiveConnectionCount\",

\"Dimensions\": \[

{\"Name\": \"LoadBalancer\", \"Value\":
\"app/iaa-aecua-pre-spn-alb/ab158ac7cc6ae1be\"}

\]

},

\"Period\": 300,

\"Stat\": \"Sum\"

},

\"AccountId\": \"056200464281\",

\"ReturnData\": true

}\]\' \\

\--start-time \$START_TIME \\

\--end-time \$END_TIME \\

\--region eu-south-2 \\

\--output json

{

\"MetricDataResults\": \[

{

\"Id\": \"misc\",

\"Label\": \"ActiveConnectionCount\",

\"Timestamps\": \[

\"2025-12-05T09:29:00+00:00\"

\],

\"Values\": \[

5.0

\],

\"StatusCode\": \"Complete\"

}

\],

\"Messages\": \[\]

}

2.  Code 2XX count

aws cloudwatch get-metric-data \\

\--metric-data-queries \'\[{

\"Id\": \"misc\",

\"MetricStat\": {

\"Metric\": {

\"Namespace\": \"AWS/ApplicationELB\",

\"MetricName\": \"HTTPCode_Target_2XX_Count\",

\"Dimensions\": \[

{\"Name\": \"LoadBalancer\", \"Value\":
\"app/iaa-aecua-pre-spn-alb/ab158ac7cc6ae1be\"}

\]

},

\"Period\": 300,

\"Stat\": \"Sum\"

},

\"AccountId\": \"056200464281\",

\"ReturnData\": true

}\]\' \\

\--start-time \$START_TIME \\

\--end-time \$END_TIME \\

\--region eu-south-2 \\

\--output text

METRICDATARESULTS misc HTTPCode_Target_2XX_Count Complete

TIMESTAMPS 2025-12-05T09:29:00+00:00

VALUES 3.0

## RDS 

1.  Conexiones activas

aws cloudwatch get-metric-data \\

\--metric-data-queries \'\[{

\"Id\": \"misc\",

\"MetricStat\": {

\"Metric\": {

\"Namespace\": \"AWS/RDS\",

\"MetricName\": \"DatabaseConnections\",

\"Dimensions\": \[

{\"Name\": \"DatabaseClass\", \"Value\": \"db.serverless\"}

\]

},

\"Period\": 300,

\"Stat\": \"Sum\"

},

\"AccountId\": \"850444357201\",

\"ReturnData\": true

}\]\' \\

\--start-time \$START_TIME \\

\--end-time \$END_TIME \\

\--region eu-south-2 \\

\--output text

METRICDATARESULTS misc DatabaseConnections Complete

TIMESTAMPS 2025-12-05T09:29:00+00:00

VALUES 110.0

# Costes

**Tráfico**\
Tomando como referencia una petición de 10KB, en un 1GB de transferencia
podrían procesarse 100.000 peticiones. Los costes de esta transferencia
varían dependiendo de cómo se vayan a consultar el API (por internet, de
manera privada, a través de un EC2 intermedio)

**Invocaciones**\
Cada llamada a GetMetricData permite recuperar hasta 500 métricas
diferentes en una sola solicitud, con un límite de hasta 108.000 puntos.

El coste es de 0,01 USD por cada 1000 métricas recuperada (si no supera
los 108.000 puntos).

**Ejemplo:**

- Servicio X con una métrica cada 60 segundos (1440 muestras/día)

- Chequeo nagios cada 5 minutos

- Nº de consultas al día: 288 (12 por hora, 24 horas al día)

- Número de métricas solicitadas: 288

- Coste total 1 día: 288 \* 0,01 / 1000 = 0,00288 USD/día

- Coste total 1 mes (30 dias): 0,0864 USD/mes

## Nagios local vs Nagios en AWS

### Costes

El precio por consulta a cloudwatch es el mismo independientemente de si
se hace desde dentro de la infraestructura en AWS o de si se hace desde
el exterior.

Hay 3 opciones de atacar a la API:

- Opcion1: Nagios ataca a la API de AWS por internet.

  - Sin infraestructura adicional necesaria.

  - Tráfico de salida por a internet egress

- Opción 2: Nagios ataca la API de AWS por DirectConnect.

  - Necesario private endpoint en la nube

  - Trafico entrante/saliente (DX, TWG, Firewall, Endpoint)

- Opción 3: Instancia Nagios en AWS

  - Necesario endpoint en la nube

  - Necesario EC2 en la nube

  - Tráfico entrante/saliente de AWS

  - Tráfico EC2 a private endpoint

Aproximadamente, teniendo la cuenta de 10 KB por petición, en cada GB se
podrían procesar 100.000 peticiones.

Una tabla aproximada de costes para varios volúmenes de datos:

  -------------------------------------------------------------
  Volumen total     a\)        b\) DX directo  c\) DX + EC2
  procesado         Internet   privado         intermedio
  ----------------- ---------- --------------- ----------------
  2 GB (1+1)        \$0.09     \$7.55          \$15.91

  20 GB (10+10)     \$0.90     \$9.80          \$18.82

  100 GB (50+50)    \$4.50     \$32.30         \$42.62

  200 GB (100+100)  \$9.00     \$57.30         \$71.62
  -------------------------------------------------------------

**Detalles técnicos:**

Opción 1: Sin infraestructura adicional. Autenticación desde fuera de
AWS (registrar App en entraID)

Opción 2: Es necesario un private endpoint. Autenticación desde fuera de
AWS (registrar App en EntraID). Aumentan los costes por pasar el tráfico
por infraestructura privada (FW, TGW, etc).

Opción 3: Es necesario un private endpoint y un ec2. Autenticación más
sencilla (roles en AWS). Aumentan costes de infraestructura y por
tráfico.
