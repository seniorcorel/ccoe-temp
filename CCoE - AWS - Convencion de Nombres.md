**Convención de nombres para recursos de AWS**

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
| 1.0                | 09/04/2025         | David Madorrán     | Primera versión del documento  |
|                    |                    | Torralba           |                                |
+--------------------+--------------------+--------------------+--------------------------------+
| 1.01               | 07/05/2025         | David Madorrán     | Se han añadido recursos        |
|                    |                    | Torralba           | adicionales                    |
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

[1. Abreviaturas [4](#abreviaturas)](#abreviaturas)

[1.1. Recursos AWS [4](#recursos-aws)](#recursos-aws)

[1.2. Entornos [6](#entornos)](#entornos)

[1.3. Regiones [6](#regiones)](#regiones)

[2. Nomenclatura [7](#nomenclatura)](#nomenclatura)

[2.1. VPC [7](#vpc)](#vpc)

[2.2. EC2 [8](#ec2)](#ec2)

[2.3. App Runner [8](#app-runner)](#app-runner)

[2.4. Elastic Container Service
[8](#elastic-container-service)](#elastic-container-service)

[2.5. Elastic Kubernetes Service
[9](#elastic-kubernetes-service)](#elastic-kubernetes-service)

[2.6. Lambda [9](#lambda)](#lambda)

[2.7. RDS [9](#rds)](#rds)

[2.8. DocumentDB [9](#documentdb)](#documentdb)

[2.9. S3 [9](#s3)](#s3)

[2.10. IAM [9](#iam)](#iam)

[2.11. CloudWach [10](#cloudwach)](#cloudwach)

[2.12. EventBridge [10](#eventbridge)](#eventbridge)

[2.13. Direct Connect [10](#direct-connect)](#direct-connect)

[2.14. KMS [10](#kms)](#kms)

[2.15. Secrets Manager [11](#secrets-manager)](#secrets-manager)

[2.16. Parameter Store [11](#parameter-store)](#parameter-store)

[2.17. WAF [11](#waf)](#waf)

[2.18. EFS [11](#efs)](#efs)

[2.19. FSx [11](#fsx)](#fsx)

[2.20. CodePipeline [12](#codepipeline)](#codepipeline)

# Abreviaturas

## Recursos AWS

Algunos de los recursos más comunes serán de uso habitual dentro del
entorno de AWS, por lo que se propone establecer esta serie de
abreviaturas:

  ---------------------------------------------------------------------
  **Tipo**          **Servicio**                      **Abreviatura**
  ----------------- --------------------------------- -----------------
  Compute &         AppRunner Instance                appr
  Containers                                          

                    EC2 Instance                      ec2

                    EC2 Launch Template               ec2lt

                    Elastic Container Service Cluster ecs

                    Elastic Kubernetes Service        eks
                    Cluster                           

                    Elastic Kubernetes Service        eksng
                    Cluster Node Group                

                    Lambda Functions                  lbda

  Databases         Managed DocumentDB                ddb

                    Managed Relational Database       rds

                    RDS Subnet Group                  rdssg**e**

  IAM               IAM Policy                        pol

                    IAM Policy Attachment             pola

                    IAM Role                          rol

                    IAM Role Policy                   rolp

                    IAM User                          usr

                    IAM User Group                    usrg

  Monitoring        CloudWatch Alarm                  cwal

                    CloudWatch Event Rule             cwer

                    CloudWatch Log Groups             cwlg

                    EventBridge Rule                  ebr

  Networking        Application Load Balancer         alb

                    Auto Scaling Group                asg

                    Direct Connect                    dx

                    Elastic IP                        eip

                    NIC's                             eni

                    Gateway Load Balancer             gwlb

                    Internet Gateway                  igw

                    NAT Gateway                       ngw

                    Network Load Balancer             nlb

                    Route Table                       rt

                    Service Discovery Service         sds

                    Security Group                    sg

                    (Private) Subnet                  snet

                    Public Subnet                     pbsnet

                    Load Balancer Target Group        tg

                    Transit Gateway                   tgw

                    Transit Gateway Attachment        tgwa

                    Transit Gateway Route Tables      tgwrt

                    Virtual Private Gateway           vgw

                    VPC                               vpc

                    VPC Endpoint                      vpce

  CodePipelines     CodeCommit Repository             ccr

                    CodeBuild Project                 cbp

  Security          Key Management Service Key        kmsk

                    Key Management Service Key Policy ksmkp

                    Secrets Manager Secret            sms

                    Web Application Firewall          waf

                    WAF Web ACL                       wafacl

                    WAF IP set                        wafips

                    WAF Regex Pattern set             wafreg

                    WAF Rule Group                    wafrg

  Storage           Amazon Machine Image              ami

                    Elastic Block Storage Volume      ebs

                    Elastic File Storage System       efs

                    Amazon FSx File System            fsx

                    S3 Bucket                         s3

                    SSM Parameter Store Parameter     ssmpsp
  ---------------------------------------------------------------------

## Entornos

Se contemplan los siguientes entornos y capas aplicativas dentro de AWS,
basados en estándares y seleccionando sólo los que tienen sentido en
Cloud.

  -------------------------- -------- -----------------------------------
                                      

                                      

                                      

                                      

                                      

                                      
  -------------------------- -------- -----------------------------------

## Regiones

Se contemplan las siguientes regiones cómo las más utilizadas en
nuestros proyectos:

  -------------------------------------------
  **Región**    **Nombre**  **Abreviatura**
  ------------ ------------ -----------------
  Global            \-      glb

  N. Virginia   us-east-1   nvr

  Ireland       eu-west-1   irl

  Spain         eu-south-2  spn
  -------------------------------------------

# Nomenclatura

Por cada uno de los componentes anteriormente mencionados, se
desarrollará una nomenclatura determinada para poder identificar de
manera fácil tanto las aplicaciones como su correspondiente segmentación
organizativa.

Generalmente la nomenclatura seguirá la siguiente estructura:
**proyecto-entorno-region-recurso-nombre**.

- Proyecto: El nombre del proyecto o grupo de cuentas a las que
  pertenece el recurso.

- Entorno: El entorno al que pertenece el recurso, según descrito en el
  punto **1.2.**

- Región: La región a la que pertenece el recurso, según el punto
  **1.3.**

- Recurso: La abreviatura del recurso, según el punto **1.1.**

- Nombre: Breve descripción del recurso en cuestión.

En los próximos apartados se muestran ejemplos de nomenclaturas
utilizadas según el tipo de recurso.

## VPC

  ------------------------------------------------------------------------------------------------------------
  **Entidad**       **Caracteres          **Patrón**                              **Ejemplo**
                    válidos**                                                     
  ----------------- --------------------- --------------------------------------- ----------------------------
  VPC               Letras minúsculas,    proyecto-entorno-región-vpc-nombre      salud-pro-spn-vpc-app01
                    números y guion                                               

  (Private) Subnet  Letras minúsculas,    proyecto-entorno-región-snet-nombre     salud-pro-spn-snet-app01
                    números y guion                                               

  Public Subnet     Letras minúsculas,    proyecto-entorno-región-pbsnet-nombre   salud-pro-spn-pbsnet-app01
                    números y guion                                               

  VPC Endpoint      Letras minúsculas,    proyecto-entorno-región-vpce-nombre     salud-pro-spn-vpce-app01
                    números y guion                                               

  Route Table       Letras minúsculas,    proyecto-entorno-región-rt-nombre       salud-pro-spn-rt-app01
                    números y guion                                               

  Internet Gateway  Letras minúsculas,    proyecto-entorno-región-igw-nombre      salud-pro-spn-igw-app01
                    números y guion                                               

  Elastic IP        Letras minúsculas,    proyecto-entorno-región-eip-nombre      salud-pro-spn-eip-app01
                    números y guion                                               

  NAT Gateway       Letras minúsculas,    proyecto-entorno-región-ngw-nombre      salud-pro-spn-ngw-app01
                    números y guion                                               

  Network ACL       Letras minúsculas,    proyecto-entorno-región-nacl-nombre     salud-pro-spn-nacl-app01
                    números y guion                                               

  Security Group    Letras minúsculas,    proyecto-entorno-región-sg-nombre       salud-pro-spn-sg-app01
                    números y guion                                               

  Transit Gateway   Letras minúsculas,    proyecto-entorno-región-tgw-nombre      salud-pro-spn-tgw-app01
                    números y guion                                               

  Transit Gateway   Letras minúsculas,    proyecto-entorno-región-tgwa-nombre     salud-pro-spn-tgwa-app01
  Attachment        números y guion                                               

  Transit Gateway   Letras minúsculas,    proyecto-entorno-región-tgwrt-nombre    salud-pro-spn-tgwrt-app01
  Route Tables      números y guion                                               
  ------------------------------------------------------------------------------------------------------------

## EC2

  ----------------------------------------------------------------------------------------------------------
  **Entidad**       **Caracteres          **Patrón**                             **Ejemplo**
                    válidos**                                                    
  ----------------- --------------------- -------------------------------------- ---------------------------
  EC2 Instance      Letras minúsculas,    proyecto-entorno-región-ec2-nombre     salud-pro-spn-ec2-app01
                    números y guion                                              

  EC2 Launch        Letras minúsculas,    proyecto-entorno-región-ec2lt-nombre   salud-pro-spn-ec2lt-app01
  Template          números y guion                                              

  Amazon Machine    Letras minúsculas,    proyecto-entorno-región-ami-nombre     salud-pro-spn-ami-app01
  Image             números y guion                                              

  Elastic Block     Letras minúsculas,    proyecto-entorno-región-ebs-nombre     salud-pro-spn-ebs-app01
  Storage Volume    números y guion                                              

  Elastic IP        Letras minúsculas,    proyecto-entorno-región-eip-nombre     salud-pro-spn-eip-app01
                    números y guion                                              

  NIC's             Letras minúsculas,    proyecto-entorno-región-eni-nombre     salud-pro-spn-eni-app01
                    números y guion                                              

  Application Load  Letras minúsculas,    proyecto-entorno-región-alb-nombre     salud-pro-spn-alb-app01
  Balancer          números y guion                                              

  Auto Scaling      Letras minúsculas,    proyecto-entorno-región-asg-nombre     salud-pro-spn-asg-app01
  Group             números y guion                                              

  Gateway Load      Letras minúsculas,    proyecto-entorno-región-gwlb-nombre    salud-pro-spn-gwlb-app01
  Balancer          números y guion                                              

  Network Load      Letras minúsculas,    proyecto-entorno-región-nlb-nombre     salud-pro-spn-nlb-app01
  Balancer          números y guion                                              

  Load Balancer     Letras minúsculas,    proyecto-entorno-región-tg-nombre      salud-pro-spn-tg-app01
  Target Group      números y guion                                              
  ----------------------------------------------------------------------------------------------------------

## App Runner

  ------------------------------------------------------------------------------------------------------
  **Entidad**   **Caracteres válidos**  **Patrón**                            **Ejemplo**
  ------------- ----------------------- ------------------------------------- --------------------------
  AppRunner     Letras minúsculas,      proyecto-entorno-región-appr-nombre   salud-pro-spn-appr-app01
                números y guion                                               

  ------------------------------------------------------------------------------------------------------

## Elastic Container Service

  -------------------------------------------------------------------------------------------------------
  **Entidad**        **Caracteres          **Patrón**                           **Ejemplo**
                     válidos**                                                  
  ------------------ --------------------- ------------------------------------ -------------------------
  Elastic Container  Letras minúsculas,    proyecto-entorno-región-ecs-nombre   salud-pro-spn-ecs-app01
  Service Cluster    números y guion                                            

  -------------------------------------------------------------------------------------------------------

## Elastic Kubernetes Service

  ------------------------------------------------------------------------------------------------------------
  **Entidad**           **Caracteres        **Patrón**                             **Ejemplo**
                        válidos**                                                  
  --------------------- ------------------- -------------------------------------- ---------------------------
  Elastic Kubernetes    Letras minúsculas,  proyecto-entorno-región-eks-nombre     salud-pro-spn-eks-app01
  Service Cluster       números y guion                                            

  Elastic Kubernetes    Letras minúsculas,  proyecto-entorno-región-eksng-nombre   salud-pro-spn-eksng-app01
  Service Cluster Node  números y guion                                            
  Group                                                                            
  ------------------------------------------------------------------------------------------------------------

## Lambda

  ------------------------------------------------------------------------------------------------------
  **Entidad**    **Caracteres válidos** **Patrón**                            **Ejemplo**
  -------------- ---------------------- ------------------------------------- --------------------------
  Lambda         Letras minúsculas,     proyecto-entorno-región-lbda-nombre   salud-pro-spn-lbda-app01
  Functions      números y guion                                              

  ------------------------------------------------------------------------------------------------------

## RDS

  -----------------------------------------------------------------------------------------------------------
  **Entidad**        **Caracteres          **Patrón**                             **Ejemplo**
                     válidos**                                                    
  ------------------ --------------------- -------------------------------------- ---------------------------
  Managed Relational Letras minúsculas,    proyecto-entorno-región-rds-nombre     salud-pro-spn-rds-app01
  Database           números y guion                                              

  RDS Subnet Group   Letras minúsculas,    proyecto-entorno-región-rdssg-nombre   salud-pro-spn-rdssg-app01
                     números y guion                                              
  -----------------------------------------------------------------------------------------------------------

## DocumentDB

  -----------------------------------------------------------------------------------------------------
  **Entidad**      **Caracteres          **Patrón**                           **Ejemplo**
                   válidos**                                                  
  ---------------- --------------------- ------------------------------------ -------------------------
  Managed          Letras minúsculas,    proyecto-entorno-región-ddb-nombre   salud-pro-spn-ddb-app01
  DocumentDB       números y guion                                            

  -----------------------------------------------------------------------------------------------------

## S3

  --------------------------------------------------------------------------------------------------
  **Entidad**   **Caracteres válidos**  **Patrón**                          **Ejemplo**
  ------------- ----------------------- ----------------------------------- ------------------------
  S3 Bucket     Letras minúsculas,      proyecto-entorno-región-s3-nombre   salud-pro-spn-s3-app01
                números y guion                                             

  --------------------------------------------------------------------------------------------------

## IAM

  ------------------------------------------------------------------------------------------------------
  **Entidad**   **Caracteres válidos**  **Patrón**                            **Ejemplo**
  ------------- ----------------------- ------------------------------------- --------------------------
  IAM Policy    Letras minúsculas,      proyecto-entorno-región-pol-nombre    salud-pro-spn-pol-app01
                números y guion                                               

  IAM Policy    Letras minúsculas,      proyecto-entorno-región-pola-nombre   Salud-pro-spn-pola-app01
  Attachment    números y guion                                               

  IAM Role      Letras minúsculas,      proyecto-entorno-región-rol-nombre    salud-pro-spn-rol-app01
                números y guion                                               

  IAM Role      Letras minúsculas,      Proyecto-entorno-región-rolp-nombre   Salud-pro-spn-rolp-app01
  Policy        números y guion                                               

  IAM User      Letras minúsculas,      proyecto-entorno-región-usr-nombre    salud-pro-spn-usr-app01
                números y guion                                               

  IAM User      Letras minúsculas,      proyecto-entorno-región-usrg-nombre   salud-pro-spn-usrg-app01
  Group         números y guion                                               
  ------------------------------------------------------------------------------------------------------

## CloudWach

  --------------------------------------------------------------------------------------------------------
  **Entidad**       **Caracteres          **Patrón**                            **Ejemplo**
                    válidos**                                                   
  ----------------- --------------------- ------------------------------------- --------------------------
  CloudWatch Alarm  Letras minúsculas,    proyecto-entorno-región-cwal-nombre   salud-pro-spn-cwal-app01
                    números y guion                                             

  CloudWatch Event  Letras minúsculas,    proyecto-entorno-región-cwer-nombre   salud-pro-spn-cwer-app01
  Rule              números y guion                                             

  CloudWatch Log    Letras minúsculas,    proyecto-entorno-región-cwlg-nombre   salud-pro-spn-cwlg-app01
  Groups            números y guion                                             
  --------------------------------------------------------------------------------------------------------

## EventBridge

  ----------------------------------------------------------------------------------------------------
  **Entidad**   **Caracteres válidos**  **Patrón**                           **Ejemplo**
  ------------- ----------------------- ------------------------------------ -------------------------
  EventBridge   Letras minúsculas,      proyecto-entorno-región-ebr-nombre   salud-pro-spn-ebr-app01
  Rule          números y guion                                              

  ----------------------------------------------------------------------------------------------------

## Direct Connect

  --------------------------------------------------------------------------------------------------
  **Entidad**   **Caracteres válidos**  **Patrón**                          **Ejemplo**
  ------------- ----------------------- ----------------------------------- ------------------------
  Direct        Letras minúsculas,      proyecto-entorno-región-dx-nombre   salud-pro-spn-dx-app01
  Connect       números y guion                                             

  --------------------------------------------------------------------------------------------------

## KMS

  -----------------------------------------------------------------------------------------------------------
  **Entidad**          **Caracteres        **Patrón**                             **Ejemplo**
                       válidos**                                                  
  -------------------- ------------------- -------------------------------------- ---------------------------
  Key Management       Letras minúsculas,  proyecto-entorno-región-kmsk-nombre    salud-pro-spn-kmsk-app01
  Service Key          números y guion                                            

  Key Management       Letras minúsculas,  proyecto-entorno-región-ksmkp-nombre   salud-pro-spn-ksmkp-app01
  Service Key Policy   números y guion                                            
  -----------------------------------------------------------------------------------------------------------

## Secrets Manager

  ------------------------------------------------------------------------------------------------------
  **Entidad**       **Caracteres          **Patrón**                           **Ejemplo**
                    válidos**                                                  
  ----------------- --------------------- ------------------------------------ -------------------------
  Secrets Manager   Letras minúsculas,    proyecto-entorno-región-sms-nombre   salud-pro-spn-sms-app01
  Secret            números y guion                                            

  ------------------------------------------------------------------------------------------------------

## Parameter Store

  -----------------------------------------------------------------------------------------------------------
  **Entidad**        **Caracteres        **Patrón**                              **Ejemplo**
                     válidos**                                                   
  ------------------ ------------------- --------------------------------------- ----------------------------
  SSM Parameter      Letras minúsculas,  proyecto-entorno-región-ssmpsp-nombre   salud-pro-spn-ssmpsp-app01
  Store Parameter    números y guion                                             

  -----------------------------------------------------------------------------------------------------------

## WAF

  ------------------------------------------------------------------------------------------------------------
  **Entidad**       **Caracteres          **Patrón**                              **Ejemplo**
                    válidos**                                                     
  ----------------- --------------------- --------------------------------------- ----------------------------
  Web Application   Letras minúsculas,    proyecto-entorno-región-waf-nombre      salud-pro-spn-waf-app01
  Firewall          números y guion                                               

  WAF Web ACL       Letras minúsculas,    proyecto-entorno-región-wafacl-nombre   salud-pro-spn-wafacl-app01
                    números y guion                                               

  WAF IP set        Letras minúsculas,    proyecto-entorno-región-wafips-nombre   salud-pro-spn-wafips-app01
                    números y guion                                               

  WAF Regex Pattern Letras minúsculas,    proyecto-entorno-región-wafreg-nombre   salud-pro-spn-wafreg-app01
  set               números y guion                                               

  WAF Rule Group    Letras minúsculas,    proyecto-entorno-región-wafrg-nombre    salud-pro-spn-wafrg-app01
                    números y guion                                               
  ------------------------------------------------------------------------------------------------------------

## EFS

  ------------------------------------------------------------------------------------------------------
  **Entidad**       **Caracteres          **Patrón**                           **Ejemplo**
                    válidos**                                                  
  ----------------- --------------------- ------------------------------------ -------------------------
  Elastic File      Letras minúsculas,    proyecto-entorno-región-efs-nombre   salud-pro-spn-efs-app01
  Storage System    números y guion                                            

  ------------------------------------------------------------------------------------------------------

## FSx

  ------------------------------------------------------------------------------------------------------
  **Entidad**       **Caracteres          **Patrón**                           **Ejemplo**
                    válidos**                                                  
  ----------------- --------------------- ------------------------------------ -------------------------
  Amazon FSx File   Letras minúsculas,    proyecto-entorno-región-fsx-nombre   salud-pro-spn-fsx-app01
  System            números y guion                                            

  ------------------------------------------------------------------------------------------------------

## CodePipeline

  ------------------------------------------------------------------------------------------------------
  **Entidad**       **Caracteres          **Patrón**                           **Ejemplo**
                    válidos**                                                  
  ----------------- --------------------- ------------------------------------ -------------------------
  CodeCommit        Letras minúsculas,    proyecto-entorno-región-ccr-nombre   salud-pro-spn-ccr-app01
  Repository        números y guion                                            

  CodeBuild Project Letras minúsculas,    proyecto-entorno-región-cbp-nombre   salud-pro-spn-cbp-app01
                    números y guion                                            
  ------------------------------------------------------------------------------------------------------

## Service Discovery Service

  ------------------------------------------------------------------------------------------------------
  **Entidad**       **Caracteres          **Patrón**                           **Ejemplo**
                    válidos**                                                  
  ----------------- --------------------- ------------------------------------ -------------------------
  Service Discovery Letras minúsculas,    proyecto-entorno-región-sds-nombre   salud-pro-spn-sds-app01
  Service           números y guion                                            

  ------------------------------------------------------------------------------------------------------
