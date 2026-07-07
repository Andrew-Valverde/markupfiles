# AWS — Servicios y cómo trabajan entre sí

> Guía tipo examen: qué hace cada servicio y con qué otros se integra. Pensada para Cloud Practitioner, Developer Associate y AI Practitioner.

**Ver también:** [servicios-referencia.md](./servicios-referencia.md) (tablas rápidas) · [developer-associate.md](./developer-associate.md) · [ai-practitioner.md](./ai-practitioner.md)

---

## Cómo leer esta guía

Cada servicio incluye:

1. **Qué es** — definición directa, como en una pregunta de examen.
2. **Trabaja con** — otros servicios que suele usar y **por qué** se conectan.

---

## 1. Red y conectividad

### Amazon VPC (Virtual Private Cloud)

**Qué es:** Red privada lógica y aislada dentro de AWS donde despliegas recursos (EC2, RDS, Lambda en VPC, etc.). Permite definir rangos de IP, subredes, tablas de ruteo y control de tráfico.

**Trabaja con:**
- **Subnets** — segmentos de la VPC (públicas con acceso a Internet, privadas sin IP pública directa).
- **Internet Gateway (IGW)** — conecta la VPC a Internet; las subnets públicas enrutan `0.0.0.0/0` hacia él.
- **NAT Gateway / NAT Instance** — permite que instancias en subnets **privadas** salgan a Internet (actualizaciones, APIs) sin recibir tráfico entrante desde Internet.
- **Security Groups** — firewall a nivel de instancia/enlace (stateful); se asocian a EC2, RDS, Lambda en VPC, ALB, etc.
- **NACLs** — firewall a nivel de subnet (stateless); capa adicional opcional.
- **EC2, RDS, ElastiCache, ECS** — casi todo compute y bases de datos viven **dentro** de una VPC.
- **VPC Endpoints** — acceso privado a S3, DynamoDB u otros servicios AWS sin salir por Internet.
- **Route 53** — resuelve nombres de dominio hacia recursos en la VPC (ALB, CloudFront, etc.).

> **Examen:** “Necesito una red interna aislada para mis servidores” → **VPC**. “Mis EC2 privadas necesitan descargar parches” → **NAT Gateway** en subnet pública.

---

### Subnets (públicas y privadas)

**Qué es:** División de la VPC en rangos IP más pequeños, cada uno en una Availability Zone.

**Trabaja con:**
- **VPC** — pertenecen a una sola VPC.
- **IGW** — subnet pública tiene ruta al IGW.
- **NAT Gateway** — se despliega en subnet **pública**; las privadas usan su ruta por defecto.
- **EC2 / RDS** — se lanzan en subnets concretas; RDS multi-AZ usa subnets en varias AZ.
- **Lambda en VPC** — necesita subnets **privadas** + security group.

> **Examen:** Bases de datos y backends → subnets **privadas**. Load balancers y NAT → subnets **públicas**.

---

### Elastic IP (EIP)

**Qué es:** Dirección IPv4 pública estática que puedes asociar y reasociar a instancias EC2 o interfaces de red (ENI). No cambia aunque reinicies la instancia.

**Trabaja con:**
- **EC2** — se asocia a una instancia para tener IP pública fija (servidor web, bastion).
- **NAT Gateway** — usa un Elastic IP como IP pública del NAT.
- **VPC** — el EIP es un recurso regional de la cuenta.

> **Examen:** “La IP pública cambia cada vez que paro la instancia” → asignar **Elastic IP**. Cuidado: EIP sin usar genera costo.

---

### Route 53

**Qué es:** Servicio DNS gestionado: registra dominios, resuelve nombres a IPs o a otros recursos AWS, balanceo de tráfico y health checks.

**Trabaja con:**
- **CloudFront** — alias `A` apunta al distribution de CloudFront.
- **ALB / ELB** — alias hacia el balanceador.
- **S3** — hosting estático con bucket como website endpoint.
- **API Gateway** — dominio personalizado con certificado ACM.
- **EC2** — registro `A` a Elastic IP.
- **Health checks** — puede enrutar tráfico solo a endpoints sanos (failover, weighted routing).

> **Examen:** “Registrar dominio y apuntar a mi load balancer” → **Route 53**. “Alta disponibilidad DNS entre regiones” → routing policies (failover, latency).

---

### AWS Direct Connect / VPN

**Qué es:** Conexión privada (Direct Connect) o cifrada por Internet (Site-to-Site VPN) entre tu datacenter/on-premise y la VPC.

**Trabaja con:**
- **VPC** — se conecta mediante Virtual Private Gateway o Transit Gateway.
- **Transit Gateway** — hub central para conectar varias VPC y redes on-prem.

---

## 2. Cómputo

### Amazon EC2 (Elastic Compute Cloud)

**Qué es:** Máquinas virtuales (instancias) con SO elegido (Linux, Windows). Tú gestionas el SO, parches y la aplicación (modelo IaaS).

**Trabaja con:**
- **EBS** — disco persistente adjunto a la instancia; guarda SO y datos aunque la instancia se detenga.
- **Elastic IP** — IP pública fija asociada a la instancia.
- **VPC / Subnets / Security Groups** — la instancia se lanza en una subnet con reglas de firewall.
- **AMI** — imagen plantilla para lanzar instancias idénticas.
- **Auto Scaling Group** — escala el número de instancias según demanda.
- **ELB (ALB/NLB)** — distribuye tráfico entre varias EC2.
- **IAM Role** — credenciales temporales para que la app acceda a S3, DynamoDB, etc. sin access keys en disco.
- **CloudWatch** — métricas (CPU, red) y logs del SO/aplicación.
- **RDS / ElastiCache** — la app en EC2 se conecta a bases de datos en la misma VPC.

> **Examen:** “Servidor siempre encendido con control total del SO” → **EC2**. “Disco que sobrevive al apagado de la instancia” → **EBS**, no instance store.

---

### Amazon EBS (Elastic Block Store)

**Qué es:** Almacenamiento en bloque persistente y de alto rendimiento para **una** instancia EC2 (como un disco duro virtual).

**Trabaja con:**
- **EC2** — se adjunta como volumen (`/dev/xvda`, etc.); tipos gp3, io2, st1.
- **Snapshots** — copia incremental del volumen, almacenada en **S3** (gestionado por AWS).
- **AMI** — crear AMI desde snapshot para clonar servidores.
- **KMS** — cifrado en reposo del volumen.

> **Examen:** Datos de EC2 que deben persistir → **EBS**. Compartir archivos entre muchas instancias → **EFS**, no EBS.

---

### AWS Lambda

**Qué es:** Ejecuta código sin provisionar servidores; pagas por invocación y duración. Escala automáticamente.

**Trabaja con:**
- **API Gateway** — expone la función como API HTTP/REST.
- **S3** — trigger al subir/borrar objetos.
- **DynamoDB Streams** — reacciona a cambios en la tabla.
- **SQS / SNS** — cola de eventos o notificaciones como origen o destino (DLQ, destinations).
- **EventBridge** — reglas que invocan Lambda ante eventos.
- **Step Functions** — orquesta varias Lambdas en un workflow.
- **IAM Role** — permisos de ejecución (obligatorio; sin access keys).
- **VPC** — acceso a RDS/ElastiCache privados (aumenta cold start).
- **CloudWatch Logs / X-Ray** — logs y trazas.
- **KMS / Secrets Manager** — cifrar variables de entorno y secretos.
- **Cognito** — usuario autenticado → API Gateway → Lambda.

> **Examen:** “Procesar uploads S3 sin servidor” → **S3 event → Lambda**. “API sin gestionar EC2” → **API Gateway + Lambda**.

---

### AWS Elastic Beanstalk

**Qué es:** PaaS que despliega apps web (Node, Python, Java, Docker…) y provisiona automáticamente EC2, ALB, Auto Scaling, etc.

**Trabaja con:**
- **EC2, ALB, Auto Scaling** — Beanstalk los crea y gestiona por ti.
- **RDS** — puedes asociar base de datos al entorno.
- **S3** — almacena versiones de la aplicación desplegada.
- **CloudWatch** — métricas y logs del entorno.

> **Examen:** “Desplegar app web rápido sin configurar infra manualmente” → **Elastic Beanstalk** (más control que Lambda, menos que EC2 puro).

---

### Amazon ECS / Amazon EKS / Amazon ECR

**Qué es:**
- **ECR** — registro privado de imágenes Docker.
- **ECS** — orquesta contenedores en AWS (integración nativa Fargate o EC2).
- **EKS** — Kubernetes gestionado.

**Trabaja con:**
- **ECR** — las imágenes se suben aquí; ECS/EKS las descargan al desplegar.
- **Fargate** — ejecuta contenedores sin gestionar servidores.
- **EC2** — modo ECS/EKS sobre instancias que tú escalas.
- **ALB** — enruta tráfico a servicios/tasks.
- **VPC** — tasks/pods en subnets con security groups.
- **CloudWatch / X-Ray** — logs y trazas de contenedores.
- **CodePipeline / CodeDeploy** — CI/CD hacia ECS/EKS.

---

## 3. Almacenamiento

### Amazon S3 (Simple Storage Service)

**Qué es:** Almacenamiento de **objetos** (archivos) ilimitado, durabilidad 11 nueves, acceso vía API HTTP.

**Trabaja con:**
- **CloudFront** — CDN que cachea objetos S3 cerca del usuario.
- **Lambda** — eventos `s3:ObjectCreated` disparan funciones.
- **Glacier / Intelligent-Tiering** — clases de almacenamiento para archivo o costo optimizado.
- **KMS / SSE** — cifrado en reposo.
- **IAM** — políticas de bucket y objetos.
- **EventBridge** — notificaciones de eventos S3 al bus.
- **Athena** — consultas SQL sobre datos en S3.
- **SageMaker / Bedrock** — datasets de entrenamiento y documentos para RAG en buckets S3.
- **Static website hosting** — sitios estáticos; suele ir detrás de **CloudFront** + **Route 53**.

> **Examen:** “Archivos, backups, artefactos de build, sitio estático” → **S3**. “Disco de boot de EC2” → **EBS**, no S3.

---

### Amazon EFS (Elastic File System)

**Qué es:** Sistema de archivos NFS gestionado, compartido entre **múltiples** instancias EC2 a la vez.

**Trabaja con:**
- **EC2** — varias instancias montan el mismo filesystem.
- **ECS** — volúmenes compartidos entre tasks.
- **VPC** — mount targets en subnets.

> **Examen:** Contenido compartido read/write entre muchas EC2 → **EFS**. Un solo servidor → **EBS**.

---

### AWS Storage Gateway

**Qué es:** Híbrido: conecta almacenamiento on-premise con S3 o Glacier en la nube.

**Trabaja con:**
- **S3 / Glacier** — backend en la nube para backups y archivo.

---

## 4. Bases de datos y caché

### Amazon RDS / Amazon Aurora

**Qué es:** Bases de datos relacionales gestionadas (MySQL, PostgreSQL, MariaDB, Oracle, SQL Server). Aurora es el motor propio de AWS, compatible con MySQL/PostgreSQL, más rápido y escalable.

**Trabaja con:**
- **VPC / Subnets privadas** — la instancia RDS no es pública por defecto.
- **Security Groups** — solo permiten tráfico desde EC2, Lambda en VPC, etc.
- **EC2 / Lambda / Beanstalk** — aplicaciones se conectan por endpoint JDBC/ODBC.
- **Read Replicas** — lecturas escaladas; **Multi-AZ** — failover automático.
- **Secrets Manager** — almacena y rota credenciales de BD.
- **KMS** — cifrado en reposo.
- **CloudWatch** — métricas y logs de RDS.
- **S3** — snapshots y exports.

> **Examen:** “SQL gestionado con backups automáticos” → **RDS/Aurora**. “NoSQL key-value” → **DynamoDB**.

---

### Amazon DynamoDB

**Qué es:** Base de datos NoSQL serverless, key-value y documento, latencia de milisegundos, escala automática.

**Trabaja con:**
- **Lambda** — acceso vía SDK; **DynamoDB Streams** → Lambda para CDC.
- **API Gateway** — APIs CRUD directas (a veces con Lambda en medio).
- **DAX** — caché en memoria delante de DynamoDB para lecturas ultrarrápidas.
- **Kinesis / Kinesis Data Streams** — exportación o integración analítica.
- **S3** — export/import de datos.
- **IAM** — políticas fine-grained por tabla.
- **KMS** — cifrado en reposo.
- **CloudWatch** — métricas throttling, consumo RCU/WCU.
- **Cognito** — apps móviles con acceso directo (con IAM fine-grained).

> **Examen:** “Millones de requests, sin gestionar servidores de BD” → **DynamoDB**. “Joins SQL complejos” → **RDS**, no DynamoDB.

---

### Amazon ElastiCache

**Qué es:** Caché en memoria gestionada (Redis o Memcached) para reducir carga en bases de datos y acelerar lecturas.

**Trabaja con:**
- **RDS / DynamoDB** — la app cachea resultados frecuentes en ElastiCache.
- **EC2 / Lambda en VPC** — clientes en la misma VPC.
- **DAX** — alternativa específica solo para DynamoDB.

> **Examen:** “Sesiones de usuario en memoria” o “reducir lecturas a RDS” → **ElastiCache (Redis)**.

---

### Amazon OpenSearch Service

**Qué es:** Motor de búsqueda y análisis (logs, full-text search, dashboards Kibana/OpenSearch Dashboards).

**Trabaja con:**
- **CloudWatch Logs** — exportación de logs a OpenSearch.
- **Kinesis Data Firehose** — ingesta streaming hacia OpenSearch.
- **Bedrock / RAG** — almacén de vectores (embeddings) para búsqueda semántica.
- **VPC** — dominios en subnets privadas.

---

## 5. Red de entrega y balanceo

### Elastic Load Balancing (ALB / NLB / CLB)

**Qué es:** Distribuye tráfico entrante entre múltiples targets (EC2, IPs, Lambda, contenedores).

**Trabaja con:**
- **EC2 / ECS / Lambda** — targets del balanceador.
- **VPC** — ALB/NLB en subnets públicas.
- **Auto Scaling** — el ASG registra/desregistra instancias según salud.
- **ACM (Certificate Manager)** — certificados HTTPS en ALB.
- **Route 53** — DNS al nombre del ALB.
- **WAF** — asociado al ALB para filtrar ataques web.

> **Examen:** “HTTP/HTTPS con path-based routing” → **ALB**. “Ultra baja latencia TCP/UDP” → **NLB**.

---

### Amazon CloudFront

**Qué es:** CDN global: cachea contenido en edge locations cerca del usuario, reduce latencia y carga en el origen.

**Trabaja con:**
- **S3** — origen para sitios estáticos y archivos.
- **ALB / EC2** — origen para contenido dinámico o mixto.
- **Route 53** — DNS al distribution.
- **ACM** — certificado SSL en el edge (us-east-1 para CloudFront).
- **WAF** — protección en el edge.
- **Lambda@Edge / CloudFront Functions** — lógica en el edge (headers, redirects).
- **API Gateway** — a veces como origen (con cacheo limitado).

> **Examen:** “Usuarios globales, contenido estático en S3 lento desde lejos” → **CloudFront** delante de S3.

---

## 6. Mensajería e integración

### Amazon SQS (Simple Queue Service)

**Qué es:** Cola de mensajes gestionada; el productor envía, el consumidor hace **pull**. Desacopla componentes.

**Trabaja con:**
- **Lambda** — event source mapping (poll de la cola).
- **EC2 / ECS** — workers que procesan mensajes.
- **SNS** — patrón fan-out: SNS → varias colas SQS.
- **DLQ (Dead Letter Queue)** — otra cola SQS para mensajes fallidos.
- **EventBridge** — puede enviar a SQS como target.

> **Examen:** “Desacoplar picos de tráfico, procesar en background” → **SQS**. “Un mensaje a muchos suscriptores al instante” → **SNS**, no SQS solo.

---

### Amazon SNS (Simple Notification Service)

**Qué es:** Pub/Sub: un mensaje publicado llega a **todos** los suscriptores (email, SMS, Lambda, SQS, HTTP).

**Trabaja con:**
- **SQS** — fan-out: cada suscriptor tiene su cola.
- **Lambda** — trigger directo.
- **Email / SMS** — alertas humanas.
- **CloudWatch Alarms** — notificación cuando una métrica supera umbral.
- **S3 / EventBridge** — fuentes de eventos que publican en SNS.

---

### Amazon EventBridge

**Qué es:** Bus de eventos serverless; enruta eventos entre servicios AWS, SaaS y apps propias según reglas (event patterns).

**Trabaja con:**
- **Lambda, SQS, SNS, Step Functions** — targets de las reglas.
- **API Gateway / SaaS partners** — fuentes de eventos.
- **CloudWatch Events** — EventBridge es la evolución del bus de eventos de CloudWatch.
- **Scheduled rules** — cron para invocar Lambda periódicamente.

> **Examen:** “Arquitectura event-driven con filtrado por contenido del evento” → **EventBridge**.

---

### AWS Step Functions

**Qué es:** Orquestación visual de workflows: secuencias, paralelo, condiciones, reintentos, estados de espera.

**Trabaja con:**
- **Lambda** — cada paso puede ser una función.
- **ECS / SageMaker / DynamoDB / SNS / SQS** — integraciones nativas como estados.
- **EventBridge** — inicia ejecuciones de state machines.

> **Examen:** “Proceso de varios pasos con lógica condicional y manejo de errores” → **Step Functions** (orquestación); si cada servicio reacciona solo → coreografía con **EventBridge**.

---

## 7. Seguridad e identidad

### AWS IAM (Identity and Access Management)

**Qué es:** Control de **quién** puede hacer **qué** sobre **qué recursos**. Usuarios, grupos, roles y políticas JSON.

**Trabaja con:**
- **Todos los servicios AWS** — cada llamada API se autoriza vía IAM.
- **STS** — los roles asumen credenciales temporales.
- **EC2 / Lambda / ECS** — **IAM Roles** para que el código acceda a S3, DynamoDB, etc.
- **Cognito** — usuarios finales distintos de usuarios IAM.
- **Organizations / SCPs** — límites a nivel de cuenta/OU.

> **Examen:** “Lambda necesita leer DynamoDB” → **IAM Role** en la función, no access keys. Principio de **least privilege**.

---

### AWS STS (Security Token Service)

**Qué es:** Emite credenciales temporales (access key, secret, session token) al asumir un rol o federarse.

**Trabaja con:**
- **IAM Roles** — `AssumeRole` devuelve credenciales STS.
- **Cognito Identity Pools** — usuarios autenticados obtienen credenciales AWS vía STS.
- **Federación SAML/OIDC** — login corporativo → rol IAM → STS.

---

### Amazon Cognito

**Qué es:** Autenticación de usuarios finales: registro, login, MFA, tokens JWT (User Pools) y credenciales AWS temporales (Identity Pools).

**Trabaja con:**
- **API Gateway** — JWT authorizer valida tokens de User Pool.
- **Lambda** — triggers (pre-sign-up, post-confirmation).
- **S3 / DynamoDB** — acceso directo desde app móvil con Identity Pool + IAM.
- **Social IdP** — Google, Facebook, SAML.

> **Examen:** “Login de usuarios en app móvil/web” → **Cognito User Pools**. “Usuarios autenticados escriben en S3” → **Cognito Identity Pool + IAM role**.

---

### AWS KMS (Key Management Service)

**Qué es:** Creación y gestión de claves de cifrado (CMK); cifra/descifra datos y controla quién usa cada clave.

**Trabaja con:**
- **S3, EBS, RDS, DynamoDB** — SSE-KMS cifrado en reposo.
- **Lambda** — cifrar variables de entorno.
- **Secrets Manager / Parameter Store** — cifran secretos con KMS.
- **CloudTrail** — logs cifrados con KMS.

---

### AWS Secrets Manager / Systems Manager Parameter Store

**Qué es:**
- **Secrets Manager** — secretos (passwords BD, API keys) con **rotación automática**.
- **Parameter Store** — configuración y secretos; tier Standard gratis, Advanced con KMS.

**Trabaja con:**
- **RDS** — rotación automática de credenciales.
- **Lambda / EC2** — leer secretos en runtime vía SDK.
- **KMS** — cifrado de valores sensibles.

> **Examen:** “Rotación automática de password de RDS” → **Secrets Manager**. “Config no sensible, sin costo” → **Parameter Store Standard**.

---

### AWS WAF / AWS Shield

**Qué es:**
- **WAF** — firewall de aplicación web; bloquea SQLi, XSS, rate limiting por IP.
- **Shield Standard** — protección DDoS básica gratis en CloudFront/ALB.
- **Shield Advanced** — protección DDoS avanzada + soporte DRT.

**Trabaja con:**
- **CloudFront** — WAF en el edge.
- **ALB / API Gateway** — WAF asociado al recurso regional.

---

## 8. Observabilidad y operaciones

### Amazon CloudWatch

**Qué es:** Métricas, logs, alarmas y dashboards de recursos AWS y aplicaciones.

**Trabaja con:**
- **EC2, Lambda, RDS, API Gateway, etc.** — métricas automáticas (CPU, invocaciones, errores).
- **CloudWatch Logs** — log groups de Lambda, VPC Flow Logs, aplicaciones.
- **SNS** — alarmas envían notificaciones.
- **EventBridge** — algunas alarmas generan eventos.
- **Auto Scaling** — escala según métricas CloudWatch.
- **X-Ray** — complementa con trazas distribuidas.

> **Examen:** “Alerta cuando errores Lambda > 5%” → **CloudWatch Alarm → SNS**.

---

### AWS X-Ray

**Qué es:** Trazas distribuidas: sigue una request a través de API Gateway → Lambda → DynamoDB y muestra mapa de servicios y cuellos de botella.

**Trabaja con:**
- **Lambda, API Gateway, ECS, Elastic Beanstalk** — SDK X-Ray activado.
- **CloudWatch** — service map y métricas derivadas.

---

### AWS CloudTrail

**Qué es:** Registro de llamadas API en la cuenta (quién hizo qué, cuándo, desde dónde). Auditoría y compliance.

**Trabaja con:**
- **S3** — almacenamiento de logs de CloudTrail.
- **CloudWatch Logs** — envío de trail a logs para alertas.
- **EventBridge** — reaccionar a eventos de API (ej. `DeleteBucket`).

---

## 9. Infraestructura como código y CI/CD

### AWS CloudFormation

**Qué es:** Provisiona recursos AWS desde plantillas YAML/JSON declarativas. Stack = conjunto de recursos con dependencias.

**Trabaja con:**
- **Cualquier recurso AWS** — EC2, VPC, Lambda, DynamoDB, etc.
- **SAM / CDK** — SAM es transform de CloudFormation; CDK genera plantillas CFN.
- **CodePipeline** — despliega stacks en cada etapa.
- **Drift Detection** — detecta cambios manuales fuera del template.

---

### AWS SAM (Serverless Application Model)

**Qué es:** Extensión de CloudFormation simplificada para serverless (Lambda, API Gateway, DynamoDB).

**Trabaja con:**
- **CloudFormation** — `sam deploy` genera y despliega stack CFN.
- **Lambda, API Gateway** — recursos principales del template.
- **CodeBuild / CodePipeline** — `sam build` en CI.

---

### CodePipeline / CodeBuild / CodeDeploy / CodeCommit

**Qué es:** Pipeline CI/CD nativo: código → build → test → deploy.

**Trabaja con:**
- **CodeCommit / GitHub / Bitbucket** — fuente del código.
- **CodeBuild** — compila, tests, produce artefactos (zip, imagen Docker).
- **CodeDeploy** — despliega a EC2, Lambda, ECS, on-prem.
- **CodePipeline** — orquesta las etapas.
- **S3** — artefactos entre etapas.
- **ECR** — imágenes Docker del build.
- **CloudFormation / SAM** — etapa de deploy de infra.
- **Elastic Beanstalk / ECS** — destinos de despliegue.

---

## 10. IA y Machine Learning

### Amazon Bedrock

**Qué es:** Servicio gestionado para usar Foundation Models (Claude, Llama, Titan, etc.) vía API: texto, chat, embeddings, fine-tuning, agentes.

**Trabaja con:**
- **Knowledge Bases** — RAG: documentos en **S3** → embeddings → búsqueda en **OpenSearch Serverless / Aurora pgvector / Pinecone**.
- **Bedrock Agents** — orquestan LLM + herramientas (Lambda, APIs).
- **Bedrock Guardrails** — filtra contenido tóxico, PII, temas prohibidos.
- **Lambda / API Gateway** — exponer chat a usuarios finales.
- **IAM** — permisos `bedrock:InvokeModel`.
- **CloudWatch** — logs y métricas de invocación.
- **KMS** — cifrado de datos custom.

> **Examen:** “Chat con documentos internos sin entrenar modelo desde cero” → **Bedrock Knowledge Bases (RAG)**. “LLM gestionado sin infra” → **Bedrock**.

---

### Amazon SageMaker AI

**Qué es:** Plataforma completa MLOps: preparar datos, entrenar, desplegar endpoints, monitorear y reentrenar modelos custom.

**Trabaja con:**
- **S3** — datasets, modelos, artefactos.
- **IAM Roles** — permisos de training jobs y notebooks.
- **VPC** — training e inference en red privada.
- **Lambda / API Gateway** — invocar endpoints de inferencia.
- **SageMaker Clarify** — detectar sesgo y explicabilidad.
- **SageMaker Model Monitor** — drift en producción → **CloudWatch**.
- **Bedrock** — alternativa si no necesitas entrenar modelo propio.

> **Examen:** “Entrenar modelo propio con tus datos” → **SageMaker**. “Solo usar LLM pre-entrenado” → **Bedrock**.

---

### Servicios de IA pre-entrenados (API única)

| Servicio | Qué hace | Trabaja con |
|----------|----------|-------------|
| **Comprehend** | NLP: sentimiento, entidades, PII | S3 (documentos), Lambda (procesamiento batch) |
| **Rekognition** | Imagen/video: objetos, caras, texto | S3, Kinesis Video Streams |
| **Textract** | Extrae texto/tablas de PDF escaneados | S3, Lambda, Step Functions (flujos documentales) |
| **Transcribe** | Audio → texto | S3 (archivos audio), subtítulos |
| **Polly** | Texto → voz | Lex, apps IVR, Lambda |
| **Translate** | Traducción automática | Comprehend, apps multilingües |
| **Lex** | Chatbots conversacionales | Lambda (fulfillment), Connect, Cognito |
| **Kendra** | Búsqueda empresarial inteligente | S3, SharePoint, conectores; alternativa a RAG custom |
| **Personalize** | Recomendaciones en tiempo real | S3 (interacciones), API desde app e-commerce |

> **Examen:** “Análisis de sentimiento en reseñas” → **Comprehend**. “Detectar objetos en cámara de seguridad” → **Rekognition**. “Factura escaneada a JSON” → **Textract**.

---

## 11. Diagramas de relaciones frecuentes

### Arquitectura web clásica (3 capas)

```
Internet → Route 53 → CloudFront → ALB → EC2 (Auto Scaling)
                                              ↓
                                         RDS (privado)
                                         ElastiCache
```

- **VPC** aísla todo.
- **EC2** usa **EBS** para disco y **Elastic IP** o ALB para acceso.
- **Security Groups** entre capas.

### Arquitectura serverless

```
Usuario → Route 53 → API Gateway → Lambda → DynamoDB
                      ↓ Cognito (auth)
S3 upload → Event → Lambda → SQS (DLQ)
```

- **IAM Roles** en Lambda.
- **CloudWatch + X-Ray** para operación.

### RAG con GenAI

```
Documentos (S3) → Bedrock Knowledge Base → Embeddings → OpenSearch
Usuario → API Gateway → Lambda → Bedrock (Retrieve + Generate) → respuesta
                              → Guardrails (filtros)
```

---

## 12. Tabla resumen — “Si el examen dice…, piensa en…”

| Escenario del examen | Servicio principal | Se apoya en |
|---------------------|-------------------|-------------|
| Red privada aislada | VPC | Subnets, IGW, NAT, SG |
| Servidor con SO propio | EC2 | EBS, AMI, SG, IAM Role |
| IP pública que no cambia | Elastic IP | EC2, NAT Gateway |
| Archivos y backups | S3 | CloudFront, KMS, Lambda |
| Disco de una instancia | EBS | EC2, Snapshots, KMS |
| Archivos compartidos entre EC2 | EFS | EC2, VPC |
| API sin servidores | API Gateway + Lambda | IAM, DynamoDB |
| Cola de trabajo | SQS | Lambda, DLQ |
| Notificar a muchos | SNS | SQS fan-out, email, Lambda |
| Bus de eventos | EventBridge | Lambda, Step Functions |
| Workflow multi-paso | Step Functions | Lambda, SQS |
| SQL gestionado | RDS / Aurora | VPC, Secrets Manager |
| NoSQL serverless | DynamoDB | DAX, Streams → Lambda |
| Caché en memoria | ElastiCache | RDS, EC2 |
| CDN global | CloudFront | S3, ALB, WAF |
| DNS y dominios | Route 53 | ALB, CloudFront, health checks |
| Usuarios de la app | Cognito | API Gateway, IAM |
| Permisos AWS | IAM | STS, todos los servicios |
| Cifrado de claves | KMS | S3, RDS, Lambda, Secrets Manager |
| Secretos con rotación | Secrets Manager | RDS, Lambda, KMS |
| Logs y alarmas | CloudWatch | SNS, Auto Scaling |
| Trazas entre servicios | X-Ray | Lambda, API Gateway |
| Infra como código | CloudFormation / SAM | CodePipeline |
| CI/CD | CodePipeline | CodeBuild, CodeDeploy, S3 |
| LLM sin entrenar | Bedrock | S3, Knowledge Bases, Guardrails |
| Entrenar modelo propio | SageMaker | S3, CloudWatch |
| Sentimiento / PII en texto | Comprehend | S3, Lambda |

---

> Esta guía complementa [servicios-referencia.md](./servicios-referencia.md). Para dominios y pesos de examen, usa [ai-practitioner.md](./ai-practitioner.md) y [developer-associate.md](./developer-associate.md).
