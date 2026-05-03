**Procedimiento para creación y gestión de proyectos en Jira para Lote 2
Cloud**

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
| 1.0                | 13/01/2026         | Pablo Sebastián    | Primera versión del documento  |
|                    |                    | Volpe da Silva     |                                |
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

1\. Objetivo [5](#objetivo)

2\. Espacio Jira [6](#espacio-jira)

3\. Estructura de work items [7](#estructura-de-work-items)

4\. Tableros Kanban [9](#tableros-kanban)

4.1. Tablero CCoE Proyectos [9](#tablero-ccoe-proyectos)

4.1.1. Columnas y estados asociados [9](#columnas-y-estados-asociados)

4.1.2. Consideraciones adicionales [10](#consideraciones-adicionales)

4.1.3. Filtros aplicados [11](#filtros-aplicados)

4.1.4. Acceso al tablero [11](#acceso-al-tablero)

4.2. Tablero CCoE Tareas [11](#tablero-ccoe-tareas)

4.2.1. Columnas y estados asociados
[11](#columnas-y-estados-asociados-1)

4.2.2. Características adicionales [12](#características-adicionales)

4.2.3. Filtros aplicados [12](#filtros-aplicados-1)

4.2.4. Acceso al tablero [12](#acceso-al-tablero-1)

5\. Automatizaciones en Jira [13](#automatizaciones-en-jira)

5.1. Regla \[CCoE\] Comments → Subtasks
[13](#regla-ccoe-comments-subtasks)

5.1.1. Objetivo [13](#objetivo-1)

5.1.2. Condiciones [13](#condiciones)

5.1.3. Acción [13](#acción)

5.1.4. Campos generados automáticamente
[14](#campos-generados-automáticamente)

5.1.5. Acceso a la regla [15](#acceso-a-la-regla)

5.2. Regla \[CCoE\] Comments GC → Subtasks
[15](#regla-ccoe-comments-gc-subtasks)

5.2.1. Objetivo [15](#objetivo-2)

5.2.2. Condiciones [15](#condiciones-1)

5.2.3. Acción [15](#acción-1)

5.2.4. Campos generados automáticamente
[17](#campos-generados-automáticamente-1)

5.2.5. Asignación automática [17](#asignación-automática)

5.3. Regla \[CCoE\] Tareas recurrentes
[17](#regla-ccoe-tareas-recurrentes)

5.3.1. Objetivo [17](#objetivo-3)

5.3.2. Condiciones [18](#condiciones-2)

5.3.3. Acción [18](#acción-2)

5.3.4. Campos generados automáticamente
[20](#campos-generados-automáticamente-2)

5.3.5. Integración de Smart Checklist
[20](#integración-de-smart-checklist)

5.3.5.1. Condiciones [20](#condiciones-3)

5.3.5.2. Acción [20](#acción-3)

5.3.5.3. Checklists incorporados automáticamente
[22](#checklists-incorporados-automáticamente)

5.3.5.4. Resultado [22](#resultado)

6\. Creación de subtareas (Requisitos)
[23](#creación-de-hitos-proyectos-del-ccoe)

6.1. Creación de Subtareas desde Jira mediante Comentarios en el Hito
[23](#creación-de-subtareas-desde-jira-mediante-comentarios-en-el-hito)

6.1.1. Paso a paso [23](#paso-a-paso)

6.1.2. Consideraciones importantes [23](#consideraciones-importantes)

6.2. Integración de Jira Cloud con Microsoft Teams
[24](#integración-de-jira-cloud-con-microsoft-teams)

6.2.1. Objetivo [24](#objetivo-5)

6.2.2. Limitantes [24](#limitantes)

6.2.3. Proceso paso a paso [24](#proceso-paso-a-paso)

6.2.4. Resultado [27](#resultado-1)

6.2.5. Beneficios [28](#beneficios-1)

# Objetivo

Estandarizar cómo se crea, estructura y gobierna el trabajo del CCoE en
Jira, garantizando visibilidad y trazabilidad desde el nivel Épica,
pasando por Hitos (cada uno equivalente a un "proyecto" operativo),
hasta las tareas diarias (Requisitos) y su gestión kanban en los
tableros CCoE Proyectos y CCoE Tareas.

# Espacio Jira

Todo el trabajo se gestiona en el espacio "Gestión de Proyectos", donde
se encuentra:

- El Epic principal: Proyecto -- Lote 2 Cloud, que actúa como contenedor
  maestro.

- Los Hitos (proyectos operativos) y sus Requisitos (tareas).

- Las automatizaciones que facilitan la creación de subtareas desde
  comentarios.

# Estructura de work items

La estructura de trabajo en Jira para el CCoE se organiza en tres
niveles jerárquicos que permiten mantener la trazabilidad desde el
programa global hasta las tareas operativas:

1.  **Epic (Proyecto Global)**

- Representa el contenedor maestro del programa:\
  **Proyecto -- Lote 2 Cloud**.

- Su función es agrupar todos los Hitos relacionados con el Lote 2 Cloud
  y facilitar la visión global del avance, costes y dependencias.

2.  **Hitos (Proyectos Operativos)**

    - Cada Hito equivale a un proyecto específico dentro del Epic.

    - **Convención de nombre**: Se utiliza la misma nomenclatura
      empleada para el nombre del proyecto.\
      Ejemplo: AWS-SIBA-BIO - Diseño y Despliegue de App para SIBA y
      SGCRFS.

    - **Etiqueta obligatoria**: CCoE para permitir filtrado y
      automatización.

    - **Campos clave**:

      - Proveedor: CLOUD LOTE 2.

      - \% Avance, Valoración Horas, Fechas planificadas.

      - Gestor de Proyecto (AST).

      - Recursos asignados (cuando participan varios técnicos).

    - Cada Hito se vincula al Epic mediante el campo **Parent**.

3.  **Requisitos (Tareas)**

    - Son subtareas dentro de cada Hito que representan las actividades
      concretas del día a día.

    - **Asignación**:

      - **Assignee**: responsable principal.

      - **Recursos asignados**: técnicos adicionales si aplica.

    <!-- -->

    - **Convención de nombre**: \<Hito\> -- Tarea \<ID/descriptor\>.\
      Ejemplo: AWS-INAEM-IA, CCoE -- Tarea 162620.

    - **Tareas genéricas del CCoE**: se registran en el Hito **Gestión
      Continua** para mantener la trazabilidad de actividades
      transversales.

Esta estructura asegura:

1.  **Jerarquía clara**: Epic → Hito → Requisito.

2.  **Visibilidad completa** en los tableros Kanban.

3.  **Automatización eficiente** mediante etiquetas y reglas definidas.

# Tableros Kanban

## Tablero CCoE Proyectos

El tablero CCoE Proyectos es la herramienta visual que permite realizar
el seguimiento integral de los Hitos (proyectos operativos) del Lote 2
Cloud a lo largo de las fases definidas por el CCoE. Su objetivo
principal es ofrecer una visión clara del estado actual de cada
proyecto, identificar cuellos de botella y facilitar la planificación y
priorización.

Este tablero está organizado en columnas que representan las etapas del
ciclo de vida del proyecto, y cada columna agrupa los Hitos según su
estado en el workflow. Las tarjetas muestran información clave como el
nombre del Hito, la etiqueta CCoE, el vínculo al Epic padre (Proyecto --
Lote 2 Cloud), y otros indicadores relevantes.

### Columnas y estados asociados

**TO DO**

> Estados:

- **Pendiente Ejecución:** el proyecto está definido pero aún no se ha
  iniciado.

- **Pendiente Planificación:** requiere completar la planificación antes
  de comenzar.

- **En Espera:** bloqueado temporalmente por dependencias externas o
  internas.

**EN PREPARACIÓN**

> Estados:

- **Solicitud Replanificación:** se ha solicitado un ajuste en fechas o
  alcance.

- **En Progreso:** el proyecto está en ejecución activa.

**INFRAESTRUCTURA LISTA**

> Estado:

- **Pendiente de Validación:** la infraestructura está desplegada y
  lista para revisión.

**DESPLEGADO PRE**

Estado:

- **Pendiente Paso a PRO:** el proyecto ha sido validado en entorno PRE
  y está listo para pasar a producción.

**DESPLIEGUE EN PRO**

Estado:

- **Validado:** el proyecto ha completado el despliegue en producción y
  ha sido validado.

![Interfaz de usuario gráfica, Texto, Aplicación, Correo electrónico El
contenido generado por IA puede ser
incorrecto.](media/image1.png){width="6.299305555555556in"
height="1.6715277777777777in"}

### Consideraciones adicionales

El estado Cancelado no se muestra en el tablero, ya que corresponde a
proyectos cerrados sin continuidad.

El tablero permite aplicar filtros por Epic, Label y Quick Filters, lo
que facilita la segmentación por tipo de proyecto, proveedor o fase.

Cada tarjeta incluye información visual como etiquetas, vínculos al Epic
y, en algunos casos, indicadores de prioridad o progreso.

Este diseño asegura que el equipo tenga una visión clara y en tiempo
real del estado de cada proyecto, permitiendo una gestión ágil y
colaborativa.

### Filtros aplicados

Filtro aplicado en CCoE Proyectos

project in (10003) AND issuetype in (10006) ORDER BY Rank ASC

### Acceso al tablero

El tablero es accesible desde en la siguiente URL:
<https://astproyectos.atlassian.net/jira/software/c/projects/GDP/boards/148>

## Tablero CCoE Tareas

El tablero CCoE Tareas es el espacio visual donde se gestiona el trabajo
operativo del equipo, representado por los Requisitos (tareas) asociados
a los Hitos. Su objetivo es ofrecer una vista clara y simplificada del
flujo de trabajo diario, permitiendo al equipo organizar, priorizar y
dar seguimiento a cada tarea desde su planificación hasta su
finalización.

### Columnas y estados asociados

El tablero está dividido en columnas que representan las fases
principales del ciclo de vida de una tarea, con estados específicos
mapeados en cada columna:

- **Planificado**

  - Estado asociado:

    1.  **Pendiente:** tarea registrada pero aún no iniciada.

- **En Progreso**

  - Estado asociado:

    1.  **En Progreso:** tarea en ejecución activa.

- **Completado**

  - Estados asociados:

  <!-- -->

  - **Terminado:** tarea finalizada correctamente.

  - **Cancelado:** tarea cerrada sin ejecución (por cambio de alcance o
    decisión, o creada por error).

![Interfaz de usuario gráfica, Aplicación El contenido generado por IA
puede ser incorrecto.](media/image2.png){width="6.299305555555556in"
height="1.5965277777777778in"}

### Características adicionales

- El tablero utiliza un enfoque Kanban simplificado, con solo tres
  columnas principales para reducir la complejidad y agilizar la
  gestión.

- Cada tarjeta muestra información clave: nombre del Requisito, vínculo
  al Hito padre, responsable asignado y estado actual.

- Se aplican filtros rápidos (Quick Filters) para segmentar tareas por
  responsable, estado o tipo de trabajo.

Este diseño permite al equipo mantener una visión clara y en tiempo real
del trabajo operativo, priorizar tareas críticas y garantizar que el
flujo de trabajo avance sin bloqueos.

### Filtros aplicados

El filtro aplicado en CCoE Tareas es CCoE Task Filter

project IN (GDP) AND (type = Requisito and \"Proveedor\[Group Picker
(single group)\]\" = \"CLOUD LOTE 2\")

### Acceso al tablero

El tablero es accesible desde en la siguiente URL:
<https://astproyectos.atlassian.net/jira/software/c/projects/GDP/boards/115>

# Automatizaciones en Jira

Las automatizaciones en Jira permiten optimizar la gestión del trabajo
reduciendo tareas manuales y asegurando que las acciones repetitivas se
ejecuten de forma automática. En el contexto del CCoE, estas reglas son
esenciales para mantener la trazabilidad y agilizar la creación de
tareas derivadas de interacciones en los Hitos. Tal y como se ha
configurado Jira en AST, la creación de Hitos y Requisitos conlleva una
operación de completado manual de algunos campos obligatorios, que con
la automatización de la creación facilita la operativa diaria sobre todo
para la creación de los work ítems de subtareas que son los que más
frecuencia tendrán a la hora de la gestión del proyecto.

Las automatizaciones se configuran como reglas a través de Automation
del Space setting:
<https://astproyectos.atlassian.net/jira/software/c/projects/GDP/settings/automate>

## Regla \[CCoE\] Comments → Subtasks

Esta automatización está diseñada para crear automáticamente un
Requisito (subtask) cuando se añade un comentario en un Hito que
contiene la etiqueta CCoE. Está pensado para la creación de subtareas
relacionadas exclusivamente con Hitos de Proyecto y excluyendo al hito
transversal de Gestión Continua. De esta manera, cualquier acción o
solicitud registrada en los comentarios se convierte en una tarea formal
dentro del flujo de trabajo, evitando que se pierdan detalles
importantes.

### Objetivo

Transformar comentarios relevantes en tareas accionables sin
intervención manual, garantizando que cada requerimiento quede
registrado y asignado dentro del espacio de trabajo del CCoE.

### Condiciones

- **Trigger**: La regla se activa cuando se añade un comentario en un
  Hito.

- **Filtro**: El Hito debe contener la etiqueta CCoE.

### Acción

- Crear un nuevo Requisito en el espacio Gestión de Proyectos.

- El Requisito se vincula automáticamente al Hito donde se originó el
  comentario.

> ![Interfaz de usuario gráfica, Texto, Aplicación, Chat o mensaje de
> texto El contenido generado por IA puede ser
> incorrecto.](media/image3.png){width="4.458955599300087in"
> height="4.031812117235345in"}

### Campos generados automáticamente

- **Summary**: {issue.labels} - Tarea {comment.id}

  - Esto asegura que el título incluya la etiqueta del Hito y el
    identificador del comentario.

- **Descripción**: {comment.body}

  - El contenido del comentario se convierte en la descripción de la
    tarea.

<!-- -->

- **Fechas**: Fecha de inicio y fin planificada: el día actual.

- **Valoración Horas**: Inicialmente 0 (editable posteriormente por el
  equipo).

### Acceso a la regla

La regla es accesible desde:
[https://astproyectos.atlassian.net/jira/software/c/projects/GDP/settings/automate#/rule/019aea0e-c5cc-73b7-839b-fbd152ed3f65](https://astproyectos.atlassian.net/jira/software/c/projects/GDP/settings/automate%23/rule/019aea0e-c5cc-73b7-839b-fbd152ed3f65)

## Regla \[CCoE\] Comments GC → Subtasks

Esta automatización complementa la anterior, pero está específicamente
diseñada para el Hito "Gestión Continua", que agrupa las tareas
transversales del CCoE. Su propósito es garantizar que cualquier
comentario realizado en este Hito se convierta automáticamente en una
tarea formal y se asigne directamente al autor del comentario, evitando
pasos manuales y asegurando responsabilidad inmediata.

### Objetivo

Crear automáticamente un Requisito (subtask) a partir de comentarios en
el Hito Gestión Continua, asignando la tarea al usuario que originó el
comentario.

### Condiciones

- **Trigger**: La regla se activa cuando se añade un comentario en el
  Hito Gestión Continua.

- **Filtro**: El comentario debe contener la referencia CCoE - Gestión
  Continua en el resumen.

### Acción

- Crear un nuevo Requisito en el espacio Gestión de Proyectos.

- Vincular el Requisito al Hito Gestión Continua.

- Asignar automáticamente el Assignee al autor del comentario.

![Interfaz de usuario gráfica, Texto, Aplicación, Chat o mensaje de
texto El contenido generado por IA puede ser
incorrecto.](media/image4.png){width="5.104878608923885in"
height="8.667876202974629in"}

### Campos generados automáticamente

- **Summary**: CCoE - {{comment.body}}

- **Descripción**: {comment.body}

- **Fechas**:

  - Fecha actual como inicio y fin planificada.

- **Valoración Horas**:

  - Inicialmente 0 (editable posteriormente).

### Asignación automática

La diferencia clave respecto a la automatización anterior es la
asignación del responsable mediante un bloque adicional que edita los
campos del ítem recién creado. Esto se logra con la siguiente
configuración en formato JSON:

{

\"fields\": {

\"assignee\": { \"id\":
\"{{triggerIssue.comments.last.author.accountId}}\" }

}

}

Este fragmento indica que el campo assign se completará con el ID del
usuario que realizó el último comentario, garantizando que la tarea
quede asignada de forma inmediata y sin intervención manual.

## Regla \[CCoE\] Tareas recurrentes

La automatización \[CCoE\] Tareas recurrentes está diseñada para generar
de forma automática una subtarea diaria destinada a las "Revisiones del
CCoE", evitando que el equipo tenga que crear manualmente estas tareas
repetitivas. Esta automatización garantiza disciplina operativa,
seguimiento constante y homogeneidad en las tareas de control y
revisión.

### Objetivo

Crear automáticamente un Requisito diario para el equipo del CCoE que
recuerde realizar las tareas recurrentes de revisión, checklist, control
diario y otras actividades esenciales del funcionamiento de la operación
de cloud

### Condiciones

- **Tipo de disparador**: Programado

<!-- -->

- **Frecuencia**:

  - Todos los días laborables: lunes, martes, miércoles, jueves y
    viernes.

<!-- -->

- **Hora de ejecución**:

  - 05:30 AM.

### Acción

- Creación automática de un Requisito en el espacio Gestión de
  Proyectos.

- El Requisito se vincula automáticamente al Hito padre definido de
  Gestión Continua
  (<https://astproyectos.atlassian.net/browse/GDP-31307>) mediante el
  campo parent.

{

\"fields\": {

> \"parent\": {
>
> \"key\": \"GDP-31307\"
>
> }

}

}

- Tras la creación del Requisito:

- Se ejecuta un branch sobre el ítem recién creado (*Most recently
  created work item*).

- Se ajusta explícitamente el Due date para asegurar coherencia con las
  fechas planificadas.

![Interfaz de usuario gráfica, Texto, Aplicación, Chat o mensaje de
texto El contenido generado por IA puede ser
incorrecto.](media/image5.png){width="5.302823709536308in"
height="7.532300962379702in"}

### Campos generados automáticamente

- **Summary**: CCoE - Revisiones diarias

- **Descripción**: Resolver en Smart CheckList

- **Fechas**:

  - Fecha actual como inicio y fin planificada.

  - Fecha de vencimiento: Fecha actual

- **Valoración Horas**:

  - Inicialmente 0 (editable posteriormente).

### Integración de Smart Checklist

Como complemento a la automatización \[CCoE\] Tareas recurrentes, se
dispone de una regla adicional de Smart Checklist que permite incorporar
automáticamente listas de verificación en los Requisitos generados,
asegurando que las revisiones recurrentes del CCoE se ejecuten de forma
estandarizada.

#### Condiciones

La automatización de Smart Checklist se ejecuta bajo las siguientes
condiciones:

- **Trigger**:

  - *Issue created* (cuando se crea un nuevo Requisito).

- **Filtros aplicados**:

  - **Issue Type**:

    - Requisito.

  - **Summary**:

    - Contiene el texto:

    - CCoE -- Revisiones diarias

Estas condiciones vinculan directamente esta automatización a los
Requisitos generados por la regla \[CCoE\] Tareas recurrentes, evitando
que se aplique a otros tipos de tareas.

#### Acción

- Importación automática de plantillas de Smart Checklist en el
  Requisito recién creado.

- La carga del checklist se realiza de forma automática e inmediata, sin
  necesidad de intervención del usuario.

![Interfaz de usuario gráfica, Aplicación, Correo electrónico El
contenido generado por IA puede ser
incorrecto.](media/image6.png){width="6.299305555555556in"
height="7.1090277777777775in"}

#### Checklists incorporados automáticamente

Cuando se cumplen las condiciones anteriores, se añaden las siguientes
plantillas de checklist:

- Revisión pipeline start/stop iaa-ecua

- Revisión pipeline start/stop inaem-ia

- Revisión pipeline start/stop inaem-discapacidad

- Revisión pipeline start/stop salud-telemonitorización

- Revisión pipeline start/stop vivienda-sub

- Revisión pipeline start/stop salud-videoidentificación

Cada checklist se crea con todos sus ítems en estado TODO, quedando
listo para su ejecución diaria.

#### Resultado

Como resultado de la combinación de ambas automatizaciones:

1.  Se crea automáticamente el Requisito diario del CCoE.

2.  El Requisito queda vinculado al Hito correspondiente.

3.  Se incorporan automáticamente los checklists operativos necesarios.

4.  El equipo dispone de una tarea completamente preparada para su
    ejecución desde primera hora.

# Creación de Hitos (Proyectos del CCoE)

La creación de los Hitos, que para el CCoE representan los proyectos
operativos, es el primer paso del ciclo de vida de un proyecto en Jira.
Este proceso se realiza de forma manual y controlada para garantizar que
la información inicial del proyecto quede correctamente definida antes
de iniciar la ejecución y aplicar automatizaciones adicionales.

## Responsable de la creación

La creación de los Hitos es responsabilidad del Responsable del
Servicio, quien actúa como owner funcional del proyecto y asegura que
toda la información mínima necesaria quede reflejada en Jira desde el
inicio.

## Datos obligatorios en la creación del Hito

En el momento de crear el Hito, el Responsable del Servicio debe
completar los siguientes campos:

- **Summary**

  - Debe incluir el nombre del proyecto, siguiendo la convención
    estándar:

  - \<CLOUD\>-\<ÁREA/CLIENTE\>-\<Descripción corta\>

  - Ejemplo:\
    AWS-TRANSPORTE-WEB - Portal Transportes de Aragón

- **Descripción**\
  La descripción debe contener, de forma clara y concisa, la información
  relevante del proyecto, incluyendo:

  - Breve detalle del alcance del proyecto.

  - Partner responsable de la ejecución.

  - Gestor de proyecto de AST asignado.

  - Enlace al canal de Microsoft Teams utilizado para la coordinación
    del proyecto.

- **Fecha inicio planificada**

  - Fecha estimada de inicio del proyecto.

- **Fecha fin planificada**

  - Fecha estimada de finalización del proyecto.

- **Reporter**

  - Se asigna al Responsable del Servicio, quedando reflejado como
    solicitante y referencia funcional del Hito.

- **Valoración Horas**

  - Inicialmente se informa con valor 0.

  - Este campo podrá actualizarse posteriormente durante la
    planificación detallada del proyecto.

## Implementación de Smart Checklist en la creación de Hitos

Con el objetivo de estandarizar la gestión de los proyectos del CCoE
desde su inicio, se ha implementado un Smart Checklist específico para
los Hitos, que se aplica automáticamente en el momento de su creación.
Este checklist define las fases del proyecto y las actividades
principales asociadas a cada una de ellas, sirviendo como guía operativa
y de control durante todo el ciclo de vida del Hito.

### Objetivo

Asegurar que todos los Hitos (proyectos operativos) sigan un flujo
homogéneo de fases, facilitando:

- La planificación inicial.

- El seguimiento del avance.

- La validación de entregables por fase.

- La trazabilidad del estado real del proyecto.

### Mecanismo de implementación

La implementación se realiza mediante un template de Smart Checklist que
se importa automáticamente al crear un Hito, sin intervención manual por
parte del usuario.

- **Nombre del template**: \[CCoE\] - Fases proyectos

- **ID del template**: 85429

- **Aplicación automática**:

  - Configurada para el tipo de ítem **Hito**.

  - El checklist se añade automáticamente en el momento de creación del
    Hito.

### Estructura del Smart Checklist

> El checklist está organizado por fases del proyecto, representadas
> como grupos, y cada fase contiene las actividades clave a validar
> antes de avanzar.

- **FASE 1 -- Solicitud Recibida**

  - Revisar información inicial.

  - Validar alcance preliminar.

  - Abrir canal de Teams.

- **FASE 2 -- Arquitectura en Iteración**

  - Entrega del documento de arquitectura de referencia.

  - Iteración y feedback.

  - Validación de solución madura.

- **FASE 3 -- Provisionamiento del Entorno**

  - Creación de la cuenta Cloud.

  - Asignar permisos de acceso al Cloud.

  - Provisionar Bitbucket.

  - Asignar permisos de acceso a Bitbucket.

  - Crear repositorios base.

  - Creación de infraestructura (IaC).

- **FASE 4 -- Despliegue Inicial**

  - PRs de infraestructura.

  - Despliegue de contenedores / funciones.

  - Verificación de componentes iniciales.

- **FASE 5 -- Pruebas y Ajustes**

  - Cambio de dominio en frontal y API.

  - Ajustes de infraestructura.

Cada ítem se incorpora inicialmente en estado **TODO**, sirviendo como
guía estructurada del avance del proyecto.

### Relación con la gestión del Hito

- El Smart Checklist no sustituye al workflow del Hito ni a los estados
  de Jira.

- Actúa como un elemento de control operativo complementario.

- Permite verificar que todas las actividades clave de una fase se han
  completado antes de avanzar a la siguiente.

### Edición y flexibilidad

El contenido del Smart Checklist:

- Puede ser editado (marcar, desmarcar, ajustar ítems, incorporar nuevos
  sin afectar el template) según las necesidades específicas del
  proyecto.

- No requiere modificar:

  - El Summary del Hito.

  - La descripción del Hito.

  - Los campos utilizados por automatizaciones.

Esto permite adaptar el checklist a particularidades del proyecto sin
afectar la estructura base ni las reglas automáticas asociadas al Hito.

### Beneficios

- Estandarización del ciclo de vida de los proyectos del CCoE.

- Mayor visibilidad del estado real del proyecto más allá del workflow.

- Reducción de errores y omisiones en fases críticas.

- Trazabilidad clara de las actividades realizadas por fase.

- Facilidad de adopción: el checklist aparece automáticamente al crear
  el Hito.

# Creación de subtareas (Requisitos)

## Creación de Subtareas desde Jira mediante Comentarios en el Hito

Una funcionalidad clave en la gestión del trabajo del CCoE es la
posibilidad de crear subtareas (Requisitos) automáticamente a partir de
comentarios realizados en los Hitos. Esta práctica permite convertir
interacciones informales en acciones concretas sin necesidad de crear
manualmente cada tarea, optimizando la trazabilidad y reduciendo el
tiempo de gestión.

### Paso a paso

1.  El usuario añade un comentario en el Hito (proyecto operativo o el
    Hito Gestión Continua).

2.  La automatización correspondiente detecta el comentario y genera una
    subtarea (Requisito) vinculada al Hito.

3.  La subtarea se crea con los campos predefinidos:

- **Summary**: incluye la etiqueta del Hito y el identificador del
  comentario.

- **Descripción**: el contenido del comentario.

- **Fechas**: fecha actual como inicio y fin planificada.

- **Valoración Horas**: 0 (editable posteriormente).

### Consideraciones importantes

- Para los Hitos estándar de proyecto, la creación de subtareas funciona
  sin restricciones,

- Limitación en el Hito Gestión Continua:

<!-- -->

- La automatización utiliza el valor del comentario para completar el
  campo Summary de la subtarea: CCoE - {{comment.body}}

- Debido a esta configuración, no se soportan comentarios con más de 255
  caracteres ni comentarios multilínea. Esto se debe a que el campo
  Summary en Jira tiene una longitud máxima y no admite saltos de línea.

- Recomendación:

  - Si el comentario excede el límite, resumir el contenido antes de
    publicarlo.

  - Para detalles extensos, explayarse dentro de la descripción de la
    propia subtarea y usar un título breve como comentario del Hito.

## Integración de Jira Cloud con Microsoft Teams

La integración entre Jira Cloud y Microsoft Teams permite simplificar la
creación de subtareas (Requisitos) a partir de conversaciones en los
canales del equipo, asegurando que las solicitudes o comentarios
relevantes no se pierdan y se transformen en acciones concretas dentro
del flujo de trabajo del CCoE.

### Objetivo

Facilitar la generación de subtareas en Jira basadas en comentarios
realizados en los canales de Teams, utilizando la automatización
previamente configurada en Jira para convertir comentarios en subtareas.

### Limitantes

Desde los hilos de conversación en Teams no es posible crear
directamente un comentario en Jira. Para resolver esta limitación, se
utiliza la funcionalidad del agente Jira Cloud en Teams, que permite
reenviar mensajes y convertirlos en comentarios dentro de un work item
en Jira.

La creación de subtareas para el Hito Gestión Continua no está soportada
para comentarios de Teams de más de 255 caracteres o multilíneas, dado
que, en la regla de automatización correspondiente del Hito Gestión
Continua, se incorpora el summary de la subtarea con el valor del
comentario (CCoE - {{comment.body}})

### Proceso paso a paso

1.  **Reenviar el mensaje al agente Jira Cloud**

    - En el mensaje del hilo de Teams, seleccionar la opción Forward y
      elegir destinatario Jira Cloud.

    - Esto enviará el contenido del mensaje al historial de conversación
      con el agente Jira Cloud.

> ![Interfaz de usuario gráfica, Texto, Aplicación El contenido generado
> por IA puede ser
> incorrecto.](media/image7.png){width="4.0546030183727035in"
> height="3.9276596675415574in"}

*(Imagen 1 muestra la ventana de reenvío con el mensaje original y el
destinatario Jira Cloud seleccionado).*

2.  **Acceder al historial con Jira Cloud en Teams**

    - Una vez reenviado, el mensaje aparecerá en el chat con el agente
      Jira Cloud.

    - Desde los tres puntos del mensaje, seleccionar la opción Comment
      in Jira, que también puede estar dentro del submenú More actions

![Interfaz de usuario gráfica, Aplicación El contenido generado por IA
puede ser incorrecto.](media/image8.png){width="1.8231714785651794in"
height="4.281847112860892in"}

*(Imagen 2 muestra el menú contextual con la opción "Comment in Jira").*

3.  **Crear el comentario en Jira**

    - Se abrirá una ventana donde se muestra el contenido del mensaje
      reenviado.

    - El usuario puede elegir:

      - El work item relacionado, que puede ser:

        - Un Hito específico del proyecto.

        - El Hito Gestión Continua para tareas transversales.

    - Confirmar la acción con Post comment.

![Interfaz de usuario gráfica, Texto El contenido generado por IA puede
ser incorrecto.](media/image9.png){width="4.375540244969379in"
height="4.7522681539807525in"}

*(Imagen 3 muestra la ventana de Jira Cloud en Teams con el mensaje, el
selector de sitio y la lista de work items disponibles).*

### Resultado

- El comentario se publica automáticamente en el Hito seleccionado en
  Jira.

- Gracias a las automatizaciones configuradas en Jira:

  - Si el Hito tiene la etiqueta CCoE, se genera una subtarea
    (Requisito) con el contenido del comentario.

  - Si el comentario se publica en el Hito Gestión Continua, la subtarea
    se crea y se asigna automáticamente al autor del comentario.

### Beneficios

- **Agilidad**: Permite convertir conversaciones en Teams en tareas
  formales sin salir del entorno colaborativo.

- **Trazabilidad**: Cada mensaje relevante queda registrado en Jira como
  comentario y subtarea.

- **Automatización**: Reduce la carga manual y asegura que las tareas se
  asignen correctamente.
