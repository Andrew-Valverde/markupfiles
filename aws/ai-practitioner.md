# Guía de Estudio — AWS Certified AI Practitioner (AIF-C01)

Certificación **foundational** sobre conceptos de IA, ML y GenAI en AWS. No requiere programar modelos; sí elegir el servicio y enfoque correcto.

**Examen:** 65 preguntas · 90 min · aprobar con **700/1000**

---

## Resumen de dominios

| # | Dominio | Peso |
|---|---------|------|
| 1 | Fundamentos de IA y ML | 20% |
| 2 | Fundamentos de GenAI | 24% |
| 3 | Aplicaciones de Foundation Models | 28% |
| 4 | Directrices de IA responsable | 14% |
| 5 | Seguridad, cumplimiento y gobernanza | 14% |

> Los dominios 2 y 3 suman **más del 50%** del examen. Prioriza Bedrock, prompt engineering y RAG.

---

## 1. Fundamentos de IA y ML (20%)

### 1.1 Conceptos y terminología

| Término | Definición breve |
|---------|------------------|
| **AI** | Sistemas que imitan capacidades humanas (razonamiento, percepción, lenguaje) |
| **ML** | Subconjunto de IA: aprende patrones desde datos sin reglas explícitas |
| **Deep Learning** | ML con redes neuronales profundas (muchas capas) |
| **GenAI** | Genera contenido nuevo (texto, imagen, código) a partir de modelos entrenados |
| **Agentic AI** | Agentes autónomos que planifican, usan herramientas y ejecutan tareas en varios pasos |
| **FM (Foundation Model)** | Modelo grande pre-entrenado adaptable (LLM, modelos multimodales) |
| **LLM** | Modelo de lenguaje grande entrenado con vastos corpus de texto |
| **Inferencia** | Usar un modelo entrenado para obtener predicciones o generar salida |
| **Entrenamiento** | Ajustar pesos del modelo con datos |

### Tipos de aprendizaje

| Tipo | Datos | Objetivo | Ejemplo |
|------|-------|----------|---------|
| **Supervisado** | Etiquetados | Predecir etiqueta conocida | Clasificación, regresión |
| **No supervisado** | Sin etiquetas | Encontrar estructura | Clustering, reducción dimensional |
| **Por refuerzo** | Recompensas/penalizaciones | Maximizar recompensa acumulada | Juegos, robots, optimización |

### Tipos de inferencia

| Tipo | Cuándo usarlo |
|------|---------------|
| **Batch** | Grandes volúmenes, sin latencia estricta (procesamiento nocturno) |
| **Real-time / síncrona** | Respuesta inmediata (chatbots, APIs) |
| **Asíncrona** | Cola de trabajos, resultados diferidos |
| **Serverless** | Sin gestionar infraestructura (Lambda, Bedrock serverless) |

### Tipos de datos

- **Estructurados:** tablas (CSV, SQL)
- **No estructurados:** texto, imágenes, audio, video
- **Etiquetados vs no etiquetados:** con o sin clase/respuesta conocida
- **Series temporales:** datos ordenados en el tiempo

### Técnicas ML clásicas vs Foundation Models

| Situación | Preferir |
|-----------|----------|
| Datos tabulares, alta explicabilidad, regulación estricta | ML tradicional (SageMaker, regresión, árboles) |
| Lenguaje natural, generación de contenido, tareas abiertas | Foundation Models (Bedrock, JumpStart) |
| Necesitas resultado determinista exacto | Reglas/lógica, no predicción probabilística |
| Escalar decisión humana repetitiva | ML/GenAI según el caso |

### 1.2 Casos de uso y servicios AWS pre-entrenados

| Servicio | Función | Caso de uso |
|----------|---------|-------------|
| **Amazon SageMaker AI** | Plataforma completa ML (entrenar, desplegar, monitorear) | Pipelines ML personalizados, MLOps |
| **Amazon Comprehend** | NLP: sentimiento, entidades, PII, clasificación de texto | Análisis de feedback, moderación |
| **Amazon Rekognition** | Visión: objetos, caras, texto en imágenes/video | Seguridad, catálogos visuales |
| **Amazon Textract** | Extraer texto y tablas de documentos escaneados | Facturas, formularios |
| **Amazon Transcribe** | Voz a texto | Subtítulos, transcripciones de llamadas |
| **Amazon Polly** | Texto a voz | IVR, accesibilidad |
| **Amazon Translate** | Traducción automática | Contenido multilingüe |
| **Amazon Lex** | Chatbots conversacionales | Asistentes virtuales |
| **Amazon Kendra** | Búsqueda empresarial inteligente | Knowledge bases internas |
| **Amazon Personalize** | Recomendaciones en tiempo real | E-commerce, streaming |

### 1.3 Ciclo de vida ML / MLOps

```
Recopilar datos → Preprocesar → Entrenar → Evaluar → Desplegar → Monitorear → Re-entrenar
```

| Etapa | Servicios AWS relevantes |
|-------|--------------------------|
| Datos | S3, Glue, SageMaker Data Wrangler |
| Entrenamiento | SageMaker Training, Bedrock fine-tuning |
| Despliegue | SageMaker Endpoints, Bedrock (API gestionada) |
| Monitoreo | SageMaker Model Monitor, CloudWatch |
| Experimentación | SageMaker Experiments, MLflow |

**Métricas de modelo:**

| Métrica | Qué mide |
|---------|----------|
| **Accuracy** | Aciertos totales / total |
| **Precision** | Verdaderos positivos / (VP + FP) — evitar falsas alarmas |
| **Recall** | Verdaderos positivos / (VP + FN) — no perder casos positivos |
| **F1** | Media armónica de precision y recall |

**Métricas de negocio:** ROI, costo por usuario, feedback de clientes, tiempo de desarrollo.

---

## 2. Fundamentos de GenAI (24%)

### Conceptos clave

| Concepto | Descripción |
|----------|-------------|
| **Token** | Unidad mínima de texto que procesa el modelo (palabra, subpalabra o carácter) |
| **Embedding** | Representación vectorial numérica de texto/imagen que captura significado semántico |
| **Context window** | Cantidad máxima de tokens que el modelo puede procesar de una vez |
| **Hallucination** | Salida plausible pero incorrecta o inventada |
| **Temperature** | Controla aleatoriedad: baja = determinista, alta = creativa |
| **Top-p / Top-k** | Limita el espacio de tokens candidatos en cada paso de generación |

### Stack GenAI en AWS

| Servicio | Rol |
|----------|-----|
| **Amazon Bedrock** | Acceso a FMs de terceros (Anthropic, Meta, Amazon, etc.) vía API; RAG, fine-tuning, agentes |
| **Amazon Q** | Asistente GenAI para negocio, desarrollo (Q Developer) y operaciones |
| **SageMaker JumpStart** | Modelos pre-entrenados listos para desplegar o fine-tunar |
| **PartyRock** | Playground sin código para experimentar con GenAI (aprendizaje) |

### Modalidades de Foundation Models

- **Texto:** LLMs (Claude, Llama, Titan)
- **Imagen:** generación y edición (Stable Diffusion, Titan Image)
- **Multimodal:** texto + imagen en un solo modelo

---

## 3. Aplicaciones de Foundation Models (28%)

### 3.1 Selección de modelo

Criterios a evaluar:

- **Costo** (tokens de entrada/salida, fine-tuning, infraestructura)
- **Latencia** (tiempo de respuesta)
- **Modalidad** (texto, imagen, multimodal)
- **Idiomas** soportados
- **Tamaño del modelo** vs calidad
- **Personalización** (¿admite fine-tuning o solo prompting?)
- **Longitud** de entrada/salida
- **Prompt caching** (reutilizar contexto para reducir costo)

### RAG (Retrieval Augmented Generation)

```
Usuario → Consulta → Buscar en base de conocimiento (embeddings) → Contexto relevante + prompt → FM → Respuesta fundamentada
```

| Componente AWS | Función |
|----------------|---------|
| **Bedrock Knowledge Bases** | RAG gestionado: ingesta, chunking, embeddings, búsqueda |
| **OpenSearch Service** | Vector database para embeddings |
| **Aurora / RDS PostgreSQL** | pgvector para almacenar embeddings |
| **Amazon Neptune** | Grafos + búsqueda vectorial |

**Ventaja de RAG vs fine-tuning:** actualizar conocimiento sin re-entrenar el modelo.

### Enfoques de personalización (tradeoffs de costo)

| Enfoque | Costo | Cuándo |
|---------|-------|--------|
| **Prompt engineering / in-context learning** | Bajo | Tareas generales, pocos ejemplos |
| **RAG** | Medio | Conocimiento propio que cambia frecuentemente |
| **Fine-tuning** | Alto | Estilo, dominio o formato específico |
| **Continuous pre-training** | Muy alto | Vocabulario/dominio muy especializado |
| **Distillation** | Medio | Modelo pequeño que imita uno grande |

### 3.2 Prompt engineering

| Técnica | Descripción |
|---------|-------------|
| **Zero-shot** | Instrucción sin ejemplos |
| **One-shot / Few-shot** | Incluir 1 o varios ejemplos en el prompt |
| **Chain-of-thought (CoT)** | Pedir razonamiento paso a paso |
| **Prompt templates** | Plantillas reutilizables con variables |
| **Negative prompts** | Qué evitar en la salida |
| **System prompt** | Rol y reglas del asistente |

**Buenas prácticas:** ser específico y conciso, iterar, usar guardrails, versionar prompts (Bedrock Prompt Management).

**Riesgos:** prompt injection, jailbreaking, data poisoning, exposición de datos sensibles en el contexto.

### 3.3 Fine-tuning

| Método | Descripción |
|--------|-------------|
| **Instruction tuning** | Entrenar con pares instrucción-respuesta |
| **Domain adaptation** | Adaptar a terminología de un sector |
| **Transfer learning** | Reutilizar conocimiento de un modelo base |
| **RLHF** | Refuerzo con feedback humano para alinear salidas |

**Preparación de datos:** curación, gobernanza, tamaño suficiente, etiquetado, representatividad (evitar sesgo).

### 3.4 Evaluación de FMs

| Métrica | Uso |
|---------|-----|
| **BLEU** | Traducción / generación de texto (n-gramas) |
| **ROUGE** | Resúmenes (solapamiento con referencia) |
| **BERTScore** | Similitud semántica con embeddings |
| **LLM-as-a-judge** | Otro LLM evalúa la calidad de la respuesta |

**Enfoques:** benchmarks públicos, evaluación humana (human-in-the-loop), Bedrock Model Evaluation.

**Métricas de negocio:** tasa de completitud de tareas, satisfacción del usuario, costo por interacción.

### Agentes de IA

Agentes que **planifican**, **usan herramientas** (APIs, bases de datos) y **ejecutan** tareas multi-paso.

- **Amazon Bedrock Agents** — orquestación de agentes con acciones y knowledge bases
- **Bedrock AgentCore** — identidad y políticas para agentes

---

## 4. Directrices de IA responsable (14%)

### Pilares de IA responsable

| Pilar | Significado |
|-------|-------------|
| **Fairness / equidad** | Trato justo entre grupos demográficos |
| **Bias / sesgo** | Tendencia sistemática del modelo hacia ciertos resultados |
| **Inclusividad** | Datos y diseño que representen diversidad |
| **Robustez** | Comportamiento estable ante entradas inesperadas |
| **Safety** | Evitar daño a usuarios o sociedad |
| **Veracity** | Veracidad y confiabilidad de las salidas |
| **Transparency** | Entender cómo y por qué el modelo decide |

### Overfitting vs underfitting

| Problema | Síntoma | Causa |
|----------|---------|-------|
| **Overfitting** | Muy bien en entrenamiento, mal en producción | Modelo memoriza ruido |
| **Underfitting** | Mal en entrenamiento y producción | Modelo demasiado simple |

### Herramientas AWS

| Herramienta | Función |
|-------------|---------|
| **Amazon Bedrock Guardrails** | Filtrar contenido dañino, PII, temas restringidos |
| **SageMaker Clarify** | Detectar sesgo en datos y predicciones, explicabilidad |
| **SageMaker Model Monitor** | Monitorear drift y calidad en producción |
| **Amazon A2I** | Revisión humana en el loop para casos de baja confianza |
| **SageMaker Model Cards** | Documentación transparente del modelo (datos, limitaciones, métricas) |

### Riesgos legales de GenAI

- Infracción de propiedad intelectual
- Salidas sesgadas o discriminatorias
- Pérdida de confianza del cliente
- Alucinaciones presentadas como hechos

---

## 5. Seguridad, cumplimiento y gobernanza (14%)

### Seguridad de sistemas de IA

| Área | Práctica / servicio |
|------|---------------------|
| **Identidad** | IAM roles, políticas de mínimo privilegio |
| **Cifrado** | En reposo (KMS) y en tránsito (TLS) |
| **Datos sensibles** | Amazon Macie (descubrir PII en S3) |
| **Red privada** | AWS PrivateLink (tráfico sin internet público) |
| **Prompt injection** | Guardrails, validación de entrada/salida |
| **Data leakage** | No incluir secretos en prompts; filtrar salidas |
| **Auditoría** | CloudTrail (quién llamó a qué API de Bedrock) |
| **Grounding** | RAG + validación de salida + confidence scoring |

### Modelo de responsabilidad compartida (IA)

- **AWS:** infraestructura, servicios gestionados, seguridad del cloud
- **Cliente:** datos, configuración, prompts, fine-tuning, gobernanza de uso

### Gobernanza y compliance

| Servicio | Función |
|----------|---------|
| **AWS Config** | Evaluar conformidad de recursos |
| **AWS CloudTrail** | Registro de llamadas API |
| **AWS Audit Manager** | Auditorías automatizadas |
| **AWS Artifact** | Reportes de compliance (SOC, ISO, etc.) |
| **Amazon Inspector** | Evaluación de vulnerabilidades |

**Estrategias de gobernanza de datos:** ciclo de vida, residencia, retención, logging, observación, políticas de revisión periódica.

---

## Preguntas tipo examen — trampas frecuentes

| Escenario | Respuesta típica correcta |
|-----------|---------------------------|
| Chatbot con documentos internos que cambian | **RAG** (Knowledge Bases), no fine-tuning |
| Análisis de sentimiento en reseñas | **Comprehend** (servicio pre-entrenado) |
| Detectar objetos en imágenes de seguridad | **Rekognition** |
| Traducir sitio web a 10 idiomas | **Translate** |
| Modelo que alucina respuestas factuales | **RAG + grounding**, no solo subir temperature |
| Reducir sesgo en predicciones | **SageMaker Clarify** + datos balanceados |
| Filtrar contenido tóxico en chatbot | **Bedrock Guardrails** |
| Explicar por qué el modelo predijo X | **Clarify** (SHAP, explicabilidad) |
| Costo bajo, tarea general de texto | **Prompt engineering** en Bedrock |
| Dominio médico con terminología propia | **Fine-tuning** o RAG según si el conocimiento cambia |

---

## Fuera de alcance (no estudiar para AIF-C01)

- Desarrollar o codificar algoritmos ML desde cero
- Feature engineering avanzado
- Hyperparameter tuning manual
- Construir pipelines de infraestructura ML
- Análisis matemático profundo de modelos

---

## Checklist pre-examen

- [ ] Diferencio AI, ML, DL, GenAI y agentic AI
- [ ] Sé cuándo usar cada servicio pre-entrenado (Comprehend, Rekognition, etc.)
- [ ] Explico tokens, embeddings, temperature y context window
- [ ] Comparo RAG vs fine-tuning vs prompt engineering
- [ ] Conozco técnicas de prompt (zero-shot, few-shot, CoT)
- [ ] Identifico métricas BLEU, ROUGE, precision, recall, F1
- [ ] Sé qué hace Guardrails, Clarify, Model Monitor y A2I
- [ ] Entiendo sesgo, fairness, overfitting y transparencia
- [ ] Relaciono IAM, KMS, Macie, CloudTrail con seguridad de IA
