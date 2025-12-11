# Caso Práctico:  Plataforma Telco 'DataWave Mobile'

## Sección A – Caso práctico para el alumno

**"Plataforma Telco 'DataWave Mobile' – Líneas y planes 100% en la nube"**

---

### 1. Contexto de la empresa

Tú formas parte del equipo de arquitectura de **DataWave Mobile**, una startup Telco 100% digital que nace directamente en la nube. La empresa quiere operar sin ningún tipo de datacenter propio:  todo debe construirse sobre servicios cloud, desde la red hasta las aplicaciones, datos e integraciones.

#### Sector y servicios: 

* DataWave Mobile ofrecerá: 
  * Líneas móviles prepago. 
  * Planes de datos y voz. 
  * Paquetes adicionales de datos (bolsas de gigas, redes sociales ilimitadas, etc.).
  * Recargas digitales de saldo. 

* Cliente objetivo:
  * Personas naturales (consumo masivo).
  * En una segunda etapa, pequeñas empresas con pocas líneas.

#### Canales digitales principales:

* **Aplicación móvil** para clientes finales (iOS/Android).
* **Portal web** público para registro, consulta de información y autoservicio básico.
* **APIs hacia partners externos**, principalmente: 
  * Un **agregador de recargas digitales**. 
  * Potenciales marketplaces o billeteras digitales que quieran vender recargas y paquetes de datos de DataWave.

#### Plan de crecimiento:

* Primera etapa: operación en un solo país, con enfoque 100% digital.
* Dentro de 12–18 meses: 
  * Posible expansión a un segundo país de la región.
  * Incorporación de nuevos tipos de planes y paquetes (roaming, packs corporativos simples).
* La arquitectura debe contemplar esta posible expansión sin rediseñar todo desde cero.

#### Restricciones clave:

* No existe infraestructura on-premise. 
* No se permite depender de un datacenter propio ni de servidores físicos.
* Cualquier integración con terceros será mediante: 
  * APIs expuestas en internet. 
  * Integraciones con servicios SaaS y APIs de partners.
* La solución debe ser **cloud-native** y aprovechar servicios administrados y modelos basados en eventos y autoservicio.

---

### 2. Alcance funcional del caso

El objetivo es diseñar una arquitectura cloud completa (infraestructura + aplicaciones + datos) para un conjunto **acotado** de capacidades de negocio, pero suficiente para recorrer todas las capas de la solución. 

Debes enfocarte en 4 bloques funcionales principales:

---

#### 2.1 Onboarding digital de clientes

Los clientes podrán registrarse desde:

* La **app móvil**. 
* El **portal web público**. 

El flujo mínimo de onboarding debe incluir:

##### 1. Registro de cuenta:

* Captura de datos: 
  * Nombre completo.
  * Tipo y número de documento de identidad.
  * Número de contacto (puede ser un número temporal).
  * Dirección (al menos distrito/ciudad).
  * Correo electrónico.
* Validación básica de formato y coherencia. 

##### 2. Validación de identidad mediante uno o más servicios externos:

* Por ejemplo: 
  * Verificación de documento en una API de un proveedor de validación de identidad.
  * Verificación de número móvil mediante código de verificación (OTP) por mensaje de texto u otro canal digital.
* Este proceso debe considerarse como una integración con servicios externos, a través de APIs. 

##### 3. Creación de la "cuenta principal" del cliente:

* Asignación de: 
  * Una línea móvil (número).
  * Un plan inicial (por ejemplo, plan prepago con un paquete de datos base).
* Registro del estado de la línea: 
  * Activa. 
  * En revisión.
  * Bloqueada por riesgo (si aplica).

##### 4. Almacenamiento de documentación de onboarding (opcional pero recomendado):

* Archivos como:
  * Foto del documento de identidad.
  * Capturas de pantalla de aceptación de términos y condiciones.
  * Comprobantes de primera recarga o pago. 

Tu diseño debe contemplar dónde se almacenan estos documentos y cómo se referencian desde los registros del cliente.

---

#### 2.2 Operaciones básicas sobre la línea y el plan

Una vez que el cliente tiene su línea, DataWave Mobile necesita ofrecer operaciones básicas desde la app y el portal web:

##### 1. Consulta de estado: 

* Ver si la línea está: 
  * Activa. 
  * Bloqueada. 
  * En revisión. 
* Ver el **plan actual** (nombre del plan, datos incluidos, minutos, vigencia).

##### 2. Consulta de "movimientos" recientes:

* Recargas realizadas (monto, fecha, canal).
* Consumo de datos (bloques agregados, consumo total aproximado).
* Cambios de plan recientes.

##### 3. Operaciones de recarga y paquetes:

* Registrar recargas de saldo realizadas: 
  * Desde la app/portal. 
  * Desde partners externos (ver siguiente sección).
* Compra de **paquetes adicionales de datos**:
  * Por ejemplo, "Paquete 5 GB por 7 días". 
  * Debe actualizar el estado del cliente y estar registrado como operación. 

##### 4. Operación de cambio simple adicional: 

Elige e incluye al menos una operación más, por ejemplo:

* Cambio de plan (de "Plan Básico" a "Plan Plus").
* Pausa temporal de la línea (suspender por viaje).
* Activación/desactivación de roaming. 

No se requiere un motor de reglas complejo, pero sí debes considerar cómo se registran estas operaciones y cómo se mantiene la consistencia entre los datos del cliente, la línea y el plan.

---

#### 2.3 Integración con un partner externo vía API

DataWave firmó un acuerdo con un **agregador de recargas digitales** que ya trabaja con otras Telcos.  Este partner desea integrarse a DataWave para: 

* Ofrecer recargas y paquetes de datos de DataWave en: 
  * Su propia app. 
  * Otros canales asociados (por ejemplo, billeteras digitales o marketplaces).

La integración se hará mediante una **API expuesta por DataWave Mobile**, donde el partner enviará solicitudes de recarga o compra de paquetes. 

Tu diseño debe contemplar:

##### 1. Exposición de una API segura hacia internet para el partner. 

##### 2. Validaciones mínimas al recibir una solicitud: 

* Verificar que la línea existe. 
* Verificar que la línea está activa (no bloqueada por fraude, por ejemplo).
* Verificar que el país/segmento de la línea permite el tipo de recarga/paquete solicitado. 

##### 3. Registro de la recarga o paquete:

* Registrar la operación en los sistemas de DataWave. 
* Actualizar el saldo o los beneficios del cliente. 

##### 4. Confirmación al partner:

* Confirmación sincrónica (respuesta inmediata de éxito/error).
* Opcionalmente, envío de una notificación asíncrona a otros módulos internos (por ejemplo, auditoría o riesgo).

Queda a tu criterio si consideras necesarias medidas adicionales, como:

* Límite de frecuencia de recargas.
* Detección simple de patrones sospechosos (muchas recargas en poco tiempo, etc.), siempre que no compliques en exceso el caso. 

---

#### 2.4 Portal interno de operaciones / soporte / riesgo

DataWave necesita un **portal interno simple** para que el equipo de backoffice pueda:

##### 1. Visualizar clientes y líneas:

* Lista de clientes con filtros básicos (por documento, número de línea, estado).
* Detalle del cliente y sus líneas.
* Estado de la línea (activa, bloqueada, en revisión).

##### 2. Ver historial de operaciones:

* Recargas. 
* Cambios de plan. 
* Pausas/activaciones de línea. 
* Bloqueos y desbloqueos.

##### 3. Ejecutar acciones administrativas simples:

* Bloquear/desbloquear línea.
* Marcar línea "en revisión" por posible fraude.
* Revertir una recarga reciente (por ejemplo, en caso de error del partner).
* Forzar la activación de un paquete por compensación comercial.

Este portal interno es de **uso exclusivo de personal de la empresa**, por lo que debe estar protegido a nivel de red y autenticación.  No debe ser accesible directamente desde internet sin controles adicionales.

---

### 3. Requisitos no funcionales

Tu diseño arquitectónico debe abordar explícitamente los siguientes aspectos:

---

#### 3.1 Alta disponibilidad y resiliencia

* La plataforma debe estar disponible la mayor parte del tiempo, especialmente: 
  * En horarios de mayor tráfico (tardes, fines de semana).
  * Durante campañas masivas de recarga. 

* Debes considerar:
  * Cómo tolerar la caída de instancias individuales de componentes.
  * Si utilizarás o no múltiples zonas de disponibilidad, justificando tu decisión. 
  * Una estrategia básica de recuperación ante desastres: 
    * Por ejemplo, uso de otra región como respaldo, backups periódicos, replicación de datos, etc.

---

#### 3.2 Seguridad y segmentación de red

Debes dividir la arquitectura en capas bien definidas, con segmentación de red entre ellas:

* Capa de **presentación**:
  * Portal web público. 
  * Interfaces para la app móvil. 

* Capa de **servicios de negocio / APIs**:
  * Módulos que gestionan clientes, líneas, planes y recargas. 

* Capa de **datos**:
  * Bases de datos relacionales.
  * Almacenes NoSQL. 

* Capa de **integración y mensajería**:
  * Procesos asíncronos. 
  * Integraciones con servicios externos.

* Capa de **gestión/administración**:
  * Portal interno de operaciones y soporte. 

Considera explícitamente: 

* Separar estas capas en subredes lógicas distintas.
* Asegurar que las bases de datos no sean accesibles directamente desde internet. 
* Definir cómo accede el personal interno a los entornos administrativos: 
  * Desde dónde se conectan.
  * Qué restricciones de red o controles aplican.
* Incluir algún tipo de componente central de inspección de tráfico (por ejemplo, un firewall o equivalente).
* Definir el uso de nombres de dominio: 
  * Dominio público para portales y APIs externas.
  * Si corresponde, dominios internos para servicios no expuestos a internet.

---

#### 3.3 Gobernanza, organización y entornos

DataWave quiere, desde el inicio, evitar el "desorden" típico de cuentas y recursos.  Tu propuesta debe incluir:

* Separación de **entornos**:
  * Al menos:  Desarrollo, Pruebas, Producción. 

* Uso de una estructura lógica de: 
  * Grupos de administración. 
  * Suscripciones.
  * Grupos de recursos.

* Definición de una estrategia básica de **etiquetado (tags)** para:
  * Identificar entorno, aplicación, propietario, centro de costo, etc. 

* Consideraciones de **políticas básicas**:
  * Por ejemplo, limitar la creación de ciertos tipos de recursos.
  * Obligar el uso de tags. 
  * Establecer restricciones geográficas (regiones permitidas).

---

#### 3.4 Escalabilidad y manejo de picos

La empresa espera picos de carga en situaciones como:

* Campañas de recarga "2x1".
* Lanzamiento de nuevos planes con promoción.
* Promociones conjuntas con el partner de recargas.

Tu arquitectura debe: 

* Permitir escalar los componentes críticos expuestos a internet (portales y APIs).
* Considerar el impacto en las bases de datos y proponer mecanismos para: 
  * Reducir latencia.
  * Evitar sobrecarga en componentes centrales.
* Incluir un **mecanismo de caché distribuida** para consultas frecuentes: 
  * Por ejemplo, detalles de plan, catálogo de paquetes, información básica de la línea.

---

#### 3.5 Procesamiento asíncrono y desacoplamiento

No todas las operaciones deben realizarse de manera sincrónica.  Debes incluir en tu diseño el uso de:

* **Mensajería** basada en colas y tópicos para:
  * Procesos diferidos (notificaciones, auditorías, generación de comprobantes).
  * Comunicación entre servicios de negocio.

* **Patrones de publicación/suscripción** para eventos clave, por ejemplo:
  * "RecargaExitosa". 
  * "LineaBloqueada".
  * "CambioPlanRealizado". 

Ejemplos de procesos asíncronos: 

* Envío de notificación al cliente (correo, mensaje) después de una recarga.
* Registro de eventos de auditoría.
* Procesos de conciliación nocturna de recargas.

---

#### 3.6 Datos y almacenamiento

Debes diseñar una capa de datos que contemple:

* **Base de datos relacional** para: 
  * Clientes.
  * Líneas.
  * Planes. 
  * Operaciones de recarga, cambios de plan, bloqueos/desbloqueos.

* **Almacén NoSQL** para:
  * Eventos de uso.
  * Telemetría o trazas funcionales.
  * Datos semiestructurados que no encajen bien en el modelo relacional.

* **Almacenamiento de objetos** para:
  * Documentos de onboarding (fotos de documentos, PDFs, etc.).
  * Comprobantes o vouchers de recarga.
  * Archivos simples generados por procesos batch/event-driven. 

Debes definir las relaciones básicas entre estos elementos y cómo se consumen desde los módulos de negocio.

---

#### 3.7 Procesos event-driven y tareas programadas

Algunos procesos deben dispararse automáticamente con base en:

* La llegada de un mensaje a una cola.
* La publicación de un evento en un tópico.
* La creación/modificación de un archivo u objeto en el almacenamiento. 
* El cumplimiento de un horario (tareas programadas).

Incluye ejemplos como:

* Limpieza diaria de caché o datos temporales.
* Envío automático de resúmenes de operación al final del día.
* Tarea programada para revisar líneas marcadas "en revisión" y generar alertas.

Tu diseño debe favorecer el uso de **procesos event-driven y servicios administrados** frente a soluciones basadas íntegramente en contenedores o máquinas virtuales.

---

#### 3.8 Entrega y publicación hacia internet

Debes definir: 

* El punto o puntos de entrada de tráfico para:
  * Portal web.
  * APIs consumidas por la app móvil.
  * API utilizada por el partner externo. 

* La forma en que: 
  * Proteges las aplicaciones frente a ataques web (por ejemplo, protección a nivel de capa de aplicación).
  * Distribuyes y balanceas el tráfico entrante. 

* Cómo manejarás:
  * Nombres de dominio (por ejemplo, `www.datawavemobile.com`, `api.datawavemobile.com`, `partner-api.datawavemobile. com`).
  * Certificados digitales (al menos conceptualmente).

---

### 4. Entregables requeridos del alumno

Deberás entregar dos vistas principales de la arquitectura:

---

#### a) Arquitectura de Infraestructura (Física / Red)

Debes documentar al menos:

##### 1. Regiones: 
* Región principal. 
* Si contemplas región secundaria para DR, justificando.

##### 2. Zonas de disponibilidad: 
* Indicar si las usarás o no, y por qué. 

##### 3. Estructura de gobernanza:
* Grupos de administración (si los utilizas).
* Suscripciones (por entorno, dominio u otra lógica).

##### 4. Grupos de recursos:
* Cómo los organizas (por dominio funcional, por capa, por entorno, etc.).

##### 5. Red virtual y subredes:
* Subred para frontends (portales, endpoints externos).
* Subred para servicios de negocio/APIs.
* Subred para datos.
* Subred para integración/mensajería. 
* Subred para administración/gestión.

##### 6. Seguridad de red:
* Reglas de seguridad entre subredes.
* Algún componente central de filtrado/inspección (firewall o equivalente).

##### 7. Conectividad con terceros:
* Tráfico hacia/desde internet.
* Si consideras conexiones privadas o túneles con algún partner, debe seguir siendo 100% cloud (nunca hacia un datacenter propio).

##### 8. DNS y entrada de tráfico:
* Dominios públicos. 
* Dominios internos (si aplica).
* Componentes de balanceo y terminación de conexiones externas. 

Puedes representar esta arquitectura mediante diagramas y/o tablas, siempre que quede clara la segmentación y la separación de entornos.

---

#### b) Arquitectura Lógica (Aplicaciones / Solución)

Debes proponer y justificar:

##### 1. Módulos de negocio / microservicios (entre 3 y 5, no más), por ejemplo: 
* Módulo de Onboarding y Gestión de Clientes.
* Módulo de Líneas y Planes.
* Módulo de Recargas y Paquetes.
* Módulo de Operaciones Internas / Soporte / Riesgo.

##### 2. APIs internas y externas:
* APIs utilizadas por la app móvil y el portal web.
* API exclusiva para el partner de recargas. 

##### 3. Dónde se ejecutan los distintos componentes:
* Frontend web. 
* Backend para la app móvil.
* Servicios de negocio. 
* Procesos de backoffice y tareas programadas.

##### 4. Uso de servicios administrados y modelos event-driven como primera opción:
* Procesos que reaccionan a colas, eventos y cambios en almacenamiento. 
* Mínimo uso de contenedores o VMs, solo si lo justificas claramente.

##### 5. Uso de mensajería y desacoplamiento:
* Colas y tópicos para comunicación asíncrona.
* Eventos que disparan flujos internos.

##### 6. Diseño de la capa de datos:
* Modelo conceptual relacional.
* Uso de almacén NoSQL para eventos/telemetría.
* Uso de almacenamiento de objetos para documentos y comprobantes.

##### 7. Caché distribuida:
* Qué datos se cachean (por ejemplo, planes, catálogos, datos estáticos y algunas consultas frecuentes).
* Cómo se invalida o refresca el contenido. 

##### 8. Exposición y protección de endpoints: 
* Cómo proteges las APIs y portales (autenticación, autorización, limitación de tráfico a nivel conceptual).
* Consideraciones de seguridad básicas frente a ataques comunes.

Se espera que acompañes tus diagramas con una breve descripción escrita que explique las decisiones arquitectónicas más importantes. 

---

## Sección B – Guía / Rúbrica para el estudiante (auto-evaluación)

Usa la siguiente checklist para revisar tu solución antes de entregarla. 

### 1. Alineamiento con el caso

- [ ] ¿He cubierto el **onboarding de clientes** adaptado al contexto Telco (registro, validación de identidad, creación de cuenta con línea y plan)?
- [ ] ¿He definido **operaciones básicas sobre la línea/plan principal** (consultas, recargas, paquetes adicionales, al menos una operación extra como cambio de plan o pausa)?
- [ ] ¿He modelado al menos **una integración con un partner externo** vía API (agregador de recargas u otro similar)?
- [ ] ¿He incluido un **portal interno simple** para operaciones/soporte/riesgo (visualizar clientes, historial, bloquear/desbloquear, revertir recargas)?
- [ ] ¿Mi solución se mantiene **100% cloud**, sin datacenter propio ni servidores on-premise?

---

### 2. Infraestructura / Red

- [ ] ¿He definido la(s) **región(es)** donde se desplegará la solución y justificado su elección (latencia, clientes, normativa, etc.)?
- [ ] ¿He indicado si uso o no **zonas de disponibilidad**, y he explicado por qué?
- [ ] ¿He estructurado de forma lógica los **grupos de administración, suscripciones y grupos de recursos** (por entorno y/o dominio funcional)?
- [ ] ¿He diseñado una **red virtual con subredes separadas por capas** (frontend, backend, datos, integración, gestión)?
- [ ] ¿He considerado **DNS** (público y, si aplica, privado) y el **punto de entrada de tráfico** (balanceo, terminación de conexiones externas)?

---

### 3. Seguridad y segmentación

- [ ] ¿He definido **reglas de seguridad entre subredes** que limiten qué puede hablar con qué?
- [ ] ¿He considerado algún **componente central de inspección de tráfico** (firewall o similar) entre internet y mis servicios internos?
- [ ] ¿He evitado **exponer las bases de datos directamente a internet**?
- [ ] ¿He definido cómo se accede de forma segura a los **entornos administrativos** (portal interno, gestión, accesos privilegiados)?

---

### 4. Arquitectura lógica / microservicios

- [ ] ¿He definido entre **3 y 5 módulos de negocio/microservicios** claramente delimitados (clientes/onboarding, líneas/planes, recargas/paquetes, operaciones internas, etc.)?
- [ ] ¿He diseñado **APIs internas y externas** coherentes con los flujos del caso (app móvil, portal web, partner externo)?
- [ ] ¿He priorizado el uso de **servicios serverless/event-driven** como primera opción (funciones, disparadores de eventos, etc.) en vez de depender únicamente de contenedores o VMs?
- [ ] Si he propuesto **contenedores o clusters**, ¿he justificado claramente por qué son necesarios (limitaciones del runtime, librerías especiales, etc.)?

---

### 5. Datos, mensajería y caché

- [ ] ¿He propuesto **bases de datos relacionales** para la información estructurada crítica (clientes, líneas, planes, operaciones)?
- [ ] ¿He considerado algún **almacén NoSQL** para eventos, telemetría o datos semiestructurados? 
- [ ] ¿He incluido **almacenamiento de objetos** para documentos de onboarding, comprobantes o archivos relacionados? 
- [ ] ¿He incorporado **mensajería (colas/tópicos)** para desacoplar procesos, soportar procesamiento asíncrono y publicar eventos como "RecargaExitosa" o "LineaBloqueada"? 
- [ ] ¿He propuesto un mecanismo de **caché distribuida** para reducir latencia y aliviar la carga de las bases de datos en consultas frecuentes?

---

### 6. Gobernanza y costos

- [ ] ¿He separado al menos los entornos **Dev/Test/Prod** usando suscripciones y/o grupos de recursos según convenga?
- [ ] ¿He considerado **políticas básicas** (por ejemplo, restricciones de tipos de recursos, etiquetado obligatorio para control de costos y cumplimiento)?
- [ ] ¿He favorecido el uso de **servicios PaaS/serverless** para reducir complejidad operativa y optimizar costos frente a soluciones basadas principalmente en VMs o clusters complejos?

---

### 7. Errores frecuentes a evitar

Revisa si has caído en alguno de estos errores típicos.  Si la respuesta es "sí" en alguno, considera corregir tu diseño: 

- [ ] He puesto **todo** en una sola subnet y en un único grupo de recursos, sin ninguna separación lógica ni por entorno. 
- [ ] He **expuesto bases de datos directamente a internet** (por ejemplo, con IP pública).
- [ ] No he usado **mensajería ni eventos**, a pesar de que el caso describe procesos asíncronos claros (notificaciones, auditoría, conciliación, etc.).
- [ ] He diseñado conexiones hacia un **"datacenter propio" o infraestructura on-premise**, lo cual rompe la premisa de solución 100% cloud. 
- [ ] He resuelto prácticamente todo con **máquinas virtuales** o con un único **cluster de contenedores**, ignorando opciones serverless/PaaS. 
- [ ] He definido más de **5–6 microservicios/módulos principales**, generando una solución innecesariamente compleja para el objetivo del laboratorio. 
- [ ] He mezclado tráfico de clientes, tráfico administrativo y tráfico de integración en la misma capa de red, sin reglas ni segmentación clara.

---

Si tu solución evita estos errores y cumple la mayoría de las casillas anteriores, es muy probable que esté bien alineada con los objetivos del laboratorio y con las buenas prácticas de arquitectura cloud para una startup Telco 100% digital. 