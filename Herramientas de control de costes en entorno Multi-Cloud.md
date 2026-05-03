**Herramientas de control de costes en entorno Multi-Cloud**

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
| 1.0                | DD/MM/AAAA         | David Madorrán     | Primera versión del documento  |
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

2\. Herramientas de AWS [5](#herramientas-de-aws)

2.1. Budgets [5](#budgets)

2.1.1. Costes asociados al servicio [5](#costes-asociados-al-servicio)

2.1.2. Estrategia de utilización [5](#estrategia-de-utilización)

2.1.2.1. Preproducción [5](#_Toc207278719)

2.1.2.2. Producción [6](#_Toc207278720)

2.2. Saving Plans [7](#saving-plans)

2.2.1. Compute Savings Plans [7](#compute-savings-plans)

2.2.2. Cúando y cómo aplicarlos [7](#_Toc207278723)

2.3. Reserved Instances [7](#reserved-instances)

2.3.1. RDS Reserved Instances [7](#rds-reserved-instances)

2.3.2. Recomendación de uso [7](#recomendación-de-uso-1)

2.4. Cost Optimization Hub [7](#cost-optimization-hub)

2.4.1. Costes asociados al servicio [8](#_Toc207278728)

2.5. Trusted Advisor [8](#_Toc207278729)

2.5.1. Costes asociados al servicio [8](#_Toc207278730)

2.6. Data Export/QuickSight [8](#_Toc207278731)

2.6.1. Costes asociados a los servicios [8](#_Toc207278732)

3\. Herramientas de Azure [9](#herramientas-de-azure)

# Introducción

En este documento se detallarán las diferentes herramientas que serán
utilizadas a la hora de realizar el control de costes en los diferentes
entornos Cloud de AST (AWS y Azure).

# Herramientas de AWS

1.  
2.  

## Budgets

Un Budget es una herramienta de AWS que permite establecer límites de
gasto y recibir alertas personalizadas cuando los costos o el uso de los
servicios de AWS se acercan o superan los umbrales definidos, ayudando a
gestionar y controlar los gastos en la nube.

### Costes asociados al servicio

Este servicio no lleva ningún gasto asociado a su uso, así que es
extremadamente recomendado su utilización para mejorar el control de los
gastos.

### Estrategia de utilización

Los Budgets serán asociados a nivel de cuenta individual, pero desde la
cuenta de "management" y dependerán del entorno al que esta pertenece.

Se definirán Budgets de costes mensuales y diarios, para los que se
configurarán alertas con el objetivo de detectar anomalías o
crecimientos del gasto, que serán recibidas por correo electrónico (a
una cuenta/buzón diseñado para alertas de gastos) o por webhook al canal
de Teams del proyecto al que pertenece la cuenta.

Los valores de los Budgets se configurarán para que no tengan en cuenta
picos recurrentes, como son las tasas aplicadas a principio de mes, para
evitar notificaciones innecesarias.

## Saving Plans

AWS Savings Plan es un modelo de precios que permite obtener descuentos
significativos en el uso de ciertos servicios, a cambio de comprometerse
a un nivel de uso constante medido en dólares por hora, durante un
período de 1 o 3 años. Este plan es flexible, ya que los descuentos se
aplican automáticamente a los servicios elegibles, independientemente de
la región, tipo de instancia o sistema operativo, siempre que se cumpla
el compromiso de gasto. Es ideal para optimizar costos en cargas de
trabajo predecibles.

### Compute Savings Plans

Los Compute Savings Plans son un tipo específico de Savings Plan que
proporciona descuentos en servicios de cómputo, como EC2, Lambda y
Fargate.

Estos son los ahorros aproximados (en el servicio de Fargate) que se
podrían conseguir mediante el uso de los Compute Saving Plans:

  -----------------------------------------------------------------------
  Duración del       Opción de pago          Ahorro aproximado comparado
  compromiso                                 con el gasto sin Saving
                                             Plans
  ------------------ ----------------------- ----------------------------
  1 año              No Upfront (sin pago    21%
                     inicial)                

  1 año              Partial Upfront (pago   25%
                     parcial inicial)        

  1 año              All Upfront (todo pago  26%
                     inicial)                

  3 años             No Upfront (sin pago    46%
                     inicial)                

  3 años             Partial Upfront (pago   50%
                     parcial inicial)        

  3 años             All Upfront (todo pago  51%
                     inicial)                
  -----------------------------------------------------------------------

### Recomendación de uso

El uso de Compute Saving Plans es imprescindible para reducir los gastos
generados en nuestra Landing Zone de AWS, ya que esta está centrada en
el uso de servicios serverless como Lambda y Fargate, servicios para los
que está diseñado los Compute Saving Plans.

Se recomienda realizar aplicar Compute Saving Plans a nivel de cuenta,
cuando un proyecto haya entrado en una situación de gasto
estable/predecible. Se empezaría con un plan de 1 año sin pago inicial,
para tener la flexibilidad de modificarlo al final del periodo si este
Plan no se ajustaba correctamente. Cuando ya se tenga un Plan que se
ajustase correctamente, recomendamos pasar a planes de 3 años sin pago
adelantado, para conseguir alrededor de un 46% de descuento dependiendo
del servicio.

Además se puede utilizar el servicio de Budgets para poder monitorizar
el uso de los Saving Plans y así poder distinguir si se les está dando
un uso correcto a estos.

## Reserved Instances

Una Reserved Instance es un modelo de precios de AWS que ofrece
descuentos para servicios, a cambio de comprometerse a utilizar
instancias específicas (tipo, región, sistema operativo) durante un
período de 1 o 3 años.

### RDS Reserved Instances

Las RDS Reserved Instances son una aplicación específica del modelo de
Reserved Instances para RDS. Este servicio permite a los usuarios
reservar capacidad de bases de datos relacionales (como MySQL,
PostgreSQL, Oracle, etc.) con un compromiso a largo plazo, lo que
resulta en ahorros significativos en comparación con el uso de
instancias On-Demand. Otro aspecto relevante es que las RDS Reserved
Instances garantizan capacidad en la región seleccionada, lo que es
crucial para cumplir con requisitos de disponibilidad y rendimiento.

### Recomendación de uso

Se recomienda realizar un plan semejante al descrito en Saving Plans, ya
que reservar instancias de RDS puede reducir los costos operativos hasta
en un 30-60% en comparación con el modelo On-Demand, dependiendo del
tipo de instancia y el plazo del compromiso.

## Cost Optimization Hub

El Cost Optimization Hub es una funcionalidad integrada de AWS Billing
and Cost Management, el cual actúa como un \"centro de comando\" para la
optimización de gastos en la nube, permitiendo identificar oportunidades
de ahorro de manera eficiente sin necesidad de navegar por múltiples
herramientas. Es gratuito, disponible en la mayoría de las regiones de
AWS (excepto AWS China y AWS GovCloud), y se integra con AWS
Organizations para una vista unificada en múltiples cuentas y regiones.

## Cost Anomaly Detection

AWS Cost Anomaly Detection es una funcionalidad dentro de AWS Billing
and Cost Management que utiliza inteligencia artificial y aprendizaje
automático para identificar patrones de gasto inusuales. Esta
herramienta monitorea automáticamente los costos y detecta anomalías,
como picos inesperados o gastos fuera de lo normal. Además Costa Anomaly
Detection no tiene un costo asociado a su uso.

# Herramientas de Azure

3.  

## Budgets and Alerts 

Semejantemente a AWS, estos permiten definir límites de gasto y
configurar notificaciones automáticas para mantener un control
satisfactorio. Continuando con las semejanzas a AWS, este también es un
servicio gratuito en el que se configurarán alertas mensuales y diarias
cuyas alertas podrán ser recibidas por los métodos descritos en el
apartado de Budgets de AWS.

## Azure Advisor

Azure Advisor es un servicio de uso gratuito impulsado por IA que
analiza el uso de recursos y propone optimizaciones para reducir coste.
Contiene recomendaciones personalizadas, tales como la adquisición de
instancias reservadas (hasta un 72% de ahorro en cargas predecibles),
eliminación de recursos inactivos o migración a opciones de
almacenamiento más económicas
