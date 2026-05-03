**Información CI/CD**

Ficha de control documental

+---------------------------------------------------------------------------------------------+
| Información del documento                                                                   |
+=====================================+=======================================================+
| **Versión**                         | 2.0                                                   |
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
| 1.0                | 07/07/2025         | David Madorran     | Primera versión del documento  |
|                    |                    | Torralba           |                                |
+--------------------+--------------------+--------------------+--------------------------------+
| 2.0                | 23/07/2025         | David Madorran     | Segunda versión del documento  |
|                    |                    | Torralba           |                                |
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

2\. Descripción general [5](#descripción-general)

2.1. Flujo de los pipelines [6](#flujo-de-los-pipelines)

2.2. Inicio de los pipelines [8](#inicio-de-los-pipelines)

2.3. Logs de los pipelines [8](#logs-de-los-pipelines)

2.3.1. Información de los logs y errores
[9](#información-de-los-logs-y-errores)

3\. Integración Continua (CI) [10](#integración-continua-ci)

4\. Despliegue Continuo (CD) [12](#despliegue-continuo-cd)

5\. Arquitectura CI/CD específica para AWS Lambda
[13](#arquitectura-cicd-específica-para-aws-lambda)

5.1.1. Estructura de repositorios: Un repositorio por función Lambda
[13](#estructura-de-repositorios-un-repositorio-por-función-lambda)

5.1.2. Uso de contenedores Docker en Lambda
[13](#uso-de-contenedores-docker-en-lambda)

5.1.2.1. Ventajas de usar contenedores en Lambda:
[13](#ventajas-de-usar-contenedores-en-lambda)

5.1.3. Separación de responsabilidades: SAM para empaquetado, Terraform
para infraestructura
[14](#separación-de-responsabilidades-sam-para-empaquetado-terraform-para-infraestructura)

5.1.3.1. SAM (Serverless Application Model)
[14](#sam-serverless-application-model)

5.1.3.2. Terraform [14](#terraform)

5.1.4. Justificación de la separación SAM/Terraform
[15](#justificación-de-la-separación-samterraform)

5.1.5. Flujo CI/CD para Lambda con SAM y Terraform
[15](#flujo-cicd-para-lambda-con-sam-y-terraform)

5.1.5.1. Pipeline CI (Código de la función):
[15](#pipeline-ci-código-de-la-función)

5.1.5.2. Pipeline CD (Despliegue): [16](#pipeline-cd-despliegue)

5.1.6. Estructura de proyecto Lambda con Docker
[16](#estructura-de-proyecto-lambda-con-docker)

5.1.6.1. Ejemplo de Dockerfile optimizado para Lambda:
[17](#ejemplo-de-dockerfile-optimizado-para-lambda)

5.1.7. Configuración bitbucket-pipelines.yml para Lambda con Docker
[18](#configuración-bitbucket-pipelines.yml-para-lambda-con-docker)

5.1.8. Integración con Terraform para el despliegue
[19](#integración-con-terraform-para-el-despliegue)

5.1.9. Ventajas del enfoque Docker + SAM + Terraform
[20](#ventajas-del-enfoque-docker-sam-terraform)

5.1.10. Conclusión y recomendaciones La arquitectura correcta para
Lambda en CI/CD requiere:
[20](#conclusión-y-recomendaciones-la-arquitectura-correcta-para-lambda-en-cicd-requiere)

6\. ANEXO: Utilización de las funcionalidades de Bitbucket
[21](#anexo-utilización-de-las-funcionalidades-de-bitbucket)

6.1. Escrutinio y descarga de logs de pipelines
[21](#escrutinio-y-descarga-de-logs-de-pipelines)

6.2. Inicio manual de un pipeline [21](#inicio-manual-de-un-pipeline)

# Introducción

Este documento tiene como objetivo informar sobre la implementación del
ciclo CI/CD. Los repositorios de código están alojados en Bitbucket, y
el proceso de CI/CD se gestiona mediante los pipelines de Bitbucket para
automatizar las pruebas, la integración y el despliegue.

# Descripción general

El ciclo CI/CD se encuentra dividido en los entornos de preproducción
(pre) y producción (pro). Cada aplicación tendrá su propio repositorio
de Bitbucket desde el que se dispararán los pipelines necesarios.

Cada paso del ciclo se encuentra dividido en dos pipelines, uno situado
en el repositorio propio de la aplicación y el otro en el repositorio
central dedicado a pipelines (xxxx-pipelines). El pipeline situado en el
repositorio de la aplicación tiene como función inicializar y aportar
datos al pipeline centralizado el cual realizará todas las acciones del
paso del ciclo en el que se encuentra. Esta división en dos pipelines es
debido a motivos de seguridad, ya que los desarrolladores solo tienen
acceso de lectura al repositorio centralizado de pipelines, evitando así
modificaciones accidentales a los pipelines del ciclo.

Como vista general, si se realiza un commit en la Branch main de alguno
de los repositorios empezará el ciclo, iniciando en primer lugar el
pipeline de PRE CI, si este se ejecuta correctamente, se inicia PRE CD,
si este se ejecuta correctamente, se ejecuta PRO CI. Finalmente, el paso
de PRO CD sólo se inicia manualmente, cuando se determine que es seguro
y no habrá problemas.

![Interfaz de usuario gráfica, Aplicación El contenido generado por IA
puede ser incorrecto.](media/image1.png){width="5.197916666666667in"
height="3.0625in"}

## Flujo de los pipelines

1.  En repositorio de código de una aplicación se realiza un commit en
    la rama "main". Commits en otras ramas no provocan el inicio de todo
    el proceso.

2.  Esto provoca el inicio del pipeline PRE CI en el repositorio de la
    aplicación.

3.  Este pipeline se encarga de iniciar el pipeline de mismo nombre en
    el repositorio "xxxx-pipelines", aportándole los datos necesarios
    para realizar todos los pasos de CI. Este pipeline se quedará en
    espera mientras el otro esté en ejecución, solo finalizando
    correctamente cuando el anterior también finalice correctamente.

4.  El pipeline del repositorio de pipelines realizará todos los pasos
    de CI (detallados en su apartado dedicado, [punto 3](#_CI)).

5.  Si el pipeline del repositorio de la aplicación finaliza
    correctamente sin ser interrumpido, en el repositorio de la
    aplicación comenzará automáticamente el pipeline de PRE CD.

6.  Este pipeline se encarga de iniciar el pipeline de mismo nombre en
    el repositorio "xxxx-pipelines", aportándole los datos necesarios
    para realizar todos los pasos de CD. Este pipeline se quedará en
    espera mientras el otro esté en ejecución, solo finalizando
    correctamente cuando el anterior también finalice correctamente.

7.  El pipeline del repositorio de pipelines realizará todos los pasos
    de CD (detallados en su apartado dedicado, [punto
    4](#despliegue-continuo-cd)).

8.  Si el pipeline del repositorio de la aplicación finaliza
    correctamente sin ser interrumpido, en el repositorio de la
    aplicación comenzará automáticamente el pipeline de PRO CI.

9.  Este pipeline se encarga de iniciar el pipeline de mismo nombre en
    el repositorio "xxxx-pipelines", aportándole los datos necesarios
    para realizar todos los pasos de CI. Este pipeline se quedará en
    espera mientras el otro esté en ejecución, solo finalizando
    correctamente cuando el anterior también finalice correctamente.

10. El pipeline del repositorio de pipelines realizará todos los pasos
    de CI (detallados en su apartado dedicado, [punto 3](#_CI)).

11. Tras la finalización correcta del pipeline de PRO CI, se realizarán
    las comprobaciones necesarias para determinar la estabilidad y
    funcionamiento correcto de esta versión de la aplicación.

12. Si se determina que está listo para desplegar en pro, se iniciará
    manualmente el pipeline PRO CD en el repositorio de la aplicación.

13. Este pipeline se encarga de iniciar el pipeline de mismo nombre en
    el repositorio "xxxx-pipelines", aportándole los datos necesarios
    para realizar todos los pasos de CD. Este pipeline se quedará en
    espera mientras el otro esté en ejecución, solo finalizando
    correctamente cuando el anterior también finalice correctamente.

14. El pipeline del repositorio de pipelines realizará todos los pasos
    de CD (detallados en su apartado dedicado, [punto
    4](#despliegue-continuo-cd)).

![Diagrama El contenido generado por IA puede ser
incorrecto.](media/image2.png){width="4.23127624671916in"
height="6.375in"}

## Inicio de los pipelines

Los pipelines del ciclo CI/CD pueden ser iniciadas de tres formas:

- **Commit en rama "main":** El pipeline PRE CI se inicia cuando detecta
  un commit en dicha rama en el repositorio de la aplicación.

- **Iniciada tras otra Pipeline:** PRE CD se ejecuta automáticamente
  tras PRE CI y PRO CI tras este.

- **Manual:** El pipeline PRO CD se ejecuta manualmente en el
  repositorio de la aplicación solamente en el caso de que tras las
  pruebas necesarias se determine que es seguro aplicar los cambios en
  el entorno de producción.

Existe la posibilidad en los repositorios de código de crear
restricciones para evitar pusheos directos a la rama "**main**". En este
caso, las pipelines que se inician tras Commits en rama "main" se
iniciarán automáticamente después de mergear (tras aprobar una Pull
Request) los Commits de una rama diferente a "main".

## Logs de los pipelines

Los pipelines se inician en los repositorios de las aplicaciones, pero
la ejecución de los pasos del ciclo se ejecuta en los pipelines del
repositorio llamado "xxxx-pipelines". Por esto, para consultar los logs
de los pipelines hay que consultar los dos repositorios en su apartado
de pipelines. Al final del paso **"pipe: ..."** del pipeline de la
aplicación se encuentra un link hacia el pipeline iniciado en el
repositorio de pipelines:

![](media/image3.png){width="6.299305555555556in"
height="0.2465277777777778in"}

![Texto El contenido generado por IA puede ser
incorrecto.](media/image4.png){width="6.299305555555556in"
height="1.6409722222222223in"}

### Información de los logs y errores

Los logs del repositorio propio de la aplicación detallan el proceso por
el que se inicializa el pipeline en el repositorio centralizado de
pipelines. Los errores que se pueden detectar en este log pueden ser de
dos tipos:

- [Problema realizando la inicialización del pipeline
  centralizado:]{.underline} Detallará el tipo de error que ha ocurrido.

- [Se ha interrumpido el proceso del pipeline centralizado:]{.underline}
  Si se ha interrumpido el proceso del pipeline centralizado, en estos
  logs aparecerá el hecho de que ha ocurrido, pero no el motivo. Para
  ver el motivo de este error habrá que visitar los logs del repositorio
  centralizado.

Los logs del repositorio centralizado de pipelines detallan todo el
proceso del ciclo CI/CD. Los errores que se pueden detectar en estos
logs serán muy variados ya que serán fallos de los pasos tomados durante
el ciclo, así que habrá que referirse a los diferentes apartados del
ciclo para entender porqué ha fallado el pipeline.

# Integración Continua (CI)

El funcionamiento de los pipelines de CI es prácticamente idéntico tanto
en preproducción como en producción. La diferencia entre ambos entornos
se encuentra en las interrupciones programadas de la ejecución de estos,
mientras que en preproducción la ejecución se detiene cuando detecta al
menos una vulnerabilidad CRITICAL, en producción también se detendrá si
detecta al menos una vulnerabilidad HIGH.

El CI se inicia en el pipeline del repositorio de aplicaciones, aunque
este no realiza ninguna de los pasos propios del CI, este pipeline solo
tiene una función, iniciar el pipeline de CI en el repositorio
centralizado y en el entorno de preproducción, después de que termine
correctamente el pipeline centralizado, pasar a ejecutar el pipeline PRE
CD del repositorio de la aplicación. Por este motivo el resto de este
apartado detallará los pasos propios al CI, los cuales son procesados
únicamente en los pipelines del repositorio centralizado.

- **[Setup del pipeline]{.underline}**

Durante el inicio del pipeline se realizan todas las configuraciones
iniciales necesarias para realizar el CI. Las acciones realizadas son,
establecer variables, instalar dependencias, clonar el repositorio de
aplicaciones, configurar las credenciales necesarias y comprobar que el
repositorio al que se subirá la imagen existe. Este apartado dura hasta
el siguiente paso (no incluido) del pipeline:

![](media/image5.png){width="6.299305555555556in" height="0.25625in"}

Los siguientes apartados de este documento corresponderán a los
siguientes pasos del pipeline, empezando por el descrito en la imagen.

- **[Escaneo del código]{.underline}**

En este apartado se realizará un escaneo del código de la aplicación a
través de Lacework en el que almacenará los resultados en una carpeta
interna para posteriormente generar un reporte. Este escaneo detectará
diferentes vulnerabilidades que serán clasificadas según su riesgo de
mayor a menor: Critical, High, Medium y Low. El paso correspondiente a
este apartado es el de la imagen del apartado anterior.

- **[Construcción de la imagen]{.underline}**

Tras el escaneo del código del repositorio se realizará la generación de
la imagen tanto para ECS como Lambda.

- **[Escaneo de la imagen generada y creación del reporte de
  seguridad]{.underline}**

Nada más finalizar la generación de la imagen, esta será escaneada con
el mismo proceso que el código. Cuando este ha finalizado, se ejecutará
el script de generación del reporte de seguridad. Este script se
encargará de combinar la información recopilada en los dos escaneos para
generar el reporte, el cual será subido a un s3, llamado
"id-cuenta-lacework-reports", en la cuenta de AWS del proyecto.
Seguidamente a través de los webhooks de Teams se enviará un resumen del
reporte al canal de Teams del proyecto. Este reporte contendrá links (a
través de "presigned" URLs) al reporte y parte de estes, tal y cómo se
puede ver en la imagen siguiente.

![Texto El contenido generado por IA puede ser
incorrecto.](media/image6.png){width="3.323273184601925in"
height="3.2283858267716536in"}

- **[Subida de la imagen]{.underline}**

Si al final de todo el proceso anterior, las vulnerabilidades detectadas
están dentro de los límites aceptables para cada entorno, ningún
Critical para preproducción y ningún Critical ni High para producción,
la imagen generada será subida a su repositorio correspondiente, lista
para ser usada en CD. En caso de que se hayan encontrado
vulnerabilidades no aceptables, el pipeline fallará deliberadamente.

# Despliegue Continuo (CD)

Los pipelines de CD se encargan del despliegue de las imágenes generadas
durante CI. En el inicio de los pipelines, estos se comportan de manera
similar en ambos entornos, instalando dependencias, generando variables
de entorno, ejecutando scripts iniciales y configurando las credenciales
necesarias. Todo esto es hasta el paso "./scripts/cd/deploy-ecs.sh" del
pipeline, el cual no forma parte del setup del pipeline.

Este paso inicia en ambos entornos el script de despliegue. En
preproducción el despliegue se realizará de manera directa, y se harán
pruebas de salud para comprobar que se ha realizado correctamente. En
producción si las pruebas de salud finales han fallado, se realizará un
rollback a la anterior imagen (la que estaba en uso antes del inicio del
CD).

A grandes rasgos, el script realiza los siguientes pasos:

- Extrae información necesaria de SSM.

- Registra una nueva "Task definition"

- Comprueba si existe el servicio de ECS. Si no existe crea uno nuevo.

- Si existe el servicio de ECS, lo actualiza.

- Realiza pruebas de salud del servicio, si en producción estas pruebas
  fallan, se realizará un rollback al estado anterior.

- Guarda toda la información relevante a SSM para que esté disponible
  para la siguiente ejecución.

# Arquitectura CI/CD específica para AWS Lambda

Las funciones Lambda requieren una arquitectura CI/CD específica que
respete los principios de ingeniería de software modernos. La
centralización de múltiples funciones Lambda en un único repositorio es
un antipatrón que debe evitarse.

###  Estructura de repositorios: Un repositorio por función Lambda

Cada función Lambda debe tener su propio repositorio Git independiente.
Esta decisión arquitectónica es fundamental por las siguientes razones:

- **Ciclo de vida independiente:** Cada Lambda evoluciona a su propio
  ritmo. Centralizar múltiples funciones fuerza despliegues innecesarios
  y aumenta el riesgo.

- **Versionado semántico real:** Imposible mantener versionado coherente
  cuando múltiples funciones comparten versión.

- **Segregación de responsabilidades:** Equipos pueden trabajar en sus
  funciones sin afectar a otros.

- **Pipeline específico:** Cada función puede tener sus propias
  validaciones, tests y configuraciones.

- **Rollback granular:** Problemas en una función no requieren rollback
  de todas las demás.

- **Auditoría y compliance:** Trazabilidad clara de cambios por función.

- **Permisos granulares:** Control de acceso específico por función
  según criticidad.

<!-- -->

- **Antipatrón para evitar:** Repositorio monolítico con múltiples
  Lambdas rompe el principio de responsabilidad única y crea
  acoplamiento innecesario.

### Uso de contenedores Docker en Lambda

Las funciones Lambda se despliegan utilizando imágenes de contenedor
Docker, no archivos ZIP. Esta decisión está basada en evidencia empírica
y mejoras significativas de AWS:

#### Ventajas de usar contenedores en Lambda:

- **Rendimiento mejorado:** AWS ha mejorado el rendimiento de cold start
  de contenedores en aproximadamente 15x. Para Python, las imágenes de
  contenedor superan significativamente a las funciones ZIP cuando
  superan los 200MB.

- **Mayor límite de tamaño:** Hasta 10GB vs 250MB descomprimido para
  ZIP, permitiendo incluir modelos ML, bibliotecas pesadas, etc.

- **Multi-stage builds:** Optimización del tamaño de imagen separando
  dependencias de build y runtime.

- **Portabilidad:** La misma imagen puede ejecutarse en Lambda, Fargate
  o ECS sin cambios.

- **Herramientas estándar:** Uso de Docker, herramienta ubicua en el
  desarrollo de software moderno.

- **Cross-compilation sencilla:** Fácil compilación para x86 y ARM64
  usando buildx.

### Separación de responsabilidades: SAM para empaquetado, Terraform para infraestructura

> La arquitectura correcta separa claramente las responsabilidades:

#### SAM (Serverless Application Model)

> SAM se utiliza exclusivamente para:

- **Build de imágenes Docker:** sam build \--use-container para
  construir la imagen de contenedor

- **Testing local con Docker:** sam local start-lambda para ejecutar la
  función en contenedor local

- **Gestión de dependencias:** Instalación de dependencias dentro del
  contenedor

- **Push a ECR:** sam package para subir la imagen a Amazon ECR

#### Terraform

> Terraform gestiona toda la infraestructura como código (IaC):

- **Recursos AWS:** Lambda, API Gateway, EventBridge, SQS, SNS, etc.

- **Configuración de Lambda:** Variables de entorno, timeouts, memoria,
  concurrencia

- **Permisos IAM:** Roles y políticas de seguridad

- **Networking:** VPC, subnets, security groups

- **Integraciones:** Triggers, destinos, DLQ

- **Referencia a imagen ECR:** URI de la imagen Docker construida por
  SAM

### Justificación de la separación SAM/Terraform

> Esta separación es crítica porque:

1.  Ciclos de vida diferentes:

- El código de la aplicación cambia frecuentemente (múltiples veces al
  día)

- La infraestructura cambia ocasionalmente (timeouts, memoria, permisos)

- Mezclar ambos fuerza actualizaciones de infraestructura innecesarias

2.  Equipos diferentes:

- Desarrolladores: Modifican código y lógica de negocio

- DevOps/SRE: Gestionan infraestructura, seguridad y configuración

- Usar solo SAM mezcla responsabilidades

3.  Riesgos de seguridad:

- Cambios de código no deben poder modificar permisos IAM
  accidentalmente

- La infraestructura requiere revisiones y aprobaciones más estrictas

4.  Gestión de estado:

- Terraform mantiene estado de infraestructura en S3 con locking

- SAM no tiene gestión de estado robusta para infraestructura compleja

### Flujo CI/CD para Lambda con SAM y Terraform

> El flujo correcto separa claramente las fases:

#### Pipeline CI (Código de la función):

1.  Checkout del código del repositorio de la función

2.  Validación de sintaxis y linting

3.  Tests unitarios del código de la función

4.  SAM Build: Compilación y resolución de dependencias

5.  Escaneo de seguridad con Lacework (código y dependencias)

6.  SAM Package: Creación del artefacto (imagen Docker)

7.  Upload a S3/ECR: Almacenamiento del artefacto versionado

8.  Generación de metadatos: Version, SHA, ubicación del artefacto

#### Pipeline CD (Despliegue):

1.  Recuperar metadatos del artefacto a desplegar

2.  Terraform Plan: Verificar cambios de infraestructura

3.  Terraform Apply: Actualizar función con nuevo artefacto

4.  Smoke tests: Validación básica de la función

5.  Rollback automático: Si falla validación o métricas

### Estructura de proyecto Lambda con Docker

Estructura recomendada para cada repositorio de función Lambda usando
contenedores:

![Texto El contenido generado por IA puede ser
incorrecto.](media/image7.png){width="6.299305555555556in"
height="3.783333333333333in"}

#### Ejemplo de Dockerfile optimizado para Lambda:

![Interfaz de usuario gráfica, Texto El contenido generado por IA puede
ser incorrecto.](media/image8.png){width="6.299305555555556in"
height="5.719444444444444in"}

### Configuración bitbucket-pipelines.yml para Lambda con Docker

Ejemplo de pipeline para Lambda con separación SAM/Terraform:

![Texto El contenido generado por IA puede ser
incorrecto.](media/image9.png){width="5.006199693788276in"
height="6.658559711286089in"}

### Integración con Terraform para el despliegue

Terraform consume el artefacto generado por SAM:

![Texto El contenido generado por IA puede ser
incorrecto.](media/image10.png){width="4.491867891513561in"
height="6.479246500437445in"}

### Ventajas del enfoque Docker + SAM + Terraform

Este enfoque proporciona:

1.  **Mejor rendimiento:** Contenedores optimizados con cold starts
    mejorados 15x por AWS

2.  **Separación clara:** SAM construye imágenes, Terraform gestiona
    infraestructura

3.  **Portabilidad:** Las mismas imágenes pueden ejecutarse en Lambda,
    ECS o Fargate

4.  **Gestión de estado:** Terraform mantiene estado consistente de toda
    la infraestructura

5.  **Rollbacks seguros:** Revertir a imagen anterior es instantáneo

6.  **CI/CD moderno:** Usa herramientas estándar de la industria
    (Docker, ECR)

### Conclusión y recomendaciones  La arquitectura correcta para Lambda en CI/CD requiere:

1.  **Un repositorio Git por cada función Lambda:** Sin excepciones,
    cada Lambda tiene su ciclo de vida

2.  **Imágenes Docker para todas las Lambdas:** Mejor rendimiento,
    portabilidad y herramientas modernas

3.  **SAM para construir imágenes Docker:** Gestiona build y push a ECR,
    no infraestructura

4.  **Terraform para toda la infraestructura:** Gestión de estado,
    versionado de infra, rollbacks controlados

5.  **Optimización de cold starts:** Multi-stage builds, imágenes
    mínimas, pre-compilación

6.  **Pipelines independientes:** CI para código/imagen, CD para
    infraestructura

**\**
Cualquier propuesta de centralizar múltiples Lambdas en un único
repositorio o usar solo SAM para todo debe ser rechazada. Esta
arquitectura está basada en mejores prácticas de la industria y
evidencia empírica sobre rendimiento de contenedores en Lambda.

# ANEXO: Utilización de las funcionalidades de Bitbucket

## Escrutinio y descarga de logs de pipelines

Para poder navegar y poder leer más eficiente los logs de los pipelines,
Bitbucket ofrece dos funcionalidades muy útiles.

La primera es un buscador para encontrar términos concretos en su
interior. Para utilizarlo hay que interaccionar con el icono de lupa en
la parte superior derecha del log.

La segunda es la posibilidad de descargar el log. Para ello habrá que
interaccionar con el icono con forma de nube también ubicado en la parte
superior derecha del log

![Texto El contenido generado por IA puede ser
incorrecto.](media/image11.png){width="6.299305555555556in"
height="2.06875in"}

## Inicio manual de un pipeline

Para iniciar manualmente un pipeline en Bitbucket es necesario navegar
al menú de pipelines en el repositorio deseado. En este menú habrá que
interaccionar con el botón "Run pipeline" situado en la parte superior
derecha. Esto desplegará una ventana en la que habrá que indicar tanto
la rama a la que pertenece el pipeline, como el pipeline concreto que
queremos iniciar.

Para iniciar el paso PRO CD, habrá que empezarlo iniciando el pipeline
del repositorio de la aplicación, NO desde el repositorio centralizado
de pipelines.

![](media/image12.png){width="6.299305555555556in"
height="0.4444444444444444in"}
