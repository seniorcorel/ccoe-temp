**Evaluación de backups personalizados de sistemas on-prem en AWS**

Análisis

Ficha de control documental

+---------------------------------------------------------------------------------------------+
| Información del documento                                                                   |
+=====================================+=======================================================+
| **Versión**                         | 1.0                                                   |
+-------------------------------------+-------------------------------------------------------+
| **Clasificación**                   | Uso Interno                                           |
+-------------------------------------+-------------------------------------------------------+
| **Autor/es**                        | CCoE                                                  |
+-------------------------------------+-------------------------------------------------------+

+-----------------------------------------------------------------------------------------------+
| Registro de cambios                                                                           |
+:==================:+:==================:+:==================:+:==============================:+
| **Versión**        | **Fecha**          | **Autor**          | **Descripción**                |
+--------------------+--------------------+--------------------+--------------------------------+
| 1.0                | 26/02/2026         | CCoE               | Primera versión del documento  |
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

2\. Visión del CCoE [5](#visión-del-ccoe)

3\. Principios clave [6](#principios-clave)

3.1. Escalabilidad [6](#escalabilidad)

3.2. Responsabilidad [6](#responsabilidad)

3.3. Organización y Gobierno [7](#organización-y-gobierno)

3.4. Gestión de costes [7](#gestión-de-costes)

3.5. Autenticación y Modelo de Seguridad
[8](#autenticación-y-modelo-de-seguridad)

4\. Propuesta del CCoE [9](#propuesta-del-ccoe)

# Introducción

Desde uno de los departamentos se ha trasladado la necesidad de disponer
de un repositorio de almacenamiento tipo S3 para alojar las copias de
seguridad generadas por una aplicación on-premise.

Si bien actualmente se realizan backups a nivel de nodo por parte del
área de Sistemas, estos no garantizan una recuperación funcional de la
aplicación, ya que no incluyen los recursos y configuraciones necesarios
para su restauración completa.

Esta solicitud no debe analizarse únicamente como un requerimiento
puntual, sino como un caso representativo de futuras necesidades
similares que podrían surgir para otras aplicaciones on-premise.

En consecuencia, resulta necesario abordar esta tipología de peticiones
desde una perspectiva estratégica, definiendo un marco común que
establezca criterios, responsabilidades y modelo de provisión para este
tipo de repositorios de backup en la nube.

# Visión del CCoE

Desde la perspectiva del CCoE, la solicitud implica habilitar y
gestionar una solución de backup para una aplicación individual y
específica.

Este enfoque plantea varios riesgos:

- Fragmentación de la estrategia de backup.

- Multiplicación de excepciones arquitectónicas.

- Incremento de la complejidad operativa.

- Dificultad para escalar el modelo a futuro.

El CCoE debe velar por modelos que sean:

- Escalables.

- Gobernables.

- Auditables.

- Sostenibles en el tiempo.

Habilitar soluciones ad-hoc por aplicación no se alinea con estos
principios.

# Principios clave

## Escalabilidad

No es escalable diseñar, desplegar y mantener configuraciones
específicas por cada aplicación que requiera un backup particular.

Si hoy se habilita un bucket o cuenta para una aplicación concreta,
mañana podrían existir múltiples solicitudes similares de otras áreas,
generando:

- Proliferación de repositorios aislados.

- Políticas de acceso heterogéneas.

- Dificultad de control centralizado.

- Mayor superficie de riesgo.

La estrategia debe contemplar un modelo estándar de backup para entornos
on-premise que:

- Sea reutilizable.

- Permita segmentación lógica.

- Mantenga un patrón repetible.

- Evite excepciones individuales.

## Responsabilidad

Es importante delimitar claramente la responsabilidad operativa.

La aplicación está desplegada en infraestructura on-premise. Por tanto:

- La responsabilidad funcional y técnica de los backups.

- La gestión de accesos.

- Las pruebas de restauración.

- La definición de retenciones.

Debe recaer en los equipos responsables del servicio on-premise
(Sistemas / Aplicación).

El CCoE no debe asumir la operación de backups de servicios que no están
bajo su ámbito directo de infraestructura cloud.

Si el almacenamiento de destino se encuentra en la nube, esto no
traslada la responsabilidad operativa al equipo cloud.

## Organización y Gobierno

Los backups de entornos cloud y los de entornos físicos deben estar
separados.

**Motivos:**

- Diferentes políticas de acceso.

- Diferentes responsables.

- Diferentes criterios de retención.

- Separación de ámbitos de auditoría.

- Control de privilegios y cumplimiento normativo.

Mezclar ambos mundos rompe la trazabilidad organizativa y complica el
modelo de gobierno.

Además, desde el punto de vista de gestión financiera:

## Gestión de costes

Cada aplicación o departamento debe poder asumir sus propios costes de
almacenamiento y operación.

Un modelo centralizado bajo cuentas cloud genéricas dificultaría:

- La imputación directa de costes.

- La trazabilidad presupuestaria.

- La transparencia financiera.

El diseño debe permitir que los costes sean atribuibles a los
responsables del servicio.

## Autenticación y Modelo de Seguridad

Actualmente, el CCoE ha validado e implantado un modelo de acceso
programático a AWS basado en federación de identidades y asunción de
roles, evitando el uso de credenciales estáticas.

El flujo estándar establecido es el siguiente:

- La aplicación se autentica contra Entra ID corporativo mediante una
  App Registration.

- A través de un proveedor OIDC configurado en la cuenta de AWS, la
  identidad autenticada puede asumir un rol IAM específico.

- El acceso a recursos se realiza mediante credenciales temporales
  derivadas de dicha asunción de rol.

Este modelo constituye la solución preferente para cualquier integración
aplicación--AWS y debe ser la primera opción a evaluar en todos los
casos, al garantizar:

- Autenticación centralizada y supervisada por el área de Seguridad.

- Eliminación de credenciales estáticas persistentes.

- Uso exclusivo de credenciales temporales con caducidad.

- Trazabilidad completa de accesos.

- Gobierno centralizado del ciclo de vida de identidades.

- Aplicación homogénea de controles de seguridad corporativos.

Permitir el uso de Access Keys directas para que una herramienta externa
acceda al almacenamiento S3 supondría introducir una excepción
significativa al modelo validado, generando:

- Uso de credenciales estáticas de larga duración.

- Mayor riesgo de exposición o fuga de credenciales.

- Dificultad en la rotación y control efectivo.

- Pérdida de trazabilidad homogénea.

Únicamente en aquellos casos en los que, tras un análisis técnico
formal, se demuestre que la integración mediante App Registration y
federación OIDC no es viable, podría evaluarse de manera excepcional el
uso de Access Keys, siempre bajo controles reforzados y con validación
expresa del área de Seguridad.

# Propuesta del CCoE

El CCoE considera que:

- No es sostenible crear configuraciones específicas para aplicaciones
  individuales.

- No es escalable mantener excepciones técnicas por cada solicitud
  puntual.

- No debe asumirse desde cloud la responsabilidad operativa de backups
  on-premise.

Se propone:

- Que el área de Sistemas centralice los backups de recursos on-premise
  dentro de su propio ámbito de responsabilidad.

- Que, si se requiere almacenamiento S3, este se ubique en una cuenta o
  entorno gestionado por Sistemas (ya sea centralizada o individual)

- Que el modelo sea reutilizable para futuras aplicaciones, evitando
  soluciones ad-hoc.

- Que cloud actúe como proveedor de capacidad, no como operador del
  servicio de backup.

- Siempre que sea posible se mantenga el modelo estándar de
  autenticación sin excepciones específicas por herramienta.

De esta forma:

- Se mantiene la coherencia arquitectónica.

- Se preserva la separación organizativa.

- Se facilita la imputación de costes.

- Se evita la proliferación de soluciones particulares.

- Se protege el modelo de gobierno y seguridad existente.
