**Cross-Region Inference en AWS Bedrock**

Guía Explicativa para la Región España (eu-south-2)

Ficha de control documental

+---------------------------------------------------------------------------------------------+
| Información del documento                                                                   |
+=====================================+=======================================================+
| **Versión**                         | 1.0                                                   |
+-------------------------------------+-------------------------------------------------------+
| **Clasificación**                   | Uso Interno                                           |
+-------------------------------------+-------------------------------------------------------+
| **Autor/es**                        | Pedro Aibar Marco                                     |
+-------------------------------------+-------------------------------------------------------+

+-----------------------------------------------------------------------------------------------+
| Registro de cambios                                                                           |
+:==================:+:==================:+:==================:+:==============================:+
| **Versión**        | **Fecha**          | **Autor**          | **Descripción**                |
+--------------------+--------------------+--------------------+--------------------------------+
| 1.0                | 24/10/2025         | Pedro Aibar Marco  | Primera versión del documento  |
+--------------------+--------------------+--------------------+--------------------------------+
| 1.1                | 27/10/2025         | Pedro Aibar Marco  | Actualizado el consumo de      |
|                    |                    |                    | modelos claude                 |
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
| 24/10/2025         | ALBERTO ARANDA     | CCoE - AST             |                    |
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

Contenido

# Contenido {#contenido .TOC-Heading}

[1.1. Introducción [4](#introducción)](#introducción)

[Contexto: Las Regiones Opt-In de AWS
[5](#contexto-las-regiones-opt-in-de-aws)](#contexto-las-regiones-opt-in-de-aws)

[La situación de España (eu-south-2)
[5](#la-situación-de-españa-eu-south-2)](#la-situación-de-españa-eu-south-2)

[¿Qué es Cross-Region Inference?
[5](#qué-es-cross-region-inference)](#qué-es-cross-region-inference)

[1.2. Inference Profiles: Obligatorios vs Opcionales
[5](#inference-profiles-obligatorios-vs-opcionales)](#inference-profiles-obligatorios-vs-opcionales)

[Características y Beneficios
[5](#características-y-beneficios)](#características-y-beneficios)

[¿Cómo Funciona? [5](#cómo-funciona)](#cómo-funciona)

[1.3. Restricciones de Acceso a Modelos
[5](#restricciones-de-acceso-a-modelos)](#restricciones-de-acceso-a-modelos)

[1.4. Campo inferenceRegion en logs:
[5](#_Toc212462857)](#_Toc212462857)

[Modelos Disponibles mediante Cross-Region
[6](#modelos-disponibles-mediante-cross-region)](#modelos-disponibles-mediante-cross-region)

[Implementación Práctica
[6](#implementación-práctica)](#implementación-práctica)

[Consideraciones Importantes
[6](#consideraciones-importantes)](#consideraciones-importantes)

[Monitorización y Costes
[6](#monitorización-y-costes)](#monitorización-y-costes)

[Referencias y Recursos
[6](#referencias-y-recursos)](#referencias-y-recursos)

[1.5. Referencias sobre Inference Profiles Obligatorios:
[6](#referencias-sobre-inference-profiles-obligatorios)](#referencias-sobre-inference-profiles-obligatorios)

[Crear Application Profiles para Tracking
[6](#crear-application-profiles-para-tracking)](#crear-application-profiles-para-tracking)

[1.6. Opción 1: Application Profile CON cross-region (recomendado)
[6](#opción-1-application-profile-con-cross-region-recomendado)](#opción-1-application-profile-con-cross-region-recomendado)

[1.7. Opción 2: Application Profile SIN cross-region (solo España)
[6](#opción-2-application-profile-sin-cross-region-solo-españa)](#opción-2-application-profile-sin-cross-region-solo-españa)

[1.8. Ventajas de los Application Profiles:
[6](#ventajas-de-los-application-profiles)](#ventajas-de-los-application-profiles)

[Conclusión [7](#conclusión)](#conclusión)

# Introducción

Cross-Region Inference (CRI) es una funcionalidad de AWS Bedrock que
distribuye automáticamente las solicitudes entre múltiples regiones AWS,
mejorando la disponibilidad y el throughput de los modelos de IA
generativa.

Para la región eu-south-2 (España), CRI es fundamental para acceder a
modelos generativos. España tiene desplegados físicamente algunos
modelos, pero:

- **Claude 4**: Requiere obligatoriamente el uso de Inference Profiles
  (restricción global de AWS para toda la familia Claude 4). Se puede
  acceder mediante system-defined profiles (perfiles con CRI gestionados
  por AWS) o creando application profiles propios (con o sin CRI)

- **Amazon Nova**: Solo accesible mediante system-defined profiles con
  CRI proporcionados por AWS. No admite la creación de application
  profiles personalizados, por lo que obligatoriamente se debe usar CRI

- **Amazon Titan Text Embeddings V2**: Único modelo invocable
  directamente mediante su ARN, sin necesidad de inference profiles

No todos los modelos disponibles en Europa pueden utilizarse desde
España mediante Cross-Region Inference. Solo están disponibles aquellos
que:

1.  Tienen habilitada la funcionalidad de CRI en regiones europeas

2.  Permiten específicamente solicitudes originadas desde eu-south-2

Actualmente, desde España se pueden utilizar: Claude 4 Sonnet, Claude
4.5 Sonnet, Claude 4.5 Haiku (con flexibilidad para usar CRI o no),
Amazon Nova Pro, Lite y Micro (obligatoriamente mediante CRI), y Cohere
Embed v4 (embeddings). Otros modelos disponibles en regiones europeas
como Llama, Mistral o Claude 3.5 no están accesibles desde eu-south-2.
Sin esta funcionalidad, las capacidades de IA generativa en España
estarían extremadamente limitadas.

Esto significa que para utilizar Claude 4 Sonnet o Claude 4.5 Sonnet
desde España, debes:

- Usar un System-Defined Inference Profile con cross-region habilitado

- O crear un Application Inference Profile propio

Intentar invocar estos modelos directamente resultará en un error de
validación de AWS.

Esta guía explica qué es Cross-Region Inference, por qué es necesario en
España, cómo funciona técnicamente, la diferencia entre Inference
Profiles obligatorios y opcionales, y qué modelos están realmente
disponibles para nuestros partners desde la región española.

# Contexto: Las Regiones Opt-In de AWS

AWS tiene dos tipos de regiones:

**Regiones Estándar:**

- Disponibles automáticamente para todas las cuentas

- Catálogo completo de servicios AWS

- Ejemplos: eu-west-1 (Irlanda), eu-central-1 (Frankfurt)

**Regiones Opt-In:**

- Requieren activación manual en AWS Billing and Cost Management

- Lanzadas para cumplir requisitos específicos de residencia de datos

- Adopción gradual de servicios (empiezan con servicios básicos)

- Menor disponibilidad de servicios avanzados

- Ejemplos en Europa: España (eu-south-2), Milán (eu-south-1), Zurich
  (eu-central-2)

Las regiones opt-in como España se lanzan principalmente para garantizar
que los datos permanezcan dentro del territorio nacional, pero esto
conlleva limitaciones en la disponibilidad inicial de servicios.

# La situación de España (eu-south-2)

La región eu-south-2 fue lanzada en 2022 y presenta las siguientes
características en cuanto a AWS Bedrock:

Disponibilidad Actual de Modelos:

+--------------------+------------------+------------------------------+
| **Tipo de Modelo** | **Disponibilidad | **Modelos**                  |
|                    | Nativa**         |                              |
+====================+==================+==============================+
| Embeddings         | ✓ SÍ             | - Amazon Titan Text          |
|                    |                  |   Embeddings V2              |
+--------------------+------------------+------------------------------+
| Modelos Nova       | ✗ NO             | - Nova micro                 |
|                    |                  |                              |
|                    |                  | - Nova                       |
|                    |                  |                              |
|                    |                  | - Nova                       |
+--------------------+------------------+------------------------------+
| Modelos Claude     | ✓ SÍ (solo via   | - Claude Sonnet 4            |
|                    | Inference        |                              |
|                    | Profiles)        | - Claude Sonnet 4.5          |
|                    |                  |                              |
|                    |                  | - Claude Haiku 4.5           |
+--------------------+------------------+------------------------------+
| Modelos Cohere     | ✗ NO             | - Cohere Embed v4            |
+--------------------+------------------+------------------------------+

**Nota crítica sobre Claude 4:**

Los modelos Claude 4 (Opus y Sonnet) están físicamente disponibles en
eu-south-2, pero AWS requiere obligatoriamente el uso de Inference
Profiles para acceder a ellos. No se pueden invocar directamente
mediante el ARN del foundation model. Esta es una restricción específica
de la familia Claude 4 impuesta por AWS.

**Conclusión:** Sin un mecanismo alternativo, desde España solo
podríamos hacer búsquedas semánticas con embeddings, pero no podríamos
generar texto, responder preguntas, crear contenido o cualquier otra
tarea de IA generativa.

# ¿Qué es Cross-Region Inference?

Cross-Region Inference es una funcionalidad de AWS Bedrock que actúa
como un \"puente inteligente\" entre regiones. Permite que las
aplicaciones en una región con disponibilidad limitada de modelos
accedan a los modelos disponibles en otras regiones de la misma
geografía.

Conceptos Clave:

- **Inference Profile:** Un identificador especial (como
  eu.anthropic.claude-3-7-sonnet-20250219-v1:0) que indica que queremos
  usar Cross-Region Inference para un modelo específico.

- **Región de Origen:** Donde está tu aplicación (en nuestro caso,
  eu-south-2).

- **Regiones de Destino:** Las regiones donde AWS puede procesar la
  petición (Frankfurt, Irlanda, París, etc.).

- **Enrutamiento Inteligente:** AWS selecciona automáticamente la mejor
  región disponible en cada momento.

## Inference Profiles: Obligatorios vs Opcionales

Existen dos tipos de situaciones con Inference Profiles en Bedrock:

Inference Profiles Obligatorios (Claude 4):

• Los modelos Claude 4 (Opus y Sonnet) requieren obligatoriamente el uso
de inference profiles

• No se pueden invocar directamente con el ARN del foundation model

• Esto aplica incluso si el modelo está físicamente disponible en tu
región

Ejemplo de error al intentar invocación directa:

ValidationException: Invocation of model ID
anthropic.claude-sonnet-4-20250514-v1:0 with on-demand throughput isn\'t
supported. Retry your request with the ID or ARN of an inference profile
that contains this model.

Inference Profiles Opcionales (otros modelos):

• Modelos como Claude 3.5, Nova, Titan pueden invocarse directamente
dependiendo de la región, aunque no aplica en el caso de eu-south-2

• Los inference profiles son opcionales (útiles para tracking y
cross-region)

Tipos de Inference Profiles:

1\. **System-Defined Profiles (con cross-region):**

• Ejemplo: eu.anthropic.claude-sonnet-4-20250514-v1:0

• Gestionados por AWS

• Incluyen múltiples regiones de destino

• Enrutamiento automático según capacidad

2\. **Application Profiles (con o sin cross-region):**

• Creados por el usuario

• Permiten tags para cost allocation

• Pueden apuntar a:

○ Un foundation model directo (sin cross-region)

○ Un system-defined profile (con cross-region)

# Características y Beneficios

**Características Principales:**

- Transparencia Total: No requiere cambios en el código más allá de usar
  el Inference Profile ID correcto

- Selección Automática: AWS elige la región óptima basándose en
  disponibilidad y latencia

- Red Privada: Todo el tráfico viaja por AWS Backbone, no por Internet
  público

- Sin Configuración: No requiere configurar VPNs, peering o conexiones
  entre regiones

- Alta Disponibilidad: Si una región tiene problemas, automáticamente se
  usa otra

**Beneficios Específicos para España:**

- Acceso Completo: Podemos usar a muchos modelos de IA generativa
  disponibles en Europa, que de otra manera no podríamos.

- Cumplimiento GDPR: Los datos nunca salen de la Unión Europea

- Sin Costes Adicionales: No hay cargos extra por Cross-Region Inference

- Latencia Mínima: Solo 20-50ms adicionales, imperceptible para usuarios
  finales

- Centralización: Logs y métricas se mantienen en eu-south-2

# ¿Cómo Funciona?

**El proceso es completamente automático:**

- Paso 1 - Solicitud: Tu aplicación en eu-south-2 llama a Bedrock con un
  Inference Profile ID (ejemplo:
  eu.anthropic.claude-sonnet-4-5-20250929-v1:0)

- Paso 2 - Evaluación: AWS comprueba la disponibilidad en Frankfurt
  (eu-central-1), Irlanda (eu-west-1), París (eu-west-3), Estocolmo
  (eu-north-1) y Milán (eu-south-1)

- Paso 3 - Selección: Se elige la región con mejor capacidad disponible
  en ese momento

- Paso 4 - Procesamiento: La petición se procesa en la región
  seleccionada a través de la red privada de AWS

- Paso 5 - Respuesta: El resultado vuelve a tu aplicación en eu-south-2

- Todo este proceso ocurre en milisegundos y es completamente
  transparente para la aplicación.

## Restricciones de Acceso a Modelos

• Claude 4 (Opus y Sonnet): Requieren obligatoriamente inference
profiles. No se pueden invocar directamente mediante el foundation model
ARN, incluso si están disponibles en la región

• Opt-in regions: España (eu-south-2) es una región opt-in. Algunos
inference profiles pueden enrutar peticiones a España incluso si no has
activado explícitamente la región

• Service Control Policies (SCPs): Si usas inference profiles con
cross-region, las SCPs deben permitir las regiones de destino. Si
cualquier región de destino está bloqueada, la petición fallará

# Modelos Disponibles mediante Cross-Region

Gracias a Cross-Region Inference, desde España tenemos acceso a:

+-------------+---------------------------+---------------------------+
| **Familia** | **Modelos Disponibles**   | **Casos de Uso**          |
+=============+===========================+===========================+
| Claude      | - Claude Haiku 4.5        | Análisis complejo,        |
| (Anthropic) |                           | generación de código,     |
|             | - Claude 4 Sonnet         | razonamiento avanzado,    |
|             |                           | tareas creativas          |
|             | - Claude 4.5 Sonnet       |                           |
+-------------+---------------------------+---------------------------+
| Amazon Nova | - Nova Micro              | Tareas rápidas, análisis  |
|             |                           | eficiente, balance        |
|             | - Nova Lite               | costo-rendimiento         |
|             |                           |                           |
|             | - Nova Pro                |                           |
+-------------+---------------------------+---------------------------+
| Cohere      | - Cohere Embed v4         | Mejorar búsquedas y       |
|             |                           | análisis de texto e       |
|             |                           | imágenes                  |
+-------------+---------------------------+---------------------------+

# Implementación Práctica

Este fragmento de código muestra cómo invocar un modelo de Amazon
Bedrock desde la región eu-south-2 (España) utilizando un Inference
Profile ID, que permite enrutar la solicitud a otra región europea donde
el modelo está realmente alojado (como Frankfurt o París), sin que el
usuario tenga que cambiar la configuración regional.

El Inference Profile ID (eu.anthropic.claude-3-7-sonnet-20250219-v1:0)
es clave: indica que aunque el cliente esté en España, la inferencia se
ejecutará en otra región europea compatible, manteniendo cumplimiento
normativo y baja latencia. Esto simplifica el uso de modelos que no
están disponibles directamente en todas las regiones.

**Ejemplo de código Python:**

import boto3

import json

\# Cliente configurado para España

bedrock = boto3.client(

\'bedrock-runtime\',

region_name=\'eu-south-2\' \# España

)

\# Usar Inference Profile para Cross-Region

\# El prefijo \'eu.\' indica Cross-Region en Europa

model_id = \'eu.anthropic.claude-3-7-sonnet-20250219-v1:0\'

\# La petición se procesará automáticamente

\# en Frankfurt, Irlanda, París, etc.

response = bedrock.invoke_model(

modelId=model_id,

body=json.dumps({\...})

)

# Consideraciones Importantes

**Cumplimiento Normativo:**

- Los datos NUNCA salen de la Unión Europea

- Cumple completamente con GDPR

- Las regiones de destino son todas dentro de la UE

**Requisitos Técnicos:**

- Las SCPs deben permitir Bedrock en las regiones de destino EU

- No requiere configuración de red adicional

- Compatible con todos los SDKs de AWS

**Limitaciones:**

- Algunos modelos grandes (Llama 405B) no están disponibles desde
  eu-south-2

- Latencia adicional de 20-50ms (generalmente imperceptible)

- Dependencia de la disponibilidad en otras regiones EU

# Monitorización y Costes

**Monitorización:**

CloudTrail registra dónde se procesó cada petición:

\"awsRegion\": \"eu-south-2\", // Región origen

\"additionalEventData\": {

\"inferenceRegion\": \"eu-central-1\" // Región procesamiento

}

**Costes:**

- **NO hay costes adicionales** por usar Cross-Region Inference

- Se aplican las tarifas estándar de la región eu-south-2

- Mismo precio que si el modelo estuviera disponible localmente

# Referencias y Recursos

Documentación Oficial:

- Cross-Region Inference Guide:
  <https://docs.aws.amazon.com/bedrock/latest/userguide/cross-region-inference.html>Cross-Region
  Inference Guide:
  https://docs.aws.amazon.com/bedrock/latest/userguide/cross-region-inference.html

- Inference Profiles Support:
  <https://docs.aws.amazon.com/bedrock/latest/userguide/inference-profiles-support.html>

- Model Regions Support:
  <https://docs.aws.amazon.com/bedrock/latest/userguide/models-regions.html>

- AWS Bedrock Pricing: <https://aws.amazon.com/bedrock/pricing/>

Para consultar los modelos disponibles:

aws bedrock list-inference-profiles \--region eu-south-2

## Referencias sobre Inference Profiles Obligatorios:

• AWS re:Post - Batch Inference con Claude:
<https://repost.aws/questions/QUVLMQMc00Tfy4nMo-AQOI2w>

• AWS Blog - Claude Sonnet 4.5:
<https://aws.amazon.com/es/blogs/aws/introducing-claude-sonnet-4-5-in-amazon-bedrock-anthropics-most-intelligent-model-best-for-coding-and-complex-agents/>

• AWS Blog - Global Cross-Region Inference:
<https://aws.amazon.com/es/blogs/machine-learning/unlock-global-ai-inference-scalability-using-new-global-cross-region-inference-on-amazon-bedrock-with-anthropics-claude-sonnet-4-5>

# Crear Application Profiles para Tracking

Los Application Profiles permiten trackear costos y uso de forma
granular mediante tags:

## Opción 1: Application Profile CON cross-region (recomendado)

aws bedrock create-inference-profile \\

  \--region eu-south-2 \\

  \--inference-profile-name \"aragon-claude-sonnet-4-eu\" \\

  \--description \"Profile con cross-region EU para Claude Sonnet 4\" \\

  \--model-source \'{

    \"copyFrom\": \"eu.anthropic.claude-sonnet-4-20250514-v1:0\"

  }\' \\

  \--tags \'\[

    {\"key\": \"Departamento\", \"value\": \"CCOE\"},

    {\"key\": \"Proyecto\", \"value\": \"IA-Generativa\"}

  \]\'

## Opción 2: Application Profile SIN cross-region (solo España)

  aws bedrock create-inference-profile \\

  \--region eu-south-2 \\

  \--inference-profile-name \"aragon-claude-sonnet-4-local\" \\

  \--model-source \'{

    \"copyFrom\":
\"arn:aws:bedrock:eu-south-2::foundation-model/anthropic.claude-sonnet-4-20250514-v1:0\"

  }\' \\

  \--tags \'\[

    {\"key\": \"Departamento\", \"value\": \"CCOE\"}

  \]\'

## Ventajas de los Application Profiles:

• Cost allocation mediante tags

• Tracking granular por departamento/proyecto

• Métricas específicas en CloudWatch

• Pueden elegir entre cross-region o región única

# Conclusión

Cross-Region Inference transforma la región eu-south-2 de tener
capacidades muy limitadas (solo embeddings) a ofrecer acceso completo a
todos los modelos de IA generativa disponibles en Europa. **Es la
solución que permite a las organizaciones en España aprovechar toda la
potencia de AWS Bedrock manteniendo sus datos dentro del territorio
europeo y sin costes adicionales.**
