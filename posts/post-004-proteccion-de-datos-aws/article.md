# Protección de datos proporcional en AWS: clasificar para decidir, decidir para invertir

> La clasificación de datos convierte la protección en una decisión de inversión: más control donde el riesgo lo justifica, menos fricción donde no aporta. Un ciclo de decisiones arquitectónicas — respaldado por AWS Well-Architected — permite mantener esa proporcionalidad vigente durante todo el ciclo de vida del dato.

**Autora:** Gabriela Moya
**Publicado:** [fecha]
**Última modificación:** [fecha]

---
Cuando alguien pregunta "¿nuestros datos están protegidos?", la respuesta suele ser técnica: están cifrados, tienen políticas de acceso, hay backups. Rara vez la respuesta explica por qué cada tipo de dato recibe el nivel de protección que tiene — y si esa protección responde a su riesgo real.

## Cuando todo está cifrado, la decisión real es otra

Amazon S3 cifra automáticamente todos los nuevos objetos desde enero de 2023. Muchos servicios AWS ofrecen cifrado en reposo por defecto. Para la mayoría de los data stores, cifrar ya no es algo que haya que decidir.

Pero hay una pregunta que el cifrado por defecto no responde:

> ¿Puedo explicar, para cada clase de dato en mi sistema, por qué recibe exactamente el nivel de protección que tiene?

Si la respuesta es "todos reciben lo mismo", hay un problema que más cifrado no resuelve. Se invierte de más donde no importa y de menos donde el riesgo es real. Y no existe un criterio gobernable para justificar ninguna de las dos cosas.

Esa pregunta requiere una decisión de diseño. Esa decisión tiene nombre: protección proporcional.

## Proporcionalidad como principio de diseño

Este principio no es una opinión. AWS lo documenta como best practice y su ausencia como anti-pattern.

El Security Pillar del AWS Well-Architected Framework define explícitamente que aplicar el mismo nivel de controles de protección a todos los datos puede llevar a sobreprovisionar controles de seguridad para datos de baja sensibilidad o a protección insuficiente para datos altamente sensibles. [1]

La práctica recomendada es la contraria: alinear controles con la clasificación. AWS documenta que esto permite invertir niveles más altos de control donde se necesitan y, donde se necesitan menos controles, mejorar la accesibilidad y disponibilidad de los datos para el equipo, clientes o usuarios. [1]

El beneficio es doble y vale la pena hacerlo explícito. Reduce exposición en datos sensibles. Y habilita uso legítimo en datos de menor sensibilidad al no restringirlos innecesariamente.

ISO y NIST, citados por AWS, recomiendan que cada nivel de clasificación se asocie con controles proporcionales al nivel de protección designado. [2] El principio es consistente entre frameworks.

## Cinco decisiones que mantienen la proporcionalidad vigente

AWS documenta mejores prácticas de clasificación (SEC07), protección en reposo (SEC08) y protección en tránsito (SEC09) como áreas individuales. La integración de estas prácticas en un ciclo de decisiones es un modelo arquitectónico que construimos a partir de ellas para comunicar que las decisiones se retroalimentan y no terminan con el cifrado.

### 1. Clasificar

La clasificación responde cuatro preguntas: qué datos existen, dónde viven, quién es responsable y qué sensibilidad tienen.

AWS la define como el primer paso del camino de protección de datos y documenta que permite reducir costos al dimensionar los controles según el tipo de dato. [3]

Hay dos dimensiones complementarias:

**Etiquetar el recurso.** Los resource tags declaran sensibilidad como metadata del contenedor. Por ejemplo, un tag `Classification: Confidential` en un bucket S3. Las tag policies de AWS Organizations estandarizan y gobiernan esas etiquetas a escala.

**Descubrir qué hay adentro.** Amazon Macie evalúa de forma recurrente objetos representativos en S3 mediante muestreo, buscando información sensible como PII, credenciales o datos financieros.

Un ejemplo concreto: un bucket etiquetado como `Classification: Internal` podría contener, por error de un pipeline, números de tarjeta de crédito. El tag dice "interno". Macie descubre que el contenido real es sensible. Sin ambas dimensiones, esa brecha pasa inadvertida.

Los tags pueden estar incompletos o desactualizados. Macie solo opera sobre S3 y usa sampling — no inspección exhaustiva. Juntos cubren contexto declarado y contenido verificado. Ninguno reemplaza al otro.

### 2. Definir tratamiento

Con la clasificación definida, la siguiente decisión es determinar qué tratamiento corresponde a cada clase: acceso, aislamiento, estrategia de claves, retención y monitoreo.

**Estrategia de claves.** AWS recomienda utilizar los niveles de clasificación existentes y definir al menos una KMS key por nivel como punto de partida. [4] Por ejemplo: una key para datos Confidential, otra para Internal-Only, otra para Sensitive. La implementación depende de la complejidad de acceso de cada organización — es un criterio de diseño, no una regla rígida.

**Aislamiento.** AWS recomienda separar datos en diferentes cuentas según su nivel de sensibilidad, usando SCPs para restringir servicios y acciones permitidos en cada nivel. [1] Cuentas con datos más sensibles operan con restricciones más estrictas.

**Cifrado como baseline.** Amazon S3 cifra automáticamente todos los nuevos objetos con SSE-S3. No se puede desactivar. [5] El cifrado base existe independientemente de la clasificación. Lo que la clasificación determina es cuándo elevar: un bucket con logs operativos usa SSE-S3 (baseline). Un bucket con datos de salud usa SSE-KMS con una customer managed key y key policy restringida. La diferencia la define la sensibilidad.

**El riesgo de sobreproteger.** AWS advierte que clasificar amplias cantidades de datos al mismo nivel de sensibilidad puede generar gastos innecesarios, impactar operaciones de negocio y limitar el uso legítimo de la información. [2] La proporcionalidad funciona en ambas direcciones: proteger de menos genera exposición; proteger de más genera fricción y costo sin retorno.

### 3. Aplicar controles

Con la clasificación y el tratamiento decididos, los servicios AWS materializan las decisiones: KMS con customer managed keys donde la clasificación lo requiere; AWS managed keys donde el baseline es suficiente. TLS para tránsito. SCPs y separación por cuentas para aislamiento. Los mecanismos operan como implementación de decisiones ya tomadas, no como punto de partida.

### 4. Verificar

La clasificación puede volverse obsoleta. Los controles pueden desviarse. Datos sensibles pueden aparecer donde no corresponde. El ciclo necesita verificación.

Dos mecanismos AWS cumplen funciones complementarias:

**AWS Config** evalúa si la configuración de los recursos cumple reglas predefinidas. Ejemplo: "¿este bucket tiene habilitado el cifrado con la KMS key requerida para su clasificación?" Si no, Config lo marca como no conforme y puede disparar remediación.

**Amazon Macie** evalúa de forma recurrente objetos representativos en S3 y detecta información sensible donde no se espera. Ejemplo: "¿este bucket clasificado como público contiene PII?"

Config aporta evidencia sobre cumplimiento de controles. Macie aporta evidencia sobre presencia de datos sensibles. Uno verifica que la protección exista. El otro verifica que los datos estén donde corresponde.

### 5. Retener o eliminar

La última decisión pregunta si sigue existiendo una razón válida para conservar los datos.

AWS documenta como anti-pattern retener datos más allá de su utilidad y período de retención requerido. Una estrategia de lifecycle bien definida mantiene compliance, mejora seguridad y optimiza costos de almacenamiento. [6]

S3 Lifecycle policies automatizan la transición y expiración de objetos según reglas configurables. Datos temporales expiran. Datos regulados transicionan a storage classes de menor costo durante su retención obligatoria. Datos sin justificación son superficie de exposición y costo sin retorno.

AWS recomienda clasificar lo más cerca posible del punto y momento de ingesta [6] — el ciclo de vida empieza temprano. Y cuando el negocio, la regulación o la arquitectura cambian, esas señales retroalimentan la clasificación. El ciclo no termina.

## Proporcionalidad como decisión arquitectónica

Cada paso del ciclo es una decisión que puede romperse:

- **Protección sin clasificación** → controles uniformes, sin criterio para evaluar si son suficientes o excesivos.
- **Controles sin verificación** → falsa confianza; desviaciones no detectadas mientras los sistemas evolucionan.
- **Retención sin criterio** → datos que ya no deberían existir siguen consumiendo recursos de protección.

La protección proporcional también necesita coordinación cross-equipo. Data/business owners clasifican y definen propósito. Seguridad establece requisitos por nivel. Arquitectura diseña patrones y guardrails. Engineering implementa y opera. Legal valida obligaciones de retención y tratamiento. Una política de clasificación sin ownership definido se queda en un documento. La proporcionalidad necesita responsabilidades claras para convertirse en controles mantenibles.

## AWS como evidencia de las decisiones

Los mecanismos no son la tesis — son la evidencia de que cada decisión se puede materializar:

| Decisión | Pregunta | Mecanismo AWS | Qué demuestra |
|---|---|---|---|
| Clasificar | ¿Qué sensibilidad tienen mis datos? | Resource tags + tag policies | Sensibilidad declarada como metadata gobernable a escala. |
| | ¿Hay datos sensibles donde no se espera? | Amazon Macie | Evidencia basada en contenido real, no solo declaraciones. |
| Definir tratamiento | ¿Qué estrategia de claves corresponde? | KMS keys por clasificación | Separación de claves materializa diferenciación de acceso. |
| | ¿Qué aislamiento necesita cada clase? | Organizations + SCPs | Límites proporcionales: más sensibilidad, más restricción. |
| Aplicar | ¿Cómo materializo cifrado proporcional? | KMS + TLS | Baseline (SSE-S3) + elevación a CMK según clasificación. |
| Verificar | ¿Los controles siguen implementados? | AWS Config rules | Cumplimiento de configuración evaluado contra reglas. |
| | ¿Datos sensibles donde no corresponde? | Amazon Macie (ongoing) | Detección fuera de límites esperados. |
| Retener/eliminar | ¿Cuánto tiempo conservar cada clase? | S3 Lifecycle policies | Transición y expiración proporcional a clasificación. |

## El valor para el negocio

La protección proporcional no busca gastar menos en seguridad. Busca que la inversión responda al riesgo que realmente se quiere gobernar:

| Decisión | Relación causal |
|---|---|
| Clasificar | Conocer sensibilidad → diferenciar tratamientos → evitar decisiones uniformes. |
| Tratamiento proporcional | Más control donde el riesgo lo justifica → menor exposición real. Menos restricción donde no aporta → menor fricción y mayor accesibilidad. |
| Verificar | Detección de desviaciones antes de incidente → menor costo de respuesta. Evidencia de cumplimiento → auditorías más rápidas. |
| Retener/eliminar | Menor superficie de exposición. Menor costo de almacenamiento y protección sin justificación. |

## Cierre

La pregunta con la que empezamos es la misma con la que conviene cerrar:

> ¿Puedo explicar, para cada clase de dato en mi sistema, por qué recibe exactamente el nivel de protección que tiene?

Si la respuesta es "todos reciben lo mismo", la protección genera costo donde no hay riesgo proporcional y deja exposición donde sí lo hay. Si la respuesta es "depende de su clasificación, su riesgo y su ciclo de vida", entonces la protección responde a decisiones. Y las decisiones se pueden gobernar, justificar y mejorar.

Brian Foote y Joseph Yoder lo formularon en 1997 hablando de arquitectura de software. La lógica aplica igual a la protección de datos:

> "If you think good architecture is expensive, try bad architecture."

---

## Glosario

- **Clasificación de datos** — Categorización según sensibilidad y criticidad para determinar controles apropiados.
- **Proporcionalidad** — Principio de aplicar controles cuyo nivel corresponda al riesgo y sensibilidad del dato protegido.
- **Data lifecycle** — Ciclo completo del dato: ingesta, transformación, uso, retención, archival y destrucción.
- **Data ownership** — Responsabilidad definida sobre clasificación, acceso y ciclo de vida de un conjunto de datos.
- **Cifrado en reposo** — Protección de datos persistidos mediante transformación criptográfica.
- **Cifrado en tránsito** — Protección de datos durante transmisión entre sistemas.
- **Resource tags** — Metadata asociada a recursos AWS para gestión, clasificación operativa y gobierno.
- **Discovery de datos sensibles** — Detección automatizada de información sensible dentro del contenido almacenado. En AWS, Amazon Macie opera sobre S3.
- **Evaluación de configuración** — Verificación de que la configuración de recursos cumple con reglas predefinidas. En AWS, AWS Config rules.
- **Alcance regulatorio** — Perímetro de datos, sistemas y procesos sujetos a una regulación específica.

## Referencias

1. AWS. *SEC07-BP02 Apply data protection controls based on data sensitivity* — Well-Architected Security Pillar. https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/sec_data_classification_define_protection.html
2. AWS. *Data Classification Whitepaper — Overview*. https://docs.aws.amazon.com/whitepapers/latest/data-classification/data-classification-overview.html
3. AWS. *SEC07-BP01 Understand your data classification scheme* — Well-Architected Security Pillar. https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/sec_data_classification_identify_data.html
4. AWS. *Encryption — AWS KMS Best Practices* — Prescriptive Guidance. https://docs.aws.amazon.com/prescriptive-guidance/latest/aws-kms-best-practices/data-protection-encryption.html
5. AWS. *Default encryption FAQ* — Amazon S3 User Guide. https://docs.aws.amazon.com/AmazonS3/latest/userguide/default-encryption-faq.html
6. AWS. *SEC07-BP04 Define scalable data lifecycle management* — Well-Architected Security Pillar. https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/sec_data_classification_lifecycle_management.html
7. Foote, B. & Yoder, J. *Big Ball of Mud*. Fourth Conference on Patterns Languages of Programs (PLoP), 1997.

---

**Tags:** #cloud-security #data-protection #well-arch-framework #security-architecture #aws-community-builders

*Las opiniones expresadas en este artículo son las de su autora y pueden no reflejar las de AWS.*
