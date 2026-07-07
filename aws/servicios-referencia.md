# AWS — Referencia Rápida de Servicios

Tabla comparativa de servicios **en scope** para las certificaciones de esta carpeta.

---

## Por certificación

| Servicio | AI Practitioner (AIF-C01) | Developer Associate (DVA-C02) |
|----------|:-------------------------:|:-----------------------------:|
| Amazon Bedrock | ✓ | — |
| Amazon SageMaker AI | ✓ | — |
| Amazon Comprehend | ✓ | — |
| Amazon Rekognition | ✓ | — |
| Amazon Textract | ✓ | — |
| Amazon Transcribe | ✓ | — |
| Amazon Polly | ✓ | Fuera de scope |
| Amazon Translate | ✓ | — |
| Amazon Lex | ✓ | — |
| Amazon Kendra | ✓ | — |
| Amazon Personalize | ✓ | — |
| SageMaker Clarify | ✓ | — |
| Bedrock Guardrails | ✓ | — |
| AWS Lambda | ✓ (conceptual) | ✓ |
| Amazon API Gateway | — | ✓ |
| Amazon DynamoDB | — | ✓ |
| Amazon S3 | ✓ | ✓ |
| Amazon SQS / SNS | — | ✓ |
| Amazon EventBridge | — | ✓ |
| AWS Step Functions | — | ✓ |
| Amazon Cognito | — | ✓ |
| AWS IAM / STS | ✓ | ✓ |
| AWS KMS | ✓ | ✓ |
| AWS Secrets Manager | — | ✓ |
| AWS CloudFormation / SAM | — | ✓ |
| AWS CodePipeline / Build / Deploy | — | ✓ |
| Amazon CloudWatch | ✓ | ✓ |
| AWS X-Ray | — | ✓ |
| Amazon CloudFront | — | ✓ |
| Amazon ElastiCache | — | ✓ |
| Amazon OpenSearch | ✓ (vectores) | ✓ (búsqueda) |
| Amazon Q / Q Developer | ✓ | ✓ |
| AWS AppConfig | — | ✓ |
| AWS Amplify | — | ✓ |

---

## AI / ML — ¿Qué servicio usar?

| Necesidad | Servicio |
|-----------|----------|
| Chat con documentos internos | Bedrock + Knowledge Bases (RAG) |
| Generar texto / código con LLM | Amazon Bedrock |
| Análisis de sentimiento | Amazon Comprehend |
| Detectar objetos en imágenes | Amazon Rekognition |
| Extraer texto de PDF escaneado | Amazon Textract |
| Transcribir audio | Amazon Transcribe |
| Texto a voz | Amazon Polly |
| Traducir idiomas | Amazon Translate |
| Chatbot con intents | Amazon Lex |
| Búsqueda en documentos empresariales | Amazon Kendra |
| Recomendaciones personalizadas | Amazon Personalize |
| Entrenar modelo custom | SageMaker AI |
| Modelos pre-entrenados listos | SageMaker JumpStart |
| Detectar sesgo | SageMaker Clarify |
| Filtrar contenido tóxico / PII | Bedrock Guardrails |
| Revisión humana de predicciones | Amazon A2I |
| Agentes autónomos | Bedrock Agents |
| Almacenar embeddings | OpenSearch, Aurora pgvector, Neptune |

---

## Desarrollo — ¿Qué servicio usar?

| Necesidad | Servicio |
|-----------|----------|
| Ejecutar código sin servidor | AWS Lambda |
| API REST / HTTP | Amazon API Gateway |
| Base de datos NoSQL key-value | Amazon DynamoDB |
| Almacenar archivos / artefactos | Amazon S3 |
| Cola de mensajes (pull) | Amazon SQS |
| Pub/Sub (push a múltiples) | Amazon SNS |
| Bus de eventos | Amazon EventBridge |
| Orquestar workflow multi-paso | AWS Step Functions |
| Autenticación de usuarios | Amazon Cognito |
| Permisos para código/servicios | IAM Roles + Policies |
| Credenciales temporales | AWS STS (AssumeRole) |
| Cifrar datos | AWS KMS |
| Guardar secretos | Secrets Manager / Parameter Store |
| Infraestructura como código | CloudFormation / SAM / CDK |
| Pipeline CI/CD | CodePipeline + CodeBuild + CodeDeploy |
| Logs y métricas | Amazon CloudWatch |
| Trazas distribuidas | AWS X-Ray |
| CDN / caché de contenido | Amazon CloudFront |
| Caché en memoria | Amazon ElastiCache |
| Feature flags / config dinámica | AWS AppConfig |
| Despliegue simple de web app | Elastic Beanstalk |
| Contenedores | ECR + ECS/EKS |

---

## Comparativas frecuentes en exámenes

### SQS vs SNS vs EventBridge

| | SQS | SNS | EventBridge |
|--|-----|-----|-------------|
| Modelo | Cola (1 consumidor por mensaje*) | Pub/Sub | Bus de eventos |
| Consumidor | Pull | Push | Push a targets |
| Retención | Hasta 14 días | No persiste | Reintentos configurables |
| Filtrado | — | Filter policies | Event patterns (content-based) |
| Uso típico | Work queues, DLQ | Fan-out, notificaciones | Arquitectura event-driven |

*FIFO permite consumer groups.

### Secrets Manager vs Parameter Store

| | Secrets Manager | Parameter Store |
|--|-----------------|-----------------|
| Rotación automática | ✓ | ✗ (manual) |
| Costo | Por secreto/mes | Standard gratis |
| Cifrado KMS | ✓ | Advanced tier |
| Caso típico | DB passwords, API keys | Config, flags no sensibles |

### CloudFormation vs SAM vs CDK

| | CloudFormation | SAM | CDK |
|--|----------------|-----|-----|
| Formato | YAML/JSON | YAML (+ transform) | TypeScript/Python/Java |
| Enfoque | Cualquier recurso AWS | Serverless simplificado | Código → CloudFormation |
| En DVA-C02 | ✓ | ✓ (prioritario) | ✓ (mencionado) |

### REST API vs HTTP API (API Gateway)

| | REST API | HTTP API |
|--|----------|----------|
| Costo | Mayor | ~70% más barato |
| Features | Más (caching, WAF, request validation) | Básico, JWT authorizer |
| Latencia | Mayor | Menor |
| WebSocket | No (API separada) | No |

### DynamoDB capacity modes

| | On-Demand | Provisioned |
|--|-----------|-------------|
| Escalado | Automático | Manual o auto-scaling |
| Costo | Por request | Por RCU/WCU reservadas |
| Uso | Tráfico impredecible | Tráfico estable y predecible |

### Lambda invocation types

| Tipo | Comportamiento | Retry |
|------|----------------|-------|
| Síncrona | Espera respuesta | Cliente reintenta |
| Asíncrona | Encola y procesa | 0, 1 o 2 reintentos automáticos → DLQ |
| Stream (Kinesis/DDB) | Batch con checkpoint | Reintenta batch fallido |
| Poll (SQS) | Long polling | Visibility timeout + DLQ |

---

## Siglas que aparecen en los exámenes

| Sigla | Significado |
|-------|-------------|
| IAM | Identity and Access Management |
| STS | Security Token Service |
| KMS | Key Management Service |
| SQS | Simple Queue Service |
| SNS | Simple Notification Service |
| DLQ | Dead Letter Queue |
| GSI | Global Secondary Index |
| IaC | Infrastructure as Code |
| CI/CD | Continuous Integration / Continuous Delivery |
| RAG | Retrieval Augmented Generation |
| FM | Foundation Model |
| LLM | Large Language Model |
| RLHF | Reinforcement Learning from Human Feedback |
| CoT | Chain of Thought |
| PII | Personally Identifiable Information |
| PHI | Protected Health Information |
| EMF | Embedded Metric Format |
| WAF | Web Application Firewall |
| PaaS | Platform as a Service |

---

## Modelo de responsabilidad compartida (resumen)

| AWS responsable de | Cliente responsable de |
|--------------------|------------------------|
| Hardware, hypervisor, red física | Datos y cifrado de datos |
| Servicios gestionados (Lambda runtime, DynamoDB) | Configuración IAM y permisos |
| Parches de infraestructura | Parches de SO (en EC2) |
| Disponibilidad del servicio | Código de la aplicación |
| Compliance de la plataforma | Compliance de los datos y uso |
