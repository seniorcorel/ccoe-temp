**Metodología de trabajo del CCoE**

Gestión de Infraestructura como Código (IaC) con Terraform.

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
| 1.0                | 04/03/2026         | CCoE               | Primera versión del documento  |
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

2\. Marco operativo [5](#marco-operativo)

2.1. IaC como estándar [5](#iac-como-estándar)

2.2. Bitbucket como punto central de colaboración
[5](#bitbucket-como-punto-central-de-colaboración)

2.3. Ejecuciones controladas [5](#ejecuciones-controladas)

2.4. Trazabilidad obligatoria [5](#trazabilidad-obligatoria)

3\. Flujo estándar de trabajo [6](#flujo-estándar-de-trabajo)

4\. Uso controlado de la consola web
[7](#uso-controlado-de-la-consola-web)

4.1. Contexto [7](#contexto)

4.2. Registro obligatorio [7](#registro-obligatorio)

5\. Fuentes de la verdad [8](#fuentes-de-la-verdad)

5.1. Git (Bitbucket) [8](#git-bitbucket)

5.2. Estado de Terraform (Remote State en S3)
[8](#estado-de-terraform-remote-state-en-s3)

6\. Barreras protectoras ante desviaciones
[9](#barreras-protectoras-ante-desviaciones)

6.1. Protección Nativa de Terraform (Drift Detection)
[9](#protección-nativa-de-terraform-drift-detection)

6.2. Limitación Importante: Recursos Nuevos Creados Manualmente
[9](#limitación-importante-recursos-nuevos-creados-manualmente)

7\. Equilibrio entre Agilidad y Gobernanza
[11](#equilibrio-entre-agilidad-y-gobernanza)

8\. Conclusión [12](#conclusión)

# Introducción

> El equipo del CCoE adopta como principio fundamental la gestión de la
> infraestructura a través de **Infraestructura como Código (IaC)**
> utilizando **Terraform**.
>
> El objetivo de este documento es describir la forma de trabajo actual,
> detallando cómo combinamos el uso prioritario de IaC con situaciones
> puntuales donde se requiere intervención manual a través de consola,
> manteniendo el equilibrio entre **agilidad operativa** y **gobernanza
> técnica**.

# Marco operativo

## IaC como estándar

Todos los despliegues e infraestructuras deben definirse y aplicarse
mediante código Terraform.

## Bitbucket como punto central de colaboración

El código reside en repositorios corporativos en Bitbucket, donde se
gestionan:

- Versionado

- Pull Requests

- Code Reviews

- Pipelines de despliegue

## Ejecuciones controladas

Toda ejecución de Terraform sigue el flujo:

*terraform plan → validación → terraform apply*

Nunca se realiza un apply sin haber revisado y aprobado previamente un
plan.

## Trazabilidad obligatoria

Cualquier intervención manual debe quedar registrada y posteriormente
reflejada en Terraform.

# Flujo estándar de trabajo

El flujo habitual es el siguiente:

1.  Commit y Push al repositorio en Bitbucket.

2.  Ejecución de pipelines donde se incluye:

    - terraform validate

    - terraform plan

3.  Revisión del plan.

4.  Ejecución de terraform apply desde un pipeline diferente.

Este flujo garantiza:

- Control de versiones

- Auditoría de cambios

- Reproducibilidad

- Eliminación de configuraciones manuales no trazadas

# Uso controlado de la consola web

## Contexto

Existen situaciones operativas donde se requiere iteración rápida para
encontrar una configuración válida o estable.\
Ejemplo:

- Modificación de una policy de IAM con múltiples ajustes hasta alcanzar
  la versión definitiva.

- Añadir excepciones del WAF hasta conseguir que un endpoint deje de ser
  bloqueado ante peticiones legítimas.

- Modificación de permisos de una SCP que impide el funcionamiento
  normal de una aplicación.

En estos casos:

1.  Se realizan ajustes iterativos desde consola.

2.  Se valida el comportamiento deseado.

3.  Se extrae la configuración final.

4.  Se codifica en Terraform.

5.  Se ejecuta el flujo estándar (plan → apply).

## Registro obligatorio

Cuando se realiza cualquier modificación manual:

- Se crea una tarjeta Jira.

- La tarjeta documenta:

<!-- -->

- Qué recurso fue modificado.

- Motivo de la intervención.

- Entorno afectado.

- Estado: *Pendiente de terraformar*.

La tarjeta no se cierra hasta que el cambio esté reflejado en código y
aplicado mediante pipeline.

# Fuentes de la verdad

En el modelo actual existen dos fuentes principales de verdad:

## Git (Bitbucket)

- Contiene el código Terraform.

- Representa el estado deseado de la infraestructura.

- Permite auditoría histórica y control de cambios.

## Estado de Terraform (Remote State en S3)

El estado remoto se almacena en un bucket de Amazon S3.

Este state:

- Representa el estado conocido por Terraform.

- Permite detectar desviaciones entre:

  - Estado real en AWS

  - Estado definido en código

# Barreras protectoras ante desviaciones

El modelo actual incorpora varios mecanismos que actúan como protección
ante olvidos o desviaciones que ayuda a evitar que un recurso esté
creado a mano y no esté reflejado en IaC.

## Protección Nativa de Terraform (Drift Detection)

Si un recurso existente en Terraform se modifica manualmente:

En el siguiente: *terraform plan*

Terraform mostrará:

- Cambios detectados

- Diferencias entre estado real y estado definido

- Acciones correctivas a aplicar

Esto actúa como una barrera contra modificaciones manuales no reflejadas
en código. En el momento de realizar un *terraform plan* nos daremos
cuenta de que se plantea realizar un cambio que no corresponde con los
cambios registrados en el código, por lo que podremos deducir que hay un
drift por una creación manual.

## Limitación Importante: Recursos Nuevos Creados Manualmente

Si se crea un recurso nuevo directamente por consola:

- Terraform no lo conoce.

- No aparece en el state.

- No será detectado en el plan.

Esto implica:

- Pérdida de visibilidad.

- Ausencia de barrera protectora.

- Riesgo de configuración paralela no gobernada.

**Por esta razón, el equipo no tiene contemplado crear nuevos recursos
por consola.**\
La intervención manual se limita únicamente a modificaciones temporales
de recursos ya gestionados por Terraform.

# Equilibrio entre Agilidad y Gobernanza

El modelo actual se basa en:

- IaC como estándar innegociable

- Uso excepcional y controlado de consola

- Trazabilidad obligatoria

- Barreras automáticas de detección de drift

- Automatización mediante pipelines

Este enfoque permite:

- Iteración rápida cuando es necesaria

- Mantener la infraestructura alineada con código

- Minimizar riesgos de configuración no gobernada

- Preservar la auditabilidad del entorno

# Conclusión

El CCoE prioriza de forma sistemática los despliegues mediante
Infraestructura como Código utilizando Terraform y pipelines gestionadas
en Bitbucket.

El uso de consola se contempla únicamente como herramienta de
experimentación o ajuste fino previo a la codificación definitiva, nunca
como mecanismo permanente de gestión.

La combinación de:

- Git como fuente de verdad del estado deseado

- Remote state en S3 como estado conocido por Terraform

- Pipelines obligatorias

- Drift detection automática

- Registro en Jira

- Revisión por pares

conforma un modelo operativo que permite mantener el equilibrio entre
eficiencia operativa y buenas prácticas de gobierno Cloud.
