# Caso Práctico: Plataforma Logística "TransRoute Cloud"

## Plataforma logística "TransRoute Cloud" – Gestión de envíos 100% en la nube

---

### 1. Contexto de la empresa

Ustedes han sido contratados como equipo de arquitectura cloud para **TransRoute Cloud**, una startup de transporte y logística 100% digital, que nace directamente en la nube sin ningún sistema previo on-premise.

#### Sector y servicios principales

**Sector:** transporte y logística urbana e interurbana. 

**Servicios digitales:**

* Gestión de envíos nacionales para pymes y comercios online.
* Coordinación de recojo y entrega mediante una red de transportistas afiliados.
* Seguimiento en línea (tracking) para remitentes y destinatarios. 
* Emisión de comprobantes digitales (boletas/facturas) y comprobantes de entrega simples. 

#### Tipo de clientes

Principalmente: 

* Comercios electrónicos pequeños y medianos.
* Retailers que venden por marketplace. 
* Emprendedores que venden por redes sociales. 

#### Canales digitales

**Portal web** para clientes (remitentes) donde:

* Se registran, crean envíos y consultan su estado. 

**Aplicación móvil** para: 

* Transportistas/repartidores (para registrar hitos de entrega).
* Consulta de tracking por parte de destinatarios.

**APIs hacia partners:**

* Un marketplace o plataforma de ecommerce que envía órdenes de envío directamente a TransRoute Cloud.
* Eventualmente, socios comerciales que ofrezcan el servicio de entrega como complemento de sus productos.

#### Estrategia de crecimiento

* **Fase inicial:** operar en una sola ciudad/país, con volúmenes bajos pero en rápido crecimiento.
* **Fase posterior:** expansión a otro país de la región con una nueva instancia de la plataforma o extensión de la actual. 

Desde el inicio, quieren que el diseño de la arquitectura sea: 

* Escalable. 
* Segura.
* Preparada para separar entornos (Dev/Test/Prod).

#### Restricciones clave

* **No existe datacenter propio** ni servidores físicos. 
* **No se permite** diseñar conexiones a "on-premise". 
* Toda la solución debe ejecutarse **100% en la nube**: 
  * Red, cómputo, datos, mensajería, integraciones.
* Si se integra con terceros, debe ser: 
  * A través de APIs o servicios SaaS en internet.
  * Opcionalmente, a través de una VPN solo si se justifica y sigue siendo un entorno cloud–to–cloud (sin datacenter propio).

---

### 2. Alcance funcional (limitado pero arquitectónicamente completo)

El caso se centra en pocas capacidades clave, suficientes para obligarte a diseñar todas las capas de arquitectura (red, cómputo, datos, mensajería, APIs, seguridad, gobernanza).

---

#### 2.1 Onboarding de clientes remitentes

Tu solución debe cubrir:

##### Registro de clientes (remitentes) desde: 

* Portal web. 
* Aplicación móvil. 

##### Datos básicos del cliente:

* Razón social / nombre comercial.
* Número de documento (RUC/DNI u equivalente).
* Persona de contacto.
* Email, teléfono de contacto.
* Dirección principal de recojo. 

##### Validación de identidad y riesgo básico mediante servicios externos (vía API), por ejemplo:

* Consulta simple a un servicio externo para validar el RUC/DNI o situación fiscal.
* Verificación de correo o teléfono con un token. 

##### Creación de la cuenta logística principal del cliente: 

Parámetros básicos de operación:

* Ciudades donde realiza envíos.
* Tipos de servicio permitidos (same-day, estándar).
* Límites de crédito o restricciones simples (ej.: límite de cantidad de envíos diarios).

Tu diseño debe permitir que este flujo de onboarding se ejecute bajo demanda y pueda crecer en cantidad de clientes. 

---

#### 2.2 Operaciones básicas sobre el "servicio principal":  envío y tracking

El "servicio principal" de la plataforma es la gestión de envíos.  Debes contemplar:

##### Creación de envío:

El cliente registrado crea un envío con:

* Datos del remitente (prellenado).
* Datos del destinatario (nombre, dirección, ciudad, teléfono).
* Detalles del paquete (peso, dimensiones, tipo de contenido genérico).
* Tipo de servicio (same-day / estándar).

Se genera: 

* Un identificador único de envío.
* Una etiqueta básica con código de barras/QR (no detallar implementación, solo considerar que se genera y se guarda como archivo).

##### Seguimiento del envío (tracking):

El sistema debe registrar los principales hitos del envío, por ejemplo:

* "Orden creada". 
* "Recojo programado".
* "Recojo realizado".
* "En tránsito".
* "En ruta de entrega".
* "Entregado".
* "Incidencia reportada" (por ejemplo, dirección incorrecta).

Clientes y destinatarios pueden consultar el estado actual y los últimos movimientos.

##### Operaciones básicas adicionales (elige 1–2, no más):

* Reprogramación de fecha de entrega (si aún no se ha intentado entregar).
* Cancelación de envío antes del recojo.
* Registro de una incidencia (ej.: dirección no encontrada).

Estas operaciones deben poder ser consultadas y gestionadas desde: 

* El portal web de clientes.
* Las APIs consumidas por la app móvil. 

---

#### 2.3 Integración con un partner externo vía API

Debes incluir al menos una integración con un partner, por ejemplo:

* Un marketplace de ecommerce que centraliza pedidos de múltiples tiendas.
* Cuando una tienda vende un producto en ese marketplace, este llama a la API de TransRoute Cloud para crear el envío automáticamente. 

##### Requisitos: 

**El partner debe consumir una API expuesta por la plataforma:**

* Endpoint para crear envíos (similar al usado por el portal).

**Tu arquitectura debe contemplar:**

* Autenticación y autorización del partner.
* Validaciones mínimas: 
  * Cliente asociado al partner habilitado.
  * Zona de destino soportada. 

**Cuando la API del partner registra un envío:**

* Se crea la orden de envío.
* Se registra el evento en el historial/log funcional.
* (Opcional) Se dispara un flujo asíncrono para: 
  * Notificaciones (correo/push).
  * Preparación de documentación.
  * Envío de información al área de operaciones.

Las reglas de negocio son simples: no se requiere motor complejo de precios ni optimización de rutas detallada; basta con que el flujo sea realista pero acotado.

---

#### 2.4 Portal interno mínimo para operaciones / soporte / riesgo

Debe existir un portal interno (backoffice) para el personal de TransRoute Cloud.  Requisitos mínimos:

##### Consultar: 

* Lista de clientes. 
* Lista de envíos filtrados por estado (en tránsito, entregado, con incidencia).

##### Ver detalle del envío:

* Datos del remitente y destinatario.
* Hitos registrados.
* Información básica de la operación (tipo de servicio, ciudad, transportista asignado si aplica).

##### Acciones administrativas simples:

* Marcar un envío como "en revisión" (por posible fraude o inconsistencia).
* Bloquear temporalmente la cuenta de un cliente para nuevos envíos.
* Registrar la resolución de una incidencia. 

No agregues procesos adicionales complejos (facturación avanzada, gestión de flotas en detalle, optimización de rutas con algoritmos, etc.). El foco es que estas funciones obliguen a diseñar:

* Módulos de negocio. 
* Exposición de APIs internas.
* Capa de datos.
* Mecanismos de auditoría y trazabilidad básicos.

---

### 3. Requisitos no funcionales

Estos requisitos están diseñados para que tengas que pensar en todas las capas de arquitectura. 

---

#### 3.1 Alta disponibilidad y resiliencia

La plataforma debe mantenerse operativa ante: 

* Fallas de instancias de cómputo individuales.
* Problemas puntuales en un componente específico. 

Se espera que analices:

* Uso o no de múltiples zonas de disponibilidad y tu justificación.
* Una estrategia básica de recuperación ante desastres, por ejemplo:
  * Respaldo en otra región de la nube.
  * Copias de seguridad periódicas de datos críticos (clientes, envíos, tracking).

---

#### 3.2 Seguridad y segmentación de red

Debes diseñar una red lógica segmentada, considerando al menos:

##### Separación en capas:

* Presentación (frontends web y endpoints públicos).
* Servicios de negocio / APIs. 
* Datos. 
* Integración/mensajería.
* Gestión/administración.

##### Bases de datos:

* No deben ser accesibles directamente desde internet. 

##### Acceso administrativo:

* Solo desde rangos de red y/o mecanismos de acceso seguro definidos.

##### Reglas de seguridad:

* Entre subredes con controles explícitos (qué puede hablar con qué).
* Un componente central de inspección de tráfico (por ejemplo, firewall aplicado al tráfico que entra/sale de la red).

##### Definición de: 

* Nombres de dominio públicos para portales y APIs.
* Nombres de dominio internos (si aplica) para comunicación entre servicios.

---

#### 3.3 Gobernanza y organización

Debes proponer una organización lógica de la suscripción o suscripciones de la nube, incluyendo:

##### Separación de entornos:

* Al menos:  Desarrollo, Pruebas, Producción. 

##### Uso de: 

* Alguna forma de agrupar a nivel superior (por ejemplo, grupos de administración o estructura equivalente).
* Suscripciones diferenciadas por entorno y/o dominio (si lo consideras necesario).
* Grupos de recursos o agrupadores lógicos para: 
  * Frontend. 
  * Backend.
  * Datos.
  * Integración y mensajería. 

##### Consideraciones de políticas y control de costos, por ejemplo:

* Restricción de tipos de recursos. 
* Etiquetado obligatorio (aplicación, entorno, dueño, costo, etc.).

---

#### 3.4 Escalabilidad y picos de tráfico

La plataforma debe poder manejar picos de carga, por ejemplo:

* Campañas promocionales de envío con descuento.
* Eventos comerciales de alto tráfico (Cyber, Black Friday, campañas del partner).

##### Se requiere: 

* Capacidades de autoescalado en los componentes expuestos a internet (frontends y APIs).
* Diseño para minimizar la latencia percibida en: 
  * Consulta de tracking.
  * Creación de envíos. 

Debes considerar el uso de una **caché distribuida** para: 

* Consultas muy frecuentes de tracking.
* Datos de configuración leídos muchas veces y cambiados raramente (por ejemplo, catálogos simples).

---

#### 3.5 Procesamiento asíncrono y desacoplamiento

Se espera que uses mensajería y eventos para desacoplar procesos:

##### Colas: 

Para procesar tareas que no requieran respuesta inmediata:

* Envío de correos/notificaciones.
* Generación de comprobantes o etiquetas.
* Registro de auditoría.

##### Tópicos / publicación–suscripción:

Para notificar eventos clave a múltiples consumidores:

* "Envío creado".
* "Envío entregado".
* "Cuenta de cliente bloqueada". 

Debes pensar en **procesos event-driven**, donde ciertas funciones se disparan automáticamente cuando: 

* Llega un mensaje a una cola.
* Se registra un nuevo evento de tracking.
* Se sube un archivo o documento a un almacenamiento de objetos. 
* Se cumple un horario (por ejemplo, tareas nocturnas de conciliación).

Se espera que priorices **servicios serverless/event-driven** sobre grandes clusters o servidores permanentes.

---

#### 3.6 Datos y almacenamiento

Diseña la capa de datos contemplando:

##### Base de datos relacional para:

* Clientes.
* Envíos.
* Hitos de tracking.
* Estados de cuenta del cliente (límite de envíos, restricciones simples).

##### Algún tipo de almacén NoSQL para:

* Eventos de negocio.
* Telemetría funcional o registros semiestructurados.

##### Almacenamiento de objetos para:

* Etiquetas de envío.
* Comprobantes simples (PDFs, imágenes).
* Evidencia de entrega (foto de paquete, firma digital simple).

---

#### 3.7 Entrega y publicación hacia internet

Debes definir: 

##### Punto(s) de entrada pública para: 

* Portal web.
* APIs consumidas por la app móvil. 
* API del partner externo.

##### Mecanismos de protección frente a ataques web:

* Filtros de tráfico web.
* Reglas de protección básicas (por ejemplo, limitación de tasas, bloqueo de patrones maliciosos).

##### Balanceo de tráfico: 

* Distribución de solicitudes entre las instancias de tus servicios. 

##### Una posible estrategia de entrada global:

* Único punto de entrada con capacidad de enrutar tráfico a servicios internos. 

---

### 4. Entregables del alumno

Debes entregar dos vistas de arquitectura: 

---

#### 4.1 Arquitectura de Infraestructura (Física / Red)

Incluye, al menos: 

##### Región o regiones de la nube elegidas y justificación:

* Latencia. 
* Proximidad a los clientes.
* Cumplimiento normativo. 

##### Decisión sobre uso de zonas de disponibilidad y justificación. 

##### Estructura de: 

* Grupos de administración (o equivalente).
* Suscripciones por entorno/dominio (si aplica).
* Grupos de recursos o unidades lógicas.

##### Diseño de red:

**Red virtual principal.**

**Subredes separadas por capa:**

* Frontend.
* Backend/APIs.
* Datos.
* Integración/mensajería. 
* Gestión/administración.

##### Seguridad de red:

* Reglas entre subredes.
* Uso de un firewall o componente de inspección. 

##### Conectividad:

* Hacia internet.
* VPN opcional hacia partners cloud (sin datacenter propio).

##### Nombres de dominio:

* Públicos para portales y APIs.
* Internos si aplica. 

##### Balanceadores y puntos de entrada. 

---

#### 4.2 Arquitectura Lógica (Aplicaciones / Solución)

Debes proponer y justificar: 

##### Módulos de negocio / microservicios (3–5 máximo), por ejemplo:

* Onboarding de clientes.
* Gestión de envíos.
* Tracking y notificaciones.
* Integración con partner.
* Backoffice / operaciones internas.

##### APIs: 

* Externas (app móvil, portal, partner).
* Internas (comunicación entre módulos).

##### Dónde y cómo se ejecutan:

* Frontend web.
* Lógica de negocio orientada a servicios.
* Procesos de backoffice. 

##### Uso preferente de: 

* Funciones y procesos event-driven.
* Servicios administrados de plataforma, en lugar de servidores dedicados.

##### Diseño de mensajería:

* Colas para tareas asíncronas.
* Tópicos para eventos que consumen múltiples servicios. 

##### Capa de datos:

* Relacional. 
* NoSQL.
* Objetos.

##### Diseño de caché distribuida. 

##### Exposición y protección de endpoints:

* Consideraciones de seguridad (autenticación/autorización, protección web, límites de consumo).

---

## Sección B – Guía / Rúbrica para el estudiante (auto-evaluación)

Utiliza esta checklist para validar tu propia solución antes de entregarla.

---

### 1. Alineamiento con los requisitos del caso

- [ ] ¿He cubierto un flujo claro de **onboarding de clientes remitentes** adaptado al contexto de transporte/logística? 
- [ ] ¿He definido **operaciones básicas** sobre el servicio principal de envíos (creación de envío, consulta de tracking, al menos 1–2 operaciones adicionales simples)?
- [ ] ¿He modelado al menos **una integración con un partner externo vía API** (por ejemplo, un marketplace de ecommerce que crea envíos automáticamente)?
- [ ] ¿He incluido un **portal interno simple** para operaciones/soporte/riesgo (consulta de envíos, acciones administrativas básicas)?
- [ ] ¿Mi solución se mantiene **100% cloud**, sin depender de un datacenter propio ni servidores on-premise? 

---

### 2. Infraestructura / Red

- [ ] ¿He definido la(s) **región(es)** de la nube donde se desplegará la solución y justificado su elección (latencia, cobertura, cumplimiento)?
- [ ] ¿He indicado si utilizo o no **zonas de disponibilidad**, con una justificación clara?
- [ ] ¿He estructurado de forma lógica: 
  - [ ] Grupos de administración (o equivalente).
  - [ ] Suscripciones (por entorno y/o dominio, si aplica).
  - [ ] Grupos de recursos o agrupadores lógicos? 
- [ ] ¿He diseñado una **red virtual** con **subredes separadas por capas** (frontend, backend, datos, integración, gestión)?
- [ ] ¿He considerado el uso de **DNS** (público y, si aplica, privado) y definido el **punto de entrada de tráfico** (balanceador, puerta de enlace, etc.)?

---

### 3. Seguridad y segmentación

- [ ] ¿He definido **reglas de seguridad entre subredes**, especificando qué se puede comunicar con qué?
- [ ] ¿He contemplado algún **componente central de inspección de tráfico** (firewall o similar) para proteger el perímetro y el tráfico entre zonas críticas?
- [ ] ¿He evitado **exponer las bases de datos directamente a internet**?
- [ ] ¿He definido cómo se realiza el **acceso seguro a los entornos administrativos** (bastion host, VPN, controles de identidad, etc.)?

---

### 4. Arquitectura lógica / microservicios

- [ ] ¿He definido entre **3 y 5 módulos de negocio/microservicios** claramente delimitados para el dominio de logística (onboarding, envíos, tracking, integración, backoffice)?
- [ ] ¿He diseñado **APIs internas y externas** coherentes con los flujos del caso (web, móvil, partner)?
- [ ] ¿He priorizado el uso de **servicios serverless/event-driven** (por ejemplo, funciones activadas por eventos, colas, timers) sobre contenedores y servidores permanentes?
- [ ] Si he propuesto **contenedores o clusters de orquestación**, ¿he justificado claramente por qué son necesarios y en qué casos concretos agregan valor?

---

### 5. Datos, mensajería y caché

- [ ] ¿He propuesto al menos una **base de datos relacional** para la información estructurada crítica (clientes, envíos, estados, hitos de tracking)?
- [ ] ¿He considerado algún tipo de **almacén NoSQL** para eventos, telemetría o datos semiestructurados?
- [ ] ¿He incluido **almacenamiento de objetos** para etiquetas de envío, comprobantes y archivos de onboarding (evidencia de entrega, etc.)?
- [ ] ¿He incorporado **mensajería** (colas/tópicos) para desacoplar procesos y soportar procesamiento asíncrono (notificaciones, auditoría, postprocesos)?
- [ ] ¿He propuesto un **mecanismo de caché distribuida** para reducir la latencia y aliviar la carga sobre las bases de datos en consultas frecuentes (por ejemplo, tracking)?

---

### 6. Gobernanza y costos

- [ ] ¿He separado al menos los entornos **Dev / Test / Prod** a nivel de suscripciones y/o grupos de recursos?
- [ ] ¿He considerado **políticas básicas** (por ejemplo, restricciones de tipos de recursos, tamaño máximo de instancias, regiones permitidas)?
- [ ] ¿He definido un esquema de **etiquetado (tags)** para control de costos, responsables, entornos y aplicaciones?
- [ ] ¿He favorecido **servicios PaaS/serverless** para reducir complejidad operativa y optimizar costos frente a soluciones basadas enteramente en máquinas virtuales o clusters complejos?

---

### 7. Errores frecuentes a evitar

Revisa que tu solución **NO** caiga en los siguientes errores comunes: 

- [ ] Poner **todo en una sola subred** y en un solo grupo de recursos, sin separación lógica ni por entorno.
- [ ] **Exponer bases de datos directamente a internet** o permitir acceso sin controles adecuados.
- [ ] **No usar mensajería ni eventos** a pesar de que el caso plantea procesos claramente asíncronos (notificaciones, auditoría, postprocesos).
- [ ] Diseñar conexiones a un **datacenter propio o infraestructura on-premise** (rompe la premisa 100% cloud).
- [ ] Resolver todos los módulos únicamente con **máquinas virtuales** o con un único **cluster de contenedores**, ignorando opciones serverless/PaaS y procesamiento event-driven. 
- [ ] Definir más de **5–6 microservicios/módulos principales**, haciendo la solución innecesariamente compleja para el objetivo del laboratorio. 
- [ ] Olvidar la **separación de entornos** (Dev/Test/Prod), generando riesgos operativos y de seguridad. 
- [ ] **No considerar caché distribuida** a pesar de tener escenarios de lectura frecuente (ej.:  tracking).

---

Si tu solución cumple de forma razonable con la mayoría de los puntos anteriores y evita la mayoría de estos errores frecuentes, estarás bien encaminado para una entrega sólida desde el punto de vista de arquitectura cloud para el dominio de transporte/logística. 