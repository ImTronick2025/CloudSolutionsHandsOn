# Caso Práctico: Plataforma de Seguros "SeguroNube"

## Plataforma de Seguros "SeguroNube" – Pólizas 100% digitales en la nube

---

### Sección A – Caso práctico para el alumno

---

#### 1. Contexto de la empresa

"**SeguroNube**" es una startup de **seguros 100% digital** (insurtech) que nace directamente en la nube, sin ningún datacenter propio ni sistemas heredados. 

##### Características principales: 

* **Sector:** Seguros generales y personales (por ejemplo:  seguro vehicular y seguro de salud ambulatorio simple).

* **Modelo de negocio:**
  * Venta de pólizas totalmente online.
  * Autoservicio para clientes a través de canales digitales.
  * Integración con un marketplace/aggregador digital de seguros que ofrece pólizas de varios proveedores.

* **Tamaño inicial:**
  * Startup pequeña, con un equipo de TI reducido.
  * Proyección de crecimiento acelerado durante los próximos 12–18 meses.

* **Tipo de clientes:**
  * Personas naturales (clientes individuales).
  * En una segunda etapa, micro y pequeñas empresas (MYPE) podrían contratar pólizas para sus empleados o su flota vehicular.

* **Canales digitales principales:**
  * **Portal web** para contratación y autoservicio.
  * **Aplicación móvil** (Android / iOS) orientada a autoservicio del cliente.
  * **APIs B2B** hacia partners (por ejemplo, un comparador/marketplace de seguros que vende pólizas de SeguroNube).

##### Condiciones clave del contexto:

* SeguroNube **no tiene infraestructura on-premise**. 
* Todo se construye **sobre la nube**:  red, aplicaciones, datos, integraciones y seguridad.
* La arquitectura debe estar pensada para ser **multientorno** (al menos Dev, Test y Prod).
* La empresa planea, en una segunda fase, **extender su operación a un segundo país**, manteniendo la plataforma centralizada pero preparada para crecimiento.

**Tu rol** es actuar como **arquitecto/a de soluciones** y definir la arquitectura de referencia de esta plataforma en la nube.

---

#### 2. Alcance funcional del caso (acotado pero completo a nivel arquitectónico)

El caso se centra en **pocas capacidades de negocio**, pero suficientes para obligarte a diseñar todas las capas de arquitectura (red, cómputo, datos, mensajería, APIs, seguridad, gobernanza).

Se consideran **4 grandes bloques funcionales**:

1. **Onboarding de clientes y contratación de póliza**
2. **Operaciones básicas sobre la póliza (cuenta/servicio principal)**
3. **Integración con un partner externo vía API**
4. **Portal interno para operaciones/soporte/riesgo**

---

##### 2.1. Onboarding de clientes y contratación de póliza

El flujo de onboarding debe ser **simple pero completo**:

**1. Acceso del cliente:**
* El cliente accede desde la **app móvil** o el **portal web**. 

**2. El sistema debe permitir:**

* **Registro de un nuevo cliente** con datos básicos: 
  * Nombre completo. 
  * Documento de identidad.
  * Correo electrónico.
  * Teléfono de contacto.
  * Dirección (ciudad, país).

* **Registro de datos específicos** según el tipo de póliza inicial (elige un caso simple, por ejemplo: 
  * **Seguro vehicular:** placa, marca, año del vehículo, uso particular.
  * **Seguro de salud ambulatorio:** edad, historial básico de salud declarado, plan elegido).

**3. Validación básica de identidad mediante servicios externos:**

* Servicio de validación de documento (API de un proveedor externo).
* Verificación del correo y/o teléfono (código de verificación, enlace de confirmación, etc.).

**4. Cotización y contratación de una póliza digital simple:**

* Selección de un plan básico (por ejemplo:  Plan "Esencial" y Plan "Plus").
* Cálculo de la prima mensual (o anual) basado en reglas simples (edad, tipo de vehículo, plan seleccionado, etc.).
* Registro del método de pago (por ahora, tarjeta de débito/crédito; la lógica detallada del medio de pago puede abstraerse, pero debe considerarse la integración con un proveedor de pagos online).

**5. Emisión de la póliza:**

Una vez validado el pago y la identidad mínima del cliente, el sistema debe:

* **Crear la cuenta principal** del cliente en la plataforma.
* **Emitir la póliza inicial** (por ejemplo, una póliza digital de seguro vehicular o de salud ambulatorio).
* Generar y almacenar un **comprobante digital** (voucher, PDF o similar).

Como resultado, el cliente queda **onboarded** y con **una póliza activa** asociada a su cuenta.

---

##### 2.2. Operaciones básicas sobre la póliza (cuenta/servicio principal)

Una vez que el cliente tiene su póliza, la plataforma debe soportar operaciones básicas, accesibles desde la app móvil y el portal web:

**1. Consulta de estado de la póliza:**

* Vigente. 
* Vencida. 
* Cancelada.
* Suspendida temporalmente (por revisión o impago).

**2. Consulta de "movimientos" recientes de la póliza:**

* Pagos de primas recientes.
* Cambios de plan (por ejemplo, de Esencial a Plus).
* Registro de siniestros simples (por ejemplo, un parte vehicular o una consulta médica cubierta).

**3. Registro de operaciones simples:**

* **Pago de prima** (confirmación de pago de una cuota mensual).
* **Cambio de plan** (upgrade o downgrade entre 2 planes predefinidos).
* **Actualización básica de datos:** por ejemplo, actualización de dirección o teléfono. 

**4. Acciones adicionales acotadas:**

* Suspender temporalmente la póliza por impago o revisión.
* Reanudar una póliza suspendida cuando el cliente regulariza su situación. 

Las reglas de negocio deben ser **simples y explícitas** para no complicar innecesariamente la lógica funcional, pero suficientes para justificar: 

* Módulos de negocio separados. 
* Uso de una base de datos transaccional para clientes/pólizas/operaciones.
* Mecanismos de auditoría y registro de eventos. 

---

##### 2.3. Integración con un partner externo vía API

SeguroNube desea vender sus pólizas también a través de un **marketplace/aggregador digital de seguros**, que llamaremos "**BrokerHub**".

* **BrokerHub** es una plataforma SaaS externa que muestra pólizas de múltiples aseguradoras.
* Para SeguroNube, BrokerHub actúa como **partner externo** que envía solicitudes de contratación de pólizas. 

##### Requerimientos de integración:

**1. API B2B expuesta por SeguroNube:**

Debe existir una **API B2B** expuesta por la plataforma de SeguroNube, a la que BrokerHub pueda invocar para: 

* Consultar disponibilidad de planes y precios.
* Enviar solicitudes de contratación en nombre de un cliente (los datos del cliente y los datos básicos del riesgo, como vehículo o persona, llegan en la solicitud).

**2. Procesamiento de solicitudes desde BrokerHub:**

Al recibir una solicitud desde BrokerHub, la plataforma debe:

* Validar la autenticidad de la llamada (seguridad entre sistemas).
* Validar que la información mínima del cliente esté completa. 
* Evaluar reglas de elegibilidad simples (edad, país permitido, tipo de riesgo, etc.).
* Registrar la operación y, si corresponde: 
  * Crear el registro del cliente (si no existe).
  * Emitir la póliza. 
  * Registrar el pago como confirmado (supón que BrokerHub ya cobró al cliente).

**3. Notificación del resultado:**

Debe existir una forma de **notificar a BrokerHub** el resultado final de la operación:

* Póliza emitida con éxito.
* Solicitud rechazada (con un motivo simple).

Las reglas deben ser suficientemente sencillas para enfocarse en la arquitectura: 

* No se requiere un motor de decisión complejo.
* No se requiere lógica de comisiones avanzada. 

---

##### 2.4. Portal interno para operaciones / soporte / riesgo

SeguroNube necesita un **portal interno**, accesible solo para usuarios autorizados (empleados del área de operaciones, soporte y riesgo).

##### Este portal debe permitir:

**1. Visualizar clientes y pólizas:**

* Búsqueda de clientes por documento, nombre o código de cliente.
* Visualización del estado de la póliza (vigente, suspendida, cancelada, vencida).
* Visualización de los últimos movimientos (pagos, cambios de plan, siniestros reportados).

**2. Acciones administrativas básicas:**

* Bloquear o suspender una póliza (por sospecha de fraude o impago).
* Reanudar una póliza suspendida cuando el caso ha sido resuelto.
* Marcar una póliza como "en revisión de riesgo". 
* Revertir un pago reciente en casos muy específicos (simula una operación limitada).

**3. Seguimiento de siniestros simples:**

* Ver el listado de siniestros declarados por cliente.
* Cambiar el estado de un siniestro (por ejemplo, recibido, en evaluación, cerrado).

No agregues más funcionalidades internas; el objetivo es que este portal sea lo **suficientemente simple** para: 

* Justificar su propia capa de presentación.
* Justificar módulos de negocio internos y reglas de seguridad de acceso.
* Obligar a pensar en la segmentación de red y en el acceso seguro desde Internet o redes corporativas controladas.

---

#### 3. Requisitos no funcionales

Tu diseño debe obligatoriamente considerar los siguientes aspectos:

---

##### 3.1. Alta disponibilidad, resiliencia y recuperación

* La plataforma debe ofrecer alta disponibilidad para: 
  * Portal web y app móvil.
  * APIs utilizadas por el partner externo. 

* Debe considerarse si usar o no **múltiples zonas de disponibilidad**, justificando la decisión.

* Debe existir una estrategia básica de **recuperación ante desastres**, como:
  * Respaldos periódicos de las bases de datos.
  * Capacidad de recuperación en otra región (aunque sea conceptual, no es necesario diseñar todo detalle de DR).

---

##### 3.2. Seguridad y segmentación de red

* Debe existir una **red virtual central** con **subredes separadas** para: 
  * Presentación (frontends web y endpoints públicos).
  * Servicios de negocio / APIs.
  * Capa de datos (bases de datos y almacenamiento de información sensible).
  * Capa de integración y mensajería. 
  * Administración/gestión. 

* Las bases de datos **no deben ser accesibles directamente desde internet**. 

* El acceso administrativo debe estar restringido (por ejemplo, a través de una VPN o direcciones/identidades controladas).

* Deben definirse **reglas de seguridad entre subredes** y considerar algún componente central de inspección de tráfico (firewall o similar).

* Se deben definir **nombres de dominio** (públicos e internos) para:
  * Portal web público.
  * API para app móvil.
  * API B2B para el partner. 
  * Portal interno (puede ser un dominio separado o un subdominio restringido).

---

##### 3.3. Gobernanza, entornos y control de costos

* Debe existir una **separación clara de entornos**:
  * Dev. 
  * Test/UAT.
  * Prod. 

* Se espera que propongas una organización lógica mediante: 
  * Grupos de administración (si aplica).
  * Suscripciones. 
  * Grupos de recursos. 

* Debes considerar **políticas básicas** y mecanismos de control de costos, por ejemplo:
  * Restricción de ciertos tipos de recursos muy costosos. 
  * Etiquetas obligatorias (tags) para identificar dueño de la aplicación, entorno, centro de costo, etc.
  * Preferencia por servicios administrados y serverless para reducir esfuerzo operativo.

---

##### 3.4. Escalabilidad, picos de tráfico y caché

* La plataforma debe poder **escalar automáticamente** en los componentes expuestos a internet (portales y APIs) para soportar: 
  * Campañas de marketing digital intensivas.
  * Promociones temporales (por ejemplo, "mes sin prima inicial").
  * Campañas conjuntas con el marketplace/partner.

* Debes proponer un **mecanismo de caché distribuida** para: 
  * Reducir la latencia en consultas frecuentes (ej.:  datos básicos de la póliza, planes disponibles).
  * Disminuir carga sobre las bases de datos principales. 

---

##### 3.5. Procesamiento asíncrono, eventos y mensajería

* Ciertos procesos deben ser **asíncronos** y desacoplados mediante mensajería, por ejemplo:
  * Envío de notificaciones al cliente (correo, push) al emitirse una póliza o registrarse un pago.
  * Registro de eventos para auditoría (póliza emitida, pago fallido, póliza suspendida).
  * Publicación de eventos clave que otros módulos puedan suscribirse, como:
    * Póliza emitida.
    * Póliza suspendida.
    * Siniestro declarado.

* Debe haber **procesos disparados por eventos**, por ejemplo:
  * Procesos que reaccionan a mensajes en colas o tópicos.
  * Procesos que se lanzan cuando se guarda un comprobante en el almacenamiento de archivos.
  * Tareas programadas (por ejemplo, verificación nocturna de pólizas próximas a vencer).

La solución debe **favorecer funciones/eventos serverless** frente a contenedores complejos y máquinas virtuales para la mayor parte de la lógica.

---

##### 3.6. Datos y almacenamiento

Debes diseñar al menos tres tipos de almacenamiento:

**1. Base de datos relacional (transaccional) para:**

* Clientes. 
* Pólizas. 
* Operaciones/pagos.
* Estados de siniestros.

**2. Almacén NoSQL para:**

* Eventos del dominio (póliza emitida, pago registrado, suspensión, etc.).
* Telemetría funcional (logs de negocio, trazas simplificadas de procesos).

**3. Almacenamiento de objetos para:**

* Comprobantes digitales (vouchers, PDFs de pólizas).
* Archivos generados en el proceso de onboarding (por ejemplo, fotos del documento, contratos firmados digitalmente).

---

##### 3.7. Entrega y publicación hacia Internet

Debes proponer un esquema de **entrada de tráfico** que contemple:

* **Punto de entrada para:**
  * Portal web.
  * APIs consumidas por la app móvil.
  * API B2B para el partner. 

* **Mecanismos básicos de protección frente a ataques web:**
  * Filtrado de tráfico malicioso.
  * Protección contra ataques comunes (injecciones, etc.).

* Balanceo de tráfico y, si lo consideras razonable, algún mecanismo global que pueda soportar más de una región en el futuro.

---

#### 4. Entregables que debes producir

Debes entregar **dos vistas de arquitectura**:

---

##### a) Arquitectura de Infraestructura (Física / Red)

Incluye al menos:

* **Región o regiones** que utilizarás y **justificación** (latencia, cercanía a los clientes, cumplimiento regulatorio).

* Uso o no de **zonas de disponibilidad** y la justificación. 

* Organización de **grupos de administración, suscripciones y grupos de recursos**.

* Diseño de la **red virtual**:
  * Subredes por capas (frontend, backend, datos, integración, gestión).
  * Rutas y reglas de seguridad entre subredes.
  * Componente(s) central(es) de inspección (firewall o equivalente).

* Esquema de **conectividad**:
  * Hacia internet. 
  * Hacia el partner (sea únicamente por internet pública o si justificas algún tipo de conexión privada, siempre manteniendo el modelo 100% cloud de ambos lados).

* Estrategia de **DNS** (público y, si aplica, privado) y puntos de entrada de tráfico (balanceadores, gateways, etc.).

---

##### b) Arquitectura Lógica (Aplicaciones / Solución)

Incluye al menos:

* Definición de **3 a 5 módulos de negocio/microservicios**, por ejemplo:
  * Onboarding y contratación de pólizas.
  * Gestión de pólizas y pagos.
  * Gestión de siniestros simples.
  * Integración con partner. 
  * Portal interno de operaciones/soporte/riesgo. 

* Diseño de **APIs**:
  * Para app móvil y portal web (cliente final).
  * Para el partner externo (BrokerHub).

* Decisión de dónde se ejecutan: 
  * Frontends web. 
  * Lógica de negocio (priorizando ejecución en plataformas serverless/event-driven).
  * Procesos de backoffice y tareas programadas.

* Uso de **mensajería** (colas/tópicos) y eventos para desacoplar procesos.

* Diseño de la **capa de datos**:
  * Esquema general de la base de datos relacional.
  * Uso del almacén NoSQL para eventos. 
  * Uso del almacenamiento de objetos para comprobantes y documentación de onboarding.

* Diseño de **caché distribuida**:
  * Qué datos se cachean.
  * Cómo impacta esto en la reducción de carga sobre las bases de datos. 

* Exposición de **endpoints hacia Internet** con protección básica: 
  * Filtrado de tráfico. 
  * Consideraciones de limitación de tasa (rate limiting) a nivel conceptual.

---

### Sección B – Guía / Rúbrica para el estudiante (auto-evaluación)

Utiliza la siguiente **checklist** para auto-evaluar tu solución antes de entregarla. 

Marca con "[x]" aquello que hayas cubierto adecuadamente y revisa lo que quede en blanco. 

---

#### 1. Alineamiento con el caso

- [ ] ¿He cubierto el **onboarding de clientes** adaptado al contexto de seguros (registro de cliente + datos del riesgo:  vehículo o salud, etc.)?
- [ ] ¿He definido **operaciones básicas** sobre la póliza (consulta de estado, pagos de prima, cambios de plan, acciones simples como suspensión/reanudación)?
- [ ] ¿He modelado al menos **una integración con un partner externo** vía API (por ejemplo, un marketplace/comparador que envía solicitudes de emisión)?
- [ ] ¿He incluido un **portal interno simple** para operaciones/soporte/riesgo (visualizar pólizas, bloquear/reanudar, marcar en revisión, ver siniestros)?
- [ ] ¿Mi solución se mantiene **100% cloud**, sin datacenter propio ni servidores on-premise ni "conexiones al datacenter de la empresa"? 

---

#### 2. Infraestructura / Red

- [ ] ¿He definido la(s) **región(es)** de la nube donde se desplegará la solución y justificado la elección (cercanía a clientes, cumplimiento, latencia)?
- [ ] ¿He indicado si uso o no **zonas de disponibilidad**, y por qué?
- [ ] ¿He estructurado **grupos de administración, suscripciones y grupos de recursos** de forma lógica (por entorno y/o dominio funcional)?
- [ ] ¿He diseñado una **red virtual** con **subredes separadas por capas** (frontend, backend, datos, integración, gestión)?
- [ ] ¿He considerado **DNS** (público y, si aplica, privado) y el **punto de entrada de tráfico** (algún tipo de balanceo/gateway frontal)?

---

#### 3. Seguridad y segmentación

- [ ] ¿He definido **reglas de seguridad** entre subredes (quién puede hablar con quién y en qué puertos)?
- [ ] ¿He considerado algún **componente central de inspección** de tráfico (firewall o equivalente)?
- [ ] ¿He evitado exponer las **bases de datos directamente a internet**?
- [ ] ¿He definido cómo se realiza el **acceso seguro a entornos administrativos** (por ejemplo, IPs permitidas, identidades específicas, VPN u otro mecanismo controlado)?

---

#### 4. Arquitectura lógica / módulos de negocio

- [ ] ¿He definido entre **3 y 5 módulos de negocio/microservicios** claramente delimitados (por ejemplo:  onboarding, pólizas/pagos, siniestros, integración partner, portal interno)?
- [ ] ¿He diseñado **APIs internas y externas** coherentes con los flujos de negocio (app móvil, web, partner)?
- [ ] ¿He priorizado el uso de **servicios serverless y event-driven** (por ejemplo, funciones disparadas por eventos, colas, tareas programadas) sobre contenedores complejos o VMs para la lógica principal?
- [ ] Si he propuesto contenedores o clústeres, ¿he **justificado claramente** por qué son necesarios (runtime específico, dependencia particular, etc.)?

---

#### 5. Datos, mensajería y caché

- [ ] ¿He propuesto al menos una **base de datos relacional** para la información estructurada crítica (clientes, pólizas, pagos, siniestros)?
- [ ] ¿He considerado algún **almacén NoSQL** para eventos del dominio, telemetría o datos semiestructurados?
- [ ] ¿He incluido **almacenamiento de objetos** para documentos y comprobantes (polizas en PDF, vouchers, documentos de onboarding)?
- [ ] ¿He incorporado **mensajería** (colas y/o tópicos) para desacoplar procesos y soportar procesamiento asíncrono (notificaciones, auditoría, integración interna)?
- [ ] ¿He propuesto un **mecanismo de caché distribuida** para reducir latencia y aliviar la carga de las bases de datos en las operaciones más consultadas?

---

#### 6. Gobernanza, entornos y costos

- [ ] ¿He separado al menos los entornos **Dev/Test/Prod** a nivel de suscripciones y/o grupos de recursos?
- [ ] ¿He considerado **políticas básicas** (restricción de tipos de recursos, tamaños máximos, reglas de seguridad mínimas, etc.)?
- [ ] ¿He definido o sugerido el uso de **etiquetas (tags)** para control de costos, dueño de aplicaciones y entornos?
- [ ] ¿He favorecido servicios **PaaS/serverless** para reducir complejidad operativa y optimizar costos frente a VMs o clusters complejos?

---

#### 7. Errores frecuentes a evitar (revísalos contra tu diseño)

Asegúrate de NO caer en los siguientes errores:

- [ ] Poner **todo en una sola subnet** y en un único grupo de recursos, sin separación lógica ni por entorno.
- [ ] **Exponer bases de datos directamente a internet** (IPs públicas, puertos abiertos sin control).
- [ ] No usar **mensajería ni eventos** a pesar de que el caso requiere procesos asíncronos (notificaciones, auditoría, integración interna).
- [ ] Diseñar conexiones hacia un supuesto **"datacenter propio" o infraestructura on-premise**, lo cual rompe la premisa 100% cloud.
- [ ] Resolver todos los módulos únicamente con **máquinas virtuales** o con un único clúster de contenedores, ignorando opciones de **plataformas administradas y serverless**. 
- [ ] Definir más de **5–6 microservicios/módulos principales**, haciendo la solución innecesariamente compleja para el objetivo de este laboratorio. 
- [ ] Diseñar una solución tan **recargada funcionalmente** (demasiados productos, procesos, reglas complejas) que pierda el foco de demostrar una arquitectura clara, simple y bien estructurada sobre la nube.

---

Si al revisar esta lista detectas varios de estos errores en tu propuesta, corrige tu diseño antes de darlo por finalizado. 