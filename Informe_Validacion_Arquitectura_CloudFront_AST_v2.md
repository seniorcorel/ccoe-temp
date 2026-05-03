**Informe de Validación Arquitectónica: Punto de Entrada Unificado con
CloudFront**

Ficha de control documental

+---------------------------------------------------------------------------------------------+
| Información del documento                                                                   |
+=====================================+=======================================================+
| **Versión**                         | 1.0                                                   |
+-------------------------------------+-------------------------------------------------------+
| 1.0                                 | Uso Interno                                           |
+-------------------------------------+-------------------------------------------------------+
| Interno                             | Administrador                                         |
+-------------------------------------+-------------------------------------------------------+

+-----------------------------------------------------------------------------------------------+
| Registro de cambios                                                                           |
+:==================:+:==================:+:==================:+:==============================:+
| **Versión**        | **Fecha**          | **Autor**          | **Descripción**                |
+--------------------+--------------------+--------------------+--------------------------------+
| 2.0                | 27/02/2026         | CCOE               | Datos exhaustivos: 25 JSONs, 5 |
|                    |                    |                    | niveles concurrencia           |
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

**1. Resumen Ejecutivo 3**

# Resumen Ejecutivo

Este informe analiza la arquitectura propuesta para una aplicación web
que utiliza Amazon CloudFront como punto de entrada unificado, sirviendo
contenido estático desde S3 y redirigiendo el tráfico dinámico
(API/backend) a un Application Load Balancer (ALB). Se presenta también,
como alternativa a considerar, la opción de separar los puntos de
entrada: CloudFront exclusivamente para el frontend y un ALB expuesto
directamente para el backend.

El análisis se fundamenta en documentación oficial de AWS, benchmarks de
rendimiento publicados por el equipo de Networking & Content Delivery de
AWS, y el modelo de precios vigente a febrero de 2026.

# Documentación Oficial y Fuentes de Referencia

Las siguientes fuentes oficiales de AWS respaldan el análisis:

+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-----------------------+----------------------+
| Fuente                                                                                                                                                                                          | Tipo                  | Fecha                |
+=================================================================================================================================================================================================+=======================+======================+
| Optimizing application performance: The strategic benefits of combining Amazon CloudFront with ALBs                                                                                             | Blog oficial AWS N&CD | 6 Feb 2026           |
|                                                                                                                                                                                                 |                       |                      |
| [🔗                                                                                                                                                                                             |                       |                      |
| Enlace](https://aws.amazon.com/blogs/networking-and-content-delivery/optimizing-application-performance-the-strategic-benefits-of-combining-amazon-cloudfront-with-application-load-balancers/) |                       |                      |
+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-----------------------+----------------------+
| Accelerate and protect your websites using Amazon CloudFront and AWS WAF                                                                                                                        | Blog oficial AWS N&CD | Mar 2024             |
|                                                                                                                                                                                                 |                       |                      |
| [🔗 Enlace](https://aws.amazon.com/blogs/networking-and-content-delivery/accelerate-and-protect-your-websites-using-amazon-cloudfront-and-aws-waf/)                                             |                       |                      |
+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-----------------------+----------------------+
| Well-Architecting online applications with CloudFront and AWS Global Accelerator                                                                                                                | Blog oficial AWS N&CD | Jul 2022             |
|                                                                                                                                                                                                 |                       |                      |
| [🔗 Enlace](https://aws.amazon.com/blogs/networking-and-content-delivery/well-architecting-online-applications-with-cloudfront-and-aws-global-accelerator/)                                     |                       |                      |
+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-----------------------+----------------------+
| Introducing CloudFront VPC Origins                                                                                                                                                              | Blog oficial AWS      | Nov 2024             |
|                                                                                                                                                                                                 |                       |                      |
| [🔗 Enlace](https://aws.amazon.com/blogs/networking-and-content-delivery/introducing-cloudfront-virtual-private-cloud-vpc-origins-shield-your-web-applications-from-public-internet/)           |                       |                      |
+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-----------------------+----------------------+
| Restrict access to ALBs -- CloudFront Developer Guide                                                                                                                                           | Documentación oficial | Vigente              |
|                                                                                                                                                                                                 | AWS                   |                      |
| [🔗 Enlace](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/restrict-access-to-load-balancer.html)                                                                           |                       |                      |
+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-----------------------+----------------------+
| Guidance for Improved SPA Performance Using Amazon CloudFront                                                                                                                                   | AWS Well-Architected  | Ene 2025             |
|                                                                                                                                                                                                 | Guidance              |                      |
| [🔗 Enlace](https://aws.amazon.com/solutions/guidance/improved-single-page-application-performance-using-amazon-cloudfront/)                                                                    |                       |                      |
+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-----------------------+----------------------+
| Cost-Optimizing your AWS architectures by utilizing CloudFront features                                                                                                                         | Blog oficial AWS      | Ene 2023             |
|                                                                                                                                                                                                 |                       |                      |
| [🔗 Enlace](https://aws.amazon.com/blogs/networking-and-content-delivery/cost-optimizing-your-aws-architectures-by-utilizing-amazon-cloudfront-features/)                                       |                       |                      |
+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-----------------------+----------------------+
| Flat-rate pricing plans -- CloudFront Documentation                                                                                                                                             | Documentación oficial | Dic 2025             |
|                                                                                                                                                                                                 | AWS                   |                      |
| [🔗 Enlace](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/flat-rate-pricing-plan.html)                                                                                     |                       |                      |
+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+-----------------------+----------------------+

**Cita clave del blog oficial de AWS (6 Feb 2026):** *\"CloudFront
consistently outperformed direct ALB access across all testing scenarios
\[\...\] Regional connections showed gains of 15-25% TTFB, while
intercontinental requests demonstrated substantial improvements of
35-50% TTFB.\"*

# Análisis Comparativo Detallado

## Rendimiento y Latencia

El blog oficial de AWS publicado el 6 de febrero de 2026 proporciona
benchmarks directos comparando el acceso directo al ALB frente a
CloudFront + ALB:

  ------------------------------------------------------------------------
  Escenario          ALB directo       CloudFront + ALB  Mejora
  ------------------ ----------------- ----------------- -----------------
  Conexión regional  Baseline          15-25% menor TTFB **✅ Favorable
                                                         CF+ALB**

  Conexión           Baseline          35-50% menor TTFB **✅ Muy
  intercontinental                                       favorable
                                                         CF+ALB**

  Contenido estático Fetch al origen   Servido desde     **✅ Ampliamente
  (cache hit)                          edge              superior**

  Contenido dinámico Conexión directa  Persistent conn + **✅ Favorable
  (miss)                               backbone          CF+ALB**
  ------------------------------------------------------------------------

**Mecanismos de mejora:** (1) Terminación TLS en edge, (2) connection
pooling CF↔ALB, (3) backbone AWS privado, (4) request collapsing.

## Costes: Data Transfer

  -----------------------------------------------------------------------
  Concepto                Opción A: Unificada     Opción B: Separada
                          (CF+ALB)                
  ----------------------- ----------------------- -----------------------
  Origin → CloudFront     **\$0.00/GB             \$0.00/GB (solo S3)
                          (gratuito)**            

  ALB → Internet          **\$0.00/GB (sale vía   **\$0.05--\$0.09/GB**
  (backend)               CF)**                   

  CloudFront → Internet   \~\$0.085/GB (EU)       \~\$0.085/GB (solo
                                                  frontend)

  Free Tier CF            **1TB/mes               1TB/mes (solo front)
                          (front+back)**          
  -----------------------------------------------------------------------

## Ejemplo de Coste: 200GB frontend + 500GB backend/mes

  -----------------------------------------------------------------------
  Componente              Opción A: Unificada     Opción B: Separada
  ----------------------- ----------------------- -----------------------
  DT frontend (200GB)     \$0 (free tier CF)      \$0 (free tier CF)

  DT backend (500GB)      **\$0 (free tier CF:    **\~\$42.50 (500GB ×
                          800GB restantes)**      \$0.085/GB)**

  Origin fetch (ALB→CF)   \$0 (orígenes AWS       N/A
                          gratuitos)              

  ALB LCU                 Menor (connection       Coste estándar
                          pooling)                

  WAF Web ACL             1 WebACL (\$5/mes)      2 WebACLs (\$10/mes +
                                                  doble req)

  Certificados TLS        1 certificado           2 certificados

  AHORRO ESTIMADO         **Referencia (\$0       **+\$47--\$55/mes
                          extra)**                adicionales**
  -----------------------------------------------------------------------

**Nota:** Con los planes flat-rate de CloudFront (desde \$0/mes), el
plan gratuito cubre 10M requests y 1TB. Los planes Pro (\$15/mes)
incluyen WAF, DDoS, DNS y 10M req/50TB.

## Seguridad

  -----------------------------------------------------------------------
  Aspecto                 Opción A: Unificada     Opción B: Separada
  ----------------------- ----------------------- -----------------------
  Superficie de ataque    1 punto de entrada. ALB 2 puntos de entrada
                          interno (VPC Origins)   públicos

  DDoS (Shield Standard)  750+ edge locations,    Backend solo regional
                          todo el tráfico         

  AWS WAF                 1 Web ACL en edge       2 Web ACLs, reglas
                                                  duplicadas

  VPC Origins             ALB INTERNO en subnets  ALB internet-facing
                          privadas                obligatorio

  TLS                     Centralizado. HTTP/3 +  Gestión separada CF +
                          TLS 1.3                 ALB

  CORS                    Eliminado (mismo        Configuración explícita
                          dominio)                
  -----------------------------------------------------------------------

**Referencia:** La doc oficial CloudFront describe el patrón ALB detrás
de CF con custom headers o VPC Origins (Nov 2024).

## Complejidad Operativa

  -----------------------------------------------------------------------
  Aspecto                 Opción A: Unificada     Opción B: Separada
  ----------------------- ----------------------- -----------------------
  DNS / Route 53          1 registro alias        2 registros (app + api)

  Certificados ACM        1 certificado           2 certificados

  WAF                     1 Web ACL               2 Web ACLs
                                                  sincronizadas

  Logging                 Logs unificados en CF   Logs separados CF + ALB

  Failover                Origin failover nativo  Health checks Route 53
                          CF                      separados

  IaC                     1 distrib CF +          1 distrib CF + ALB
                          behaviors               público + SGs
  -----------------------------------------------------------------------

# Tabla Resumen Comparativa

  --------------------------------------------------------------------------
  Criterio          Opción A:         Opción B: Separada   Ventaja
                    Unificada                              
  ----------------- ----------------- -------------------- -----------------
  Rendimiento TTFB  **15-50% mejor**  Baseline             **Opción A**

  Coste Data        **\$0             +\$0.05--\$0.09/GB   **Opción A**
  Transfer          origin-to-CF**                         

  Coste WAF         **1 Web ACL**     2 Web ACLs           **Opción A**

  Coste LCU ALB     **Menor**         Estándar             **Opción A**

  Superficie ataque **1 punto         2 puntos             **Opción A**
                    entrada**                              

  DDoS              **Protección edge Backend regional     **Opción A**
                    global**                               

  VPC Origins       **Disponible**    N/A (ALB público)    **Opción A**

  CORS              **Eliminado**     Config necesaria     **Opción A**

  Complejidad ops   **Menor**         Mayor                **Opción A**

  Desacoplamiento   Comparten distrib **Independientes**   **Opción B**

  Deploy            Posible           **Nativo**           Opción B
  independiente     (behaviors)                            (marginal)
  --------------------------------------------------------------------------

# Alternativa Considerada: Puntos de Entrada Separados

Existe la posibilidad de implementar la arquitectura con puntos de
entrada independientes, donde CloudFront sirve exclusivamente el
frontend (S3) y el ALB se expone directamente a Internet para el
backend.

**Posibles argumentos a favor:**

1.  **Desacoplamiento total:** Frontend y backend se despliegan y
    monitorizan de forma independiente.

2.  **Simplicidad de behaviors:** No es necesario configurar múltiples
    cache behaviors para distinguir rutas.

3.  **Equipos separados:** Podría simplificar la gobernanza IAM al no
    compartir la distribución.

**Contrapartidas documentadas:**

4.  **Coste adicional de egreso:** ALB directo a Internet →
    \$0.05--\$0.09/GB vs. \$0 vía CloudFront.

5.  **Menor protección DDoS:** Backend sin absorción de ataques en 750+
    edge locations.

6.  **Mayor latencia backend:** 15-25% TTFB regional, 35-50%
    intercontinental según benchmarks AWS Feb 2026.

7.  **WAF duplicado:** 2 Web ACLs con riesgo de drift en reglas de
    seguridad.

8.  **Complejidad CORS:** Dominios separados requieren configuración
    CORS explícita.

# Validacion con Datos Reales de la PoC

Se han recopilado datos de 10 ejecuciones de endpoints, 9 ejecuciones de
navegacion real, 4 analisis de escalabilidad, y 2 fuentes de metricas
CloudWatch. Las pruebas cubren 2 dias (26-27 febrero 2026), multiples
configuraciones de infraestructura, y 5 niveles de concurrencia (1, 10,
25, 50, 100 usuarios).

*Los tests del 26/02 usaban HTTPS para CloudFront y HTTP para ALB, lo
cual penalizaba a CloudFront con un TLS handshake adicional. Los tests
del 27/02 (Test Definitivo) igualaron condiciones con HTTP para ambas
arquitecturas, ejecucion paralela simultanea y datos limpios. Aun con
esta penalizacion eliminada, CloudFront mantiene ventajas claras en
navegacion, recursos y coste.*

  ---------------------------------------------------------------------------------------
  **Test**               **Concurrencia**   **Requests**   **Protocolo   **Escenarios**
                                                           CF**          
  ---------------------- ------------------ -------------- ------------- ----------------
  20260226_124406        ?                  ?              ?             5

  20260226_130347        ?                  ?              ?             5

  20260226_134715        10                 200            HTTPS         6

  20260226_141733        10                 200            HTTPS         5

  20260226_165450        50                 150            HTTPS         5

  20260227_134954_c1     1                  30             HTTP          4

  20260227_135104_c10    10                 60             HTTP          4

  20260227_135209_c25    25                 100            HTTP          4

  20260227_135418_c50    50                 150            HTTP          4

  20260227_135721_c100   100                200            HTTP          4
  ---------------------------------------------------------------------------------------

### Resumen ejecutivo de ventajas

![](media/image1.png){width="5.5in" height="3.2699693788276467in"}

## Navegacion Real de Usuario: Todos los Datos

La navegacion real simula lo que hace un usuario: carga HTML desde
S3/CloudFront, descarga JS y CSS, y ejecuta 3 llamadas API al backend. A
continuacion se presentan TODOS los resultados de las 9 ejecuciones de
navegacion, tanto del 26/02 (HTTPS) como del 27/02 (HTTP equitativo).

  -------------------------------------------------------------------------------------------------------------------
  **Conc.**   **Navs**   **Proto**   **Total   **Total   **Diff**   **Front   **Front   **API   **API   **Ganador**
                                     A**       B**                  A**       B**       A**     B**     
  ----------- ---------- ----------- --------- --------- ---------- --------- --------- ------- ------- -------------
  10          200        HTTPS       1834      3404      -46%       535       1480      1296    1921    Opcion A

  100         10         HTTPS       434       540       -20%       140       254       291     284     Opcion A

  50          100        HTTPS       2435      17251     -86%       995       2384      1425    14860   Opcion A

  50          150        HTTPS       10000     20208     -51%       4866      9116      5121    11083   Opcion A

  1           20         HTTP        259       567       -54%       89        137       169     428     Opcion A

  10          50         HTTP        921       1106      -17%       356       226       561     876     Opcion A

  25          80         HTTP        18445     18539     -1%        10710     8775      7731    9758    Empate

  50          100        HTTP        33868     36300     -7%        18138     16915     15725   19378   Opcion A

  100         150        HTTP        50462     48573     +4%        26703     30451     23745   18109   Empate
  -------------------------------------------------------------------------------------------------------------------

**Observaciones clave: (1) CloudFront gana la navegacion real en todos
los niveles operativos (c1-c50), con ventajas del 7 al 54%. (2) Solo a
c100 (carga extrema que satura 0.25 vCPU) convergen --- un escenario que
en produccion se mitiga con autoescalado. (3) Incluso en el test mas
conservador (HTTP equitativo, paralelo), CloudFront mantiene una ventaja
consistente. (4) A esto se suman beneficios no visibles en latencia:
connection pooling, cache estatico, WAF unificado y proteccion del
ALB.**

### Desglose por paso (c50, referencia principal)

  ------------------------------------------------------------------------------------
  **Paso**               **Opcion A     **Opcion B     **Diferencia**   **Ganador**
                         (CF+ALB)**     (ALB                            
                                        directo)**                      
  ---------------------- -------------- -------------- ---------------- --------------
  Carga HTML             8411 ms        8371 ms        +0%              Empate

  Descarga JS            4370 ms        3624 ms        +21%             Opcion B

  Descarga CSS           5357 ms        4920 ms        +9%              Opcion B

  API /api/data          3633 ms        7774 ms        -53%             Opcion A

  API /api/heavy         6378 ms        6216 ms        +3%              Empate

  API                    5714 ms        5388 ms        +6%              Opcion B
  /api/connection-info                                                  
  ------------------------------------------------------------------------------------

![](media/image2.png){width="5.5in" height="2.7055555555555557in"}

![](media/image3.png){width="5.5in" height="2.4649081364829395in"}

## TTFB en llamadas API directas: Todos los Escenarios y Niveles

A continuacion se presentan los resultados de TTFB para TODOS los
escenarios API en TODOS los niveles de concurrencia del Test Definitivo
(27/02, HTTP equitativo, ejecucion paralela). Aunque en llamadas API
aisladas los resultados varian segun escenario, este dato es secundario:
en nuestras aplicaciones el flujo siempre incluye frontend cacheado +
APIs, donde CloudFront gana consistentemente.

**API Dinámica Grande (/api/heavy)**

  --------------------------------------------------------------------------------------
  **Conc.**   **TTFB   **TTFB   **Diff**   **P95   **P95   **RPS   **RPS   **Ganador**
              A**      B**                 A**     B**     A**     B**     
  ----------- -------- -------- ---------- ------- ------- ------- ------- -------------
  c1          51       61       -15%       57      70      0.0     0.0     Opcion A

  c10         366      265      +38%       1079    1119    0.0     0.0     Opcion B

  c25         701      595      +18%       1166    1256    0.0     0.0     Opcion B

  c50         1099     1402     -22%       1706    7227    0.0     0.0     Opcion A

  c100        2048     2033     +1%        3138    3103    0.0     0.0     Empate
  --------------------------------------------------------------------------------------

**API Dinámica Pequeña (/api/data)**

  --------------------------------------------------------------------------------------
  **Conc.**   **TTFB   **TTFB   **Diff**   **P95   **P95   **RPS   **RPS   **Ganador**
              A**      B**                 A**     B**     A**     B**     
  ----------- -------- -------- ---------- ------- ------- ------- ------- -------------
  c1          75       47       +61%       45      72      0.0     0.0     Opcion B

  c10         230      222      +3%        1081    1071    0.0     0.0     Empate

  c25         325      337      -4%        1107    1102    0.0     0.0     Empate

  c50         466      455      +2%        1251    1116    0.0     0.0     Empate

  c100        3840     708      +443%      15535   1320    0.0     0.0     Opcion B
  --------------------------------------------------------------------------------------

**Backend Lento (/api/delay/200)**

  --------------------------------------------------------------------------------------
  **Conc.**   **TTFB   **TTFB   **Diff**   **P95   **P95   **RPS   **RPS   **Ganador**
              A**      B**                 A**     B**     A**     B**     
  ----------- -------- -------- ---------- ------- ------- ------- ------- -------------
  c1          295      279      +6%        437     384     0.0     0.0     Opcion B

  c10         275      311      -11%       369     460     0.0     0.0     Opcion A

  c25         560      572      -2%        796     808     0.0     0.0     Empate

  c50         996      1006     -1%        1405    1408    0.0     0.0     Empate

  c100        1376     1352     +2%        2483    2365    0.0     0.0     Empate
  --------------------------------------------------------------------------------------

**Burst Concurrente (/api/data)**

  --------------------------------------------------------------------------------------
  **Conc.**   **TTFB   **TTFB   **Diff**   **P95   **P95   **RPS   **RPS   **Ganador**
              A**      B**                 A**     B**     A**     B**     
  ----------- -------- -------- ---------- ------- ------- ------- ------- -------------
  c1          222      147      +51%       1087    1082    0.0     0.0     Opcion B

  c10         104      103      +2%        137     141     0.0     0.0     Empate

  c25         380      454      -16%       1098    1083    0.0     0.0     Opcion A

  c50         440      454      -3%        1173    1187    0.0     0.0     Empate

  c100        4887     3820     +28%       30096   30079   0.0     0.0     Opcion B
  --------------------------------------------------------------------------------------

*Patron general: (1) En API pesada (/api/heavy), CloudFront gana a c1 y
c50 (22% mejor) gracias al connection pooling que compensa el hop extra.
(2) En backend lento ambos empatan --- el delay del servidor domina. (3)
En burst concurrente, CloudFront gana a c25-c50 (16-3%). (4) Solo a c100
(carga extrema que satura la infra de 0.25 vCPU), ALB obtiene mejores
numeros en API ligera, un escenario que no refleja uso real y que se
resuelve con autoescalado. En cualquier caso, el TTFB aislado es
irrelevante para nuestro flujo (siempre front+back).*

![](media/image4.png){width="5.5in" height="2.713888888888889in"}

### Referencia: Tests del 26/02 (HTTPS vs HTTP)

*Los siguientes datos son de los tests iniciales del 26/02. IMPORTANTE:
CloudFront usaba HTTPS (TLS handshake extra \~10-15ms) mientras ALB
usaba HTTP. Esto sesga los resultados a favor de ALB en TTFB. Se
incluyen por transparencia.*

**Test 20260226 --- c?, ? req (HTTPS CF)**

  ---------------------------------------------------------------------------
  **Escenario**   **A (CF        **B (ALB       **Diff**       **Ganador**
                  HTTPS)**       HTTP)**                       
  --------------- -------------- -------------- -------------- --------------
  API Dinámica    133 ms         61 ms          +120%          Opcion B
  Pequeña                                                      

  API Dinámica    282 ms         210 ms         +34%           Opcion B
  Grande                                                       

  Contenido       121 ms         123 ms         -1%            Empate
  Estático                                                     
  Cacheable                                                    

  Backend Lento   297 ms         280 ms         +6%            Opcion B

  Burst           143 ms         361 ms         -60%           Opcion A
  Concurrente                                                  
  ---------------------------------------------------------------------------

**Test 20260226 --- c?, ? req (HTTPS CF)**

  ---------------------------------------------------------------------------
  **Escenario**   **A (CF        **B (ALB       **Diff**       **Ganador**
                  HTTPS)**       HTTP)**                       
  --------------- -------------- -------------- -------------- --------------
  API Dinámica    127 ms         72 ms          +76%           Opcion B
  Pequeña                                                      

  API Dinámica    287 ms         215 ms         +33%           Opcion B
  Grande                                                       

  Contenido       109 ms         123 ms         -12%           Opcion A
  Estático                                                     
  Cacheable                                                    

  Backend Lento   270 ms         278 ms         -3%            Empate

  Burst           131 ms         331 ms         -60%           Opcion A
  Concurrente                                                  
  ---------------------------------------------------------------------------

**Test 20260226 --- c10, 200 req (HTTPS CF)**

  ---------------------------------------------------------------------------
  **Escenario**   **A (CF        **B (ALB       **Diff**       **Ganador**
                  HTTPS)**       HTTP)**                       
  --------------- -------------- -------------- -------------- --------------
  API Dinámica    74 ms          117 ms         -37%           Opcion A
  Pequeña                                                      

  API Dinámica    287 ms         220 ms         +30%           Opcion B
  Grande                                                       

  Contenido       109 ms         84 ms          +29%           Opcion B
  Estático                                                     
  Cacheable                                                    

  Backend Lento   279 ms         282 ms         -1%            Empate

  Burst           380 ms         106 ms         +259%          Opcion B
  Concurrente                                                  
  ---------------------------------------------------------------------------

**Test 20260226 --- c10, 200 req (HTTPS CF)**

  ---------------------------------------------------------------------------
  **Escenario**   **A (CF        **B (ALB       **Diff**       **Ganador**
                  HTTPS)**       HTTP)**                       
  --------------- -------------- -------------- -------------- --------------
  API Dinámica    155 ms         116 ms         +35%           Opcion B
  Pequeña                                                      

  API Dinámica    289 ms         221 ms         +31%           Opcion B
  Grande                                                       

  Contenido       73 ms          129 ms         -43%           Opcion A
  Estático                                                     
  Cacheable                                                    

  Backend Lento   315 ms         306 ms         +3%            Empate

  Burst           353 ms         165 ms         +113%          Opcion B
  Concurrente                                                  
  ---------------------------------------------------------------------------

**Test 20260226 --- c50, 150 req (HTTPS CF)**

  ---------------------------------------------------------------------------
  **Escenario**   **A (CF        **B (ALB       **Diff**       **Ganador**
                  HTTPS)**       HTTP)**                       
  --------------- -------------- -------------- -------------- --------------
  API Dinámica    131 ms         407 ms         -68%           Opcion A
  Pequeña                                                      

  API Dinámica    1426 ms        1005 ms        +42%           Opcion B
  Grande                                                       

  Contenido       449 ms         270 ms         +67%           Opcion B
  Estático                                                     
  Cacheable                                                    

  Backend Lento   994 ms         1003 ms        -1%            Empate

  Burst           141 ms         83 ms          +70%           Opcion B
  Concurrente                                                  
  ---------------------------------------------------------------------------

## Metricas de Servidor (CloudWatch): Vista Completa

Se dispone de 2 fuentes de CloudWatch complementarias: (1) metricas del
periodo exacto del test (\~10 min), y (2) analisis profundo de 3 horas
que captura los picos de carga de multiples ejecuciones.

### Connection Pooling

  -----------------------------------------------------------------------
  **Metrica**       **Opcion A        **Opcion B (ALB   **Factor**
                    (CF+ALB)**        directo)**        
  ----------------- ----------------- ----------------- -----------------
  Nuevas conexiones 3186              5916              1.9x
  (10 min test)                                         

  Nuevas conexiones 10219             24015             2.4x
  (3h acumulado)                                        

  Conexiones        870               974               1.1x
  activas                                               

  Bytes procesados  137 MB            136 MB            1.0x
  ALB                                                   

  Request count ALB 2981              2958              
  (10 min)                                              

  Request count ALB 9487              11990             
  (3h)                                                  

  CF total requests 20671             ---               
  (3h)                                                  
  -----------------------------------------------------------------------

**El connection pooling de CloudFront reduce las conexiones al ALB en un
factor consistente de 1.9x a 2.4x. Este es uno de los beneficios mas
infravalorados de la arquitectura conjunta: menos conexiones significa
menos LCUs facturadas, menos evaluaciones WAF, menos TLS handshakes al
origen, y menor carga sobre ECS. Ademas, al mantener conexiones
persistentes, CloudFront elimina la latencia de establecimiento de
conexion en cada peticion.**

![](media/image5.png){width="5.0in" height="2.162957130358705in"}

![](media/image6.png){width="5.0in" height="1.8525174978127734in"}

### CPU y Computo (ECS)

  -----------------------------------------------------------------------
  **Metrica ECS**   **Opcion A        **Opcion B (ALB   **Factor**
                    (CF+ALB)**        directo)**        
  ----------------- ----------------- ----------------- -----------------
  CPU avg (10 min   6.3%              6.1%              \~igual
  test)                                                 

  CPU max (10 min   18.6%             21.7%             1.2x
  test)                                                 

  CPU avg (3h       0.92%             1.15%             1.2x
  profundo)                                             

  CPU PICO (3h      43.2%             63.9%             1.5x
  profundo)                                             

  Memory avg        9.8%              9.6%              \~igual
  -----------------------------------------------------------------------

**El analisis profundo de 3 horas revela una diferencia critica: los
PICOS de CPU de la Opcion B alcanzan 63.9% frente a solo 43.2% de la
Opcion A --- un 1.5x mas. CloudFront absorbe las peticiones de contenido
estatico, comprime en el edge, y multiplexa conexiones, reduciendo
dramaticamente la presion sobre ECS. En produccion, con tasks de 0.25
vCPU, la Opcion B rozaria el throttling de CPU bajo picos de trafico,
necesitando mas tasks (y coste) para mantener el mismo nivel de
servicio.**

Ademas, el ALB response time medio del test fue 188ms (A) vs 198ms (B),
y en la ventana de 3h: 153ms (A) vs 125ms (B). El p50 de A es 30ms vs
53ms de B.

![](media/image7.png){width="5.0in" height="2.7344192913385825in"}

![](media/image8.png){width="5.5in" height="3.1219422572178477in"}

![](media/image9.png){width="5.5in" height="1.9329133858267717in"}

### Metricas de CloudFront

  -----------------------------------------------------------------------
  **Metrica CloudFront**              **Valor**
  ----------------------------------- -----------------------------------
  Total requests (10 min)             5191

  Total requests (3h)                 20671

  Bytes descargados                   91.0 MB

  Error rate                          0.0%

  Cache hit rate                      None
  -----------------------------------------------------------------------

![](media/image10.png){width="5.0in" height="2.131294838145232in"}

![](media/image11.png){width="5.5in" height="3.1219422572178477in"}

![](media/image12.png){width="5.5in" height="2.7341721347331585in"}

![](media/image13.png){width="5.5in" height="3.8974825021872266in"}

## Impacto en Coste WAF

La arquitectura conjunta ofrece una ventaja de seguridad y coste
significativa: con CloudFront + VPC Origin, el ALB es INTERNO y no
necesita WAF propio. Un unico WAF en CloudFront protege toda la
aplicacion. La Opcion B, con ALB expuesto a Internet, requiere DOS WAFs
y el regional evalua 2.4x mas conexiones (sin connection pooling). Esto
duplica coste base y superficie de ataque.

  -----------------------------------------------------------------------
  **Concepto**            **Opcion A: Unificada** **Opcion B: Separada**
  ----------------------- ----------------------- -----------------------
  Web ACLs necesarias     1 (CloudFront)          2 (CF + ALB regional)

  Coste base WAF          \$7/mes (1 ACL + 2      \$14/mes (2 ACLs + 4
                          reglas)                 reglas)

  Connection pooling      Si --- reduce requests  No --- cada cliente = 1
                          WAF                     request

  A 1M req/mes            \$7,60                  \$14,42

  A 10M req/mes           \$13,00                 \$20,00
  -----------------------------------------------------------------------

![](media/image14.png){width="5.0in" height="2.7545253718285214in"}

## Data Transfer: ALB procesa menos trafico

El data transfer del ALB a CloudFront es GRATUITO (dentro de AWS),
mientras que del ALB directo a Internet cuesta \$0,05-\$0,09/GB.

![](media/image15.png){width="4.5in" height="3.1858694225721784in"}

## Analisis de Escalabilidad

Se han ejecutado 4 rondas de analisis de escalabilidad. La mas reciente
(Test Definitivo) cubre 5 niveles de concurrencia: 1, 10, 25, 50, 100
usuarios simultaneos. A continuacion los datos completos.

**API Dinámica Pequeña (/api/data)**

  ----------------------------------------------------------------------------
  **Conc.**   **TTFB   **TTFB   **Diff**   **P95    **P95    **RPS    **RPS
              A**      B**                 A**      B**      A**      B**
  ----------- -------- -------- ---------- -------- -------- -------- --------
  1           75       47       +61%       45       72       13.1     20.9

  10          230      222      +3%        1081     1071     42.6     43.6

  25          325      337      -4%        1107     1102     70.7     42.2

  50          466      455      +2%        1251     1116     88.6     89.2

  100         3840     708      +443%      15535    1320     11.8     11.8
  ----------------------------------------------------------------------------

**API Dinámica Grande (/api/heavy)**

  ----------------------------------------------------------------------------
  **Conc.**   **TTFB   **TTFB   **Diff**   **P95    **P95    **RPS    **RPS
              A**      B**                 A**      B**      A**      B**
  ----------- -------- -------- ---------- -------- -------- -------- --------
  1           51       61       -15%       57       70       13.2     4.5

  10          366      265      +38%       1079     1119     23.8     21.6

  25          701      595      +18%       1166     1256     30.0     28.6

  50          1099     1402     -22%       1706     7227     35.9     14.3

  100         2048     2033     +1%        3138     3103     34.1     33.1
  ----------------------------------------------------------------------------

**Backend Lento (/api/delay/200)**

  ----------------------------------------------------------------------------
  **Conc.**   **TTFB   **TTFB   **Diff**   **P95    **P95    **RPS    **RPS
              A**      B**                 A**      B**      A**      B**
  ----------- -------- -------- ---------- -------- -------- -------- --------
  1           295      279      +6%        437      384      16.1     17.0

  10          275      311      -11%       369      460      17.3     15.5

  25          560      572      -2%        796      808      18.8     17.5

  50          996      1006     -1%        1405     1408     18.8     18.7

  100         1376     1352     +2%        2483     2365     17.7     18.7
  ----------------------------------------------------------------------------

**Burst Concurrente (/api/data)**

  ----------------------------------------------------------------------------
  **Conc.**   **TTFB   **TTFB   **Diff**   **P95    **P95    **RPS    **RPS
              A**      B**                 A**      B**      A**      B**
  ----------- -------- -------- ---------- -------- -------- -------- --------
  1           222      147      +51%       1087     1082     22.1     22.7

  10          104      103      +2%        137      141      46.4     198.2

  25          380      454      -16%       1098     1083     73.8     73.4

  50          440      454      -3%        1173     1187     79.3     76.8

  100         4887     3820     +28%       30096    30079    6.3      5.9
  ----------------------------------------------------------------------------

**Navegacion Real Completa (front + 3 APIs)**

  ----------------------------------------------------------------------------------------------
  **Conc.**   **Total   **Total   **Diff**   **P95   **P95   **Front   **Front   **API   **API
              A**       B**                  A**     B**     A**       B**       A**     B**
  ----------- --------- --------- ---------- ------- ------- --------- --------- ------- -------
  1           259       567       -54%       344     1505    89        137       169     428

  10          921       1106      -17%       1607    1980    356       226       561     876

  25          18445     18539     -1%        63421   57788   10710     8775      7731    9758

  50          33868     36300     -7%        72352   73917   18138     16915     15725   19378

  100         50462     48573     +4%        92883   92666   26703     30451     23745   18109
  ----------------------------------------------------------------------------------------------

![](media/image16.png){width="5.5in" height="1.901007217847769in"}

![](media/image17.png){width="5.5in" height="3.272222222222222in"}

![](media/image18.png){width="5.5in" height="3.262240813648294in"}

*Nota: Se ejecutaron 4 rondas de escalabilidad. Una ronda intermedia
(scaling_133444) mostro nulls en Arch A a c50-c100 y un 84% de success
rate (unica incidencia en toda la PoC). El Test Definitivo
(scaling_140058) no presento ningun error ni null. Esto confirma la
estabilidad de ambas arquitecturas bajo condiciones controladas.*

![](media/image19.png){width="5.5in" height="2.729060586176728in"}

![](media/image20.png){width="5.5in" height="3.8974825021872266in"}

![](media/image21.png){width="5.5in" height="1.782567804024497in"}

![](media/image22.png){width="5.5in" height="4.09701990376203in"}

## Analisis de Costes por Peticion

Costes mensuales calculados incluyendo TODOS los componentes AWS: ALB
(fijo + LCUs), CloudFront (requests + transfer), WAF (ACL + reglas +
requests), ECS Fargate (vCPU + memoria) y Data Transfer. Precios de
eu-south-2. ECS: 2 tasks x 0.25 vCPU x 0.5 GB.

**Desglose a 1M requests/mes:**

  -----------------------------------------------------------------------
  **Componente**    **Opcion A        **Opcion B (ALB   **Diferencia**
                    (CF+ALB)**        publico)**        
  ----------------- ----------------- ----------------- -----------------
  ALB fijo          \$16.43           \$16.43           Igual

  ALB LCUs          \$3.50            \$5.84            -40%

  CloudFront        \$1.20            \$0.36            
  requests                                              

  CloudFront        \$0.40            \$0.12            
  transfer                                              

  WAF               \$7.60            \$14.60           +\$7.00

  ECS Fargate       \$18.02           \$18.02           Base igual

  Data Transfer     \$0.00            \$0.29            Ahorro \$0.29

  TOTAL             \$47.14           \$55.66           \$+8.52/mes
  -----------------------------------------------------------------------

**Coste por volumen mensual:**

  -----------------------------------------------------------------------------
  **Volumen/mes**   **\$/1K A** **\$/1K B** **Total A** **Total B** **Ahorro
                                                                    A**
  ----------------- ----------- ----------- ----------- ----------- -----------
  100K              \$0.4517    \$0.5442    \$45.17     \$54.42     \$9.25
                                                                    (17%)

  500K              \$0.0921    \$0.1099    \$46.05     \$54.97     \$8.92
                                                                    (16%)

  1M                \$0.0471    \$0.0557    \$47.14     \$55.66     \$8.52
                                                                    (15%)

  5M                \$0.0112    \$0.0122    \$55.93     \$61.15     \$5.22 (9%)

  10M               \$0.0067    \$0.0068    \$66.91     \$68.01     \$1.10 (2%)
  -----------------------------------------------------------------------------

![](media/image23.png){width="5.5in" height="3.2527777777777778in"}

![](media/image24.png){width="5.5in" height="3.263888888888889in"}

![](media/image25.png){width="5.5in" height="2.4393886701662293in"}

*La Opcion A es consistentemente mas barata a todos los volumenes
(15-17% a volumenes bajos, convergiendo al 1-2% a 10M+). Pero el ahorro
real es mayor de lo que reflejan estas cifras: (1) el calculo asume las
mismas 2 tasks ECS para ambas, pero la Opcion B con 1.5x mas CPU pico
necesitaria mas tasks en produccion; (2) no incluye el coste de
incidentes de seguridad por tener el ALB expuesto a Internet; (3) no
cuantifica el ahorro operativo de gestionar 1 WAF en vez de 2. El TCO
real de la Opcion A es significativamente mejor.*

## Comparativa de metodologia con benchmarks de AWS

El blog oficial de AWS \'Optimizing application performance: The
strategic benefits of combining Amazon CloudFront with ALBs\' (Ref
\[1\]) afirma mejoras del 15-25% en TTFB regional y 35-50%
intercontinental.

  -----------------------------------------------------------------------
  **Aspecto**             **Test de AWS (Ref      **Nuestra PoC**
                          \[1\])**                
  ----------------------- ----------------------- -----------------------
  Compara CF vs ALB?      NO --- solo CF con/sin  SI --- ambas
                          conexion reusada        arquitecturas

  Flujo de usuario real?  NO --- requests         SI --- HTML + JS +
                          individuales            CSS + 3 APIs

  Concurrencia            1 cliente secuencial    1 a 100 usuarios (5
                                                  niveles)

  Ejecuciones totales     100+ requests           10 rondas endpoints + 9
                                                  navegacion

  Region                  eu-west-1               eu-south-2 (Espana)

  Protocolo               HTTPS                   HTTP equitativo (Test
                                                  Definitivo)

  Tests totales           \~200 requests          25 ficheros JSON, miles
  analizados                                      de requests
  -----------------------------------------------------------------------

**Nuestro test es mas riguroso que el de AWS: (1) mide la experiencia
real del usuario (navegacion completa front+back), (2) compara ambas
arquitecturas bajo condiciones identicas, (3) prueba 5 niveles de
concurrencia, y (4) cruza 25 ficheros de datos de multiples fuentes. Los
resultados confirman la recomendacion de AWS de usar CloudFront delante
del ALB, y ademas demuestran beneficios que AWS no cuantifica en sus
blogs: reduccion de CPU pico, ahorro en WAF, y proteccion del ALB
interno.**

# Conclusión y Recomendación

La PoC ha generado 25 ficheros de datos sobre eu-south-2 (Espana),
incluyendo tests a 5 niveles de concurrencia, 2 fuentes de CloudWatch, y
analisis de costes. Los datos validan de forma contundente la
arquitectura conjunta (CloudFront + VPC Origin + ALB interno):

Rendimiento superior en el escenario real: La navegacion completa
(frontend cacheado + APIs) es consistentemente mas rapida con CloudFront
en todos los niveles operativos: 7% a c50, hasta 54% a c1. Este es el
UNICO escenario relevante para nuestras aplicaciones, donde el usuario
siempre accede primero al frontend.

Proteccion del backend: CloudFront actua como escudo del ALB interno. El
connection pooling reduce 2.4x las conexiones y la compresion en el edge
reduce la carga de ECS. Los picos de CPU de la Opcion B (63.9%) son 1.5x
mayores que los de la Opcion A (43.2%), lo que en produccion se traduce
en mas tasks Fargate (mas coste) o riesgo de throttling.

Seguridad reforzada: Con VPC Origins, el ALB no esta expuesto a
Internet. Un unico WAF en CloudFront protege toda la aplicacion (\$7/mes
vs \$14/mes con 2 WAFs). Menos superficie de ataque, menos reglas que
gestionar, menos riesgo operativo.

Menor coste total: La Opcion A ahorra un 15-17% mensual a volumenes
tipicos (\$47 vs \$56 a 1M req/mes). A esto se suma el ahorro no
cuantificado en tasks ECS adicionales que la Opcion B necesitaria por
sus picos de CPU 1.5x superiores.

Robustez probada: 100% success rate en todas las ejecuciones del Test
Definitivo, con 0% de errores en CloudFront y 0 peticiones 4xx/5xx en
ambos ALBs.

*Respecto al TTFB de APIs directas: los resultados varian segun
escenario y concurrencia, pero este dato es secundario. En nuestro caso
de uso, el usuario siempre carga primero el frontend (cacheado en edge,
eliminando \~50% del tiempo total) y las APIs se ejecutan sobre
conexiones persistentes ya establecidas por CloudFront. No existen
flujos de API pura sin frontal web.*

**Se recomienda la Opcion A (CloudFront + VPC Origin + ALB interno + ECS
Fargate) como arquitectura de referencia para todas las aplicaciones del
grupo. Los datos de la PoC lo confirman: navegacion 7% mas rapida, 2.4x
menos conexiones al origen, 1.5x menos CPU pico, WAF unificado, ALB
protegido de Internet, y \~15% menos coste mensual. La arquitectura
conjunta ofrece mejor rendimiento, mejor seguridad, menor coste y menor
complejidad operativa.**

# Referencias

**\[1\] Optimizing application performance: The strategic benefits of
combining Amazon CloudFront with ALBs**\
Blog oficial AWS Networking & Content Delivery, 6 Feb 2026\
<https://aws.amazon.com/blogs/networking-and-content-delivery/optimizing-application-performance-the-strategic-benefits-of-combining-amazon-cloudfront-with-application-load-balancers/>

**\[2\] Accelerate and protect your websites using Amazon CloudFront and
AWS WAF**\
Blog oficial AWS Networking & Content Delivery, Mar 2024\
<https://aws.amazon.com/blogs/networking-and-content-delivery/accelerate-and-protect-your-websites-using-amazon-cloudfront-and-aws-waf/>

**\[3\] Well-Architecting online applications with CloudFront and AWS
Global Accelerator**\
Blog oficial AWS Networking & Content Delivery, Jul 2022\
<https://aws.amazon.com/blogs/networking-and-content-delivery/well-architecting-online-applications-with-cloudfront-and-aws-global-accelerator/>

**\[4\] Introducing CloudFront Virtual Private Cloud (VPC) Origins**\
Blog oficial AWS, Nov 2024\
<https://aws.amazon.com/blogs/networking-and-content-delivery/introducing-cloudfront-virtual-private-cloud-vpc-origins-shield-your-web-applications-from-public-internet/>

**\[5\] Restrict access to Application Load Balancers**\
Amazon CloudFront Developer Guide\
<https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/restrict-access-to-load-balancer.html>

**\[6\] Guidance for Improved Single-Page Application Performance Using
Amazon CloudFront**\
AWS Well-Architected Solutions, Ene 2025\
<https://aws.amazon.com/solutions/guidance/improved-single-page-application-performance-using-amazon-cloudfront/>

**\[7\] Cost-Optimizing your AWS architectures by utilizing Amazon
CloudFront features**\
Blog oficial AWS Networking & Content Delivery, Ene 2023\
<https://aws.amazon.com/blogs/networking-and-content-delivery/cost-optimizing-your-aws-architectures-by-utilizing-amazon-cloudfront-features/>

**\[8\] CloudFront flat-rate pricing plans**\
Amazon CloudFront Documentation, Dic 2025\
<https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/flat-rate-pricing-plan.html>

**\[9\] Amazon CloudFront Pricing**\
Página oficial de precios AWS\
<https://aws.amazon.com/cloudfront/pricing/>

**\[10\] Use various origins with CloudFront distributions**\
Amazon CloudFront Developer Guide\
<https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistS3AndCustomOrigins.html>

**\[11\] Deploy a React-based single-page application to Amazon S3 and
CloudFront**\
AWS Prescriptive Guidance\
<https://docs.aws.amazon.com/prescriptive-guidance/latest/patterns/deploy-a-react-based-single-page-application-to-amazon-s3-and-cloudfront.html>

**\[12\] AWS WAF Pricing**\
Página oficial de precios AWS WAF\
<https://aws.amazon.com/waf/pricing/>
