**ESTRATEGIA DE ETIQUETADO PARA RECURSOS CLOUD**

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
| 1.0                | 15/04/2025         | David Madorrán     | Primera versión del documento  |
|                    |                    | Torralba           |                                |
+--------------------+--------------------+--------------------+--------------------------------+
| 2.0                | 14/07/2025         | David Madorrán     | Segunda versión del documento  |
|                    |                    | Torralba           |                                |
+--------------------+--------------------+--------------------+--------------------------------+
| 3.0                | 20/02/2026         | Pedro Aibar Marco  | Tercera versión del documento  |
+--------------------+--------------------+--------------------+--------------------------------+
|                    |                    |                    |                                |
+--------------------+--------------------+--------------------+--------------------------------+

+---------------------------------------------------------------------------------------+
| Control de revisiones                                                                 |
+:==================:+:==================:+:======================:+:==================:+
| **Fecha**          | **Revisado por**   | **Área**               | **Próxima          |
|                    |                    |                        | revisión**         |
+--------------------+--------------------+------------------------+--------------------+
| 29/04/2026         | José Ramón Martin  | CCoE                   |                    |
|                    | Diez               |                        |                    |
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

# Tabla de contenido {#tabla-de-contenido .TOC-Heading}

[1. Contexto previo [4](#contexto-previo)](#contexto-previo)

[2. Etiquetado [5](#etiquetado)](#etiquetado)

[1.1. Límites y requisitos de denominación de las etiquetas
[5](#límites-y-requisitos-de-denominación-de-las-etiquetas)](#límites-y-requisitos-de-denominación-de-las-etiquetas)

[3. Estrategia de etiquetado
[6](#estrategia-de-etiquetado)](#estrategia-de-etiquetado)

[4. Diccionario de etiquetas
[10](#diccionario-de-etiquetas)](#diccionario-de-etiquetas)

[4.1. Recursos afectados [10](#_Toc195612967)](#_Toc195612967)

[4.2. Etiquetas globales [11](#etiquetas-globales)](#etiquetas-globales)

[4.3. EC2 Instance [13](#ec2-instance)](#ec2-instance)

[4.4. VPC [13](#vpc)](#vpc)

[4.5. Subnet [13](#subnet)](#subnet)

[4.6. Transit Gateway Attachment
[13](#transit-gateway-attachment)](#transit-gateway-attachment)

# Contexto previo

> El objetivo de este documento es proporcionar la estrategia de
> etiquetado para Aragonesa de Servicios Telemáticos (AST).
>
> El correcto entendimiento y utilización de esta estrategia de
> etiquetado depende de la utilización en conjunto de este documento con
> el documento de **Convención de nombres de recursos de AWS**, ya que
> varias etiquetas que se encuentran en este documento se encuentran
> descritas en mayor profundidad en el previamente nombrado.

# Etiquetado

AST asigna metadatos a sus recursos de AWS en forma de etiquetas. Las
etiquetas son una clave y un valor opcional que puede facilitar la
administración, la búsqueda y el filtrado de recursos por propósito,
propietario, entorno u otros criterios. Tanto la clave como los posibles
valores se han definido por AST.

## Límites y requisitos de denominación de las etiquetas

El etiquetado tiene los siguientes límites:

- Cada recurso puede tener un máximo de 50 etiquetas creadas por el
  usuario.

- Las etiquetas creadas por el sistema que comienzan con \"aws:\" están
  reservadas para el uso de AWS y no cuentan para este límite. Una
  etiqueta que comienza con el prefijo \"aws:\" no puede ser editada o
  eliminada.

- Para cada recurso, cada clave de etiqueta debe ser única, y cada clave
  de etiqueta sólo puede tener un valor.

- La clave de la etiqueta debe tener un mínimo de 1 y un máximo de 128
  caracteres Unicode en UTF-8.

- El valor de la etiqueta debe tener un mínimo de 0 y un máximo de 256
  caracteres Unicode en UTF-8.

- Los caracteres permitidos pueden variar según el servicio de AWS. Para
  obtener información sobre los caracteres que puede utilizar para
  etiquetar recursos en un servicio de AWS concreto, consulte la
  documentación específica del servicio que se vaya a desplegar. En
  general, los caracteres permitidos en las etiquetas son letras,
  números, espacios representables en UTF-8 y los siguientes caracteres.
  : / = + - @ .

- Las claves y los valores de las etiquetas distinguen entre mayúsculas
  y minúsculas. Como mejor práctica, decida una estrategia para escribir
  las etiquetas en mayúsculas y aplíquela de forma coherente en todos
  los tipos de recursos. Por ejemplo, decida si va a utilizar
  Costcenter, costcenter o CostCenter, y utilice la misma convención
  para todas las etiquetas. Evite utilizar etiquetas similares con un
  tratamiento inconsistente de los casos.

- Para tener etiquetas de cost allocation es necesario permitir su
  configuración desde la cuenta root.

> Nota: Algunos servicios no permiten etiquetas con un valor vacío
> (longitud de 0).

# Estrategia de etiquetado

AST etiqueta sus recursos cuando se aprovisionen utilizando el estándar
de etiquetado. Para esto en el template en el lenguaje de IaC que se
vaya a utilizar para aprovisionar sus recursos se especifican las
etiquetas requeridas. En aquellas cuentas que no se usa IaC tendrán que
etiquetarse manualmente.

Las etiquetas de AST serán todas en minúsculas, sin tildes y abstrayendo
los valores a números siempre que sea posible. Además, en el caso de
estar formadas por varias palabras, estas estarán separadas por guiones,
por ejemplo, "tipo-app"

Para asegurar que todos los usuarios utilizan los mismos valores en las
etiquetas se han definido "Tag policies", Políticas de etiquetado.

![Ilustración 1 Políticas de Etiquetado
desplegadas](media/image1.png){alt="Interfaz de usuario gráfica, Texto, Aplicación, Correo electrónico El contenido generado por IA puede ser incorrecto."
width="5.064583333333333in" height="3.3074540682414697in"}

En AST se han definido 3 tipos de etiquetas: Etiquetas obligatorias,
etiquetas opcionales y etiquetas de asignación de costes.

Para poder forzar la implementación de las etiquetas obligatorias en AST
se usan Políticas de etiquetado y SCPs. Las Políticas de etiquetado
permiten obligar el uso de los valores admitidos para las etiquetas. Es
decir, en caso de usar la etiqueta definida en la Política de
etiquetado, si no tiene uno de los valores definidos en la misma no se
podrá desplegar el recurso. Con Políticas de etiquetado no se puede
forzar el etiquetado en un recurso sin la etiqueta. Para esto es
necesario usar SCPs. Al no existir expresiones regulares en las
Políticas de etiquetado se han definido solo para las etiquetas que
tienen valores acotados. Un ejemplo de etiqueta obligatoria con valores
acotados es "ambito".

Las SCPs están configuradas para que se obliguen las etiquetas
obligatorias en los servicios indicados.

![Ilustración 2 SCPs desplegadas para forzar
etiquetas](media/image2.png){alt="Aplicación El contenido generado por IA puede ser incorrecto."
width="6.447192694663167in" height="0.8930555555555556in"}

Con estos controles el error que aparece al intentar desplegar un
recurso sin las etiquetas obligatorias desde el pipeline es el
siguiente.

![Ilustración 3 Error al desplegar una instancia sin las Etiquetas
obligatorias desde el pipeline\
\*Mensaje de error cifrado, para descifrarlo utilizar sts decode desde
la cuenta donde se esté ejecutando el
pipeline](media/image3.png){alt="Texto El contenido generado por IA puede ser incorrecto."
width="6.626729002624672in" height="2.2506332020997375in"}

En caso de intentar quitar una de las etiquetas obligatorias una vez el
recurso está desplegado se muestra el siguiente error:

![Ilustración 4 Error al eliminar Etiqueta obligatoria manualmente\
\*Mensaje de error cifrado, para descifrarlo utilizar sts
decode](media/image4.png){alt="Texto El contenido generado por IA puede ser incorrecto."
width="5.97513779527559in" height="3.592826990376203in"}

Las etiquetas de asignación de costes son las etiquetas obligatorias que
se van a utilizar para marcar distintas dimensiones en la facturación.
Para esto se utilizan etiquetas de asignación de costes personalizadas.
En este caso se han activado las etiquetas de [centro-coste]{.underline}
y [subcentro-coste]{.underline}.

![Ilustración 5 Etiquetas de asignación de costes
definidas](media/image5.png){alt="Interfaz de usuario gráfica, Texto, Aplicación, Correo electrónico El contenido generado por IA puede ser incorrecto."
width="6.197998687664042in" height="2.3162150043744534in"}

Para AST no se recomienda el uso del Tag Editor para el etiquetado de
recursos ya que se busca la reducción de acciones manuales en AWS. Para
garantizar la escalabilidad del etiquetado se recomienda cambiar las
etiquetas exclusivamente desde el IaC. Sin embargo, Tag Editor puede
servir para ver desde la consola las etiquetas utilizadas.

# Diccionario de etiquetas

Todos los recursos desplegados deben llevar las etiquetas globales. El
resto de los recursos puede ser que tengan etiquetas exclusivas a estos,
las cuales están en los apartados siguientes a las etiquetas globales.

## Etiquetas globales

Estas etiquetas serán aplicadas sobre todos los recursos descritos en el
apartado anterior.

+---------------------------+----------------------+---------------------------------+-----------------+
| **Etiqueta**              | **Valor**            | **Formato**                     | **Obligatorio** |
+:==========================+:=====================+:================================+:================+
| **ambito**                | 3                    | 1 = Justicia, 2 = Salud, 3 =    | Sí              |
|                           |                      | Administración General, 4 =     |                 |
|                           |                      | Educación                       |                 |
+---------------------------+----------------------+---------------------------------+-----------------+
| **backup-policy**         | 0 \| 1211            | AXYZ; A=0 no hay backup, A=1 si | No              |
|                           |                      | hay backup.                     |                 |
|                           |                      |                                 |                 |
|                           |                      | X frecuencia (1 diaria; 2       |                 |
|                           |                      | semanal; 3 mensual)             |                 |
|                           |                      |                                 |                 |
|                           |                      | Y retención (1 - 30 dias; 2 -   |                 |
|                           |                      | 365 dias; 3 - 2190 dias).       |                 |
|                           |                      |                                 |                 |
|                           |                      | Z 1- cross/ 0 - no-cross a      |                 |
|                           |                      | cuenta backup.                  |                 |
+---------------------------+----------------------+---------------------------------+-----------------+
| **centro-coste**          | 106200:              | Numero 6 cifras, departamento o | Sí              |
|                           |                      | Dirección General               |                 |
+---------------------------+----------------------+---------------------------------+-----------------+
| **criticidad**            | alta                 | Según el ENS qué nivel de       | Sí              |
|                           |                      | criticidad aplicaría en el      |                 |
|                           |                      | sistema de información, baja,   |                 |
|                           |                      | media o alta.                   |                 |
+---------------------------+----------------------+---------------------------------+-----------------+
| **entorno**               | pro                  | Producción 🡪 pro. Preproducción | Sí              |
|                           |                      | 🡪 pre.                          |                 |
+---------------------------+----------------------+---------------------------------+-----------------+
| **horario-servicio**      | 7x18:                | 24x7 ; 10x7 ; 24x5 ; 8x6 ; ...  | Sí              |
+---------------------------+----------------------+---------------------------------+-----------------+
| **iac**                   | terraform            | no - No IAC utilizado; Nombre   | Sí              |
|                           |                      | del iac utilizado               |                 |
+---------------------------+----------------------+---------------------------------+-----------------+
| **nagios**                | 0                    | 0 No, 1 Sí                      | Sí              |
+---------------------------+----------------------+---------------------------------+-----------------+
| **region**                | spn                  | eu-south-2 🡪 spn, eu-west-1 🡪   | Sí              |
|                           |                      | irl, global 🡪 glb               |                 |
+---------------------------+----------------------+---------------------------------+-----------------+
| **solicitante**           | <nombre@ejemplo.com> | e-mail de quien solicita la     | Sí              |
|                           |                      | infra                           |                 |
+---------------------------+----------------------+---------------------------------+-----------------+
| **ventana-mantenimiento** | 0                    | Solo aplica en caso de que el   | No              |
|                           |                      | horario de servicio sea 24x7.   |                 |
|                           |                      |                                 |                 |
|                           |                      | 0 - Sin ventana, 1 -            |                 |
|                           |                      | \[17:00-19:00\], 2-\[           |                 |
|                           |                      |                                 |                 |
|                           |                      | 20:00-22:00\],                  |                 |
|                           |                      | 3-\[00:00-02:00\]               |                 |
+---------------------------+----------------------+---------------------------------+-----------------+
| **visibilidad**           | publica              | publica/privada                 | Sí              |
+---------------------------+----------------------+---------------------------------+-----------------+
| **contacto-proveedor**    | <nombre@ejemplo.com> | e-mail del proveedor            | Sí              |
+---------------------------+----------------------+---------------------------------+-----------------+
| **nombre-proyecto**       | aws-salud-txt        | proveedor-departamento-proyecto | No              |
+---------------------------+----------------------+---------------------------------+-----------------+

## EC2 Instance

  ------------------------------------------------------------------------------------
  **Etiqueta**         **Valor**              **Formato**            **Obligatorio**
  -------------------- ---------------------- ---------------------- -----------------
  **so**               linux                  rhel, Windows, Linux   Sí
                                              ...                    

  **responsable-so**   <nombre@ejemplo.com>   e-mail del responsable Sí
                                              del SO                 

  **type**             t2.micro               Tipo de instancia      No
  ------------------------------------------------------------------------------------

## VPC

  ---------------------------------------------------------------------------------------------
  **Etiqueta**   **Valor**                                      **Formato**   **Obligatorio**
  -------------- ---------------------------------------------- ------------- -----------------
  **cidr**       [192.168.10.0/24](mailto:nombre@ejemplo.com)   CIDR          No

  ---------------------------------------------------------------------------------------------

## Subnet

  ---------------------------------------------------------------------------------------------
  **Etiqueta**   **Valor**                                      **Formato**   **Obligatorio**
  -------------- ---------------------------------------------- ------------- -----------------
  **cidr**       [192.168.10.0/24](mailto:nombre@ejemplo.com)   CIDR          No

  ---------------------------------------------------------------------------------------------

## Transit Gateway Attachment

  --------------------------------------------------------------------------------------
  **Etiqueta**        **Valor**     **Formato**                        **Obligatorio**
  ------------------- ------------- ---------------------------------- -----------------
  **id-cuenta**       0000000000    ID de la cuenta en la que está el  Sí
                                    attachment                         

  **nombre-cuenta**   Cuenta de     Nombre de la cuenta en la que está Sí
                      ejemplo       el attachment                      
  --------------------------------------------------------------------------------------
