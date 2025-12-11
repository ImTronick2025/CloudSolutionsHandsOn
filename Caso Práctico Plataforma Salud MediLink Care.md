# Caso Práctico: Plataforma Salud "MediLink Care"

## "Plataforma Salud 'MediLink Care' – Atención y planes médicos 100% en la nube"

---

### 1. Contexto de la empresa

Tú formas parte del equipo de arquitectura cloud de **MediLink Care**, una startup de salud 100% digital que nace directamente en la nube. La empresa no tiene datacenter propio ni infraestructura on-premise:  toda la solución se implementará en la plataforma cloud. 

#### Modelo de negocio y servicios principales

MediLink Care ofrece servicios de salud digitales orientados a: 

**Pacientes (personas naturales) que quieren:**

* Agendar citas médicas presenciales o por teleconsulta. 
* Contratar planes de salud básicos (consultas generales, pediatría, medicina interna).
* Adquirir paquetes preventivos (chequeos, análisis clínicos, controles de embarazo, etc.).

A futuro, se planea ofrecer planes para pequeñas empresas (PYME) como beneficio a sus colaboradores.

#### Canales digitales

Todo el modelo es digital y se apoya en tres grandes canales:

* **Aplicación móvil** (principal canal de uso).
* **Portal web** de autoservicio.
* **APIs expuestas hacia partners externos**, por ejemplo: 
  * Plataformas de beneficios corporativos.
  * Marketplaces de salud y bienestar.
  * Agregadores de pagos y financiamiento en salud.

#### Plan de crecimiento

En una primera etapa, MediLink Care operará en un solo país, pero el plan de negocio considera: 

* Ampliar a un segundo país en 12–18 meses.
* Incorporar nuevos tipos de planes de salud (odontología, psicología, nutrición).
* Aumentar la cantidad de alianzas con clínicas, laboratorios y partners de beneficios.

Todo esto se quiere hacer sobre una arquitectura cloud escalable, segura y fácilmente extensible.

---

### 2. Alcance funcional del caso (deliberadamente limitado pero completo a nivel arquitectónico)

Tu objetivo es diseñar la arquitectura cloud (infraestructura + aplicaciones + datos) para una primera versión funcional de la plataforma, con un alcance deliberadamente acotado, pero suficiente para cubrir todas las capas arquitectónicas.

El caso se centra en cuatro capacidades clave:

---

#### 2.1 Onboarding de pacientes

Debes considerar que el onboarding se puede iniciar tanto desde la app móvil como desde el portal web. 

##### El flujo mínimo es:

**Registro del paciente:**

El usuario ingresa sus datos: 

* Nombre completo, tipo y número de documento.
* Correo electrónico, número de teléfono celular.
* Fecha de nacimiento, dirección aproximada (ciudad / distrito).

El sistema debe validar:

* Formato básico de los datos. 
* Unicidad de correo y documento. 

**Verificación de identidad con servicios externos:**

Se requiere consultar al menos un servicio externo, por ejemplo:

* Servicio de verificación de identidad (basado en documento).
* Servicio externo de validación de datos personales o score de riesgo básico.

Esta validación no debe bloquear totalmente el onboarding: 

* Si el servicio externo está caído, el paciente puede quedar con estado "pendiente de verificación". 

**Creación de la "cuenta de salud digital" del paciente:**

Una vez registrado, se debe crear la cuenta principal del paciente en el sistema. 

A esta cuenta se asocia: 

* Un plan de salud inicial (por ejemplo, un plan básico con cierto número de consultas al año).
* El método de pago principal (tarjeta, billetera digital u otro).

**Confirmaciones y notificaciones:**

El paciente debe recibir:

* Confirmación de creación de cuenta.
* Detalle básico del plan asignado. 

Estas notificaciones deben gestionarse de forma no bloqueante (pueden dispararse procesos asíncronos).

---

#### 2.2 Operaciones básicas sobre la cuenta y el plan de salud

Una vez que el paciente tiene su cuenta y plan, se requiere una serie de operaciones básicas, accesibles desde la app y el portal web: 

##### Consulta de estado del plan y uso reciente: 

Ver: 

* Tipo de plan vigente (por ejemplo, "Plan Esencial").
* Fecha de inicio y vencimiento.
* Cantidad de consultas disponibles y usadas. 

Ver historial reciente de: 

* Citas realizadas.
* Cancelaciones. 
* Paquetes o servicios adicionales adquiridos.

##### Agendamiento de cita médica:

El paciente puede agendar una cita: 

* Teleconsulta. 
* Presencial (en clínicas asociadas).

El sistema debe: 

* Validar que el plan tenga disponibilidad de citas.
* Reservar un horario con un profesional disponible (sin detallar lógica compleja de agenda).
* Registrar la cita como "programada".

##### Compra de servicios adicionales simples:

El paciente puede comprar:

* Un paquete adicional de consultas.
* Un paquete preventivo (por ejemplo, "Chequeo general básico").

El sistema debe:

* Validar condiciones mínimas (paciente activo, plan vigente).
* Registrar la operación y actualizar el saldo de servicios disponibles.

##### Cambio simple de plan:

El paciente puede solicitar un upgrade de plan (por ejemplo, de "Plan Esencial" a "Plan Plus").

Requisitos:

* Validar que el nuevo plan está disponible.
* Registrar el cambio con una vigencia (por ejemplo, desde el siguiente mes).

No se requiere un motor de reglas complejo; basta con reglas sencillas. 

---

#### 2.3 Integración con un partner externo vía API

Debe existir al menos un partner principal que se conecte a MediLink Care a través de una API expuesta por la plataforma.

##### Ejemplo de partner: 

Una plataforma de beneficios corporativos donde los colaboradores de una empresa pueden: 

* Ver sus beneficios de salud.
* Activar un plan de MediLink Care.
* Comprar paquetes de servicios médicos a precios preferenciales.

##### Escenario mínimo de integración:

**El partner invoca una API externa de MediLink Care para:**

* Crear una cuenta de paciente (colaborador) asociada a una empresa.
* Asignar un plan de salud básico.
* Registrar la compra de un paquete de chequeo médico.

**Al recibir esta invocación, la plataforma de MediLink Care debe:**

Validar: 

* Que la empresa está registrada como cliente corporativo.
* Que los datos del colaborador cumplen con requisitos mínimos. 

Procesar:

* Crear o actualizar la cuenta del paciente. 
* Asociar el plan y el paquete de servicios.
* Registrar la transacción en los registros de operaciones.

**La API del partner debe:**

* Entregar respuestas consistentes y manejar errores básicos (datos inválidos, empresa no habilitada, etc.).
* Responder en tiempos razonables, apoyándose cuando sea necesario en procesamiento asíncrono.

---

#### 2.4 Portal interno para operaciones / soporte / riesgo

Se necesita un portal interno simplificado para el equipo de operaciones y soporte, con acceso restringido (no público):

##### Visualización de pacientes y estado de sus cuentas:

Lista de pacientes con:

* Estado de la cuenta (activa, suspendida, en revisión).
* Estado del plan (vigente, próximo a vencer, vencido).

Filtros básicos por:

* Nombre, documento. 
* Empresa (si es paciente corporativo).

##### Historial básico de operaciones por paciente:

* Citas agendadas y realizadas.
* Servicios adicionales comprados.
* Cambios de plan. 
* Operaciones hechas desde el partner externo.

##### Acciones administrativas simples:

* Marcar una cuenta como "en revisión" por posible riesgo o fraude.
* Suspender / reactivar la cuenta de un paciente.
* Revertir una operación reciente (por ejemplo, cancelar un paquete comprado por error y ajustar el saldo).

No se requieren más procesos de negocio.  Con este alcance acotado, se espera que igual diseñes toda la arquitectura cloud. 

---

### 3. Requisitos no funcionales

Los siguientes requisitos están pensados para que debas considerar todas las capas arquitectónicas (red, seguridad, datos, mensajería, escalabilidad, gobernanza, etc.).

---

#### 3.1 Alta disponibilidad y resiliencia

Tu diseño debe: 

* Considerar la continuidad del servicio ante fallas de componentes individuales.
* Evaluar el uso (o no) de múltiples zonas de disponibilidad, justificando tu decisión.
* Incluir una estrategia básica de recuperación ante desastres, al menos a nivel conceptual: 
  * Uso de una región secundaria.
  * Estrategia de backups y restauración.
  * RTO/RPO razonables para una startup en salud.

---

#### 3.2 Seguridad y segmentación de red

Es obligatorio diseñar una segmentación por capas, al menos: 

* Capa de **presentación** (frontends web y móvil).
* Capa de **servicios de negocio / APIs**.
* Capa de **datos**. 
* Capa de **integración y mensajería**.
* Capa de **gestión/administración**.

##### Tu solución debe:

* Ubicar las bases de datos fuera del acceso directo desde internet.
* Definir subredes separadas por tipo de carga de trabajo.
* Establecer reglas de seguridad entre subredes (qué puede hablar con qué).
* Contemplar el uso de algún elemento central de inspección de tráfico (por ejemplo, un firewall o gateway de seguridad).

##### Definir una estrategia de nombres de dominio:

* Para el portal público (por ejemplo, `app.medilinkcare.com`).
* Para el portal interno (por ejemplo, `ops.medilinkcare.internal`).
* Para las APIs externas (por ejemplo, `api.medilinkcare.com`).

---

#### 3.3 Gobernanza y organización

Debes modelar la organización lógica de la plataforma cloud, incluyendo:

* **Separación de entornos** (Desarrollo, Pruebas, Producción) mediante: 
  * Organización jerárquica (por ejemplo, agrupaciones lógicas de alto nivel).
  * Distintas unidades de aislamiento lógico (por ejemplo, diferentes unidades de facturación o suscripciones).

* **Uso de grupos de recursos** organizados por:
  * Entorno. 
  * Dominio funcional (core de negocio, integración, datos, observabilidad, etc.).

* **Mínimas políticas de gobernanza**, como:
  * Restricción de ciertos tipos de recursos.
  * Políticas de etiquetado obligatorio (aplicación, entorno, responsable, costo).

---

#### 3.4 Escalabilidad y picos de tráfico

La plataforma debe ser capaz de absorber picos de tráfico, por ejemplo:

* Campañas de marketing para nuevos planes de salud.
* Alianzas con empresas que incorporan de golpe a muchos nuevos pacientes.
* Campañas con el partner corporativo.

##### Debes: 

* Diseñar componentes escalables automáticamente en las capas expuestas a internet (frontends, APIs).
* Considerar un mecanismo de caché distribuida para: 
  * Reducir latencia.
  * Disminuir carga sobre las bases de datos en operaciones de lectura intensiva (por ejemplo, consultas de estado de plan).

---

#### 3.5 Procesamiento asíncrono y desacoplamiento

Tu diseño debe demostrar desacoplamiento entre módulos mediante mensajería y eventos. 

##### Ejemplos de uso de mensajería (colas/tópicos):

**Al crear una cuenta de paciente:**

* Publicar un evento "PacienteCreado" para que otros módulos reaccionen (notificaciones, analítica básica, auditoría).

**Al registrar una compra de paquete o cambio de plan:**

* Enviar un mensaje a procesos de: 
  * Notificación al paciente.
  * Registro para reportes internos. 

**Para tareas que no deben bloquear la respuesta al usuario:**

* Envío de correos/SMS/push. 
* Generación de comprobantes.

##### También se espera que consideres procesos event-driven, tales como: 

Reacciones automáticas cuando:

* Llega un mensaje a una cola. 
* Se escribe un archivo en un almacenamiento de objetos.
* Se alcanza una determinada hora programada (tareas periódicas).

La solución debe invitar claramente a utilizar servicios bajo demanda/orientados a eventos, en lugar de resolver todo con contenedores o máquinas virtuales.

---

#### 3.6 Datos y almacenamiento

Deberás definir: 

##### Bases de datos relacionales para:

* Información de pacientes. 
* Cuentas y planes de salud.
* Citas médicas.
* Operaciones (compras de paquetes, cambios de plan, operaciones del partner).

##### Algún tipo de almacenamiento NoSQL para:

* Eventos de negocio. 
* Telemetría funcional (logs semiestructurados).
* Trazas o métricas específicas que no encajen bien en el modelo relacional.

##### Almacenamiento de objetos para: 

* Comprobantes de compra (boletas, recibos, vouchers).
* Archivos relacionados al onboarding (por ejemplo, foto del documento de identidad).
* Archivos simples derivados de la operación (no se requiere almacenar historias clínicas completas).

##### Debes considerar también una estrategia básica de: 

* Backups. 
* Retención de datos. 
* Segregación de datos por entorno (Dev/Test/Prod).

---

#### 3.7 Entrega y publicación hacia internet

Se requiere un punto de entrada bien definido para: 

* El portal web. 
* Las APIs consumidas por: 
  * App móvil.
  * Partner externo. 

##### Tu diseño debe incluir:

* Balanceo de tráfico. 
* Un mecanismo de protección frente a ataques web (por ejemplo, reglas de protección ante amenazas comunes).
* Posible uso de un punto de entrada global que: 
  * Permita enrutar tráfico a distintos backends.
  * Aporte funcionalidades de caché y optimización a nivel de borde (edge).

---

### 4. Entregables del alumno

Debes entregar dos vistas de arquitectura:  **Infraestructura/Red** y **Aplicaciones/Solución**. Ambas deben ser consistentes entre sí. 

---

#### 4.1 Arquitectura de Infraestructura (Física / Red)

En esta vista, debes documentar al menos:

##### Regiones cloud elegidas y su justificación:

* Cercanía a la mayoría de los pacientes. 
* Latencia hacia sistemas externos (por ejemplo, servicios de verificación de identidad).
* Consideraciones regulatorias de datos de salud. 

##### Uso (o no) de zonas de disponibilidad:

* Explicar si las usas y por qué.
* O justificar por qué no, según la etapa de madurez de la startup.

##### Estructura de organización cloud:

* Cómo separar entornos (Dev/Test/Prod).
* Cómo utilizas unidades de facturación/aislamiento (suscripciones o similares).
* Cómo distribuyes los grupos de recursos.

##### Red virtual y subredes: 

Definir al menos subredes para:

* Frontend / entrada de tráfico público.
* Servicios de negocio / APIs.
* Datos. 
* Integración/mensajería. 
* Gestión/administración. 

Indicar si necesitas redes adicionales para conectarte con terceros (por ejemplo, si un partner requiere una conexión privada).

##### Seguridad de red:

* Reglas de seguridad entre subredes.
* Elemento central de inspección (firewall o equivalente).
* Segmentación de tráfico administrativo.

##### Conectividad con terceros:

* Todo debe seguir el modelo 100% cloud (nada de datacenters on-premise).
* Si algún partner requiere conexión privada (por ejemplo, vía VPN), explícalo manteniendo el enfoque cloud-to-cloud.

##### Nombres de dominio y resolución DNS:

* Dominio público para portales y APIs.
* Dominios internos, si aplica. 

##### Balanceadores/entry points:

* Cómo entra el tráfico desde internet hacia los portales y APIs.
* Cómo se reparte ese tráfico entre los distintos servicios backend. 

Puedes presentar esta vista como diagrama y/o como descripción estructurada, pero debe quedar claro: 

* Cómo se aislan las capas. 
* Cómo fluye el tráfico. 
* Cómo se protege la información. 

---

#### 4.2 Arquitectura Lógica (Aplicaciones / Solución)

En esta vista, debes definir entre **3 y 5 módulos de negocio/microservicios** claramente delimitados, por ejemplo:

* Módulo de Onboarding y cuentas de pacientes.
* Módulo de Gestión de planes y citas.
* Módulo de Pagos y servicios adicionales. 
* Módulo de Integración con partners. 
* Módulo de Operaciones internas y riesgo (backoffice).

##### Tu diseño debe: 

**Definir las APIs internas y externas:**

* APIs internas para comunicación entre módulos.
* APIs externas para: 
  * App móvil.
  * Portal web.
  * Partner corporativo.

**Indicar dónde se ejecuta cada tipo de componente:**

* Frontends web. 
* Lógica de negocio principal.
* Procesos de backoffice. 

**Priorizar el uso de servicios bajo demanda / orientados a eventos para:**

* Procesar mensajes de colas y tópicos.
* Reaccionar ante eventos de almacenamiento u otros desencadenantes.
* Tareas programadas (por ejemplo, notificaciones de citas próximas).

**Definir el uso de mensajería:**

* Colas para procesos asíncronos.
* Tópicos/publicación-suscripción para eventos de negocio (por ejemplo, "PacienteCreado", "PlanActualizado", "PaqueteComprado").

**Diseñar la capa de datos:**

* Modelo relacional principal (tablas lógicas).
* Uso específico de un almacén NoSQL para eventos/telemetría.
* Uso del almacenamiento de objetos para archivos. 

**Definir el mecanismo de caché:**

* Para qué datos se usaría (por ejemplo, catálogos de planes, configuraciones de partner, datos de lectura frecuente de planes del paciente).
* Cómo se invalida o actualiza. 

**Explicar cómo se exponen los endpoints hacia internet y cómo se protegen:**

* Esquema de autenticación/autorización (alto nivel).
* Medidas de protección ante abuso (rate limiting conceptual, protección contra ataques comunes).

Tu objetivo no es construir la solución técnica paso a paso, sino diseñar una arquitectura coherente, segura y escalable, alineada al alcance funcional y a los requisitos no funcionales descritos.

---

### Sección B – Guía / Rúbrica para el estudiante (auto-evaluación)

Usa la siguiente checklist para revisar tu solución antes de entregarla. 

---

#### 1. Alineamiento con el caso

- [ ] ¿He cubierto el **onboarding de pacientes**, incluyendo registro y validación básica de identidad con al menos un servicio externo?
- [ ] ¿He definido **operaciones básicas** sobre la cuenta y el plan de salud (consulta de estado, citas, compra de servicios adicionales, cambio simple de plan)?
- [ ] ¿He modelado al menos **una integración con un partner externo vía API** (por ejemplo, plataforma de beneficios corporativos)?
- [ ] ¿He incluido un **portal interno simple** para operaciones/soporte/riesgo (visualización de pacientes, historial básico, acciones administrativas)?
- [ ] ¿Mi solución se mantiene **100% cloud**, sin datacenter propio ni servidores on-premise?

---

#### 2. Infraestructura / Red

- [ ] ¿He definido la(s) **región(es) cloud** y justificado su elección (latencia, regulaciones de salud, cercanía a los usuarios)?
- [ ] ¿He indicado si uso o no **zonas de disponibilidad**, y he explicado por qué?
- [ ] ¿He estructurado de manera lógica la organización cloud (entornos, suscripciones/unidades, grupos de recursos) acorde a **Dev/Test/Prod**? 
- [ ] ¿He diseñado una **red virtual** con **subredes separadas por capas** (frontend, backend, datos, integración, gestión)?
- [ ] ¿He considerado la **resolución de nombres** (dominios públicos e internos) y el **punto de entrada de tráfico** (balanceo, entry point)?

---

#### 3. Seguridad y segmentación

- [ ] ¿He definido **reglas de seguridad claras** entre subredes (qué componentes pueden comunicarse y cuáles no)?
- [ ] ¿He considerado algún **componente central de inspección** (firewall o similar) para el tráfico hacia/desde internet y entre zonas sensibles?
- [ ] ¿He evitado **exponer las bases de datos directamente a internet**?
- [ ] ¿He definido cómo se accede de forma segura a los **entornos administrativos y de backoffice**?

---

#### 4. Arquitectura lógica / módulos de negocio

- [ ] ¿He definido entre **3 y 5 módulos de negocio/microservicios** claramente delimitados (onboarding, planes/citas, pagos, partners, backoffice)?
- [ ] ¿He diseñado **APIs internas y externas** coherentes con los flujos del caso (app, web, partner)?
- [ ] ¿He priorizado el uso de **servicios bajo demanda y orientados a eventos** para la lógica de negocio, en lugar de basarlo todo en máquinas virtuales o clústeres complejos?
- [ ] Si he propuesto **contenedores o clústeres**, ¿he justificado claramente por qué son necesarios y en qué casos específicos?

---

#### 5. Datos, mensajería y caché

- [ ] ¿He propuesto **bases de datos relacionales** para la información estructurada crítica (pacientes, cuentas, planes, citas, operaciones)?
- [ ] ¿He considerado algún **almacén NoSQL** para eventos, telemetría o datos semiestructurados?
- [ ] ¿He incluido **almacenamiento de objetos** para comprobantes y documentación de onboarding (por ejemplo, fotos de documentos)?
- [ ] ¿He incorporado **mensajería** (colas/tópicos) para desacoplar procesos y soportar procesamiento asíncrono (notificaciones, auditoría, eventos de negocio)?
- [ ] ¿He propuesto un **mecanismo de caché distribuida** para reducir latencia y aliviar la carga de las bases de datos en lecturas frecuentes?

---

#### 6. Gobernanza y costos

- [ ] ¿He separado al menos los entornos **Dev/Test/Prod** a nivel de organización (suscripciones/unidades) y/o grupos de recursos?
- [ ] ¿He considerado **políticas básicas** (restricciones de tipos de recursos, etiquetado para control de costos, buenas prácticas mínimas)?
- [ ] ¿He favorecido el uso de **servicios de plataforma y bajo demanda** para reducir complejidad operativa y optimizar costos, en lugar de depender masivamente de VMs o clústeres complejos?

---

#### 7. Errores frecuentes a evitar

Revisa si has caído en alguno de estos errores.  Si la respuesta es "sí" en alguno, considera ajustar tu propuesta:

- [ ] Poner **todo en una sola subnet** y en un único grupo de recursos, sin separación lógica ni por entorno.
- [ ] **Exponer bases de datos directamente a internet**, sin pasar por capas de aplicación ni controles de seguridad.
- [ ] **No usar mensajería ni eventos**, a pesar de que el caso requiere procesos asíncronos (notificaciones, auditoría, integración con partners).
- [ ] Diseñar conexiones a un supuesto **"datacenter propio" o infraestructura on-premise**, rompiendo la premisa de solución 100% cloud. 
- [ ] Resolver todos los módulos únicamente con **máquinas virtuales** o con un único **clúster de contenedores**, ignorando opciones de plataforma y ejecución bajo demanda. 
- [ ] Definir más de **5–6 microservicios/módulos principales**, haciendo la solución innecesariamente compleja para el objetivo del laboratorio. 
- [ ] Diseñar una solución tan **recargada de funcionalidades de negocio** que pierda el foco en la arquitectura cloud y en el uso equilibrado de los componentes de red, cómputo, datos, seguridad y mensajería.

---

Si tu arquitectura: 

* Cubre los flujos funcionales mínimos del caso. 
* Está bien segmentada a nivel de red y seguridad.
* Usa mensajería/eventos de forma razonable.
* Favorece servicios de plataforma y ejecución bajo demanda.
* Mantiene la complejidad funcional bajo control. 

**Entonces estás bien encaminado para cumplir los objetivos del laboratorio.**