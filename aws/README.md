# AWS — Guías de Certificación

Material de estudio para dos certificaciones AWS complementarias.

| Certificación | Código | Nivel | Archivo |
|---------------|--------|-------|---------|
| **AWS Certified AI Practitioner** | AIF-C01 | Foundational | [ai-practitioner.md](./ai-practitioner.md) |
| **AWS Certified Developer – Associate** | DVA-C02 | Associate | [developer-associate.md](./developer-associate.md) |

**Referencia rápida de servicios:** [servicios-referencia.md](./servicios-referencia.md)  
**Servicios y relaciones (tipo examen):** [servicios-relaciones.md](./servicios-relaciones.md)

---

## ¿Por qué estas dos juntas?

| Aspecto | AI Practitioner | Developer Associate |
|---------|-----------------|---------------------|
| Enfoque | Conceptos de IA/ML/GenAI y cuándo usar cada servicio | Código, despliegue, seguridad y depuración en AWS |
| Nivel técnico | Conceptual — no se programa en el examen | Hands-on — Lambda, SDK, CI/CD, DynamoDB |
| Peso GenAI | ~52% del examen (dominios 2 y 3) | Fuera de alcance (ML/GenAI no entra) |
| Prerrequisito sugerido | Hasta 6 meses de exposición a IA en AWS | 1+ año desarrollando en AWS |

La AI Practitioner te da el vocabulario y el criterio para elegir servicios de IA. La Developer Associate te enseña a construir y operar aplicaciones serverless y event-driven — la base técnica que muchas soluciones de IA despliegan detrás de Bedrock o SageMaker.

---

## Datos del examen

| | AI Practitioner (AIF-C01) | Developer Associate (DVA-C02) |
|--|-------------------------|-------------------------------|
| Preguntas | 65 (50 puntuadas + 15 no puntuadas) | 65 (50 puntuadas + 15 no puntuadas) |
| Duración | 90 min | 130 min |
| Puntuación mínima | 700 / 1000 | 720 / 1000 |
| Formato | Opción múltiple, múltiple respuesta, ordenar, emparejar | Opción múltiple, múltiple respuesta |
| Validez | 3 años | 3 años |
| Costo | ~$100 USD | ~$150 USD |

> Ambos usan **puntuación compensatoria**: no necesitas aprobar cada dominio por separado, solo el examen global.

---

## Plan de estudio sugerido (8 semanas)

### Semanas 1–3: AI Practitioner (prioridad GenAI)

| Semana | Dominio | Peso | Acción |
|--------|---------|------|--------|
| 1 | Fundamentos de IA y ML | 20% | Glosario, tipos de aprendizaje, ciclo de vida ML, servicios pre-entrenados |
| 2 | Fundamentos de GenAI + Aplicaciones de FMs | 24% + 28% | Bedrock, tokens, embeddings, RAG, prompt engineering, fine-tuning |
| 3 | IA responsable + Seguridad/Gobernanza | 14% + 14% | Guardrails, Clarify, bias, IAM, compliance |

### Semanas 4–8: Developer Associate

| Semana | Dominio | Peso | Acción |
|--------|---------|------|--------|
| 4 | Desarrollo con servicios AWS | 32% | Lambda, DynamoDB, API Gateway, SQS/SNS, EventBridge |
| 5 | Seguridad | 26% | IAM roles, Cognito, KMS, Secrets Manager |
| 6 | Despliegue | 24% | SAM, CloudFormation, CodePipeline, estrategias blue/green |
| 7 | Troubleshooting y optimización | 18% | CloudWatch, X-Ray, métricas, concurrencia Lambda |
| 8 | Repaso cruzado + simulacros | — | Preguntas de ambos exámenes, repasar servicios en scope |

---

## Recursos oficiales

- [Guía del examen AIF-C01](https://docs.aws.amazon.com/aws-certification/latest/ai-practitioner-01/ai-practitioner-01.html)
- [Guía del examen DVA-C02](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-02/developer-associate-02.html)
- [AWS Skill Builder](https://skillbuilder.aws/) — rutas de aprendizaje gratuitas
- [AWS Free Tier](https://aws.amazon.com/free/) — práctica con Lambda, DynamoDB, S3

---

## Orden recomendado

1. **Si eres nuevo en AWS:** Cloud Practitioner (CLF-C02) primero, o al menos repasar IAM, S3, Lambda y el modelo de responsabilidad compartida.
2. **Si ya desarrollas en AWS:** Developer Associate primero, luego AI Practitioner (GenAI será más fácil con contexto de despliegue).
3. **Si tu objetivo es IA/ML:** AI Practitioner primero; Developer Associate después si vas a implementar las soluciones.
