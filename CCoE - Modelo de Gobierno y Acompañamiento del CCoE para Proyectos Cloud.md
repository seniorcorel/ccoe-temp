**Modelo de Gobierno y Acompañamiento del CCoE para Proyectos Cloud**

CCoE -- Febrero 2026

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

1\. Introducción y contexto del CCoE
[5](#introducción-y-contexto-del-ccoe)

1.1. Qué es el CCOE [5](#qué-es-el-ccoe)

1.2. Objetivo del documento [6](#objetivo-del-documento)

2\. Objetivos del onboarding en el CCoE
[7](#objetivos-del-onboarding-en-el-ccoe)

2.1. Objetivos [7](#objetivos)

2.1.1. Alinear expectativas entre el partner, AST y el organismo
promotor
[7](#alinear-expectativas-entre-el-partner-ast-y-el-organismo-promotor)

2.1.2. Garantizar el cumplimiento de políticas y normativas
[8](#garantizar-el-cumplimiento-de-políticas-y-normativas)

2.1.3. Definir la arquitectura inicial y su encaje técnico
[8](#definir-la-arquitectura-inicial-y-su-encaje-técnico)

2.2. Documentación Requerida [8](#documentación-requerida)

2.3. Canales de Comunicación y Herramientas
[10](#canales-de-comunicación-y-herramientas)

2.3.1. Reuniones periódicas con el CCoE
[10](#reuniones-periódicas-con-el-ccoe)

2.3.2. Microsoft Teams [10](#microsoft-teams)

2.3.3. Correo electrónico [10](#correo-electrónico)

2.3.4. ServiceNow [11](#servicenow)

3\. Fases del proceso de onboarding
[12](#fases-del-proceso-de-onboarding)

3.1. Pre-Onboarding [12](#pre-onboarding)

3.1.1. Actividades principales [12](#actividades-principales)

3.1.2. Entradas esperadas [13](#entradas-esperadas)

3.1.3. Salidas de la fase [13](#salidas-de-la-fase)

3.2. Onboarding técnico [14](#onboarding-técnico)

3.2.1. Alcance de la fase [14](#alcance-de-la-fase)

3.2.2. Actividades principales [15](#actividades-principales-1)

3.2.3. Entradas esperadas [16](#entradas-esperadas-1)

3.2.4. Salidas de la fase [16](#salidas-de-la-fase-1)

3.2.5. Criterio de salida [16](#criterio-de-salida)

3.3. Ejecución del proyecto y despliegues
[17](#ejecución-del-proyecto-y-despliegues)

3.3.1. Preparación inicial de repositorios y accesos
[17](#preparación-inicial-de-repositorios-y-accesos)

3.3.2. Controles de seguridad en el proceso de construcción y despliegue
[18](#controles-de-seguridad-en-el-proceso-de-construcción-y-despliegue)

3.3.3. Principios de ejecución y despliegue
[18](#principios-de-ejecución-y-despliegue)

3.3.4. Modelo de despliegue [19](#modelo-de-despliegue)

3.3.5. Modelo CI/CD corporativo [19](#modelo-cicd-corporativo)

3.3.6. Modelo de colaboración y control de cambios (GitFlow para IaC y
código)
[20](#modelo-de-colaboración-y-control-de-cambios-gitflow-para-iac-y-código)

3.3.7. Roles y responsabilidades durante la ejecución
[20](#roles-y-responsabilidades-durante-la-ejecución)

3.3.8. Salidas de la fase [21](#salidas-de-la-fase-2)

3.4. Acompañamiento y control [22](#acompañamiento-y-control)

3.4.1. Naturaleza del acompañamiento
[22](#naturaleza-del-acompañamiento)

3.4.2. Momentos clave de aplicación [22](#momentos-clave-de-aplicación)

3.4.3. Ámbitos de control [23](#ámbitos-de-control)

3.4.4. Mecanismos de actuación [23](#mecanismos-de-actuación)

3.4.5. Gestión de desviaciones [24](#gestión-de-desviaciones)

3.4.6. Responsabilidades [24](#responsabilidades)

3.5. Cierre y traspaso a operación [25](#cierre-y-traspaso-a-operación)

3.5.1. Alcance del traspaso [25](#alcance-del-traspaso)

3.5.2. Modelo de soporte tras el cierre
[25](#modelo-de-soporte-tras-el-cierre)

3.5.3. Gestión de incidencias y escalado
[26](#gestión-de-incidencias-y-escalado)

3.5.4. Criterios de cierre del proyecto
[26](#criterios-de-cierre-del-proyecto)

3.6. Entradas y salidas esperadas por fase
[27](#entradas-y-salidas-esperadas-por-fase)

3.6.1. Pre‑Onboarding [27](#preonboarding)

3.6.2. Onboarding técnico [27](#onboarding-técnico-1)

3.6.3. Ejecución y despliegue [28](#ejecución-y-despliegue)

3.6.4. Acompañamiento y control (pilar transversal)
[28](#acompañamiento-y-control-pilar-transversal)

3.6.5. Cierre y traspaso a operación
[28](#cierre-y-traspaso-a-operación-1)

4\. Principios y Modelo Operativo del CCOE
[30](#principios-y-modelo-operativo-del-ccoe)

4.1. Principios rectores [30](#principios-rectores)

4.1.1. Cloud gobernado por diseño [30](#cloud-gobernado-por-diseño)

4.1.2. Seguridad por defecto [30](#seguridad-por-defecto)

4.1.3. Infraestructura como Código (IaC) como estándar
[30](#infraestructura-como-código-iac-como-estándar)

4.1.4. Automatización y trazabilidad
[30](#automatización-y-trazabilidad)

4.1.5. Enfoque cloud‑native, arquitecturas de referencia y servicios
gestionados
[31](#enfoque-cloudnative-arquitecturas-de-referencia-y-servicios-gestionados)

4.1.6. Responsabilidad compartida y roles claros
[31](#responsabilidad-compartida-y-roles-claros)

4.1.7. Observabilidad y operación desde el diseño
[31](#observabilidad-y-operación-desde-el-diseño)

4.1.8. Aislamiento por diseño en soluciones transversales
[32](#aislamiento-por-diseño-en-soluciones-transversales)

4.1.9. Eficiencia de costes y enfoque FinOps
[32](#eficiencia-de-costes-y-enfoque-finops)

4.1.10. Alineamiento continuo y mejora progresiva
[32](#alineamiento-continuo-y-mejora-progresiva)

4.2. Roles involucrados dentro del CCOE
[33](#roles-involucrados-dentro-del-ccoe)

4.2.1. Arquitectura Cloud [33](#arquitectura-cloud)

4.2.2. Seguridad Cloud [33](#seguridad-cloud)

4.2.3. DevOps y Automatización [34](#devops-y-automatización)

4.2.4. Operaciones y FinOps [34](#operaciones-y-finops)

4.2.5. Coordinación del CCoE [35](#coordinación-del-ccoe)

4.3. Expectativas sobre los partners
[37](#expectativas-sobre-los-partners)

4.3.1. Alineamiento con el marco del CCoE
[37](#alineamiento-con-el-marco-del-ccoe)

4.3.2. Responsabilidad técnica y calidad
[37](#responsabilidad-técnica-y-calidad)

4.3.3. Forma de trabajo y colaboración
[38](#forma-de-trabajo-y-colaboración)

4.3.4. Cumplimiento de seguridad, costes y operación
[38](#cumplimiento-de-seguridad-costes-y-operación)

4.3.5. Traspaso de conocimiento y cierre
[38](#traspaso-de-conocimiento-y-cierre)

5\. Anexos [40](#anexos)

5.1. Anexo A -- Catálogo de servicios AWS preaprobados por el CCoE
[40](#anexo-a-catálogo-de-servicios-aws-preaprobados-por-el-ccoe)

5.2. Anexo B -- Catálogo de servicios Azure preaprobados por el CCoE
[41](#anexo-b-catálogo-de-servicios-azure-preaprobados-por-el-ccoe)

# Introducción y contexto del CCoE

## Qué es el CCOE

El Centro de Excelencia Cloud (CCoE) de AST es la unidad de referencia
encargada de impulsar, gobernar y acompañar la adopción de servicios
cloud dentro del sector público aragonés. Como parte de AST, el CCoE
actúa como punto centralizado para asegurar que todos los proyectos
desplegados en la nube cumplen los estándares técnicos, de seguridad,
arquitectura y operación definidos para los sistemas del Gobierno de
Aragón.

El CCoE proporciona un marco común para que los diferentes
departamentos, organismos y partners tecnológicos trabajen de manera
homogénea, segura y eficiente, garantizando una evolución ordenada del
ecosistema cloud corporativo.

El CCoE de Aragón es un equipo especializado, multidisciplinar y
transversal dentro de AST que establece los criterios, buenas prácticas
y marcos de referencia para el uso de tecnologías cloud en la
Administración Pública aragonesa.

Entre sus funciones principales se encuentran:

- **Gobierno cloud corporativo:** definición de políticas, estándares y
  controles técnicos alineados con normativas de seguridad, ENS, GDPR y
  lineamientos internos de AST.

- **Arquitectura y patrones de referencia:** diseño de modelos de
  arquitectura y patrones comunes para proyectos cloud, garantizando
  consistencia en redes, identidad, seguridad, despliegues,
  monitorización y operación.

- **Acompañamiento a proyectos y partners:** apoyo directo a los equipos
  externos que desarrollan soluciones para los departamentos del
  Gobierno de Aragón.

- **Automatización e IaC:** provisión de plantillas, módulos y pipelines
  que aseguran despliegues repetibles, auditables y alineados con los
  estándares del CCoE.

- **Optimización y control de costes:** supervisión del uso adecuado de
  recursos y aplicación de buenas prácticas de eficiencia económica.

- **Supervisión de cumplimiento:** validación continua de seguridad,
  operación y gobernanza durante todo el ciclo de vida del proyecto.

- **Garantía de interoperabilidad y operación:** asegurando que cada
  nueva solución se integra correctamente con las plataformas
  corporativas existentes.

En resumen, el CCoE es el garante de que la adopción cloud en Aragón es
segura, eficiente, gobernada y sostenible, facilitando a partners y
departamentos una forma de trabajar clara y estandarizada.

## Objetivo del documento

El objetivo de este documento es ofrecer a los partners tecnológicos una
guía clara, estructurada y oficial sobre el proceso de onboarding de
proyectos cloud al CCoE de AST. Este proceso se aplica cuando un
organismo público o un partner inicia un proyecto que se desplegará en
las plataformas cloud gestionadas por AST.

En concreto, el documento busca:

- Explicar las fases del proceso de onboarding desde la petición inicial
  hasta la validación final.

- Detallar los entregables esperados del partner en cada etapa del
  proyecto.

- Definir el modelo de colaboración y comunicación con el CCoE.

- Establecer los criterios técnicos y de cumplimiento que deben
  respetarse.

- Describir qué revisiones, controles y aprobaciones realiza el CCoE.

- Alinear expectativas entre AST, los departamentos y los partners que
  ejecutan los proyectos.

- Reducir retrabajos y asegurar que desde el inicio el proyecto se
  ajusta a los estándares corporativos.

Este documento sirve como guía de referencia para garantizar que todo
nuevo proyecto cloud que entra en el ámbito de AST sigue un proceso
homogéneo, seguro y compatible con las directrices del Gobierno de
Aragón.

# Objetivos del onboarding en el CCoE

El proceso de onboarding del CCoE establece un marco común de trabajo
para que todos los proyectos cloud que acceden a las plataformas
gestionadas por AST sigan un camino ordenado, seguro y gobernado desde
sus fases iniciales.

Este proceso permite alinear desde el inicio a los partners y organismos
promotores con los criterios técnicos, normativos y operativos definidos
por el CCoE, asegurando que el diseño, despliegue y futura operación de
la solución se realizan de forma consistente y conforme a los estándares
corporativos.

El onboarding no es únicamente una revisión técnica inicial, sino un
mecanismo estructural para garantizar que el proyecto queda
correctamente:

- contextualizado dentro del modelo cloud corporativo,

- planificado desde el punto de vista técnico y operativo,

- preparado para avanzar hacia la ejecución sin bloqueos ni reprocesos.

A través del onboarding, el CCoE actúa como garante y facilitador,
asegurando que los proyectos cumplen desde el inicio los requisitos de
AST en materia de seguridad, arquitectura, eficiencia de costes y
operación, sentando las bases para un desarrollo y una explotación
sostenibles en el tiempo.

## Objetivos

### Alinear expectativas entre el partner, AST y el organismo promotor

Asegurar que todas las partes involucradas comprenden de forma clara y
homogénea el alcance, objetivos, restricciones, dependencias y forma de
trabajo dentro del entorno cloud corporativo gestionado por AST.

Este alineamiento inicial tiene como objetivo evitar malentendidos,
reprocesos y decisiones técnicas no coordinadas en fases posteriores del
proyecto.

### Garantizar el cumplimiento de políticas y normativas

Validar desde las fases iniciales que el proyecto cumple con el marco
normativo y corporativo aplicable, incluyendo, entre otros:

- Políticas internas de AST.

- Reglamento General de Protección de Datos (RGPD).

- Estándares corporativos de red, identidad, seguridad, naming y tagging
  de recursos.

- Reglas de control financiero, eficiencia de costes y gobernanza
  FinOps.

El cumplimiento normativo se concibe como un requisito estructural, no
como una validación final.

### Definir la arquitectura inicial y su encaje técnico

Establecer una visión arquitectónica inicial de la solución y validar su
encaje dentro del modelo cloud corporativo, las arquitecturas de
referencia del CCoE y la Landing Zone correspondiente.

Este objetivo sirve como base para:

- El Onboarding técnico detallado.

- La definición posterior de IaC, CI/CD y operación.

- La reducción de riesgos técnicos y operativos en ejecución.

Asegurar que todas las partes involucradas comprenden el alcance,
restricciones, dependencias y estándares del entorno cloud corporativo.

## Documentación Requerida

El documento de Arquitectura Base es el principal artefacto de
referencia durante el onboarding técnico. Este documento, mantenido por
el CCoE, está diseñado para recoger de forma estructurada y homogénea
todas las particularidades técnicas de cada proyecto cloud, y sirve como
base para la validación de arquitectura, seguridad, redes, despliegue y
operación.

Su objetivo es:

- Entender claramente el alcance funcional y técnico de la solución.

- Identificar todos los componentes cloud implicados y sus dependencias.

- Analizar flujos de datos, accesos y comunicaciones desde el punto de
  vista de seguridad.

- Validar el encaje del proyecto dentro de la Landing Zone corporativa.

- Facilitar la automatización de la infraestructura y su posterior
  operación.

El partner deberá completar todos los apartados que apliquen en función
de la naturaleza del proyecto, incluyendo, entre otros:

- Objetivo y contexto de la aplicación.

- Arquitectura por entornos (preproducción y producción).

- Diagrama de componentes y red.

- Flujos de datos y comunicaciones.

- Dependencias entre recursos.

- Requisitos de red, identidad y seguridad.

- Variables de entorno, secretos y configuración.

- Monitorización, alertas y consideraciones operativas.

De forma complementaria, el CCoE proporcionará al partner documentación
corporativa de referencia que deberá ser utilizada como marco común de
trabajo, incluyendo:

- Modelo de despliegue cloud corporativo.

- Estrategia y patrones de CI/CD y pipelines aprobados.

- Guías de colaboración de código y control de versiones.

- Convenciones de naming, etiquetado y tagging de recursos.

- Formularios y plantillas corporativas requeridas para validaciones
  técnicas y aprobaciones.

Esta documentación tiene como objetivo asegurar la homogeneidad,
trazabilidad y calidad de los proyectos, y su uso es obligatorio salvo
aprobación expresa del CCoE.

Además del documento de arquitectura base, se podrá solicitar
documentación adicional como:

- Detalles a bajo nivel de la descripción funcional de la solución.

- Estimación inicial de costes.

- Documentación adicional relacionada con soluciones de terceros que
  sean incorporadas en el proyecto.

## Canales de Comunicación y Herramientas

El CCoE establece canales claros y homogéneos para la comunicación y el
seguimiento de los proyectos cloud, con el objetivo de asegurar
trazabilidad, coordinación y correcta gestión de decisiones.

### Reuniones periódicas con el CCoE

Como parte del modelo de colaboración, se establecerán reuniones
periódicas con el CCoE, adaptadas a la fase y necesidades del proyecto.
Estas reuniones tienen como objetivo alinear expectativas, revisar el
cumplimiento técnico y facilitar la toma de decisiones de manera
coordinada.

Las principales tipologías de reuniones son:

- **Reunión de kickoff**: sesión inicial para contextualizar el
  proyecto, presentar a los actores involucrados, repasar el alcance,
  las fases del onboarding y las normas de trabajo con el CCoE.

- **Checkpoints técnicos**: reuniones de seguimiento para revisar
  arquitectura, avances técnicos, decisiones relevantes y posibles
  desviaciones respecto a los estándares definidos.

- **Reuniones de consulta**: espacios puntuales para resolver dudas
  técnicas concretas o contrastar enfoques antes de su implementación.

- **Reuniones de desbloqueo**: sesiones específicas orientadas a tratar
  riesgos, bloqueos o dependencias que requieran la intervención o
  validación del CCoE.

Estas reuniones se convocarán cuando sea necesario y siempre a través de
los canales oficiales definidos.

### Microsoft Teams

- El canal principal de trabajo será el equipo de Microsoft Teams
  AST-CCoE-Proyectos.

- Para cada proyecto se creará un canal específico identificado por el
  *codename* del proyecto, en el que se incluirán los integrantes
  definidos (CCoE, partner y otros actores necesarios).

- Este canal será el medio habitual para la interacción diaria,
  seguimiento técnico y coordinación operativa.

### Correo electrónico

- Para comunicaciones formales u oficiales se utilizará el correo
  electrónico.

- Siempre que sea posible, estas comunicaciones se pondrán también en
  copia en el canal de Microsoft Teams del proyecto, con el objetivo de
  dejar constancia y centralizar la información relevante en el espacio
  de trabajo del proyecto.

### ServiceNow

- La herramienta ServiceNow se utilizará cuando sea necesario:

  - Escalar incidencias o bloqueos.

  - Solicitar aprobaciones formales.

  - Derivar tareas a otras áreas de AST.

- Las solicitudes podrán realizarse:

  - Enviando un correo a 4100@aragon.es, o preferentemente

- A través del formulario de Otras solicitudes disponible en:

- <https://ast.service-now.com/esc?id=sc_cat_item&sys_id=1af46b1efb51e210382ff2efbeefdc23>
  Indicando como Grupo de asignación: CCOE2025::SOPORTE_CLOUD.

El CCoE no da soporte reactivo ni informal fuera de estos canales: todas
las interacciones deben producirse de forma planificada, registrada y
documentada.

Dado que el CCoE es un equipo multidisciplinar, es fundamental que no se
realicen comunicaciones directas e individuales con los miembros del
equipo al margen de los canales definidos. Internamente, el CCoE
comparte responsabilidades y gestiona la carga de trabajo de forma
coordinada, por lo que centralizar la comunicación permite:

- Garantizar tiempos de respuesta adecuados.

- Evitar dependencias de personas concretas.

- Asegurar la correcta trazabilidad de las decisiones.

- Facilitar que cualquier miembro disponible del equipo pueda dar
  continuidad al proyecto.

El uso de los canales oficiales es, por tanto, un elemento clave para
una colaboración eficiente con el CCoE.

# Fases del proceso de onboarding

## Pre-Onboarding

El objetivo principal es asegurar que el proyecto está correctamente
contextualizado y alineado con el marco del CCoE antes de iniciar
cualquier diseño detallado, desarrollo o despliegue en las plataformas
cloud gestionadas por AST.

La fase de Pre‑Onboarding es obligatoria y tiene como finalidad reducir
riesgos tempranos, evitar retrabajos posteriores y confirmar que el
proyecto es viable desde el punto de vista técnico, normativo, económico
y operativo.

Durante esta fase no se realizan despliegues ni desarrollos, sino
actividades de análisis, encaje y planificación.

### Actividades principales

Durante la fase de Pre‑Onboarding se realizan, entre otras, las
siguientes actividades:

- Convocatoria de la reunión de Pre‑Onboarding por parte del **Gerente
  de Proyecto de AST**, que actuará como coordinador principal.

- Coordinación de la disponibilidad de los diferentes actores
  implicados, incluyendo al partner, al CCoE y a otros departamentos de
  AST que participen en el proyecto.

- Presentación inicial del proyecto al CCoE.

- Identificación del organismo promotor, alcance funcional y objetivos
  del proyecto.

- Análisis preliminar del encaje cloud (tipología de solución,
  criticidad, exposición, datos manejados).

- Identificación temprana de requisitos normativos (ENS, RGPD u otros).

- Revisión de dependencias conocidas con sistemas corporativos o
  externos.

- Identificación de riesgos, restricciones y dependencias relevantes.

- Definición inicial del modelo de relación entre partner, organismo y
  CCoE.

- Alineamiento sobre la forma de trabajo y sincronización entre las
  diferentes partes involucradas (partner, CCoE, Gerencia de Proyecto y
  otros equipos de AST).

- Definición del nivel de participación y apoyo del CCoE durante el
  proyecto, incluyendo:

  - Acompañamiento y asesoramiento en la definición de la arquitectura.

  - Nivel de implicación del CCoE en la definición, revisión o provisión
    de la Infraestructura como Código (IaC).

  - Modelo de interacción para consultas técnicas, revisiones y
    validaciones.

### Entradas esperadas

El partner comentar aportar, los siguientes puntos:

- Descripción funcional de alto nivel de la solución.

- Alcance inicial del proyecto y objetivos principales.

- Información sobre los usuarios finales y uso previsto.

- Clasificación preliminar de los datos tratados.

- Estimación inicial de plazos y hitos.

- Identificación de terceros o integraciones relevantes.

### Salidas de la fase

Como resultado del Pre‑Onboarding, el CCoE proporcionará:

- Validación del encaje del proyecto dentro del modelo cloud
  corporativo.

- Identificación de condicionantes técnicos o normativos a tener en
  cuenta.

- Recomendaciones iniciales de arquitectura o enfoque tecnológico.

- Decisión de continuidad hacia el Onboarding técnico o necesidad de
  ajustes previos.

El paso a la siguiente fase estará condicionado a que el proyecto quede
correctamente contextualizado y alineado con los criterios del CCoE.

## Onboarding técnico

El objetivo de esta fase es definir, revisar y validar en detalle la
arquitectura técnica del proyecto, asegurando su alineamiento con los
estándares corporativos del CCoE antes de iniciar la ejecución y los
despliegues.

La fase de Onboarding técnico constituye el principal punto de control
del CCoE y es obligatoria para todos los proyectos cloud. En esta fase
se concreta el diseño técnico y se establecen las bases para una
ejecución controlada, segura y operable.

### Alcance de la fase

Durante el Onboarding técnico se trabaja, entre otros, sobre los
siguientes ámbitos:

- Arquitectura global de la solución y su adecuación a los patrones del
  CCoE.

- Integración con la Landing Zone corporativa.

- Modelo de red, conectividad y exposición.

- Identidad, control de accesos y permisos.

- Seguridad por capas (ENS, hardening, cifrado, logging).

- Enfoque de Infraestructura como Código (IaC).

- Estrategia de despliegue, CI/CD y gestión del código.

- Estimación detallada de costes y consideraciones FinOps.

- Requisitos de operación, monitorización, backups y soporte.

De forma específica, dentro de esta fase:

- El CCoE dispone de arquitecturas de referencia para aplicaciones cloud
  tanto en Azure como en AWS, a las que los partners pueden acogerse
  como base.

- Estas arquitecturas de referencia pueden utilizarse como guía tanto a
  nivel arquitectónico como de código e IaC, con el objetivo de
  facilitar y afinar la elaboración del Documento de Arquitectura Base.

- Las arquitecturas de referencia del CCoE están alineadas con un
  enfoque cloud‑native, priorizando:

  - Uso de servicios gestionados por el hiperescalar.

  - Arquitecturas serverless y desacopladas.

  - Escalado automático, alta disponibilidad y resiliencia nativa.

  - Reducción de carga operativa y de mantenimiento.

El objetivo principal de este enfoque es la optimización de costes, la
reducción del esfuerzo de gestión y mantenimiento y la simplificación de
las soluciones desplegadas.

Cuando un proyecto proponga arquitecturas que no se ajusten a las
arquitecturas de referencia o a los lineamientos cloud‑native, el CCoE:

- Analizará el encaje de la solución propuesta.

- Planteará alternativas o ajustes para aproximarla al modelo cloud
  corporativo.

- Evaluará, junto con el partner y la gerencia del proyecto, posibles
  sustituciones por arquitecturas más alineadas con el modelo del CCoE.

> En caso de mantener una arquitectura no alineada con el modelo
> cloud‑native:

- Será necesaria una aprobación explícita a nivel de gestión de proyecto
  o dirección.

El objetivo del CCoE no es bloquear iniciativas, sino validar las
soluciones y guiar su evolución hacia modelos más eficientes en términos
de costes, mantenimiento y simplicidad.

Las aplicaciones monolíticas o legacy deberán ser tratadas de forma
específica, analizando su viabilidad para el entorno cloud y, cuando sea
posible, proponiendo estrategias de adaptación progresiva hacia
arquitecturas cloud‑native.

El CCoE mantendrá, además, un catálogo de servicios de los
hiperescalares preaprobados, que podrá consultarse en la sección de
Anexos de este documento y servirá como referencia para el diseño de
nuevas soluciones:

- [Anexo A -- Catálogo de servicios AWS preaprobados por el
  CCoE](#anexo-a-catálogo-de-servicios-aws-preaprobados-por-el-ccoe)

- [Anexo B -- Catálogo de servicios Azure preaprobados por el
  CCoE](#anexo-b-catálogo-de-servicios-azure-preaprobados-por-el-ccoe)

### Actividades principales

Durante esta fase se realizan, entre otras, las siguientes actividades:

- Convocatoria y coordinación de las sesiones de onboarding técnico por
  parte del Gerente de Proyecto de AST, en colaboración con el CCoE.

- Elaboración y completado del Documento de Arquitectura Base por parte
  del partner.

- Revisión iterativa del documento de arquitectura base con los
  distintos roles del CCoE (arquitectura, seguridad, operación, FinOps).

- Resolución de observaciones, ajustes y recomendaciones emitidas por el
  CCoE.

- Validación del uso de patrones, servicios y configuraciones aprobadas.

- Alineamiento del modelo de CI/CD y repositorios con las guías
  corporativas.

### Entradas esperadas

Para iniciar y completar correctamente el Onboarding técnico, el partner
deberá aportar:

- Documento de Arquitectura Base completo y actualizado.

- Diagramas de arquitectura por entorno.

- Definición de flujos de datos y comunicaciones.

- Propuesta de IaC y estrategia de despliegue.

- Estimación detallada de costes por entorno.

- Información sobre requisitos operativos relevantes.

### Salidas de la fase

Como resultado del Onboarding técnico, el CCoE emitirá:

- Aprobación de la arquitectura técnica (con o sin condicionantes).

- Lista de requisitos obligatorios a cumplir durante la ejecución.

- Recomendaciones de mejora o ajustes finales.

- Autorización para pasar a la fase de Ejecución del proyecto y
  despliegues.

El inicio de la fase de ejecución no está permitido sin la aprobación
explícita del CCoE.

### Criterio de salida

- Arquitectura aprobada formalmente por el CCoE.

## Ejecución del proyecto y despliegues

El objetivo es construir y desplegar la solución cloud de forma
controlada, automatizada y conforme a la arquitectura y criterios
aprobados por el CCoE, garantizando cumplimiento normativo, seguridad,
eficiencia de costes y sostenibilidad operativa.

Esta fase se inicia únicamente tras la aprobación explícita del
Onboarding técnico

### Preparación inicial de repositorios y accesos

Previamente al inicio de los trabajos de ejecución y despliegue, se
procederá a la creación de los repositorios necesarios en Bitbucket,
diferenciando claramente entre:

- Repositorios de Infraestructura como Código (IaC).

- Repositorios de código de aplicación, incluyendo contenedores y
  funciones (por ejemplo, Lambdas, Azure Container Aps u otros
  componentes serverless).

A estos repositorios se les concederá acceso exclusivamente al personal
del partner encargado de los despliegues, siguiendo el principio de
mínimos privilegios y garantizando un control adecuado sobre los cambios
que impactan en los entornos cloud.

La gestión de permisos, protección de ramas y reglas de colaboración se
realizará conforme a los modelos corporativos definidos por el CCoE.

Adicionalmente, se otorgará al partner acceso a la consola del proveedor
cloud correspondiente (AWS Management Console o Azure Portal) con un rol
de solo lectura, denominado partner_read, con el objetivo de facilitar
tareas de observación, diagnóstico y seguimiento sin capacidad de
modificación.

En caso de que el proyecto requiera un nivel de acceso superior para
tareas concretas de soporte o validación técnica, podrá concederse de
manera excepcional un rol partner_dev, con permisos limitados y acotados
en el tiempo. Esta ampliación de permisos deberá solicitarse formalmente
a través de ServiceNow o mediante el correo corporativo 4100@aragon.es,
quedando sujeta a evaluación, aprobación y seguimiento por parte de AST
y el CCoE.

### Controles de seguridad en el proceso de construcción y despliegue

Durante el proceso de construcción de imágenes y artefactos, se
aplicarán controles de seguridad automáticos, incluyendo:

- Escaneo de vulnerabilidades del código y dependencias mediante la
  herramienta Fortinet Lacework FortiCNAPP durante la fase de
  Integración Continua (CI).

- Evaluación del nivel de severidad de las vulnerabilidades detectadas.

El pipeline de Despliegue Continuo (CD) quedará bloqueado
automáticamente en caso de detectarse vulnerabilidades de nivel CRITICAL
o HIGH.

En estos casos:

- El partner deberá corregir las vulnerabilidades detectadas, realizar
  los ajustes necesarios en el código y volver a realizar commit de los
  cambios para reejecutar el pipeline.

- Si no existiese una solución técnica viable a corto plazo, será
  necesario solicitar una excepción formal, que deberá gestionarse a
  través del canal oficial 4100@aragon.es, quedando sujeta a evaluación
  y aprobación por parte del equipo de Ciberseguridad de AST

### Principios de ejecución y despliegue

Durante la ejecución del proyecto se aplican de forma obligatoria los
siguientes principios:

- **Infraestructura como Código (IaC) obligatoria**: toda la
  infraestructura deberá desplegarse mediante IaC (Terraform)

- **Automatización por defecto**: no se permiten despliegues manuales en
  los entornos cloud gestionados por AST.

- **Uso de Landing Zones corporativas**: todos los recursos deberán
  desplegarse dentro de las Landing Zones de AWS o Azure gestionadas por
  AST.

- **Cloud‑native como enfoque preferente**: se prioriza el uso de
  servicios gestionados, PaaS y serverless frente a soluciones IaaS
  tradicionales.

- **Optimización de entornos**: AST solo provee entornos de
  preproducción y producción que deberán construirse de forma que puedan
  activarse o desactivarse bajo demanda, evitando consumos innecesarios.

### Modelo de despliegue

- El despliegue de la infraestructura y de la aplicación se realizará
  mediante pipelines de CI/CD, alineados con las guías corporativas del
  CCoE.

- El código de aplicación y el código de infraestructura deberán estar
  versionados y gestionados mediante repositorios corporativos o
  aprobados.

- Se recomienda que los pipelines incluyan al menos:

  - Validaciones automáticas de infraestructura y configuración.

  - Controles de seguridad y cumplimiento.

  - Despliegues segregados por entorno.

### Modelo CI/CD corporativo

El CCoE dispone de una guía corporativa de CI/CD que define el modelo de
referencia para la integración y el despliegue continuo de soluciones
cloud. Este modelo se basa en los siguientes principios:

- **Separación clara entre CI y CD**:

  - *CI (Integración Continua)* orientada a validación de código,
    construcción de artefactos y controles de calidad.

  - *CD (Despliegue Continuo)* orientada al despliegue controlado de
    artefactos previamente validados.

- **Separación de responsabilidades y seguridad**:

  - Cada aplicación dispone de su propio repositorio de código.

  - Los pipelines de ejecución residen en repositorios centralizados
    gestionados por el CCoE, evitando modificaciones no controladas.

- **Flujo de despliegue por entornos**:

  - Los despliegues siguen un flujo progresivo (preproducción →
    producción).

  - El despliegue a producción requiere ejecución manual y validación
    explícita, tras comprobar la estabilidad de la versión.

- **Automatización de controles de seguridad**:

  - Escaneo de código y dependencias durante CI.

  - Escaneo de artefactos generados (imágenes/paquetes).

  - Fallo automático del pipeline ante vulnerabilidades no aceptables
    según el entorno.

- **Infraestructura como Código desacoplada del código de aplicación**:

  - El código de aplicación y los artefactos se gestionan en CI.

  - La infraestructura y configuración se gestionan mediante Terraform
    durante CD.

Este modelo garantiza trazabilidad completa, rollbacks controlados,
seguridad por defecto y un alineamiento estricto con los principios
cloud‑native y de gobernanza del CCoE.

### Modelo de colaboración y control de cambios (GitFlow para IaC y código)

La colaboración sobre el código de infraestructura (IaC) y, cuando
aplique, sobre el código de aplicación, se rige por el modelo
corporativo basado en GitFlow definido por el CCoE.

Los principios clave de este modelo son:

- **Rama principal protegida (main)**:

  - Representa el estado estable y desplegable de la infraestructura.

  - No se permite el push directo; todos los cambios deben integrarse
    mediante *Pull Request*.

- **Ramas de trabajo**:

  - Los partners desarrollan los cambios en ramas dedicadas derivadas de
    *main*.

  - Permiten trabajo paralelo sin comprometer la estabilidad del
    entorno.

- **Revisión y aprobación obligatoria**:

  - Todo Pull Request debe ser revisado y aprobado por el CCoE antes de
    su merge.

  - La revisión incluye criterios de arquitectura, seguridad,
    cumplimiento normativo y estándares corporativos.

- **Trazabilidad y auditoría**:

  - El histórico de Pull Requests y aprobaciones garantiza la
    trazabilidad de los cambios, facilitando auditorías y análisis
    posteriores.

El detalle completo de este flujo se encuentra definido en el documento
corporativo "CCoE -- Proceso de colaboración de IaC basado en GitFlow",
de aplicación obligatoria para los proyectos que desplieguen
infraestructura en las plataformas cloud gestionadas por AST.

### Roles y responsabilidades durante la ejecución

- El partner es responsable del desarrollo de la solución y de adaptar
  su código y despliegues a la arquitectura aprobada.

- El CCoE realiza acompañamiento, revisiones técnicas puntuales y
  validaciones de cumplimiento, velando por la alineación con los
  estándares corporativos.

- El Gerente de Proyecto de AST coordina los hitos, dependencias,
  escalados y la comunicación entre las partes involucradas.

### Salidas de la fase

Al finalizar correctamente esta fase, se deberán disponer al menos de
los siguientes elementos:

- Infraestructura desplegada mediante IaC conforme a lo aprobado por el
  CCoE.

- Aplicación desplegada y operativa en el entorno de preproducción.

- Evidencias de cumplimiento normativo, de seguridad y de arquitectura.

- Documentación técnica y operativa actualizada del despliegue.

Cualquier desviación relevante detectada durante esta fase deberá ser
comunicada al CCoE para su análisis y validación antes de continuar.

## Acompañamiento y control

Establecer el acompañamiento y control como un pilar transversal de
actuación del CCoE, presente desde la fase de Onboarding hasta la puesta
en marcha y estabilización del servicio en producción, asegurando el
alineamiento continuo con la arquitectura aprobada, los estándares
corporativos y los requisitos normativos, de seguridad, costes y
operación.

El Acompañamiento y control no constituye una fase independiente del
ciclo del proyecto, sino una función continuada del CCoE que se
intensifica especialmente durante las fases de Ejecución y despliegue,
tanto en preproducción como en producción, y se mantiene hasta la
correcta entrada en servicio y traspaso a operación.

### Naturaleza del acompañamiento

El acompañamiento del CCoE se concibe como un mecanismo proactivo de
gobernanza técnica, cuyo objetivo es:

- Detectar de forma temprana desviaciones técnicas, de seguridad, costes
  u operación.

- Facilitar su corrección antes de que generen impacto en producción o
  en la explotación del servicio.

- Reducir reprocesos, riesgos y dependencias posteriores.

Este acompañamiento no sustituye a la responsabilidad del partner ni a
la gestión del proyecto, ni implica soporte operativo reactivo.

### Momentos clave de aplicación

El acompañamiento y control se ejerce de forma continuada en los
siguientes hitos y contextos:

- **Desde el Onboarding técnico**

  - Seguimiento del cierre de observaciones derivadas de la validación
    de arquitectura.

  - Verificación de que las decisiones aprobadas se implementan
    correctamente.

- **Durante la Ejecución y despliegue**

  - Revisión de despliegues en entornos de preproducción.

  - Seguimiento de despliegues en producción, especialmente tras cambios
    relevantes.

  - Validación continua de seguridad, costes y alineamiento técnico.

- **Previo a la puesta en marcha**

  - Confirmación de que los requisitos mínimos de operación y
    explotación están cubiertos.

  - Verificación de que no existen desviaciones abiertas críticas.

### Ámbitos de control

El CCoE podrá realizar acciones de revisión y seguimiento sobre los
siguientes ámbitos:

- **Arquitectura y consistencia técnica**

  - Verificación de que los despliegues se ajustan a la arquitectura
    aprobada durante el Onboarding técnico.

  - Identificación de cambios en servicios, configuraciones o patrones
    no comunicados o no validados.

- **Seguridad y cumplimiento**

  - Revisión de los resultados de seguridad obtenidos a través de CI/CD
    y herramientas corporativas (por ejemplo, Lacework).

  - Verificación del cumplimiento de ENS, RGPD y políticas corporativas.

  - Seguimiento de excepciones de seguridad aprobadas y de su vigencia
    temporal.

- **Costes y FinOps**

  - Contraste periódico entre costes reales y estimaciones aprobadas.

  - Identificación de desviaciones relevantes o patrones de consumo no
    previstos.

  - Propuesta de medidas de optimización y eficiencia.

- **Operación y observabilidad**

  - Validación de que la monitorización, alertas y logs definidos están
    correctamente desplegados.

  - Revisión de métricas básicas de salud del servicio.

  - Verificación de backups y procedimientos de recuperación.

### Mecanismos de actuación

El acompañamiento se articula mediante:

- **Revisiones periódicas con el CCoE**, integradas en los checkpoints
  del proyecto.

- **Revisiones puntuales** motivadas por cambios relevantes, alertas de
  seguridad o desviaciones detectadas.

- **Análisis de evidencias objetivas**: métricas, costes, informes de
  seguridad y documentación actualizada.

- Uso exclusivo de los canales oficiales definidos (Microsoft Teams,
  ServiceNow y correo corporativo), garantizando trazabilidad.

### Gestión de desviaciones

Cuando se identifique una desviación relevante respecto a lo aprobado:

- El CCoE comunicará la observación al partner y al Gerente de Proyecto
  de AST.

- Se acordarán acciones de corrección y plazos para su resolución.

- En caso de desviaciones críticas (seguridad, cumplimiento o costes),
  el CCoE podrá solicitar la paralización de despliegues o la aplicación
  inmediata de medidas correctivas.

Las desviaciones no corregidas podrán impedir la puesta en marcha del
servicio o su cierre formal.

### Responsabilidades

- El **partner** es responsable de:

  - Corregir las desviaciones detectadas.

  - Mantener alineada la implementación con lo aprobado.

  - Actualizar la documentación cuando exista impacto técnico u
    operativo.

- El **CCoE** es responsable de:

  - Ejercer el acompañamiento y control transversal.

  - Emitir observaciones y recomendaciones de mejora.

  - Velar por el cumplimiento del marco cloud corporativo.

El Acompañamiento y control se mantiene activo hasta la estabilización
del servicio y su correcta puesta en marcha, constituyendo uno de los
pilares fundamentales del modelo de gobierno cloud del CCoE.

## Cierre y traspaso a operación

El objetivo de esta fase es completar el cierre del proyecto
garantizando un traspaso ordenado de la solución a los equipos
responsables de su explotación, asegurando que la información,
conocimiento y responsabilidades quedan correctamente transferidas antes
de la puesta en servicio definitiva.

El cierre y traspaso a operación marca el final del acompañamiento
intensivo del proyecto por parte del CCoE, pero no implica que el CCoE
asuma funciones de soporte operativo de la aplicación.

### Alcance del traspaso

El traspaso a operación incluye, como mínimo, las siguientes
actividades:

- Sesiones de traspaso de conocimiento impartidas por el partner,
  dirigidas a los equipos de operación, soporte y áreas técnicas que
  correspondan.

- Entrega y validación de la documentación técnica y operativa,
  incluyendo:

  - Arquitectura final desplegada.

  - Diagramas y dependencias.

  - Procedimientos de despliegue y rollback.

  - Runbooks operativos.

  - Planes de backup y recuperación.

- Confirmación de que la solución se encuentra estable en producción y
  sin desviaciones críticas abiertas.

El CCoE participa en estas sesiones de traspaso como apoyo y garante del
alineamiento técnico, pero no como responsable del soporte funcional u
operativo de la aplicación.

### Modelo de soporte tras el cierre

Una vez realizado el traspaso:

- El soporte de la aplicación corresponde a las áreas operativas
  designadas y, cuando aplique, al partner, que es quien mejor conoce la
  solución desde el punto de vista técnico y funcional.

- El CCoE no asume el rol de soporte de primer ni segundo nivel de la
  aplicación.

No obstante, en función del grado de implicación del proyecto, el CCoE
podrá:

- Apoyar de forma puntual y acotada en el tiempo ante incidentes
  complejos.

- Participar como tercer nivel técnico cuando sea requerido para la
  resolución de problemas específicos relacionados con arquitectura
  cloud, seguridad o plataforma.

Este apoyo se realizará siempre como medida excepcional y coordinada con
las áreas responsables o el partner implantador.

### Gestión de incidencias y escalado

Tras el cierre del proyecto:

- Las incidencias ordinarias deberán gestionarse a través de los canales
  y equipos de soporte habituales.

- En caso de incidencias complejas:

  - Se priorizará el escalado al partner, como conocedor principal de la
    solución.

  - Se coordinará, si es necesario, la participación del CCoE y de las
    áreas técnicas correspondientes.

El uso de este modelo garantiza una gestión eficiente de incidencias sin
desvirtuar el rol de gobernanza del CCoE.

### Criterios de cierre del proyecto

Un proyecto se considerará correctamente cerrado cuando:

- El traspaso de conocimiento se haya realizado y documentado.

- Las áreas operativas acepten formalmente la solución.

- No existan incidencias críticas abiertas.

- La documentación esté completa y actualizada.

- Las responsabilidades de soporte estén claramente asignadas.

El cierre formal del proyecto permite pasar a un modelo de explotación
estable, sostenible y alineado con el gobierno cloud del CCoE.

## Entradas y salidas esperadas por fase

Este apartado resume, de forma sintética y homogénea, las entradas
(información/artefactos necesarios para iniciar cada fase) y las salidas
(resultados y entregables esperados) a lo largo del proceso de
onboarding y ciclo de vida del proyecto.

### Pre‑Onboarding

**Entradas**

- Descripción funcional de alto nivel del proyecto.

- Alcance inicial, objetivos y organismo promotor.

- Información preliminar sobre datos tratados y criticidad del servicio.

- Estimación inicial de plazos y dependencias.

**Salidas**

- Validación inicial del encaje cloud.

- Identificación temprana de condicionantes técnicos y normativos.

- Recomendaciones iniciales del CCoE.

- Decisión de continuidad hacia Onboarding técnico (o ajustes previos
  requeridos).

### Onboarding técnico

**Entradas**

- Documento de Arquitectura Base (borrador).

- Diagramas de arquitectura por entorno.

- Propuesta de IaC y modelo CI/CD.

- Estimación detallada de costes.

**Salidas**

- Arquitectura técnica aprobada (con o sin condicionantes).

- Lista de requisitos obligatorios para ejecución.

- Alineamiento del modelo CI/CD, GitFlow y repositorios.

- Autorización para iniciar Ejecución y despliegue.

### Ejecución y despliegue

**Entradas**

- Arquitectura aprobada.

- Repositorios creados (IaC y aplicación).

- Accesos definidos (Bitbucket, CI/CD y cloud portal).

- Pipelines CI/CD operativos y validados.

**Salidas**

- Infraestructura desplegada mediante IaC.

- Aplicación desplegada en preproducción y producción.

- Evidencias de seguridad (escaneos, controles CI/CD).

- Documentación técnica actualizada conforme a la implementación real.

### Acompañamiento y control (pilar transversal)

**Entradas**

- Arquitectura, despliegues y documentación vigentes.

- Métricas de costes, seguridad y operación.

- Informes de CI/CD, monitorización y observabilidad.

**Salidas**

- Observaciones y recomendaciones del CCoE.

- Acciones correctivas acordadas (si aplica).

- Validación de alineamiento técnico, de seguridad y costes.

- Confirmación de preparación para puesta en marcha.

### Cierre y traspaso a operación

**Entradas**

- Solución estable en producción.

- Runbooks y documentación operativa completos.

- Sesiones de traspaso planificadas.

- Identificación de áreas operativas y modelo de soporte.

**Salidas**

- Traspaso de conocimiento realizado y documentado.

- Aceptación formal por las áreas operativas.

- Responsabilidades de soporte claramente asignadas.

- Cierre formal del proyecto y paso a operación estable.

# Principios y Modelo Operativo del CCOE

## Principios rectores

Los principios rectores definen la forma en la que el CCoE actúa y toma
decisiones a lo largo de todo el ciclo de vida de los proyectos cloud.
Estos principios son de aplicación transversal y sirven como marco común
para partners, áreas técnicas y responsables de proyecto.

### Cloud gobernado por diseño

Las decisiones técnicas deben alinearse desde el inicio con las
políticas, estándares y modelos corporativos definidos por AST. El
cumplimiento no se valida al final del proyecto, sino que se integra
desde las primeras fases de diseño para evitar reprocesos y riesgos
posteriores.

### Seguridad por defecto

La seguridad es un elemento estructural de las soluciones cloud, no un
añadido posterior. Toda arquitectura deberá incorporar controles de
seguridad desde el diseño, incluyendo identidad, cifrado, segregación de
entornos y controles automatizados en CI/CD.

### Infraestructura como Código (IaC) como estándar

Toda la infraestructura debe definirse y gestionarse mediante código
versionado. El uso de IaC garantiza trazabilidad, reproducibilidad,
control de cambios y coherencia entre entornos, evitando configuraciones
manuales o no auditables.

### Automatización y trazabilidad

Los despliegues y cambios en los entornos cloud deben realizarse de
forma automatizada mediante pipelines CI/CD. Cada cambio debe quedar
registrado, versionado y ser trazable, permitiendo auditoría y rollback
controlado.

### Enfoque cloud‑native, arquitecturas de referencia y servicios gestionados

El CCoE promueve y mantiene arquitecturas de referencia corporativas,
alineadas con los principios cloud‑native y basadas prioritariamente en
servicios gestionados por el hiperescalar (PaaS, serverless y servicios
administrados), como modelo preferente para el diseño de soluciones.

Se prioriza este enfoque frente a modelos tradicionales IaaS por los
siguientes motivos:

- Reducción de carga operativa y de costes de mantenimiento.

- Mayor resiliencia, escalabilidad y disponibilidad nativas de los
  servicios gestionados.

- Mejor alineamiento con requisitos de seguridad y cumplimiento, al
  apoyarse en capacidades gestionadas y certificadas por el proveedor
  cloud.

- Simplificación del ciclo de vida de la solución, desde el despliegue
  hasta la operación.

Las arquitecturas de referencia del CCoE sirven como marco base
recomendado para los proyectos, tanto en AWS como en Azure, e incluyen
patrones orientados a:

- Arquitecturas serverless y desacopladas.

- Uso de servicios PaaS y administrados para persistencia, integración y
  exposición.

- Minimización del uso de infraestructura autogestionada.

Cuando un proyecto proponga desviaciones respecto a estas arquitecturas
de referencia, dichas decisiones deberán justificarse y validarse
explícitamente durante el Onboarding técnico.

### Responsabilidad compartida y roles claros

El CCoE gobierna y acompaña, pero no sustituye a los equipos de proyecto
ni a los partners. Cada actor debe conocer claramente su rol y
responsabilidades, evitando solapamientos y dependencias difusas.

### Observabilidad y operación desde el diseño

Las soluciones deben diseñarse teniendo en cuenta su futura operación.
Monitorización, alertas, logs, backups y planes de recuperación deben
definirse y validarse antes de la puesta en producción.

### Aislamiento por diseño en soluciones transversales

En el diseño de soluciones cloud de carácter transversal o
multi‑organismo, el CCoE prioriza modelos que garanticen el aislamiento
nativo de costes, datos y operación, evitando dependencias estructurales
entre organismos cuando estas no aportan un beneficio claro y
sostenible.

Aunque los modelos centralizados pueden ser técnicamente viables, estos
suelen requerir el desarrollo de capas adicionales de trazabilidad,
imputación de costes y desacople operativo, incrementando la
complejidad, el riesgo y el coste de mantenimiento.

Por este motivo, el CCoE favorece, como principio general, modelos
multi‑cuenta o multi‑entorno, en los que cada organismo mantiene su
independencia operativa y financiera, sin renunciar a la reutilización
de patrones, automatización, arquitecturas de referencia y servicios
gestionados.

Las excepciones a este principio deberán justificarse y validarse
explícitamente durante el Onboarding técnico.

### Eficiencia de costes y enfoque FinOps

El control de costes forma parte del diseño y de la ejecución. Las
arquitecturas deben ser eficientes por defecto y permitir visibilidad,
control y optimización continua del gasto cloud.

### Alineamiento continuo y mejora progresiva

El cumplimiento de los principios no es un evento puntual, sino un
proceso continuo. El CCoE acompaña para asegurar el alineamiento
sostenido de las soluciones y promover su mejora progresiva a lo largo
del tiempo.

## Roles involucrados dentro del CCOE

El Centro de Excelencia Cloud (CCoE) está compuesto por roles
especializados, con responsabilidades claramente delimitadas, que actúan
de forma coordinada a lo largo del ciclo de vida de los proyectos cloud.

Estos roles no asumen la operación ni el soporte funcional de las
aplicaciones, sino que ejercen funciones de gobernanza, validación
técnica y acompañamiento, de acuerdo con su ámbito de competencia.

La asignación concreta de personas a cada rol podrá variar en función
del proyecto, pero las responsabilidades asociadas a cada rol se
mantienen estables.

### Arquitectura Cloud

Responsable de definir, mantener y validar las **arquitecturas de
referencia corporativas** y los patrones técnicos aprobados por el CCoE.

**Funciones principales:**

- Validar la arquitectura propuesta por el partner durante el Onboarding
  técnico.

- Asegurar el alineamiento con las arquitecturas de referencia del CCoE
  (AWS y Azure).

- Evaluar y autorizar, cuando aplique, desviaciones justificadas
  respecto a los patrones definidos.

- Analizar el impacto de las decisiones técnicas en términos de
  escalabilidad, resiliencia, disponibilidad y mantenibilidad.

- Acompañar y revisar cambios arquitectónicos relevantes durante la fase
  de ejecución y despliegue.

### Seguridad Cloud

Responsable de garantizar que las soluciones cumplen los requisitos de
seguridad y cumplimiento normativo definidos por AST.

**Funciones principales:**

- Validar requisitos de seguridad desde la fase de diseño (ENS, RGPD y
  políticas corporativas).

- Revisar los modelos de identidad, control de accesos, cifrado,
  segmentación y exposición de servicios.

- Analizar los resultados de escaneos de seguridad integrados en CI/CD
  (por ejemplo, Lacework).

- Gestionar y evaluar solicitudes de excepciones de seguridad.

- Verificar que los controles de seguridad se mantienen correctamente en
  producción.

### DevOps y Automatización

Responsable de velar por la correcta implantación de los modelos de
automatización, CI/CD e Infraestructura como Código (IaC) definidos por
el CCoE.

**Funciones principales:**

- Definir y mantener los patrones corporativos de CI/CD.

- Validar la correcta implementación de pipelines de construcción, test
  y despliegue.

- Asegurar la aplicación del modelo corporativo de control de cambios y
  **GitFlow**.

- Validar el uso adecuado de IaC (Terraform).

- Garantizar la integración de controles de seguridad y calidad en los
  pipelines.

- Acompañar al partner en incidencias relacionadas con automatización y
  despliegues.

### Operaciones y FinOps

Responsable de garantizar que las soluciones cloud sean económicamente
eficientes, operativamente sostenibles y coherentes con el modelo de
explotación de AST, integrando la gestión de costes con criterios de
operación y uso real de los servicios.

Este rol actúa como nexo entre arquitectura, operación y costes,
evitando soluciones técnicamente válidas pero ineficientes o difíciles
de operar en el tiempo.

**Funciones principales:**

- Revisar las estimaciones de costes durante el Onboarding técnico,
  validando su coherencia con la arquitectura propuesta y el modelo de
  uso previsto.

- Analizar la relación entre diseño técnico y costes operativos,
  identificando:

  - sobredimensionamientos,

  - servicios infrautilizados,

  - dependencias innecesarias de recursos activos permanentemente.

- Realizar seguimiento de costes reales frente a estimaciones,
  especialmente tras despliegues en preproducción y producción.

- Identificar desviaciones de gasto, patrones de consumo no eficientes y
  riesgos de incremento progresivo de costes.

- Proponer medidas de optimización con impacto operativo, tales como:

  - apagado o automatización de entornos no productivos,

  - escalado bajo demanda,

  - uso de servicios gestionados que reduzcan carga de operación,

  - simplificación del número de componentes desplegados.

- Validar que los modelos de operación definidos (monitorización,
  backups, retenciones, logs) son proporcionales al valor y criticidad
  del servicio, evitando costes innecesarios.

- Acompañar decisiones arquitectónicas con impacto económico y operativo
  relevante, ofreciendo alternativas más eficientes cuando aplique.

- Participar en la fase de acompañamiento y control, aportando una
  visión integrada de:

  - coste,

  - operación,

  - sostenibilidad del servicio en el tiempo.

- Facilitar visibilidad y criterios de toma de decisiones para áreas
  técnicas y de gestión, alineando expectativas de coste, uso y
  operación.

### Coordinación del CCoE

Función transversal de coordinación interna que garantiza una actuación
coherente, alineada y trazable del CCoE como conjunto.

**Funciones principales:**

- Coordinar la participación de los distintos roles del CCoE en cada
  proyecto.

- Actuar como punto de referencia único del CCoE frente al proyecto.

- Asegurar la trazabilidad de decisiones, observaciones, validaciones y
  excepciones.

- Facilitar la comunicación con la Gerencia de Proyecto y con otras
  áreas de AST.

- Evitar comunicaciones individuales no coordinadas con miembros del
  CCoE.

Los roles del CCoE actúan de forma colaborativa y no jerárquica,
compartiendo información y responsabilidades, y permiten que el CCoE
funcione como un equipo multidisciplinar de gobierno cloud, alineado con
los objetivos técnicos, normativos y estratégicos de AST.

## Expectativas sobre los partners

El correcto funcionamiento del modelo de gobierno cloud del CCoE
requiere una relación madura, profesional y colaborativa con los
partners tecnológicos. Estas expectativas no se limitan al cumplimiento
técnico, sino que abarcan la forma de trabajar, comunicarse y tomar
decisiones a lo largo de todo el ciclo de vida del proyecto.

El partner es un actor clave en la ejecución de las soluciones, y su
actuación debe alinearse con los principios, procesos y estándares
definidos por AST y el CCoE.

### Alineamiento con el marco del CCoE

Se espera que el partner:

- Conozca y respete los principios rectores, arquitecturas de referencia
  y guías corporativas del CCoE.

- Diseñe y proponga soluciones alineadas con el enfoque cloud‑native y
  de servicios gestionados, evitando aproximaciones heredadas no
  justificadas.

- Consulte y valide con el CCoE cualquier decisión técnica relevante
  antes de su implantación.

Las decisiones unilaterales que afecten a arquitectura, seguridad,
costes u operación podrán ser objeto de revisión y corrección.

### Responsabilidad técnica y calidad

El partner es responsable de:

- Desarrollar y desplegar la solución conforme a la arquitectura
  aprobada.

- Garantizar la calidad del código, la infraestructura y los despliegues
  automatizados.

- Corregir las observaciones y desviaciones identificadas por el CCoE en
  los plazos acordados.

- Mantener la documentación técnica y operativa actualizada y coherente
  con la realidad del entorno.

La calidad técnica del proyecto es una condición necesaria para avanzar
entre fases y para el cierre del proyecto.

### Forma de trabajo y colaboración

Se espera que el partner adopte un modelo de trabajo:

- **Transparente**, compartiendo información relevante de forma
  proactiva.

- **Colaborativo**, entendiendo al CCoE como un facilitador y garante
  del marco cloud.

- **Planificado**, evitando actuaciones reactivas o improvisadas en
  entornos críticos.

Las interacciones deben realizarse siempre a través de los **canales
oficiales definidos** (Microsoft Teams, ServiceNow, correo), evitando
comunicaciones individuales no coordinadas.

### Cumplimiento de seguridad, costes y operación

El partner deberá:

- Integrar los controles de seguridad definidos por AST y el CCoE desde
  el diseño hasta la producción.

- Asumir la corrección de vulnerabilidades detectadas durante CI/CD o
  revisiones de seguridad.

- Diseñar soluciones económicamente eficientes y operables, evitando
  sobrecostes innecesarios o complejidad operativa excesiva.

- Colaborar activamente en la definición de mecanismos de
  monitorización, backups y recuperación.

### Traspaso de conocimiento y cierre

Durante la fase de cierre, se espera que el partner:

- Realice las sesiones de traspaso de conocimiento previstas hacia las
  áreas operativas.

- Entregue la documentación final completa y validada.

- Actúe como referencia técnica principal ante incidencias complejas
  tras la puesta en marcha, cuando aplique.

Sin un traspaso correcto y una colaboración adecuada, el proyecto no
podrá considerarse correctamente cerrado.

El cumplimiento de estas expectativas es una condición necesaria para
operar en las plataformas cloud gestionadas por AST y para mantener una
relación de colaboración sostenible con el CCoE.

# Anexos

## Anexo A -- Catálogo de servicios AWS preaprobados por el CCoE

El presente catálogo recoge los servicios de AWS preaprobados por el
CCoE para el diseño y despliegue de soluciones cloud en el ámbito de
AST. Estos servicios están alineados con los principios de arquitecturas
cloud‑native, priorizando el uso de servicios gestionados, serverless y
con reducción de carga operativa.

El uso de estos servicios se considera preferente. Cualquier servicio no
incluido deberá justificarse y pasar por el proceso de validación
correspondiente.

- **Computación y ejecución**

  - **AWS Lambda** -- Ejecución serverless basada en eventos.

  - **Amazon ECS (Fargate)** -- Contenedores gestionados sin gestión de
    infraestructura.

- **Almacenamiento**

  - **Amazon S3** -- Almacenamiento de objetos (datos, estáticos,
    backups).

  - **Amazon EFS** -- Sistema de ficheros gestionado.

- **Bases de datos y persistencia**

  - **Amazon Aurora (PostgreSQL/MySQL)** -- Base de datos relacional
    gestionada.

  - **Amazon RDS** -- Bases de datos relacionales gestionadas.

  - **Amazon DynamoDB** -- Base de datos NoSQL serverless.

  - **Amazon ElastiCache** -- Caché gestionada (Redis).

- **Integración y mensajería**

  - **Amazon SQS** -- Colas de mensajería.

  - **Amazon SNS** -- Publicación/suscripción.

  - **Amazon EventBridge** -- Arquitecturas orientadas a eventos.

  - **AWS Step Functions** -- Orquestación serverless.

- **Exposición y networking de aplicaciones**

  - **Application Load Balancer (ALB)** -- Balanceo L7.

  - **Amazon API Gateway** -- APIs gestionadas.

- **Seguridad e identidad**

  - **AWS IAM** -- Gestión de identidades y permisos.

  - **AWS KMS** -- Gestión de claves y cifrado.

  - **AWS Secrets Manager** -- Gestión de secretos.

  - **AWS WAF** -- Protección de aplicaciones web.

- **Observabilidad y operación**

  - **Amazon CloudWatch** -- Logs, métricas y alertas.

- **CI/CD y DevOps**

  - **Amazon ECR** -- Registro de contenedores.

## Anexo B -- Catálogo de servicios Azure preaprobados por el CCoE

El presente catálogo recoge los servicios de Microsoft Azure
preaprobados por el CCoE para el diseño y despliegue de soluciones
cloud. El enfoque está orientado a servicios PaaS y serverless,
reduciendo la gestión de infraestructura y mejorando la eficiencia
operativa.

El uso de estos servicios se considera preferente. Las excepciones
deberán ser analizadas y validadas por el CCoE.

- **Computación y ejecución**

  - **Azure Container Apps** -- Contenedores serverless gestionados.

  - **Azure Static Web Apps (SWA)** -- Servicio serverless para
    aplicaciones web estáticas y frontend

- **Almacenamiento**

  - **Azure Blob Storage** -- Almacenamiento de objetos.

- **Bases de datos y persistencia**

  - **Azure SQL Database** -- Base de datos relacional PaaS.

  - **Azure SQL Managed Instance** -- SQL gestionado compatible.

  - **Azure Database for PostgreSQL / MySQL** -- Bases de datos
    gestionadas.

  - **Azure Cosmos DB** -- Base de datos NoSQL multi‑modelo.

  - **Azure Cache for Redis** -- Caché gestionada.

- **Integración y mensajería**

  - **Azure Service Bus** -- Mensajería empresarial.

  - **Azure Event Grid** -- Arquitecturas orientadas a eventos.

- **Exposición y networking de aplicaciones**

  - **Azure Application Gateway** -- Balanceador L7 y WAF.

- **Seguridad**

  - **Azure Key Vault** -- Gestión de secretos y claves.

- **Observabilidad y operación**

  - **Azure Monitor** -- Métricas, logs y alertas.

  - **Application Insights** -- Observabilidad de aplicaciones.

- **CI/CD y DevOps**

  - **Azure Container Registry (ACR)** -- Registro de contenedores.
