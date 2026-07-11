# Database per service no es RDS per service

> Caso real: microservicios y Amazon RDS. Cómo distinguir database per service como patrón lógico de una instancia RDS por servicio como decisión de implementación.

---

## Nueve RDS: anatomía de un debate arquitectónico

Camila entró a la sala con la noticia del mes: la empresa había comprado una cadena y sus servicios web pasaban a nuestra gestión.

Hubo celebración. Hubo cálculos silenciosos sobre a quién le caería el trabajo. Y hubo alguien recordando que Diego se había tomado vacaciones justo antes. Un visionario, dijeron.

Entonces Camila, que ya había estado revisando la arquitectura, soltó tres números:

—Solo diré esto: nueve microservicios, nueve balanceadores y nueve RDS.

—¿Nueve RDS? ¿Por qué no una sola? —preguntó alguien.

La palabra antipatrón apareció casi de inmediato. Y así, sin necesidad de agenda, quedó abierta la discusión arquitectónica del día.

Lo que siguió fueron cuarenta minutos de personas muy capaces discutiendo en paralelo. Todos tenían parte de razón, y ese era exactamente el problema.

## El mismo debate en tres niveles

Antipatrón parecía ofrecer un diagnóstico rápido, pero lo que hizo fue abrir varias conversaciones a la vez.

Unos cuestionaban el patrón database per service. Otros miraban la cantidad de instancias. También aparecieron preocupaciones sobre costo, disponibilidad, mantenimiento y respaldos.

Todos hablaban de la misma arquitectura, pero cada uno evaluaba una decisión distinta:

- **El patrón arquitectónico de persistencia** — cómo se distribuye la propiedad de los datos.
- **La implementación** — cómo se materializa esa separación en AWS.
- **Las consecuencias operativas** — capacidad, monitoreo, mantenimiento, recuperación, disponibilidad y costo.

La propia documentación de AWS refleja esta separación: define el patrón en términos de propiedad de los datos y desacoplamiento entre servicios, ilustra la implementación con distintos motores conviviendo (Aurora, DynamoDB, RDS), y lista las consecuencias en transacciones distribuidas, gestión de múltiples almacenes y requisitos del teorema CAP.

Antes de discutir si nueve instancias eran demasiadas, había que ubicar la pregunta: ¿estábamos evaluando el patrón, la configuración o las consecuencias de operar?

La discusión había comenzado en el patrón.

## 1) Database per service define propiedad

Cuando AWS describe database per service¹, habla de propiedad del dato y desacoplamiento.

Cada microservicio administra su propio almacén de datos. Los demás no acceden directamente a ese almacén — consumen la información mediante la API del servicio dueño o a través de los eventos que publica. La frontera de acceso directo permanece cerrada.

El patrón define quién es dueño de qué.

En este sentido, no está dictando cuántas instancias se necesitan ni tampoco qué motor usar. Es más, admite distintas formas de implementación: una instancia por servicio, N bases dentro de una misma instancia, o incluso tecnologías de almacenamiento diferentes según lo que cada microservicio necesite, lo que llama "almacenamiento políglota".

Lo importante es resguardar la propiedad de los datos, las fronteras de los accesos y la autonomía de cada servicio.

Según la documentación de Amazon RDS², una instancia de DB puede alojar múltiples bases de datos. Esto significa que nueve bases podrían vivir en menos de nueve instancias (o más), dependiendo del motor y de los requisitos de aislamiento, rendimiento, recuperación y disponibilidad.

El patrón vive en el plano lógico. La cantidad de instancias es una decisión de implementación, aunque condicionada por los requisitos de cada servicio.

## 2) "RDS" - más de una decisión

Ahí estaba la ambigüedad que mantuvo la discusión.

Cuando algunos proponían "una sola RDS", pensaban en una instancia de Amazon RDS con varias bases separadas — una por microservicio. Los nueve servicios mantienen su propia base, pero comparten la infraestructura subyacente.

Otros entendían lo mismo como una única base de datos compartida por los nueve servicios (1 instancia = 1 DB).

Las dos cosas suenan igual en una conversación rápida, pero son configuraciones completamente diferentes.

### A) Una instancia, varias bases

Se reduce la cantidad de instancias que hay que dimensionar, monitorear y mantener. A cambio, los servicios comparten capacidad de cómputo, conexiones, ventanas de mantenimiento y alcance de respaldo y recuperación.

La separación lógica entre las bases se conserva — cada microservicio sigue siendo dueño de sus datos — pero el riesgo operativo se concentra en un único punto de fallo.

### B) Una base compartida

La otra interpretación corresponde al patrón shared-database-per-service³: varios microservicios usan una misma base y cada uno mantiene tablas privadas o un esquema propio.

AWS documenta este patrón para escenarios donde separar la persistencia es difícil por las interdependencias existentes. Las consecuencias son concretas:

**En desarrollo:** los cambios de esquema deben ser compatibles con las versiones actuales y anteriores de todos los servicios que comparten la base. Un cambio en un servicio puede requerir coordinación con otros equipos. Esto puede frenar la innovación y el flujo CI/CD.

**En runtime:** las transacciones de un servicio pueden bloquear tablas de otro. La capacidad es un recurso compartido.

AWS también recomienda evitar las hot tables — tablas sobre las que escriben varios microservicios a la vez.

## 3) Tres configuraciones, tres perfiles de riesgo

La conversación contenía tres configuraciones principales. Cada una combina de forma distinta autonomía, costo y riesgo operativo:

| Configuración | Autonomía | Costo infraestructura | Riesgo operativo |
|---|---|---|---|
| Una instancia por servicio | Alta — cada servicio escala, se mantiene y se recupera de forma independiente | Mayor — nueve instancias que dimensionar y operar | Distribuido — un fallo afecta solo a un servicio |
| Menos instancias, varias bases | Media — separación lógica, pero comparten capacidad y ciclo operativo | Menor — menos instancias que gestionar | Compartido parcialmente — un problema de instancia afecta a varios servicios |
| Base compartida | Baja — acoplamiento en desarrollo y runtime | Menor — una sola base | Concentrado — cambios de esquema y transacciones impactan a todos |

## Evaluar antes de etiquetar

"¿Por qué no una sola?" Como toda pregunta en arquitectura, admitía varias respuestas. Cada nivel de la pregunta implica un trade-off diferente.

Aunque quien diseña la arquitectura no sea quien paga la cuenta de AWS ni quien se despierta a las 3 AM cuando falla un restore, sí es quien tiene que pensar en estos escenarios y compensar entre ellos.

Tildar algo de antipatrón sin contexto es tan peligroso como adoptarlo sin criterio. El trabajo del arquitecto es evaluar riesgo, entender los requisitos del negocio y elegir la configuración que mejor los sirva sin bloquear al equipo.

## Referencias

1. Database-per-service pattern — AWS Prescriptive Guidance
2. Amazon RDS DB instances — Amazon RDS User Guide
3. Shared-database-per-service pattern — AWS Prescriptive Guidance
4. AWS Well-Architected Framework

---

**Tags:** #distributed-architecture #data-strategy #amazon-rds #architecture-patterns #microservices
