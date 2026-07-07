# Guía de Estudio — AWS Certified Developer Associate (DVA-C02)

Certificación **associate** para desarrolladores que construyen, despliegan y depuran aplicaciones en AWS.

**Examen:** 65 preguntas · 130 min · aprobar con **720/1000**  
**Prerrequisito sugerido:** 1+ año desarrollando y manteniendo aplicaciones en AWS.

---

## Resumen de dominios

| # | Dominio | Peso |
|---|---------|------|
| 1 | Desarrollo con servicios AWS | 32% |
| 2 | Seguridad | 26% |
| 3 | Despliegue | 24% |
| 4 | Troubleshooting y optimización | 18% |

> **Fuera de alcance:** diseño de arquitectura, administración IAM de usuarios/grupos, redes VPC avanzadas, servicios ML (Polly, Rekognition).

---

## 1. Desarrollo con servicios AWS (32%)

### 1.1 Patrones arquitectónicos

| Patrón | Descripción | Servicio típico |
|--------|-------------|-----------------|
| **Monolito** | Una sola aplicación desplegable | Elastic Beanstalk, EC2 |
| **Microservicios** | Servicios independientes desacoplados | Lambda + API Gateway |
| **Event-driven** | Reacción a eventos, no polling | EventBridge, SQS, SNS |
| **Fan-out** | Un evento → múltiples consumidores | SNS → varias SQS/Lambda |
| **Orchestration** | Un coordinador controla el flujo | Step Functions |
| **Choreography** | Cada servicio reacciona sin coordinador central | EventBridge + Lambda |

| Concepto | Stateful | Stateless |
|----------|----------|-----------|
| Datos de sesión | En servidor/memoria | En DynamoDB, ElastiCache, cliente |
| Escalado | Más complejo | Horizontal fácil |
| Ejemplo | Sesión en EC2 | Lambda, API Gateway |

| Acoplamiento | Descripción |
|--------------|-------------|
| **Tight (fuerte)** | Dependencia directa; fallo en uno afecta a todos |
| **Loose (débil)** | Comunicación por colas/eventos; resiliente |

| Comunicación | Cuándo |
|--------------|--------|
| **Síncrona** | Respuesta inmediata requerida (API REST) |
| **Asíncrona** | Procesamiento en background (SQS, SNS) |

### 1.2 AWS Lambda

**Configuración clave:**

| Parámetro | Efecto |
|-----------|--------|
| **Memory** | Más memoria = más CPU proporcional |
| **Timeout** | Máx. 15 min (900 s) |
| **Concurrency** | Límite de ejecuciones simultáneas (reservada vs provisionada) |
| **Runtime** | Node.js, Python, Java, Go, .NET, etc. |
| **Handler** | `archivo.funcion` (ej. `index.handler`) |
| **Layers** | Código/librerías compartidas entre funciones |
| **Environment variables** | Config sin hardcodear; cifrar sensibles con KMS |
| **Destinations** | Enviar resultado o error a SQS/SNS/EventBridge/Lambda |
| **DLQ** | Cola para eventos que fallan tras reintentos |

**Acceso a VPC:** Lambda en VPC necesita subnets privadas + security groups; puede aumentar cold start (ENI).

**Manejo de errores:**

```python
# Reintentos automáticos de Lambda (invocación asíncrona): 0, 1 o 2
# Para errores persistentes → Dead Letter Queue (SQS o SNS)

import json

def handler(event, context):
    try:
        # procesar evento
        return {"statusCode": 200, "body": json.dumps("ok")}
    except Exception as e:
        # loguear y dejar que Lambda reintente o envíe a DLQ
        print(f"Error: {e}")
        raise
```

**Triggers comunes:** API Gateway, S3, DynamoDB Streams, SQS, SNS, EventBridge, Kinesis.

### 1.3 API Gateway

| Tipo | Uso |
|------|-----|
| **REST API** | APIs REST clásicas, más opciones de configuración |
| **HTTP API** | Más barato y simple, menor latencia |
| **WebSocket** | Conexiones bidireccionales en tiempo real |

**Conceptos:**

- **Stages** (`dev`, `prod`): entornos con URL distinta (`/dev`, `/prod`)
- **Stage variables:** config por entorno (ej. URL de Lambda backend)
- **Request/response transformations:** mapping templates (VTL)
- **Authorizers:** IAM, Cognito, Lambda authorizer
- **Throttling:** rate limit y burst
- **Caching:** reducir llamadas al backend

### 1.4 Mensajería: SQS y SNS

| | **SQS** | **SNS** |
|--|---------|---------|
| Modelo | Cola (pull) | Pub/Sub (push) |
| Consumidores | 1 por mensaje (standard) o grupo (FIFO) | Múltiples suscriptores |
| Orden | FIFO garantiza orden | Standard: sin orden garantizado |
| Duplicados | FIFO: exactly-once | At-least-once |
| Retención | Hasta 14 días | Sin persistencia (entrega inmediata) |

**Patrones:**

```
Fan-out: SNS → SQS₁, SQS₂, Lambda
Worker: API → SQS → Lambda (desacoplar carga)
DLQ: SQS principal → mensajes fallidos → DLQ
```

**SQS visibility timeout:** tiempo que el mensaje está oculto mientras se procesa. Debe ser > tiempo de procesamiento.

### 1.5 EventBridge y Step Functions

- **EventBridge:** bus de eventos; reglas que enrutan eventos a targets (Lambda, SQS, etc.)
- **Step Functions:** orquestación visual de workflows; estados secuenciales, paralelos, choice, retry

### 1.6 DynamoDB

| Concepto | Detalle |
|----------|---------|
| **Partition key** | Obligatoria; determina partición física |
| **Sort key** | Opcional; ordena items dentro de partición |
| **GSI / LSI** | Índices secundarios para otros patrones de acceso |
| **Query** | Busca por clave (eficiente) |
| **Scan** | Lee toda la tabla (costoso, evitar en producción) |
| **Consistencia** | Eventual (default) o fuerte (lectura tras escritura) |
| **TTL** | Expiración automática de items |
| **Streams** | Cambios en tiempo real → Lambda |
| **DAX** | Caché en memoria para lecturas microsegundo |

**Hot partition:** partition key de baja cardinalidad → desbalanceo. Usar claves de alta cardinalidad o composite keys.

```python
import boto3

dynamodb = boto3.resource('dynamodb')
table = dynamodb.Table('Orders')

# Query (eficiente) — por partition key
response = table.query(
    KeyConditionExpression=Key('userId').eq('user-123')
)

# Scan (evitar en producción)
response = table.scan(FilterExpression=Attr('status').eq('PENDING'))
```

### 1.7 Otros almacenes de datos

| Servicio | Uso en desarrollo |
|----------|-------------------|
| **S3** | Objetos, artefactos de despliegue, static hosting |
| **RDS / Aurora** | SQL relacional |
| **ElastiCache** | Caché Redis/Memcached |
| **OpenSearch** | Búsqueda full-text y logs |

### 1.8 SDK y APIs

```python
import boto3

# Cliente de bajo nivel (llamadas API directas)
s3 = boto3.client('s3')
s3.put_object(Bucket='my-bucket', Key='file.txt', Body=b'data')

# Resource de alto nivel (orientado a objetos)
dynamodb = boto3.resource('dynamodb')
table = dynamodb.Table('MyTable')
```

**Credenciales (orden de búsqueda del SDK):** variables de entorno → archivo `~/.aws/credentials` → IAM role (en EC2/Lambda).

### 1.9 Código resiliente

- **Retry con backoff exponencial** para errores transitorios
- **Circuit breaker** para servicios de terceros caídos
- **Idempotencia** en procesamiento de mensajes SQS

### 1.10 Amazon Q Developer

Asistente de IA para generar código, tests y explicar servicios AWS. Aparece en el examen DVA-C02 v2.1.

---

## 2. Seguridad (26%)

### 2.1 IAM para desarrolladores

| Concepto | Uso |
|----------|-----|
| **IAM User** | Identidad humana (no ideal para apps) |
| **IAM Role** | Identidad temporal para servicios/apps |
| **Policy** | JSON con Allow/Deny sobre recursos |
| **AssumeRole** | Obtener credenciales temporales vía STS |
| **Least privilege** | Solo permisos mínimos necesarios |

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["dynamodb:GetItem", "dynamodb:PutItem"],
    "Resource": "arn:aws:dynamodb:us-east-1:123456789:table/Orders"
  }]
}
```

**En Lambda:** asignar execution role con permisos para los servicios que la función usa.

### 2.2 Amazon Cognito

| Componente | Función |
|------------|---------|
| **User Pools** | Directorio de usuarios, registro, login, JWT |
| **Identity Pools** | Credenciales AWS temporales para usuarios autenticados/anónimos |
| **Federated identity** | Login con Google, Facebook, SAML, OIDC |

**Flujo típico:** Usuario → Cognito User Pool → JWT → API Gateway Authorizer → Lambda.

### 2.3 Cifrado

| Tipo | Descripción | Servicio |
|------|-------------|----------|
| **En tránsito** | TLS/HTTPS | API Gateway, ALB, SDK |
| **En reposo** | Datos almacenados cifrados | S3 SSE, DynamoDB encryption, EBS |
| **Client-side** | Cifras antes de subir | Tu código + KMS |
| **Server-side** | AWS cifra al recibir | S3 SSE-S3, SSE-KMS, SSE-C |

**KMS:** gestión de claves; CMK (customer master key); rotación automática anual.

### 2.4 Datos sensibles

| Servicio | Uso |
|----------|-----|
| **Secrets Manager** | Secretos con rotación automática |
| **Systems Manager Parameter Store** | Config y secretos (Standard gratis, Advanced con cifrado KMS) |
| **KMS** | Cifrar env vars de Lambda, secretos |

**Clasificación:** PII, PHI — enmascarar en logs, no hardcodear en código.

---

## 3. Despliegue (24%)

### 3.1 AWS SAM (Serverless Application Model)

Extensión de CloudFormation para serverless.

```yaml
# template.yaml
AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31

Resources:
  GetOrdersFunction:
    Type: AWS::Serverless::Function
    Properties:
      Handler: app.handler
      Runtime: python3.12
      Events:
        Api:
          Type: Api
          Properties:
            Path: /orders
            Method: get
```

**Comandos SAM:**

```bash
sam build                    # Compilar
sam local invoke             # Probar Lambda localmente
sam local start-api          # API local
sam deploy --guided          # Desplegar (primera vez)
sam deploy                   # Despliegues siguientes
```

### 3.2 CloudFormation

- **Stack:** conjunto de recursos definidos en template YAML/JSON
- **Change set:** preview de cambios antes de aplicar
- **Drift detection:** detectar recursos modificados fuera de CFN
- **Rollback:** automático si el stack falla al crear/actualizar

### 3.3 CI/CD

```
CodeCommit/GitHub → CodePipeline → CodeBuild (build/test) → CodeDeploy → Lambda/ECS/EB
```

| Servicio | Función |
|----------|---------|
| **CodeCommit** | Repositorio Git |
| **CodeBuild** | Compilar y testear |
| **CodeDeploy** | Desplegar a destinos |
| **CodePipeline** | Orquestar el pipeline |
| **CodeArtifact** | Repositorio de paquetes (npm, pip, maven) |

### 3.4 Estrategias de despliegue

| Estrategia | Descripción |
|------------|-------------|
| **All at once** | Reemplaza todo de golpe (riesgo alto) |
| **Rolling** | Actualiza en lotes |
| **Blue/Green** | Dos entornos; switch de tráfico instantáneo |
| **Canary** | Porcentaje pequeño de tráfico al nuevo, luego incrementa |
| **Lambda aliases** | `prod` → versión 5, `beta` → versión 6 |
| **Lambda weighted aliases** | 90% v5 + 10% v6 (canary) |

### 3.5 Entornos y configuración

- **API Gateway stages:** `dev`, `staging`, `prod`
- **Lambda aliases + versions:** inmutables por versión
- **AWS AppConfig:** feature flags y config dinámica sin redesplegar
- **Amplify branches:** entornos por rama Git

### 3.6 Elastic Beanstalk

PaaS para desplegar apps web sin gestionar infra. Soporta Node, Python, Java, Docker, etc.

### 3.7 Contenedores (conocer conceptos)

- **ECR:** registro de imágenes Docker
- **ECS / EKS:** orquestación de contenedores
- Despliegue con tags de imagen por entorno

---

## 4. Troubleshooting y optimización (18%)

### 4.1 CloudWatch

| Recurso | Uso |
|---------|-----|
| **Metrics** | CPU, invocaciones Lambda, errores, latencia |
| **Logs** | Log groups por Lambda, API Gateway |
| **Alarms** | Notificar SNS cuando métrica supera umbral |
| **Dashboards** | Vista consolidada |
| **Insights / Logs Insights** | Consultas sobre logs |
| **EMF** | Embedded Metric Format — métricas custom desde código |

```python
# Structured logging
import json
import logging
logger = logging.getLogger()
logger.setLevel(logging.INFO)

def handler(event, context):
    logger.info(json.dumps({
        "event": "order_processed",
        "orderId": event.get("orderId"),
        "userId": event.get("userId")
    }))
```

### 4.2 AWS X-Ray

Trazas distribuidas: seguir una request a través de API Gateway → Lambda → DynamoDB.

- **Annotations:** indexables para filtrar (userId, orderId)
- **Metadata:** datos no indexables
- Activar en Lambda, API Gateway, SDK con `xray_recorder`

### 4.3 Root cause analysis

1. Revisar **métricas** (error rate, throttling, duration)
2. Buscar en **logs** (CloudWatch Logs Insights)
3. Analizar **trazas** (X-Ray service map)
4. Revisar **deployment logs** (CodeDeploy, CloudFormation events)

### 4.4 Optimización

| Área | Técnica |
|------|---------|
| **Lambda cold start** | Provisioned concurrency, menos dependencias, runtimes más nuevos |
| **Lambda memory** | Power tuning: más memoria puede reducir costo total si baja duration |
| **DynamoDB** | On-demand vs provisioned; DAX para lecturas hot |
| **API Gateway** | Habilitar caching |
| **S3** | CloudFront para contenido estático |
| **SNS/SQS** | Filter policies en SNS para enviar solo mensajes relevantes |
| **Concurrencia Lambda** | Reserved concurrency para garantizar capacidad; limitar para proteger downstream |

---

## Servicios en scope (resumen)

Ver lista completa en [servicios-referencia.md](./servicios-referencia.md).

**Core del examen:** Lambda, API Gateway, DynamoDB, S3, SQS, SNS, IAM, Cognito, KMS, CloudFormation, SAM, CodePipeline, CloudWatch, X-Ray, EventBridge, Step Functions.

**Fuera de scope:** Polly, Rekognition, QuickSight, Copilot, CodeGuru, DMS, Device Farm.

---

## Preguntas tipo examen — trampas frecuentes

| Escenario | Respuesta típica |
|-----------|------------------|
| Procesar uploads S3 sin polling | **S3 event notification → Lambda** |
| Desacoplar microservicios | **SQS** o **EventBridge** |
| Notificar múltiples sistemas de un evento | **SNS fan-out** |
| Credenciales en Lambda para DynamoDB | **IAM Role** (no access keys) |
| Login de usuarios en app móvil | **Cognito User Pools** |
| Secretos con rotación automática | **Secrets Manager** |
| Config no sensible, gratis | **Parameter Store (Standard)** |
| Desplegar serverless con IaC | **SAM** o **CloudFormation** |
| Canary deployment en Lambda | **Aliases con weighted routing** |
| Mensaje procesado 2 veces | Diseñar **idempotencia** (SQS at-least-once) |
| Latencia alta en lecturas DynamoDB | **DAX** o **ElastiCache** |
| Trazar request entre servicios | **X-Ray** |
| Feature flags sin redeploy | **AppConfig** |
| Test local de Lambda | **sam local invoke** |

---

## Checklist pre-examen

- [ ] Escribo handlers Lambda con manejo de errores y DLQ
- [ ] Diferencio SQS standard vs FIFO, visibility timeout
- [ ] Configuro API Gateway stages, authorizers y throttling
- [ ] Diseño partition keys DynamoDB y uso Query vs Scan
- [ ] Asigno IAM roles a Lambda (least privilege)
- [ ] Configuro Cognito User Pools + API Gateway authorizer
- [ ] Cifro datos en reposo (KMS) y en tránsito (HTTPS)
- [ ] Uso Secrets Manager / Parameter Store para secretos
- [ ] Despliego con SAM: build, local invoke, deploy
- [ ] Configuro CodePipeline para CI/CD
- [ ] Aplico blue/green y canary con Lambda aliases
- [ ] Consulto CloudWatch Logs Insights y creo alarmas
- [ ] Activo X-Ray y uso structured logging
- [ ] Optimizo concurrencia y memoria Lambda
