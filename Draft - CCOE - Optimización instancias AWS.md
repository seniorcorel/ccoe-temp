**Optimización de instancias en AWS**

Proceso de optimización de recursos en AWS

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

3\. Proceso de Optimización [6](#proceso-de-optimización)

3.1. Elección de la Tecnología Correcta
[6](#elección-de-la-tecnología-correcta)

3.1.1. Opción 1: Serverless [6](#opción-1-serverless)

3.1.2. Opción 2: Provisioned [7](#opción-2-provisioned)

3.2. Elección del Dimensionamiento Correcto
[7](#elección-del-dimensionamiento-correcto)

3.3. Evaluación de Reservas a Largo Plazo
[8](#evaluación-de-reservas-a-largo-plazo)

3.4. Programación de Apagado o Escalado a 0
[9](#programación-de-apagado-o-escalado-a-0)

4\. Orden Recomendado de Actuación [10](#orden-recomendado-de-actuación)

5\. Conclusión [11](#conclusión)

# Objetivo

Definir un marco de trabajo para optimizar los costes asociados a
instancias en AWS, tanto en servicios de bases de datos (ej. Amazon
DocumentDB) como en recursos de cómputo (EC2 u otros), garantizando:

- Uso eficiente de recursos.

- Eliminación de sobreaprovisionamiento.

- Control de compromisos financieros a medio y largo plazo.

- Alineación entre coste y patrón real de consumo.

# Introducción

En el momento inicial de despliegue de una aplicación no es posible
conocer con precisión el patrón real de uso ni el dimensionamiento
óptimo de las instancias.

Por este motivo, la estrategia de optimización debe basarse en un
enfoque iterativo:

- Desplegar con una estimación razonable.

- Recoger métricas reales durante varias semanas.

- Analizar comportamiento de carga (CPU, memoria, conexiones, IOPS,
  latencia).

- Ajustar tecnología y dimensionamiento en base a datos objetivos.

Tras un periodo mínimo de observación (habitualmente 2--6 semanas),
deberían poder extraerse conclusiones suficientes para tomar decisiones
fundamentadas de optimización.

# Proceso de Optimización

La optimización se estructura en cuatro fases principales.

## Elección de la Tecnología Correcta

(Provisioned vs Serverless)

### Opción 1: Serverless

Modelo de capacidad elástica que ajusta automáticamente los recursos en
función de la carga.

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

### Opción 2: Provisioned

Modelo tradicional con instancias de tamaño fijo.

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

## Elección del Dimensionamiento Correcto

Una vez seleccionada la tecnología, se debe ajustar el tamaño de la
instancia:

- Tipo de familia (optimizada para memoria, cómputo, generalista).

- Número de vCPU.

- Memoria RAM.

<!-- -->

- Capacidad de almacenamiento e IOPS.

El análisis debe basarse en métricas reales:

- CPU media y picos.

- Uso de memoria.

- Latencia.

- Throughput.

- Conexiones activas.

Objetivo:

- Evitar CPU sostenida por debajo del 20--30% (infrautilización).

- Evitar CPU sostenida por encima del 70--80% (riesgo de saturación).

- Ajustar capacidad para cubrir picos sin sobredimensionar de forma
  permanente.

El dimensionamiento debe revisarse periódicamente, especialmente tras
cambios funcionales relevantes.

## Evaluación de Reservas a Largo Plazo

Una vez que:

- La tecnología está validada.

- El dimensionamiento está optimizado.

- El patrón de uso es estable y previsible.

Se debe evaluar la contratación de reservas (1 o 3 años).

Opciones habituales:

- Sin pago inicial (No Upfront).

- Pago parcial inicial (Partial Upfront).

- Pago total inicial (All Upfront).

Beneficios:

- Reducción significativa frente a precios On-Demand.

- Mayor previsibilidad presupuestaria.

Consideraciones:

- Compromiso financiero a medio/largo plazo.

- Riesgo si la arquitectura cambia sustancialmente.

- Debe aplicarse únicamente tras estabilizar el consumo.

La reserva nunca debe utilizarse como sustituto del right-sizing.

## Programación de Apagado o Escalado a 0

En entornos que no requieren disponibilidad 24x7 (por ejemplo:
desarrollo, testing, laboratorios):

- Programar apagado automático fuera del horario laboral.

- Escalar a 0 cuando la tecnología lo permita.

- Automatizar mediante herramientas de orquestación o eventos
  programados.

Beneficios:

- Reducción significativa del coste mensual.

- Eliminación de gasto innecesario en periodos de inactividad.

Este punto suele representar una de las mayores oportunidades de ahorro
en entornos no productivos.

# Orden Recomendado de Actuación

- Recoger métricas reales.

- Validar si la tecnología elegida es la adecuada.

- Ajustar el dimensionamiento.

- Automatizar apagado en entornos no críticos.

- Evaluar y contratar reservas una vez estabilizado el consumo.

# Conclusión

La optimización de costes en AWS no es una acción puntual, sino un
proceso continuo basado en datos reales de uso.

Aplicando este enfoque estructurado se persigue:

- Alinear coste con consumo real.

- Reducir sobreaprovisionamiento.

- Aprovechar economías por compromiso cuando sea razonable.

- Mantener flexibilidad ante cambios de carga.
