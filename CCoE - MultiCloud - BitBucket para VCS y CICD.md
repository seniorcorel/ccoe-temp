**BITBUCKET COMO SOLUCIÓN VCS Y CI/CD**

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
| 1.0                | DD/MM/AAAA         | Autor              | Primera versión del documento  |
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

[1. Introducción [4](#introducción)](#introducción)

[2. Aspectos positivos del uso de BitBucket para CICD
[5](#aspectos-positivos-del-uso-de-bitbucket-para-cicd)](#aspectos-positivos-del-uso-de-bitbucket-para-cicd)

[2.1. Ecosistema unificado
[5](#ecosistema-unificado)](#ecosistema-unificado)

[2.1.1. Integración nativa con Jira
[5](#integración-nativa-con-jira)](#integración-nativa-con-jira)

[2.1.2. Única herramienta para VCS y CI/CD
[5](#única-herramienta-para-vcs-y-cicd)](#única-herramienta-para-vcs-y-cicd)

[2.1.3. Unificación de logs
[6](#unificación-de-logs)](#unificación-de-logs)

[2.2. Herramienta única para varios proveedores
[6](#herramienta-única-para-varios-proveedores)](#herramienta-única-para-varios-proveedores)

[2.3. Integración sencilla DevSecOps
[6](#integración-sencilla-devsecops)](#integración-sencilla-devsecops)

[2.4. Ventajas generales [7](#ventajas-generales)](#ventajas-generales)

[2.4.1. Organización [7](#organización)](#organización)

[2.4.2. Agilidad [7](#agilidad)](#agilidad)

[2.4.3. Flexibilidad [8](#flexibilidad)](#flexibilidad)

[3. Autenticación OIDC [9](#autenticación-oidc)](#autenticación-oidc)

[4. Runners en Bitbucket
[10](#runners-en-bitbucket)](#runners-en-bitbucket)

[5. Pipelines de aplicaciones
[11](#pipelines-de-aplicaciones)](#pipelines-de-aplicaciones)

[5.1. Consideraciones clave para el diseño de pipelines
[11](#consideraciones-clave-para-el-diseño-de-pipelines)](#consideraciones-clave-para-el-diseño-de-pipelines)

[5.2. Descripción de la solución
[12](#descripción-de-la-solución)](#descripción-de-la-solución)

[5.2.1. Pipeline build-deploy-pre
[15](#pipeline-build-deploy-pre)](#pipeline-build-deploy-pre)

[5.2.2. Pipeline deploy-pro
[15](#pipeline-deploy-pro)](#pipeline-deploy-pro)

[6. Pipelines de infraestructura
[16](#pipelines-de-infraestructura)](#pipelines-de-infraestructura)

[7. Propuesta de implementación de Snyk
[17](#propuesta-de-implementación-de-snyk)](#propuesta-de-implementación-de-snyk)

[8. Conclusiones [18](#conclusiones)](#conclusiones)

# Introducción

La propuesta presentada en este documento se basa en el uso de Bitbucket
como herramienta principal para la gestión del control de versiones
(VCS) en nuestros entornos de desarrollo. No obstante, es importante
destacar que esta propuesta es igualmente aplicable a otras plataformas
como GitHub y GitLab. De hecho, estas alternativas ofrecen incluso mayor
flexibilidad en la definición y gestión de pipelines, aunque Bitbucket
cumple de manera sólida con los requerimientos actuales.

Bitbucket no solo proporciona un sistema de control de versiones basado
en Git, sino que también integra capacidades de integración y entrega
continua a través de Bitbucket Pipelines. Esta funcionalidad permite
definir flujos CI/CD de forma declarativa y adaptable, lo que convierte
a Bitbucket en una solución completa para la gestión del ciclo de vida
del software. Además, su integración nativa con herramientas del
ecosistema Atlassian, como Jira, y su curva de aprendizaje accesible,
refuerzan su posición como una opción eficiente y práctica frente a
otras soluciones del mercado.

# Aspectos positivos del uso de BitBucket para CICD

## Ecosistema unificado

En Bitbucket, el control de versiones, la integración continua y la
gestión de proyectos conviven de forma nativa. A continuación, se
desarrollan en detalle estos puntos.

### Integración nativa con Jira

Una de las principales fortalezas del ecosistema Atlassian es la
integración nativa entre Bitbucket y Jira, que permite una trazabilidad
completa entre el código y la gestión de tareas. Esta integración
facilita que cada commit, pull request o deployment pueda vincularse
directamente a una incidencia de Jira, lo que mejora la visibilidad del
progreso del desarrollo y permite un seguimiento más preciso del estado
de cada funcionalidad o corrección.

Además, desde Jira es posible visualizar el estado del código
relacionado con cada tarea (por ejemplo, si está en revisión o
desplegado), y desde Bitbucket se pueden consultar los detalles de las
incidencias asociadas, sin necesidad de cambiar de herramienta,
mejorando y acelerando el trabajo.

### Única herramienta para VCS y CI/CD

Bitbucket combina el control de versiones (VCS) con capacidades nativas
de CI/CD a través de Bitbucket Pipelines. Esta integración elimina la
necesidad de configurar herramientas externas o mantener múltiples
sistemas para gestionar el ciclo de vida del software.

Al centralizar tanto el código como los flujos de automatización en una
sola herramienta:

- Se simplifica la configuración de los entornos de integración y
  despliegue.

- Se reduce la complejidad operativa, ya que no es necesario gestionar
  credenciales ni integraciones entre sistemas separados.

- Se mejora la trazabilidad, ya que los pipelines están directamente
  vinculados a los repositorios y ramas correspondientes.

### Unificación de logs

Con Bitbucket Pipelines se puede visualizar los logs dentro de un único
panel. Desde el mismo dashboard del repositorio, puedes acceder a la
ejecución completa de una pipeline, ver cada paso del proceso (build,
test, deploy, etc.) y consultar los logs en tiempo real o históricos,
todo sin salir de la interfaz de Bitbucket. Todo esto facilita la
depuración, mejora la experiencia y reduce el tiempo de resolución de
incidencias.

## Herramienta única para varios proveedores

Bitbucket permite una mayor flexibilidad para trabajar con otros
entornos Cloud sin fricciones. De esta manera, Bitbucket actúa como un
repositorio único para todos los proyectos, independientemente de dónde
se desplieguen (AWS o Azure), mejorando la trazabilidad del código en
entornos distribuidos.

##  Integración sencilla DevSecOps

Bitbucket y otras herramientas como GitLab compatibles con entornos
multi-cloud proveen la oportunidad de incorporar seguridad de forma
automatizada en los flujos de trabajo de CI/CD. Gracias a su
compatibilidad con herramientas DevSecOps, permite añadir controles de
seguridad sin complicaciones, directamente en las pipelines.

- [Seguridad como parte del ciclo de desarrollo:]{.underline}

Se pueden integrar escaneos de seguridad desde las primeras etapas del
desarrollo, lo que ayuda a detectar vulnerabilidades antes de que el
código llegue a producción. Esto se alinea con la filosofía DevSecOps,
donde la seguridad es responsabilidad de todo el equipo, no solo del
equipo de seguridad.

- [Integración con herramientas de análisis de seguridad:]{.underline}

Bitbucket Pipelines se puede integrar fácilmente con herramientas como
Snyk (análisis de dependencias y contenedores) y SonarQube (análisis
estático de código).

- [Alertas y reportes:]{.underline}

Los resultados de los escaneos pueden integrarse con Jira en el caso de
Bitbucket para crear automáticamente tickets de seguimiento. También se
pueden visualizar en dashboards, lo que facilita la auditoría y el
cumplimiento normativo.

## Ventajas generales

### Organización

- [Centralización total del flujo de trabajo en el
  repositorio:]{.underline}

En Bitbucket, todo lo relacionado con un proyecto está en un solo lugar:
código, pipelines, documentación, historial de cambios, pull requests y
configuraciones.

- [Pipelines definidos dentro del repositorio:]{.underline}

Bitbucket utiliza un archivo YAML (bitbucket-pipelines.yml) que vive
dentro del propio repositorio, que permite desplegar nuevas pipelines
rápidamente desvinculadas de la infraestructura, y sin necesidad de
mantenimiento con Terraform.

- [Gestión de proyectos y equipos más sencilla:]{.underline}

Bitbucket permite organizar los repositorios en proyectos, asignar
permisos por equipo o usuario, y mantener una jerarquía clara.

- [Escalabilidad organizativa:]{.underline}

Bitbucket está diseñado para escalar con equipos y organizaciones,
permitiendo mantener una estructura clara incluso con decenas o cientos
de repositorios.

### Agilidad

- [Configuración rápida y simplificada:]{.underline}

En Bitbucket, puedes tener un pipeline funcional en minutos con solo
añadir un archivo bitbucket-pipelines.yml al repositorio.

- [Iteración más rápida en los flujos de CI/CD:]{.underline}

Los cambios en los pipelines se versionan junto con el código, lo que
permite probar y ajustar rápidamente sin depender de plantillas
externas.

- [Feedback inmediato y visual:]{.underline}

Bitbucket ofrece una interfaz clara y visual para ver el estado de cada
pipeline, con logs accesibles y errores destacados.

### Flexibilidad

- [Control total sobre la configuración del pipeline:]{.underline}

Todo el flujo de CI/CD se define en un único archivo YAML dentro del
repositorio, lo que permite, versionar y auditar los cambios, crear
ramas con pipelines distintos para pruebas o entornos específicos y
reutilizar configuraciones entre proyectos.

- [Facilidad en el uso de IAC:]{.underline}

A la hora de realizar despliegues usando Terraform, si se requiere
realizar un "terraform destroy" puede conllevar la creación de una
pipeline entera para poder realizarlo. Con Bitbucket no es necesario
crear una pipeline completamente nueva. Puedes añadir un paso
condicional o una rama específica en el mismo archivo
bitbucket-pipelines.yml para ejecutar "terraform destroy" cuando sea
necesario.

- [Triggers basados en eventos:]{.underline}

Bitbucket y herramientas como GitHub o GitLab aportan gran flexibilidad
a la hora de trabajar con triggers de pipelines basados en más eventos
que los commits, ya que permiten triggers basados en pull requests y
otros eventos.

# Autenticación OIDC

Bitbucket Pipelines y otras herramientas como GitHub Actions o CircleCI,
permiten autenticarse de forma segura y sin necesidad de almacenar
claves de acceso al utilizar OIDC (OpenID Connect) para asumir roles en
AWS. Esta integración mejora la seguridad y simplifica la gestión de
credenciales en entornos de CI/CD.

Los tokens OIDC son de corta duración y se generan dinámicamente por
Bitbucket en cada ejecución de pipeline, se puede limitar el acceso por
repositorio, rama o incluso por paso de pipeline. Todo es gestionado
mediante políticas de confianza en AWS y configuración en Bitbucket,
eliminando la necesidad de rotar claves manualmente.

![Gráfico El contenido generado por IA puede ser
incorrecto.](media/image1.png){width="6.299305555555556in"
height="2.1256944444444446in"}

# Runners en Bitbucket

Bitbucket, GitLab, GitHub\... aportan una posibilidad de reducir los
costes operativos mediante el uso de self-hosted runners, especialmente
cuando se combinan con una estrategia de autoescalado eficiente.

Bitbucket permite ejecutar pipelines en runners autogestionados, en
lugar de usar la infraestructura compartida de Atlassian. Además, ofrece
un autoscaler oficial que permite lanzar y detener automáticamente
instancias en función de la demanda de ejecución de pipelines. Esto
significa que:

- Las instancias solo se ejecutan cuando hay pipelines en cola.

- Se pueden usar tipos de instancia optimizados por coste (como spot
  instances).

- Se puede escalar horizontalmente sin intervención manual.

Por último, en el caso de Bitbucket, este incluye una cantidad mensual
de minutos gratuitos de ejecución en sus planes de pago, lo que permite
cubrir parte de la carga de trabajo sin coste adicional. Esto es
especialmente útil para proyectos pequeños o medianos, o para entornos
de desarrollo y pruebas.

El uso de self-hosted runners con autoscaling en Bitbucket permite
optimizar significativamente los costes operativos al poder elegir donde
tener los runners.

# Pipelines de aplicaciones

## Consideraciones clave para el diseño de pipelines

Se han tenido en cuenta las respuestas a las siguientes incógnitas, para
el diseño de pipelines estándar que se utilizarán en despliegues de ECS:

- **Se debe generar un solo repositorio para PRE y para PRO, o un
  repositorio para cada entorno?**

> Se creará un repositorio único para los dos entornos.

- **Se haré uso de GitHub Flow o GitFlow?**

> Se hará uso de GitHub Flow.

- **Se desplegarán uno o dos ECR por aplicación (PRE y PRO)?**

> Se desplegarán dos repositorios ECR, uno por entorno.

- **Qué debe ocurrir cuando se hace merge de ramas feat o fix con
  main?**

> Se acuerda que el proceso CI/CD se ejecutará automáticamente para el
> entorno PRE, mientras que solo el CI se ejecutará automáticamente para
> el entorno PRO.

- **Las pipelines deben existir en el mismo repositorio o en uno
  diferente al código?**

> Existirán en un repositorio diferente. En el repositorio del código
> solo existirán pipelines que simplemente invocan a las pipelines que
> están en el repositorio específico de pipelines. El motivo, para
> evitar que cambios en la lógica de las pipelines desencadenen la
> construcción de una nueva imagen y despliegue en PRE, y por seguridad.

- **Deben existir pipelines separadas para CI y para CD?**

> Sí, deben estar separadas.

- **Se deben pasar los checks y scan en la construcción de ambas
  imágenes (PRE y PRO)?**

> Sí, deben pasar los controles en ambas ocasiones.

- **Se deben utilizar pipelines parametrizadas?**

> Se pueden utilizar pipelines parametrizadas en código que pueda
> permitir su reutilización. Se debe evitar pipelines parametrizadas que
> acepten datos de entrada manuales.

- **Quién se encarga de implementar el sistema de versioning?**

> El CCoE se encargará de utilizar el Commit SHA para el versionado de
> las imágenes de docker a las que se haga push a ECR.

## Descripción de la solución

A continuación, se detallan las peculiaridades de la solución para una
gestión eficiente en BitBucket, del ciclo de vida de las aplicaciones
del Gobierno de Aragón desplegadas en AWS ECS.

- Se creará un BitBucket Project por aplicación.

- Se creará un usuario específico que servirá como service account para
  cada aplicación. Este usuario permitirá la interacción entre distintos
  repositorios del mismo proyecto, y tendrá permisos mínimos necesarios.
  Se prefiere un usuario con un App Password antes que un OAuth
  Consumer, ya que este último da acceso a todo el Workspace y no se
  puede limitar por repositorio.

![Escala de tiempo El contenido generado por IA puede ser
incorrecto.](media/image2.png){width="6.299305555555556in"
height="1.5125in"}

Se propone crear un repositorio de pipelines por proyecto. En este
repositorio, se crearán cuatro pipelines para mejorar la seguridad,
trazabilidad y saber específicamente la pipeline de qué entorno se está
ejecutando en cada momento:

- Pipeline **ci-pre**

- Pipeline **cd-pre**

- Pipeline **ci-pro**

- Pipeline **cd-pre**

En el repositorio donde se almacena el código de la aplicación o
componente, se propone crear dos pipelines:

- Pipeline **build-deploy-pre**

- Pipeline **deploy-pro**

![Diagrama El contenido generado por IA puede ser
incorrecto.](media/image3.png){width="6.299305555555556in"
height="4.302777777777778in"}

El tipo de despliegue que se está considerando principalmente es
mediante Rolling Updates en ECS, por medio de AWS CLI, ya que será la
estrategia de despliegue que se utilizará en la mayoría de casos.

En Escenarios donde se necesite despliegues más avanzados del tipo
Canary o Blue/Green, se propone realizar integración con AWS CodeDeploy,
y desplegar los Services en ECS especificando el deployment_controller
de tipo CODE_DEPLOY.

Para despliegues de tipo Canary o Blue/Green, será necesario que los
desarrolladores adapten la aplicación y estén preparados para sacar
provecho de este tipo de despliegue. Los desarrolladores deben contar
con estrategias y herramientas que permitan realizar pruebas para
determinar si un despliegue ha sido satisfactorio.

![Diagrama El contenido generado por IA puede ser
incorrecto.](media/image4.png){width="6.299305555555556in"
height="4.277083333333334in"}

### Pipeline build-deploy-pre

La pipeline de PRE se ejecutará automáticamente cuando se haga un pull
request y se haga un merge de ramas con main. Es flujo de esta pipeline
será el siguiente:

![Diagrama El contenido generado por IA puede ser
incorrecto.](media/image5.png){width="4.576005030621173in"
height="1.493721566054243in"}

Las funciones de esta Pipeline son las siguientes:

- Invocar la pipeline CI del repositorio de pipelines para el entorno de
  PRE, para construir el artefacto, la imagen de Docker, que se
  almacenará en ECR.

- Invocar la pipeline CD del repositorio de pipelines para el entorno de
  PRE, para desplegar automáticamente los cambios mergeados en la rama
  main.

- Finalmente, invocará la pipeline CI del repositorio de pipelines para
  el entorno de PRO, y actualizará el valor de la imagen construida para
  PRO.

### Pipeline deploy-pro

La pipeline **deploy-pro** se ejecutará manualmente, y cumplirá la
función de desplegar en PRO, obteniendo la versión de la imagen a
desplegar, previamente actualizada por la pipeline de
**build-deploy-pre** en SSM Parameter Store con AWS CLI.

![Diagrama El contenido generado por IA puede ser
incorrecto.](media/image6.png){width="4.6624431321084865in"
height="1.5841305774278216in"}

# Pipelines de infraestructura

Se propone crear las siguientes pipelines en los repositorios de
infraestructura:

- Pipeline infra general PRE

- Pipeline bases de datos PRE

- Pipeline secretos PRE

- Pipeline infra general PRO

- Pipeline bases de datos PRO

- Pipeline secretos PRO

Se propone hacer uso de un solo repositorio, con separación de
directorios para entornos de PRE y PRO, lo que permitirá aplicar el
principio de **DRY (don't repeat yourself)** y reutilizar código de
forma eficiente. A continuación, se muestra como ejemplo la estructura
de un repositorio de infraestructura:

![Texto El contenido generado por IA puede ser
incorrecto.](media/image7.png){width="4.081878827646544in"
height="3.353576115485564in"}

Para evitar que se disparen todas las pipelines al detectarse cambios en
la rama main, se proponer hacer uso de la feature **condition** de
BitBucket, que permite a las pipelines hacer seguimiento de cambios en
directorios específicos.

# Propuesta de implementación de Snyk

Se propone implementar [Snyk](https://snyk.io) como solución integral de
seguridad DevSecOps en Bitbucket, aprovechando su [integración
nativa](https://www.atlassian.com/devops/security-tutorials/bitbucket-pipelines-snyk)
a través del [\"Snyk App for Bitbucket
Cloud\"](https://bitbucket.org/blog/introducing-the-new-snyk-app-for-bitbucket-cloud)
y [\"Snyk
pipe\"](https://docs.snyk.io/integrations/ci-cd-integrations/bitbucket-pipelines-integration-overview)
para Bitbucket Pipelines. Esta integración nativa simplifica el proceso
de asegurar nuestros flujos de desarrollo, permitiendo escanear de forma
automática:

- Código fuente (SAST)

- Dependencias de código abierto y vulnerabilidades

- [Imágenes de
  contenedores](https://snyk.io/product/container-vulnerability-management/)
  y sus dependencias

- Configuraciones de [Infraestructura como Código
  (IaC)](https://snyk.io/product/infrastructure-as-code-security/) para
  Terraform, CloudFormation, Kubernetes y ARM templates

- Análisis de cumplimiento normativo y mejores prácticas de seguridad

- Identificación de problemas de licencias en componentes open source

La integración permite:

- Visibilidad de problemas de seguridad directamente en la interfaz de
  Bitbucket a través de la pestaña Security

- Escaneo automático en pull requests mediante Code Insights

- Análisis de seguridad integrado en los pipelines de CI/CD

- Recomendaciones de corrección y sugerencias de fixes

- Monitoreo continuo de vulnerabilidades

Mientras esta herramienta no esté implementada, se mantendrá el nivel de
seguridad actual que incluye [Checkov](https://www.checkov.io) para
análisis de IaC y el Scan on Push para las imágenes de contenedores.
Esta solución temporal asegura que no haya brechas en nuestras prácticas
de seguridad durante el periodo de transición.

# Conclusiones

Bitbucket se consolida como una plataforma robusta y eficaz para la
gestión del ciclo de vida del software, integrando control de versiones
y automatización CI/CD en un entorno unificado. Aunque existen
alternativas como GitHub o GitLab que ofrecen mayor flexibilidad en
ciertos aspectos, Bitbucket responde de forma sólida a los
requerimientos actuales, especialmente cuando se aprovechan sus
capacidades de integración con el ecosistema Atlassian y su
compatibilidad con entornos cloud híbridos.

A pesar de algunas limitaciones funcionales, estas pueden ser abordadas
mediante soluciones prácticas y una arquitectura bien diseñada. Con el
uso de self-hosted runners y estrategias de autoscaling, Bitbucket no
solo mantiene la competitividad técnica, sino que también permite
optimizar costes operativos. En definitiva, con una implementación
adecuada, Bitbucket se posiciona como una opción plenamente válida y
competitiva frente a otras soluciones del mercado.
