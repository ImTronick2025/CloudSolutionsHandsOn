# Caso Práctico: Plataforma "BookCloud Now"

## Plataforma "BookCloud Now" – Venta de libros 100% en la nube

---

### 1. Contexto de la empresa

"**BookCloud Now**" es una startup 100% digital dedicada a la venta de libros online, tanto en formato físico como en formato digital (eBooks).

La empresa nace directamente en la nube y no cuenta con ningún tipo de infraestructura on-premise. Todo el ecosistema (frontends, APIs, datos, integraciones) será construido sobre servicios cloud.

#### Características del negocio: 

**Sector:** e-commerce / venta de libros online. 

**Productos y servicios:**

* Libros físicos (impresos) enviados a domicilio. 
* Libros digitales (eBooks) descargables y/o accesibles desde una "biblioteca digital" del cliente.
* Opcionalmente, bundles sencillos (ej.: libro físico + ebook, colecciones de autor, etc.).

**Clientes objetivo:**

* Personas naturales (lectores individuales).
* En una segunda fase, podrían atender pequeñas librerías o empresas (compras corporativas simples), pero esa fase no forma parte del alcance actual.

**Canales digitales:**

* **Portal web** para compra de libros. 
* **Aplicación móvil** (app cliente) para navegación del catálogo, compras rápidas y acceso a la biblioteca digital.
* **APIs para partners**, por ejemplo: 
  * Marketplaces que venden libros de BookCloud Now.
  * Plataformas de lectura o membresías que necesitan validar acceso a eBooks. 

#### Plan de crecimiento (visión):

* Empezar en un país (por ejemplo, un país de Latinoamérica).
* En 1–2 años, expandirse a un segundo país de la región.
* Aumentar el catálogo y lanzar campañas fuertes de marketing estacional (Black Friday, campaña navideña, ferias del libro, lanzamiento de best-sellers, etc.).

#### Restricciones clave:

La startup es **100% cloud**:

* No hay datacenter propio. 
* No se deben considerar servidores on-premise. 
* Cualquier integración externa será vía APIs de terceros o servicios SaaS (pasarelas de pago, plataformas de logística, marketplaces, etc.).

---

### 2. Alcance funcional (limitado pero completo a nivel arquitectónico)

El caso se centra en un conjunto reducido de capacidades, suficientes para obligarte a diseñar toda la arquitectura cloud: 

---

#### 2.1 Onboarding de clientes

Los usuarios deben poder registrarse desde el portal web y desde la app móvil: 

##### Registro con: 

* Nombre completo.
* Documento de identidad.
* Correo electrónico.
* Número de teléfono. 
* Dirección principal de envío (para libros físicos).

##### Verificación básica:

* Verificación básica del correo electrónico y/o teléfono (puede ser por código de verificación simple).
* Posible validación mínima de identidad usando uno o más servicios externos (por ejemplo, un servicio SaaS de verificación de correo/teléfono o antifraude básico).

##### Una vez completado el registro:

* Se crea una cuenta de cliente en el sistema.
* Se prepara el "espacio" para su biblioteca digital (aunque inicialmente esté vacía).

---

#### 2.2 Operaciones básicas sobre la cuenta / servicio principal

El "servicio principal" en este contexto se compone de:

* La cuenta del cliente. 
* Su historial de pedidos.
* Su biblioteca digital (libros digitales comprados) y, opcionalmente, listas de deseos. 

##### La solución debe contemplar, como mínimo, las siguientes operaciones:

**Consulta de catálogo y detalle de libros**

* Listar libros por categoría, autor, editorial. 
* Ver detalles de un libro (sin entrar en motores de recomendación complejos).

**Gestión de carrito y creación de pedido**

* Agregar libros (físicos o digitales) a un carrito.
* Crear un pedido a partir del carrito. 

**Pago del pedido**

* Integración con un proveedor externo de pagos (pasarela/pasarelas).
* Registrar el estado del pago (pendiente, aprobado, rechazado).

**Gestión básica de pedidos**

* Consultar el estado del pedido (en preparación, enviado, entregado).
* Para libros digitales, acceso inmediato a la biblioteca digital cuando el pago es aprobado.

**Una operación adicional sencilla, por ejemplo:**

* Cancelación de un pedido antes de ser preparado.
* Solicitud de reembolso parcial o total (sin entrar en reglas complejas).
* Actualización de datos personales del cliente.

---

#### 2.3 Integración con un partner externo vía API

Define al menos un partner principal, por ejemplo:

##### Una plataforma de logística (agregador de envíos) que gestiona envíos físicos. 

La plataforma de BookCloud Now debe:

* Exponer una API para crear órdenes de envío.
* O bien consumir la API del partner logístico para registrar el envío y obtener un código de seguimiento.

##### Alternativamente, un marketplace de terceros que vende libros de BookCloud Now: 

Debe existir una API expuesta por BookCloud Now para:

* Consultar catálogo disponible.
* Crear pedidos en nombre del marketplace. 

##### En cualquier caso, esta integración debe cumplir: 

* Comunicación vía APIs seguras.
* Validación de credenciales del partner.
* Registro de la operación en la plataforma de BookCloud Now (pedido, envío, etc.).

##### Reglas de negocio sencillas, sin motores complejos:

* Por ejemplo:  no generar una orden de envío si el pago no está aprobado. 

---

#### 2.4 Portal interno mínimo (backoffice) para operaciones / soporte / riesgo

Se requiere un portal interno (solo para personal de la startup) con capacidades básicas:

##### Consulta de clientes: 

* Buscar clientes por nombre, correo o documento. 
* Ver su historial de pedidos. 

##### Consulta y gestión de pedidos:

* Ver estado de los pedidos (pendiente de pago, en preparación, enviado, entregado, cancelado).
* Ver detalles básicos del envío (si aplica): número de seguimiento, fecha estimada. 

##### Acciones administrativas simples, por ejemplo:

* Marcar un pedido como "en revisión" por sospecha de fraude.
* Cancelar o revertir un pedido reciente (si la política simple lo permite).
* Bloquear temporalmente una cuenta de cliente en caso de situaciones de riesgo evidentes.

No se deben agregar más capacidades de negocio.  El objetivo es que, con este alcance reducido, igual tengas que pensar en: 

* Estructura de red. 
* Segmentación. 
* APIs.
* Mensajería. 
* Datos. 
* Seguridad.
* Escalabilidad. 
* Gobernanza.

---

### 3. Requisitos no funcionales

Estos requisitos están diseñados para obligarte a considerar todos los aspectos arquitectónicos relevantes. 

---

#### 3.1 Alta disponibilidad y resiliencia

La plataforma debe estar disponible durante las 24 horas del día, con especial atención a: 

* Horas pico de compra.
* Campañas de marketing (ej.: Black Friday).

##### Debes considerar:

* Uso o no uso de múltiples zonas de disponibilidad, con justificación.
* Estrategia básica de recuperación ante desastres: 
  * Uso de otra región como respaldo.
  * Copias de seguridad periódicas de datos críticos.
  * Capacidad de restaurar la plataforma en un tiempo razonable.

---

#### 3.2 Seguridad y segmentación de red

Debes proponer una separación de capas de red, por ejemplo:

* Capa de **presentación** (frontends web / móviles).
* Capa de **servicios / APIs**. 
* Capa de **datos**.
* Capa de **integración/mensajería**.
* Capa de **gestión/administración**.

##### Las bases de datos no pueden ser accesibles directamente desde internet. 

##### El acceso administrativo debe estar restringido: 

* Solo a usuarios autorizados.
* Desde redes definidas o con mecanismos fuertes de autenticación. 

##### Debes incluir:

* Reglas de seguridad entre subredes. 
* Un componente central de inspección de tráfico (firewall o equivalente).

##### Debes definir una estrategia básica de nombres de dominio:

* Para el portal web público.
* Para las APIs del canal móvil.
* Para APIs dedicadas a partners. 
* Opcionalmente, dominios internos para servicios internos/administrativos.

---

#### 3.3 Gobernanza y organización de recursos

Debes proponer cómo organizar los recursos de la plataforma en la nube:

##### Separación de entornos:

* Al menos:  Desarrollo, Pruebas y Producción. 

##### Debes plantear cómo se separan usando: 

* Grupos de administración.
* Suscripciones.
* Grupos de recursos.

##### Debes incluir consideraciones de: 

* Políticas básicas de cumplimiento (por ejemplo, limitar tipos de recursos).
* Etiquetado obligatorio para: 
  * Costos. 
  * Entorno.
  * Aplicación/módulo. 
  * Propietario. 

---

#### 3.4 Escalabilidad y picos de tráfico

La arquitectura debe soportar picos de tráfico durante:

* Campañas de descuento. 
* Lanzamientos de libros populares. 

##### Debes considerar: 

* Autoescalado de componentes expuestos a internet (frontends y APIs).
* Uso de algún tipo de caché distribuida para: 
  * Responder más rápido a consultas de catálogo.
  * Reducir la carga sobre las bases de datos.

---

#### 3.5 Procesamiento asíncrono y desacoplamiento

Debes incorporar mensajería y eventos para procesos asíncronos, por ejemplo:

##### Encolar tareas como:

* Envío de correos de confirmación de pedido.
* Notificaciones a clientes (pedido en camino, pedido entregado).
* Registro de eventos para auditoría.

##### Publicar eventos en tópicos (modelo publicación/suscripción) cuando ocurran hechos clave:

* Pedido creado.
* Pago aprobado.
* Envío iniciado.
* Pedido entregado.

##### Estos eventos pueden ser consumidos por:

* Módulos internos. 
* Procesos de reporting simple.
* Servicios futuros (por ejemplo, un motor de recomendaciones en otra fase del proyecto).

---

#### 3.6 Datos y almacenamiento

Debes proponer, como mínimo: 

##### Base de datos relacional para:

* Clientes.
* Libros (catálogo principal).
* Pedidos y líneas de pedido.
* Pagos y estados de pago.

##### Almacén NoSQL para:

* Eventos de negocio.
* Telemetría funcional (por ejemplo, registros de acciones del usuario).
* Datos semiestructurados que no requieran fuertes relaciones. 

##### Almacenamiento de objetos para:

* Archivos de eBooks (si se manejan directamente).
* Imágenes de portadas de libros.
* Comprobantes (facturas, boletas) en PDF. 
* Documentos asociados al onboarding, si aplica.

---

#### 3.7 Procesos event-driven y orientación a ejecución bajo demanda

Se espera que varios procesos se disparen automáticamente cuando: 

* Llega un mensaje a una cola. 
* Se escribe o actualiza un archivo en el almacenamiento de objetos.
* Se cumple un horario (por ejemplo, tareas nocturnas simples:  consolidación de reportes, limpieza de datos temporales).

Debes favorecer una **ejecución bajo demanda y orientada a eventos**, en lugar de diseñar todo sobre clústeres complejos o máquinas virtuales siempre encendidas.

---

#### 3.8 Entrega y publicación hacia internet

Debes definir: 

##### Un punto de entrada para:

* Portal web.
* APIs usadas por la app móvil.
* APIs para partners externos.

##### Mecanismos básicos de: 

* Protección frente a ataques web (incluyendo filtrado de tráfico malicioso).
* Balanceo global/regional de tráfico. 
* Posible enrutamiento según ruta, host o país, si lo consideras necesario.

---

### 4. Entregables del alumno

Debes producir dos vistas de arquitectura:

---

#### 4.1 Arquitectura de Infraestructura (Física / Red)

Incluye, como mínimo:

##### Regiones en las que desplegarás la solución y justificación: 

* Latencia, cercanía a clientes, cumplimiento. 

##### Decisión de uso o no uso de zonas de disponibilidad, con justificación. 

##### Diseño de: 

* Grupos de administración.
* Suscripciones.
* Grupos de recursos por entorno y/o dominio funcional (ej.: front, back, datos).

##### Diseño de red virtual:

* Subredes separadas para frontends, servicios, datos, integración/mensajería, gestión. 
* Reglas de seguridad asociadas. 

##### Componentes de seguridad de red:

* Segmentación. 
* Reglas de entrada y salida.
* Firewall central o equivalente.

##### Conectividad externa:

* Conexión a internet.
* Si lo justificas, conexiones seguras con partners (por ejemplo, VPN con un proveedor SaaS que no ofrece acceso público abierto, manteniendo siempre el modelo 100% cloud).

##### Diseño de DNS:

* Dominios públicos para portales y APIs.
* Dominios internos si corresponde.

##### Mecanismos de balanceo de carga y entrada de tráfico web. 

---

#### 4.2 Arquitectura Lógica (Aplicaciones / Solución)

Incluye y justifica:

##### Módulos de negocio / microservicios principales (entre 3 y 5), por ejemplo:

* Gestión de clientes y cuentas.
* Catálogo y búsqueda de libros.
* Pedidos y pagos.
* Logística y envíos. 
* Atención al cliente / backoffice.

##### APIs internas y externas:

* Para el portal web.
* Para la app móvil.
* Para el partner (logística o marketplace).

##### Dónde se ejecutan:

* Frontends web.
* Servicios de negocio.
* Procesos de backoffice.
* Procesos automáticos disparados por eventos o timers.

##### Uso de ejecución bajo demanda/event-driven como primera opción para:

* Procesos de integración. 
* Tareas de backoffice.
* Procesamiento de mensajes de colas y tópicos.

##### Uso de mensajería (colas, tópicos) para desacoplar: 

* Creación de pedidos.
* Envío de notificaciones.
* Auditoría de eventos.

##### Diseño de la capa de datos:

* Estructuras relacionales (tablas principales).
* Almacenes NoSQL. 
* Almacenamiento de archivos.

##### Uso de caché distribuida: 

* Para acelerar consultas de catálogo, información de libros más vendidos, etc. 

##### Estrategia de exposición de endpoints y protección: 

* Enrutamiento. 
* Conceptos básicos de protección (limitación de solicitudes, filtrado básico, etc.).

---

## Sección B – Guía / Rúbrica para el estudiante (auto-evaluación)

Usa la siguiente checklist para revisar tu solución antes de entregarla.  Marca cada ítem que hayas cubierto de forma razonable.

---

### 1. Alineamiento con el caso

- [ ] ¿He cubierto el **onboarding de clientes** para una plataforma de venta de libros online?
- [ ] ¿He definido **operaciones básicas** sobre la cuenta/servicio principal (búsqueda de libros, carrito, compra, consulta de pedidos)?
- [ ] ¿He modelado al menos **una integración con un partner externo vía API** (por ejemplo, logística o marketplace/pasarela de pago)?
- [ ] ¿He incluido un **portal interno simple** para operaciones/soporte/riesgo (gestión de clientes y pedidos)?
- [ ] ¿Mi solución se mantiene **100% cloud**, sin datacenter propio ni servidores on-premise?

---

### 2. Infraestructura / Red

- [ ] ¿He definido una o más **regiones de despliegue** y justificado su elección?
- [ ] ¿He indicado si uso o no **zonas de disponibilidad**, y explicado por qué?
- [ ] ¿He estructurado **grupos de administración, suscripciones y grupos de recursos** de forma lógica (por entorno y/o dominio funcional)?
- [ ] ¿He diseñado una **red virtual** con **subredes separadas por capas** (frontend, backend/APIs, datos, integración/mensajería, gestión)?
- [ ] ¿He considerado **DNS** (público y, si aplica, privado) y el **punto de entrada de tráfico** (balanceo de carga)?

---

### 3. Seguridad y segmentación

- [ ] ¿He definido **reglas de seguridad entre subredes** para controlar qué puede hablar con qué?
- [ ] ¿He considerado algún **componente central de inspección de tráfico** (firewall o equivalente)?
- [ ] ¿He evitado **exponer las bases de datos directamente a internet**?
- [ ] ¿He definido cómo se accede de forma segura a los **entornos administrativos** (backoffice, gestión)?

---

### 4. Arquitectura lógica / microservicios

- [ ] ¿He definido entre **3 y 5 módulos de negocio o microservicios** claramente delimitados (clientes, catálogo, pedidos/pagos, logística, backoffice, etc.)?
- [ ] ¿He diseñado **APIs internas y externas** coherentes con los flujos del caso (web, móvil, partner)?
- [ ] ¿He priorizado el uso de **ejecución bajo demanda / orientada a eventos** para la lógica de negocio y procesos asíncronos, en lugar de basar todo en contenedores o máquinas virtuales?
- [ ] Si he propuesto **contenedores o clústeres**, ¿he justificado claramente por qué son necesarios (restricciones de runtime, dependencias específicas, etc.)?

---

### 5. Datos, mensajería y caché

- [ ] ¿He propuesto **bases de datos relacionales** para la información estructurada crítica (clientes, catálogo de libros, pedidos, pagos)?
- [ ] ¿He considerado algún **almacén NoSQL** para eventos, telemetría o datos semiestructurados?
- [ ] ¿He incluido **almacenamiento de objetos** para portadas de libros, comprobantes, eBooks u otros archivos?
- [ ] ¿He incorporado **mensajería** (colas/tópicos) para desacoplar procesos y soportar procesamiento asíncrono (notificaciones, auditoría, integración con logística, etc.)?
- [ ] ¿He propuesto un **mecanismo de caché distribuida** para reducir latencia en lecturas frecuentes (catálogo, libros destacados) y aliviar la carga de las bases de datos?

---

### 6. Gobernanza y costos

- [ ] ¿He separado al menos los entornos **Dev/Test/Prod** a nivel de suscripciones y/o grupos de recursos?
- [ ] ¿He considerado **políticas básicas** (por ejemplo, restricciones de tipos de recursos, tagging obligatorio para control de costos)?
- [ ] ¿He favorecido **servicios administrados / bajo demanda** para reducir complejidad operativa y optimizar costos frente a soluciones basadas exclusivamente en máquinas virtuales o clústeres pesados?

---

### 7. Errores frecuentes a evitar

Revisa que tu solución **NO** caiga en los siguientes errores:

- [ ] Poner **todo en una sola subnet** y en un único grupo de recursos, sin separación lógica ni por entorno. 
- [ ] **Exponer bases de datos directamente a internet** (sin capa intermedia de servicios ni restricciones de acceso).
- [ ] **No usar mensajería ni eventos**, a pesar de que el caso requiere procesos asíncronos (confirmaciones, notificaciones, integración con logística, etc.).
- [ ] Diseñar conexiones a un **"datacenter propio" o infraestructura on-premise**, contradiciendo la premisa de empresa 100% cloud.
- [ ] Resolver todos los módulos únicamente con **máquinas virtuales** o con un único **clúster de contenedores**, ignorando opciones de ejecución bajo demanda y servicios administrados. 
- [ ] Definir más de **5–6 microservicios/módulos principales**, haciendo la solución innecesariamente compleja para el objetivo del laboratorio. 
- [ ] Diseñar una solución funcionalmente muy compleja (demasiados procesos y casos de uso) que no aporta mayor valor arquitectónico y dificulta el propósito del ejercicio.

---

Si marcas la mayoría de los ítems de la checklist y evitas los errores frecuentes, tu solución estará bien encaminada para cumplir los objetivos de este laboratorio. 