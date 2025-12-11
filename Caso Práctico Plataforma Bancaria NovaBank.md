# Caso Práctico: Plataforma Bancaria "NovaBank"

## Plataforma bancaria "NovaBank" – Cuentas y tarjetas 100% en la nube

---

### 1. Contexto de la empresa

Eres arquitecto/a de soluciones en **NovaBank**, una startup de banca 100% digital que nace directamente en la nube, sin ningún sistema previo ni datacenter físico. 

#### NovaBank ofrece: 

* **Cuentas digitales** en moneda local, asociadas a una tarjeta virtual y, opcionalmente, una tarjeta física. 
* **Pagos y transferencias simples** (entre cuentas NovaBank y a otros bancos).
* **Recargas de billeteras y servicios** (por ejemplo, recarga de celular, pago de servicios básicos) mediante un socio externo.
* **Operación inicial** en un solo país, con un plan de expansión a un segundo país en los próximos 12–18 meses. 

#### Características clave de la empresa:

* Es una **fintech bancaria 100% digital**, sin sucursales físicas.
* Sus clientes son principalmente **personas naturales** y, en una segunda fase, **pequeñas empresas**.
* Los **canales** son completamente digitales: 
  * Aplicación móvil. 
  * Portal web.
  * APIs hacia partners (por ejemplo, un socio que actúa como agregador de pagos de servicios).

#### Restricciones y premisas:

* **No existe infraestructura on-premise** ni datacenter propio.
* Todo se construirá sobre **servicios cloud**:  red, cómputo, datos, integración y seguridad.
* El caso está enfocado en pocos procesos, pero debe obligarte a diseñar una arquitectura cloud completa y coherente. 

---

### 2. Objetivo general de la plataforma

Tú y tu equipo deben diseñar la **arquitectura de referencia** de la plataforma bancaria central de NovaBank, cubriendo: 

* **Onboarding digital** de clientes. 
* **Operaciones básicas** sobre la cuenta principal (consulta, movimientos, pagos sencillos).
* **Integración con un partner externo** que ejecuta recargas/pagos de servicios.
* Un **portal interno mínimo** para operaciones, soporte y gestión de riesgo. 

La aplicación debe ser funcionalmente sencilla, pero diseñada de forma que recorra todas las capas de arquitectura: 

* Frontend. 
* APIs y lógica de negocio. 
* Integración y mensajería.
* Datos. 
* Seguridad, gobernanza y red.

---

### 3. Alcance funcional (deliberadamente limitado pero completo a nivel arquitectónico)

El caso se centra en un conjunto pequeño de capacidades clave, adaptadas al dominio banca digital. 

---

#### 3.1 Onboarding de clientes

Debes diseñar cómo funcionará el proceso de alta de un nuevo cliente, tanto desde la app móvil como desde el portal web: 

##### Registro inicial: 

El cliente se registra con: 

* Nombre completo.
* Documento de identidad.
* Número de teléfono.
* Correo electrónico.
* Dirección. 

Debes considerar **validaciones básicas** (formato, unicidad de documento, etc.).

##### Verificación de identidad mediante servicios externos:

* NovaBank **no implementará su propio motor de verificación**. 
* Se consumen uno o más **servicios externos** (por ejemplo, verificación de documento, validación de identidad, listas de riesgo).
* La plataforma debe llamar a estos servicios a través de una **capa de integración bien definida**.

##### Creación de la "cuenta principal":

Una vez validado el cliente, se crea: 

* Una **cuenta digital** en moneda local.
* Una **tarjeta virtual** vinculada a esa cuenta. 

Se registran los parámetros esenciales:

* Estado de la cuenta (activa, bloqueada, en revisión).
* Límites básicos de operación (montos máximos diarios, etc.).

##### Almacenamiento de documentación de onboarding:

Se almacena la información de respaldo, por ejemplo:

* Fotos de documentos. 
* Formularios en PDF.
* Comprobantes de aceptación de términos y condiciones. 

Debes diseñar **dónde se almacenan estos datos**, tanto estructurados como no estructurados.

---

#### 3.2 Operaciones básicas sobre la cuenta principal

Una vez que el cliente está dado de alta, debe poder realizar algunas operaciones esenciales a través de la app y el portal web:

##### Consulta de saldo y movimientos:

El cliente consulta:

* Saldo disponible.
* Lista de movimientos recientes (depósitos, pagos, recargas, comisiones).

##### Registro de una operación simple de pago o recarga:

El caso debe contemplar al menos una de estas dos variantes (puedes incluir ambas si lo deseas, pero no es obligatorio complicarlo de más):

**Pago simple a un tercero:**

* El cliente realiza un pago a otra cuenta NovaBank o a un banco externo.
* Se registra la operación y se refleja en los movimientos de la cuenta.

**Recarga de billetera o servicio** (por ejemplo, recarga de celular):

* El cliente elige el servicio a recargar (por ejemplo, operador móvil, servicio básico).
* Autoriza el débito de su cuenta.
* La plataforma registra la operación y genera un comprobante.

##### Operación de interacción adicional:

Debe existir al menos una acción administrativa simple que el cliente pueda solicitar:

* Congelamiento temporal de la tarjeta (bloqueo preventivo).
* Reactivación de tarjeta. 
* Ajuste de un límite de consumo (dentro de rangos preestablecidos).

Estas operaciones deben quedar **registradas** y ser **visibles** desde el portal interno para monitoreo. 

---

#### 3.3 Integración con un partner externo vía API

NovaBank se integra con un **partner externo** que actúa como **agregador de pagos de servicios y recargas**. 

* Este partner **no tiene acceso directo** a la base de datos de NovaBank. 
* La integración se realiza mediante **APIs expuestas por NovaBank**. 

##### Flujo mínimo que debes considerar:

**1. El partner invoca una API expuesta por NovaBank para:**

* Ejecutar una recarga. 
* Ejecutar un pago de servicio a nombre de un cliente NovaBank. 

**2. La plataforma de NovaBank debe:**

**Validar:**

* Que la cuenta esté activa.
* Que la tarjeta asociada no esté bloqueada por riesgo. 
* Que el país de operación y otros parámetros cumplan reglas básicas.

**Registrar la operación:**

* Registro en la base de datos transaccional.
* Registro en algún tipo de bitácora o eventos para auditoría.

**3. La respuesta de la API al partner debe incluir:**

* Estado de la operación (éxito, rechazado, en revisión).
* Identificadores necesarios para conciliación posterior. 

Las reglas de negocio deben ser simples; no estás diseñando un motor completo de scoring o fraude, pero sí debes considerar cómo se podría conectar con uno en el futuro (sin implementarlo por completo).

---

#### 3.4 Portal interno mínimo (operaciones / soporte / riesgo)

Debes contemplar un **portal interno web**, accesible solo al personal de NovaBank, con al menos estas capacidades:

##### Visualizar lista de clientes y cuentas:

* Estado de cada cuenta (activa, bloqueada, en revisión).
* Límites configurados. 

##### Visualizar un historial básico de operaciones:

* Pagos.
* Recargas.
* Bloqueos/desbloqueos de tarjeta.
* Ajustes de límites.

##### Ejecutar acciones administrativas simples:

* Bloquear/desbloquear una cuenta o tarjeta.
* Marcar una cuenta como "en revisión".
* Revertir una recarga o pago reciente (cuando esté dentro de una ventana limitada).

No se requieren más funcionalidades. El portal es simple, pero debe estar integrado con la misma plataforma de negocio y respetar las capas de seguridad y segmentación.

---

### 4. Requisitos no funcionales

Estos requisitos tienen el objetivo de obligarte a pensar en todas las capas arquitectónicas. 

---

#### 4.1 Alta disponibilidad y resiliencia

* La plataforma debe ser **tolerante a fallas** de componentes individuales.
* Debes considerar si usas o no **múltiples zonas de disponibilidad** dentro de una misma región, y justificarlo.
* Define una aproximación básica de **recuperación ante desastres**, contemplando: 
  * Uso de otra región de respaldo (aunque sea solo a nivel de datos/backups).
  * Estrategia de respaldo de datos transaccionales y documentos. 

---

#### 4.2 Seguridad y segmentación de red

Debes diseñar una **red virtual en la nube** con segmentación por capas, considerando al menos:

* Subred de **presentación** (frontends web y entrada de tráfico público).
* Subred de **servicios de negocio / APIs**.
* Subred de **datos**. 
* Subred de **integración/mensajería**.
* Subred de **gestión/administración** (si lo consideras necesario).

##### Además: 

* Las bases de datos **no deben ser accesibles directamente desde internet**.
* El acceso administrativo debe restringirse: 
  * Por direcciones de red.
  * Por mecanismos de autenticación y autorización fuerte.
* Debes definir **reglas de seguridad entre subredes** y, si corresponde, el uso de un **componente central de inspección de tráfico** (equivalente a un firewall de próxima generación).

##### Considera la necesidad de nombres de dominio:

* Públicos (para app y portal web).
* Internos (para servicios internos y APIs privadas).

---

#### 4.3 Gobernanza, entornos y organización lógica

La plataforma debe considerar **múltiples entornos** (por ejemplo, Dev, Test, Prod). Debes proponer cómo:

* Organizar **grupos de administración** (si aplica).
* Separar **suscripciones** (por ejemplo, una para no productivo y otra para productivo, o incluso segregación por dominio).
* Estructurar **grupos de recursos lógicos** por: 
  * Entorno. 
  * Dominio funcional (por ejemplo, core bancario, integración, datos, monitoreo).

##### También debes incluir ideas básicas de: 

**Políticas** que controlen:

* Tipos de recursos que se pueden crear.
* Ubicaciones permitidas.
* Requisitos de etiquetas. 

**Etiquetado de recursos** para: 

* Costos.
* Entorno.
* Propietario. 
* Aplicación/módulo. 

---

#### 4.4 Escalabilidad y picos de tráfico

NovaBank espera **picos de tráfico** en situaciones como:

* Campañas de marketing digital para captar nuevos clientes.
* Promociones con el partner de pagos de servicios.
* Lanzamiento de nuevos beneficios. 

##### Debes diseñar la solución de forma que:

* Los componentes expuestos a internet (frontends y APIs) puedan **escalar automáticamente** con la demanda.
* Se minimice el **acoplamiento entre componentes** para evitar cuellos de botella.
* Se aprovechen mecanismos de **caché distribuida** para: 
  * Reducir la presión sobre las bases de datos. 
  * Mejorar la latencia en consultas frecuentes (por ejemplo, configuraciones, catálogos, algunas vistas de datos no críticos en tiempo real).

---

#### 4.5 Procesamiento asíncrono y orientación a eventos

No todas las operaciones deben procesarse de forma síncrona.  Debes contemplar el uso de **mensajería y eventos** para:

* Enviar notificaciones al cliente (por ejemplo, confirmación de pago o recarga).
* Registrar eventos para auditoría. 
* Integrar procesos de conciliación o reporting diferido.

##### Ejemplos de eventos:

* "Cuenta creada". 
* "Pago ejecutado".
* "Recarga aprobada".
* "Tarjeta bloqueada". 

Estos eventos deben publicarse mediante un mecanismo de **colas y/o tópicos**, permitiendo que otros módulos los consuman de manera asíncrona.

##### Además, contempla procesos disparados automáticamente cuando:

* Llega un mensaje a una cola. 
* Se registra un nuevo evento.
* Aparece un nuevo archivo de comprobante en el almacenamiento de objetos. 
* Se alcanza un horario (tareas periódicas, como cierres de día).

La intención es que pienses en **funciones o tareas event-driven** como primera opción, antes que en soluciones basadas en máquinas virtuales o clústeres complejos. 

---

#### 4.6 Datos y almacenamiento

Debes diseñar la **capa de datos** considerando:

##### Base de datos relacional para:

* Clientes.
* Cuentas.
* Tarjetas.
* Operaciones básicas (pagos, recargas, bloqueos, reversas).

##### Algún tipo de almacenamiento NoSQL para:

* Eventos. 
* Telemetría funcional.
* Logs de negocio que requieran consulta flexible.

##### Almacenamiento de objetos para: 

* Comprobantes de operaciones (boletas, vouchers).
* Documentación de onboarding (imágenes, PDFs).
* Archivos de configuración o plantillas.

##### Debes tener en cuenta:

* Estrategias de respaldo y retención.
* Separación de datos por entorno.
* Implicancias de crecimiento futuro.

---

#### 4.7 Entrega y publicación hacia internet

Tu diseño debe incluir un **punto de entrada unificado** (o una estructura clara) para:

* Portal web.
* APIs consumidas por la app móvil.
* API expuesta al partner externo.

##### Además, debes considerar:

* **Protección frente a ataques web** (inyección, ataques de capa 7, etc.).
* **Balanceo de tráfico** entre instancias de los componentes de frontend y APIs.
* Uso de un **punto de entrada global** (similar a un front door) si lo consideras necesario para: 
  * Mejorar latencias.
  * Soportar expansión a un segundo país. 

---

### 5. Entregables del alumno

Tu trabajo debe incluir, como mínimo, dos vistas principales de la solución:

---

#### 5.1 Arquitectura de Infraestructura (Física / Red)

En esta vista debes documentar:

##### Región o regiones que utilizarás y su justificación:

* Cercanía a los clientes.
* Cumplimiento regulatorio.
* Latencia. 

##### Uso o no de zonas de disponibilidad, y por qué. 

##### Organización lógica: 

* Grupos de administración (si los incluyes).
* Suscripciones.
* Grupos de recursos (por entorno y/o dominio).

##### Red virtual y subredes, respetando la separación por capas:

* Frontend.
* Backend/APIs.
* Datos. 
* Integración/mensajería.
* Gestión/administración.

##### Componentes de seguridad de red:

* Segmentación. 
* Reglas entre subredes.
* Uso de un firewall o componente equivalente de inspección. 

##### Conectividad con terceros:

* Con internet (entrada y salida).
* Con el partner (por ejemplo, a través de internet o un canal dedicado en la nube).
* **Recuerda:** no se permite conexión a un datacenter propio. 

##### DNS: 

* Dominios públicos para canales externos.
* Dominios internos para servicios internos (si lo consideras necesario).

##### Balanceo de carga y entrada de tráfico web:

* Cómo distribuyes el tráfico hacia tus componentes de frontend y APIs. 

Puedes presentar esta vista en forma de **diagrama de red** y una breve explicación. 

---

#### 5.2 Arquitectura Lógica (Aplicaciones / Solución)

En esta vista debes proponer y justificar: 

##### 1. Módulos de negocio / microservicios (entre 3 y 5, por ejemplo):

* Onboarding de clientes.
* Gestión de cuentas y tarjetas.
* Pagos y recargas.
* Integración con partner. 
* Portal interno / backoffice.

##### 2. APIs internas y externas:

* APIs para la app móvil y el portal web.
* APIs expuestas al partner. 
* APIs internas para colaboración entre módulos.

##### 3. Plataforma de ejecución:

* Dónde se ejecutan los módulos de negocio.
* Qué partes implementas como procesos event-driven / funciones sin servidor.
* Qué componentes, si alguno, justificarían contenedores o máquinas virtuales.

##### 4. Uso de mensajería y eventos:

* Qué eventos publicas. 
* Qué colas o tópicos utilizas.
* Qué procesos se disparan asíncronamente.

##### 5. Diseño de la capa de datos:

* Qué información va a la base relacional.
* Qué información va a almacenes NoSQL.
* Qué tipo de archivos se almacenan en objetos.

##### 6. Diseño de caché distribuida:

* Qué datos cacheas.
* Cómo reduces la carga en las bases de datos. 

##### 7. Exposición de endpoints hacia internet y protección básica:

* Puntos de entrada. 
* Capa de protección (por ejemplo, firewall de aplicaciones web, limitación de tasas de petición a nivel conceptual).

Puedes presentar esta vista mediante un **diagrama lógico de componentes** y una explicación que justifique tus decisiones, enfatizando el uso de servicios administrados y serverless cuando sea posible.

---

## Sección B – Guía / Rúbrica para el estudiante (auto-evaluación)

Utiliza el siguiente checklist para revisar tu solución antes de entregarla. 

---

### 1. Alineamiento con el caso

- [ ] ¿He cubierto el **onboarding digital de clientes** adaptado al contexto bancario (registro, verificación externa de identidad, creación de cuenta y tarjeta)?
- [ ] ¿He definido **operaciones básicas sobre la cuenta principal** (consulta de saldo, movimientos, pago simple y/o recarga de servicios)?
- [ ] ¿He modelado al menos **una integración con un partner externo vía API** (por ejemplo, agregador de pagos de servicios)?
- [ ] ¿He incluido un **portal interno simple** para operaciones/soporte/riesgo (bloqueos, revisión, reversas)?
- [ ] ¿Mi solución se mantiene **100% cloud**, sin datacenter propio ni servidores on-premise?

---

### 2. Infraestructura / Red

- [ ] ¿He definido la(s) **región(es)** donde se ejecutará la solución y he justificado mi elección?
- [ ] ¿He indicado si uso o no **zonas de disponibilidad**, explicando por qué?
- [ ] ¿He estructurado **grupos de administración, suscripciones y grupos de recursos** de manera lógica (por entorno y/o dominio funcional)?
- [ ] ¿He diseñado una **red virtual segmentada** con subredes separadas por capas (frontend, backend/APIs, datos, integración, gestión)?
- [ ] ¿He considerado **DNS** (público y, si aplica, privado) y el **punto de entrada de tráfico** (balanceo, front door, etc.)?

---

### 3. Seguridad y segmentación

- [ ] ¿He definido **reglas de seguridad claras entre subredes** (qué puede hablar con qué y por qué)?
- [ ] ¿He considerado al menos un **componente central de inspección** (firewall o similar) para tráfico entrante/saliente crítico?
- [ ] ¿He evitado **exponer directamente las bases de datos a internet**?
- [ ] ¿He definido cómo se realiza el **acceso seguro a entornos administrativos** (por ejemplo, jump hosts, VPN, controles de identidad adecuados)?

---

### 4. Arquitectura lógica / microservicios

- [ ] ¿He definido entre **3 y 5 módulos de negocio/microservicios** claramente delimitados (onboarding, core de cuentas, pagos/recargas, partner, portal interno)?
- [ ] ¿He diseñado **APIs internas y externas** coherentes con los flujos del caso (app móvil, portal web, partner)?
- [ ] ¿He priorizado el uso de **servicios serverless/event-driven** (funciones y tareas disparadas por eventos) sobre contenedores o VMs para la lógica que no requiere infraestructura dedicada?
- [ ] Si he propuesto **contenedores o clústeres**, ¿he justificado claramente por qué son necesarios (por ejemplo, requisitos de runtime específicos)?

---

### 5. Datos, mensajería y caché

- [ ] ¿He propuesto una **base de datos relacional** para la información estructurada crítica (clientes, cuentas, tarjetas, operaciones)?
- [ ] ¿He considerado algún **almacén NoSQL** para eventos, telemetría o datos semiestructurados de auditoría o trazabilidad?
- [ ] ¿He incluido **almacenamiento de objetos** para documentos de onboarding y comprobantes (vouchers, boletas)?
- [ ] ¿He incorporado **mensajería (colas/tópicos)** para desacoplar procesos y soportar procesamiento asíncrono (notificaciones, auditoría, conciliaciones)?
- [ ] ¿He propuesto un mecanismo de **caché distribuida** para reducir la latencia y aliviar la carga de las bases de datos en consultas frecuentes?

---

### 6. Gobernanza y costos

- [ ] ¿He separado claramente al menos los entornos **Dev/Test/Prod** a nivel de suscripciones y/o grupos de recursos?
- [ ] ¿He considerado **políticas básicas** (restricción de tipos de recursos, ubicaciones, tamaños, etc.) y etiquetado obligatorio para control de costos y trazabilidad?
- [ ] ¿He favorecido **servicios PaaS/serverless** para reducir complejidad operativa y optimizar costos, en lugar de apoyarme principalmente en máquinas virtuales o clústeres complejos? 

---

### 7. Errores frecuentes a evitar

Revisa que tu solución **no incurra** en ninguno de estos errores:

- [ ] Poner **todo en una sola subred** y en un único grupo de recursos, sin separación lógica ni por entorno. 
- [ ] **Exponer bases de datos directamente a internet** (por IP pública o puertos abiertos).
- [ ] **No usar mensajería ni eventos**, a pesar de que el caso requiere procesos asíncronos (notificaciones, auditoría, conciliación).
- [ ] Diseñar conexiones a un **"datacenter propio" o infraestructura on-premise**, rompiendo la premisa de solución 100% cloud. 
- [ ] Resolver todos los módulos únicamente con **máquinas virtuales** o con un único **clúster de contenedores**, ignorando opciones serverless/PaaS para la lógica de negocio y procesamiento event-driven. 
- [ ] Definir más de **5–6 microservicios principales**, volviendo la solución innecesariamente compleja para el objetivo del laboratorio.

---

Si marcas alguno de estos ítems como verdadero, revisa tu diseño y ajústalo para alinearlo mejor a los objetivos del caso y a las buenas prácticas de arquitectura cloud. 