**Proceso de colaboración de IaC basado en GitFlow**

CCoE

Ficha de control documental

+---------------------------------------------------------------------------------------------+
| Información del documento                                                                   |
+=====================================+=======================================================+
| **Versión**                         | 1.0                                                   |
+-------------------------------------+-------------------------------------------------------+
| **Clasificación**                   | Uso Interno                                           |
+-------------------------------------+-------------------------------------------------------+
| **Autor/es**                        | Pablo Sebastián Volpe da Silva                        |
+-------------------------------------+-------------------------------------------------------+

+-----------------------------------------------------------------------------------------------+
| Registro de cambios                                                                           |
+:==================:+:==================:+:==================:+:==============================:+
| **Versión**        | **Fecha**          | **Autor**          | **Descripción**                |
+--------------------+--------------------+--------------------+--------------------------------+
| 1.0                | 04/09/2025         | Autor              | Primera versión del documento  |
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
| 04/12/2025         | ALBERTO ARANDA     | AST - CCoE             |                    |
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

# Contenido

#  {#section .TOC-Heading}

[1. Contenido [3](#contenido)](#contenido)

[2. Introducción [4](#introducción)](#introducción)

[3. Roles y Responsabilidades
[5](#roles-y-responsabilidades)](#roles-y-responsabilidades)

[4. Protección de rama [6](#protección-de-rama)](#protección-de-rama)

[1.1. Configuración [6](#configuración)](#configuración)

[1.2. Características [6](#características)](#características)

[5. Estrategia de Branching
[7](#estrategia-de-branching)](#estrategia-de-branching)

[5.1. Flujo general [7](#flujo-general)](#flujo-general)

[5.2. Ejemplo de Flujo Completo
[7](#ejemplo-de-flujo-completo)](#ejemplo-de-flujo-completo)

# Introducción

> Este documento describe el proceso de colaboración Git utilizando
> Bitbucket para gestionar cambios en el repositorio "infra" del
> proyecto asignado, que contiene una rama principal (main) como base
> para el estado estable de la infraestructura. El flujo permite a los
> proveedores proponer y desarrollar nuevas funcionalidades o cambios en
> la infraestructura en ramas dedicadas, mientras el equipo del CCoE
> revisa, valida y mergea los cambios a main.

- **Objetivo**: Estandarizar la colaboración para garantizar calidad,
  trazabilidad y seguridad en los cambios de infraestructura, con un
  proceso claro de Pull Requests (PR) y aprobaciones.

- **Herramientas requeridas**:

  - Git (instalado localmente).

  - Cuenta en Bitbucket con permisos adecuados:

    - Proveedores: Lectura/escritura en ramas feature.

    - CCoE: Permisos de aprobación y merge en main.

- **Beneficios:** Control de calidad, auditoría clara, colaboración
  eficiente y reducción de errores en producción.

El flujo sigue un modelo inspirado en Git Flow, con ramas feature
derivadas de main, Pull Requests para revisión y merge controlado a
main:
<https://www.atlassian.com/es/git/tutorials/comparing-workflows/gitflow-workflow>

# Roles y Responsabilidades

- **Proveedores**:

  - Crear ramas feature desde main.

  - Desarrollar cambios, realizar commits y push a Bitbucket.

  - Crear Pull Requests hacia main.

  - Responder a comentarios y ajustar el código según feedback.

- **CCoE**:

  - Revisar Pull Requests: Validar funcionalidad, seguridad, compliance
    y estándares.

  - Aprobar o rechazar PRs.

  - Mergear cambios aprobados a main.

  - Resolver conflictos si es necesario.

  - Configurar reglas de branching y PR en Bitbucket (e.g., aprobaciones
    obligatorias, checks de CI/CD).

  - Gestionar permisos de usuarios.

# Protección de rama

## Configuración

Proteger la rama main, estableciendo:

- Requerir al menos 1 aprobación para merge.

- Impedir push directo a main (solo vía PR).

- Prohibir eliminar la rama.

- Requerir que el PR esté actualizado con main (sin conflictos).

- Permitir push directo a ramas feature/\* para proveedores.

## Características

- **Garantizar calidad y estabilidad:** La rama main representa el
  estado estable y deployable de la infraestructura (producción o
  preproducción). Protegerla asegura que solo los cambios revisados y
  aprobados se integren, evitando errores o configuraciones no validadas
  que podrían interrumpir servicios críticos.

- **Control de cambios mediante aprobaciones:** Requerir al menos una
  aprobación de un miembro del CCoE asegura que un experto valide la
  funcionalidad, seguridad y cumplimiento (compliance) de los cambios.
  Esto reduce riesgos como vulnerabilidades, configuraciones incorrectas
  o desviaciones de estándares organizacionales.

- **Prevenir modificaciones accidentales:** Impedir push directo a main
  elimina la posibilidad de que un proveedor o usuario modifique
  accidentalmente (o intencionadamente) la rama principal sin revisión,
  lo que podría introducir errores catastróficos en producción.

- **Proteger la integridad histórica:** Prohibir eliminar la rama main
  asegura la trazabilidad del historial de cambios, esencial para
  auditorías, rollback en caso de fallos y cumplimiento normativo.

- **Evitar conflictos no resueltos:** Requerir que los PR estén
  actualizados con main garantiza que los cambios sean compatibles con
  el estado actual del repositorio, minimizando conflictos de merge y
  asegurando un historial limpio y coherente.

- **Flexibilidad para proveedores:** Permitir push directo a ramas
  feature/\* da autonomía a los proveedores para desarrollar y subir sus
  cambios sin restricciones innecesarias, manteniendo el control solo en
  la integración final a main. Esto equilibra agilidad y seguridad,
  permitiendo a los proveedores trabajar eficientemente mientras el CCoE
  supervisa los mergeos.

# Estrategia de Branching

- **Rama principal**: main -- Estado estable, deployable o en
  producción.

- **Ramas feature**: Derivadas de main, nombradas como
  feature/\<descripción-corta\> (e.g., feature/nueva-vpc,
  feature/actualizar-helm-chart).

- **Ramas opcionales**:

  - **hotfix/\<descripción\>:** Para correcciones urgentes en main.

  - **release/\<versión\>:** Para preparar despliegues versionados.

1.  

2.  

3.  

4.  

## Flujo general

1.  Crear rama feature/\<nombre\> desde main.

2.  Desarrollar cambios.

3.  Commit de cambios

4.  Crear PR hacia main

5.  Revisión y aprobación por CCoE.

6.  Merge a main.

![](media/image1.png){width="6.290972222222222in"
height="1.2555555555555555in"}

## Ejemplo de Flujo Completo

1.  Proveedor crea rama: git checkout -b feature/nueva-vpc && git push
    origin feature/nueva-vpc.

<!-- -->

5.  Desarrolla, commitea y pushea los cambios.

6.  Crea PR en Bitbucket de feature/nueva-vpc a main.

7.  CCoE revisa, pide cambios (e.g., \"Agregar tags a recursos\").

8.  Proveedor hace un rebase, ajusta, pushea: git rebase origin/main &&
    git push \--force.

9.  CCoE aprueba y mergea a main.

10. Rama feature/nueva-vpc se elimina. (opcional en configuración)

11. Todos actualizan local: git pull origin main.
