**Elección tecnología AWS**

Proceso de elección de tecnología AWS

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
| 1.0                | 17/02/2026         | CCoE               | Primera versión del documento  |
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

1\. Objetivo [4](#objetivo)

2\. Introducción [5](#introducción)

3\. Elección de la Tecnología Correcta
[6](#elección-de-la-tecnología-correcta)

3.1. Opción Serverless [6](#opción-serverless)

3.2. Opción Provisioned [6](#opción-provisioned)

3.3. Opción Provisioned con Autoscaling
[7](#opción-provisioned-con-autoscaling)

# Objetivo

Definir un marco de trabajo para elegir el tipo de tecnología instancias
en AWS, tanto en servicios de bases de datos (ej. Amazon DocumentDB)
como en recursos de cómputo (Servicios ECS, EC2 u otros), garantizando:

- Uso eficiente de recursos.

- Eliminación de sobreaprovisionamiento.

- Control de compromisos financieros a medio y largo plazo.

- Alineación entre coste y patrón real de consumo.

# Introducción

En el proceso de definición de los componentes de una aplicación,
probablemente, no se puede saber con seguridad qué uso va a tener dicha
aplicación y por lo tanto que cantidad de recursos va a necesitar. Sin
embargo, sí será posible anticipar el comportamiento qué tendrá la
aplicación.

En este documento no se centra en cuantificar los recursos necesarios de
la aplicación ya que pueden ser modificados una vez desplegados, sino en
la elección de la tecnología que no es posible cambiarla sin rediseñar
la infraestructura.

# Elección de la Tecnología Correcta

La elección de la tecnología depende del tipo de recurso que estamos
desplegando ya que ofrecerá unas opciones u otras, pero en todos los
casos debe basarse en el patrón de carga esperado y en los objetivos de
coste y flexibilidad.

## Opción Serverless

Modelo de capacidad elástica que ajusta automáticamente los recursos en
función de la carga. Válido para recursos como bases de datos.
Aplicable, entre otros, para Aurora, opensearch, dynamodb

**Ventajas**

- Reduce riesgo de sobreaprovisionamiento.

- Evita problemas de subdimensionamiento.

- Adecuado para cargas variables o impredecibles.

- Simplifica la gestión operativa.

**Consideraciones**

- Coste unitario superior frente a provisioned.

- Puede resultar más caro si la carga es constante y elevada.

- Mayor variabilidad en el coste mensual.

Recomendado cuando:

- La carga no es predecible.

- Existen picos significativos.

- Se prioriza flexibilidad frente a coste mínimo.

------------------------------------------------------------------------

## Opción Provisioned

Modelo tradicional con instancias de tamaño fijo. Válido para máquinas
EC2, bases de datos RDS, OpenSearch, etc.

**Ventajas**

- Coste inferior frente a serverless cuando la carga es estable.

- Mayor previsibilidad financiera.

- Permite aplicar reservas a largo plazo.

**Consideraciones**

- Requiere dimensionamiento adecuado.

- Riesgo de infrautilización si no se ajusta correctamente.

Recomendado cuando:

- La carga está clara y es estable.

- El patrón de uso es predecible.

- Se busca maximizar eficiencia económica.

## Opción Provisioned con Autoscaling

Modelo híbrido que combina instancias provisionadas con mecanismos
automáticos de ajuste de capacidad. Válido para EC2, ECS, EKS, etc.

**Ventajas**

- Permite mantener un mínimo de capacidad estable y escalar
  automáticamente ante picos.

- Reduce el riesgo de subdimensionamiento sin necesidad de
  sobredimensionar.

- Mejora la eficiencia económica frente a un provisioned fijo.

- Mantiene control sobre la capacidad base y los costes mínimos.

- Adecuado para cargas parcialmente predecibles o con variaciones
  moderadas.

**Consideraciones**

- Requiere definir políticas de escalado (CPU, memoria, RPS, métricas
  personalizadas).

- El escalado no siempre es instantáneo; puede haber latencia en el
  ajuste.

- La complejidad operativa es mayor que en serverless.

- Puede ser necesario ajustar límites máximos para evitar costes
  inesperados.

Recomendado cuando:

- La carga es mayoritariamente estable, pero con picos ocasionales.

- Se desea optimizar costes sin renunciar a elasticidad.

- Se necesita un control más fino del rendimiento que el que ofrece
  serverless.

- La aplicación requiere tiempos de respuesta muy consistentes.
