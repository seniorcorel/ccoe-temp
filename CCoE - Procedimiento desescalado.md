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
| 1.0                | 28/05/2025         | CCoE -- Pedro      | Primera versión del documento  |
|                    |                    | Aibar Marco        |                                |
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

# Contenido {#contenido .TOC-Heading}

[1. Resumen Ejecutivo [4](#resumen-ejecutivo)](#resumen-ejecutivo)

[2. Objetivo [5](#objetivo)](#objetivo)

[3. Funcionamiento General
[6](#funcionamiento-general)](#funcionamiento-general)

[1.1.1. Descripción del Sistema
[6](#descripción-del-sistema)](#descripción-del-sistema)

[1.1.2. Horarios de Operación
[6](#horarios-de-operación)](#horarios-de-operación)

[4. Procedimiento [7](#procedimiento)](#procedimiento)

[Proceso Automatizado [7](#proceso-automatizado)](#proceso-automatizado)

[5. Beneficios [8](#beneficios)](#beneficios)

[1.2. Ahorro de Costos [8](#ahorro-de-costos)](#ahorro-de-costos)

[1.3. Beneficios Operacionales
[8](#beneficios-operacionales)](#beneficios-operacionales)

[6. Consideraciones [9](#consideraciones)](#consideraciones)

[1.4. Seguridad [9](#seguridad)](#seguridad)

[1.5. Alcance [9](#alcance)](#alcance)

[7. Impacto y Resultados
[10](#impacto-y-resultados)](#impacto-y-resultados)

[Métricas de Éxito [10](#métricas-de-éxito)](#métricas-de-éxito)

# Resumen Ejecutivo

> Este documento describe el procedimiento automatizado para dar de baja
> recursos de aplicaciones en entornos no productivos (PRE) mediante el
> uso de **Scheduled Pipelines** de Bitbucket. El sistema utiliza una
> variable personalizada que controla el escalado a cero de las tareas
> de Amazon ECS.

# Objetivo

> Optimizar costos mediante la automatización de la parada de recursos
> en entornos de preproducción durante horarios no laborales, fines de
> semana o períodos de inactividad programados.

# Funcionamiento General

### Descripción del Sistema

> El sistema funciona mediante **pipelines programados** que se ejecutan
> automáticamente en horarios específicos para gestionar el estado de
> los recursos de ECS y RDS en el entorno PRE.
>
> **Componentes principales:**

- **Bitbucket Scheduled Pipelines** - Ejecutan automáticamente los
  procesos.

- **Variable de control** - force_zero_desired_count que determina el
  comportamiento.

- **Amazon ECS** - Servicios que se escalan según la programación.

- **Amazon RDS** -- Servicios que se escalan según la programación.

### Horarios de Operación

> **Ciclo Diario Automatizado:**

- **07:00 UTC** → Recursos activos (inicio del día laboral)

- **18:00 UTC** → Recursos inactivos (fin del día laboral)

- **Fines de semana** → Recursos permanecen inactivos

> **Programación:**

- **Restauración**: Lunes a Viernes a las 07:00 UTC

- **Destrucción**: Lunes a Viernes a las 18:00 UTC

# Procedimiento

## Proceso Automatizado

> **Baja de Recursos (18:00 UTC)**

1.  El scheduled pipeline se ejecuta automáticamente

2.  Se aplica la variable force_zero_desired_count=true

3.  Los servicios de ECS escalan a cero tareas y RDS a cero instancias

4.  Se registra el proceso en los logs del pipeline

> **Subida de Recursos (07:00 UTC)**

1.  El scheduled pipeline se ejecuta automáticamente

2.  Se utiliza la configuración normal (sin forzar cero)

3.  Los servicios de ECS y RDS restauran su operación normal

4.  Se registra el proceso en los logs del pipeline

# Beneficios

## Ahorro de Costos

- **11 horas diarias** de recursos inactivos (18:00 a 07:00)

- **48 horas continuas** durante fines de semana (Viernes 18:00 a Lunes
  07:00)

- Reducción estimada del **65-75%** en costos de ECS durante horarios
  programados

- Reducción estimada del **50-55%** en costos de RDS durante horarios
  programados.

- Optimización automática sin intervención manual

## Beneficios Operacionales

- **Automatización completa** del proceso

- **Reversibilidad automática** cada día laboral

- **Monitoreo integrado** con logs de pipeline

- **Escalabilidad** para múltiples aplicaciones

# Consideraciones

## Seguridad

- Autenticación OIDC con AWS para acceso seguro

- Permisos específicos solo para el entorno PRE

- Variables de entorno protegidas en Bitbucket

## Alcance

- **Aplicado a**: Entorno PRE únicamente

- **Servicios afectados**: Aplicaciones en la capa general-infra

- **Exclusiones**: Servicios críticos o de infraestructura base

# Impacto y Resultados

## Métricas de Éxito

- **Tiempo de inactividad programado**: 11 horas diarias + fines de
  semana

- **Ahorro de costos**: 65-75% durante períodos de inactividad

- **Automatización**: 100% sin intervención manual requerida

- **Disponibilidad**: Restauración automática garantizada cada día
  laboral
