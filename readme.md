## Índice

0. [Ficha del proyecto](#0-ficha-del-proyecto)
1. [Descripción general del producto](#1-descripción-general-del-producto)
2. [Arquitectura del sistema](#2-arquitectura-del-sistema)
3. [Modelo de datos](#3-modelo-de-datos)
4. [Especificación de la API](#4-especificación-de-la-api)
5. [Historias de usuario](#5-historias-de-usuario)
6. [Tickets de trabajo](#6-tickets-de-trabajo)
7. [Pull requests](#7-pull-requests)

---

## 0. Ficha del proyecto

### **0.1. Tu nombre completo:**

### **0.2. Nombre del proyecto:**

CityFix

### **0.3. Descripción breve del proyecto:**

CityFix es una plataforma, actualmente en fase de definición, para comunicar y gestionar incidencias en espacios públicos de España (baches, farolas averiadas, aceras dañadas, limpieza, contenedores, parques o señalización), facilitando su aviso, seguimiento y resolución entre ciudadanos, gestores, operarios y administradores.

### **0.4. URL del proyecto:**

> Puede ser pública o privada, en cuyo caso deberás compartir los accesos de manera segura. Puedes enviarlos a [alvaro@lidr.co](mailto:alvaro@lidr.co) usando algún servicio como [onetimesecret](https://onetimesecret.com/).

### 0.5. URL o archivo comprimido del repositorio

https://github.com/frankfullstack/AI4Devs-finalproject

> Puedes tenerlo alojado en público o en privado, en cuyo caso deberás compartir los accesos de manera segura. Puedes enviarlos a [alvaro@lidr.co](mailto:alvaro@lidr.co) usando algún servicio como [onetimesecret](https://onetimesecret.com/). También puedes compartir por correo un archivo zip con el contenido


---

## 1. Descripción general del producto

> Describe en detalle los siguientes aspectos del producto:

### **1.1. Objetivo:**

CityFix busca facilitar que los avisos ciudadanos sobre espacios públicos de España se registren con una ubicación confirmada, se revisen, se asignen y se resuelvan, con seguimiento para quien avisa y respetando su privacidad.

La idea parte de una hipótesis por validar: los avisos urbanos pueden quedar dispersos en distintos canales, tener ubicaciones imprecisas, duplicarse o carecer de un seguimiento claro. No se presupone que ninguna administración pública utilice la plataforma ni se afirman beneficios medidos.

**Para quién:** ciudadanos, que avisan y siguen sus incidencias; gestores municipales, que las revisan y supervisan; operarios, que ejecutan y documentan los trabajos; y administradores, que gestionan la plataforma o su ámbito municipal.

**Estado:** el proyecto está en fase de definición. Los requisitos de producto están recogidos en [`docs/PRD.md`](docs/PRD.md), aprobado como base funcional con cuestiones abiertas. No hay ninguna funcionalidad implementada ni verificada.

### **1.2. Características y funcionalidades principales:**

Capacidades **previstas** de CityFix. Ninguna está implementada; el detalle y su estado de decisión se encuentran en [`docs/PRD.md`](docs/PRD.md).

- **Territorio:** catálogo de todos los municipios de España, habilitación operativa municipal y validación de la ubicación confirmada por el ciudadano.
- **Avisos y seguimiento:** registro de incidencias por ciudadanos autenticados y seguimiento de las propias.
- **Tramitación:** revisión, clasificación, priorización, asignación y resolución por gestores y operarios, con historial y reapertura.
- **Publicación y privacidad:** consulta pública de incidencias publicadas, revisión del gestor antes de publicar y protección de la identidad, las fotografías y las ubicaciones.
- **Duplicados:** sugerencia de avisos cercanos y vinculación decidida por el gestor.
- **Notificaciones:** centro de notificaciones, push y correo configurables, y actualizaciones en tiempo real.
- **Gestión municipal:** categorías, dashboard con listados, filtros, mapas, métricas y exportaciones autorizadas, y administración de usuarios y configuración.
- **IA opcional:** propuestas supervisadas por personas, con credenciales de proveedores de IA configuradas centralmente y presupuesto global compartido. CityFix debe funcionar íntegramente sin IA.
- **Datos:** conservación diferenciada, supresión y anonimización cuando procedan.

Las cuestiones pendientes de decidir figuran en la sección 16 del PRD.

### **1.3. Diseño y experiencia de usuario:**

> Proporciona imágenes y/o videotutorial mostrando la experiencia del usuario desde que aterriza en la aplicación, pasando por todas las funcionalidades principales.

### **1.4. Instrucciones de instalación:**
> Documenta de manera precisa las instrucciones para instalar y poner en marcha el proyecto en local (librerías, backend, frontend, servidor, base de datos, migraciones y semillas de datos, etc.)

---

## 2. Arquitectura del Sistema

### **2.1. Diagrama de arquitectura:**
> Usa el formato que consideres más adecuado para representar los componentes principales de la aplicación y las tecnologías utilizadas. Explica si sigue algún patrón predefinido, justifica por qué se ha elegido esta arquitectura, y destaca los beneficios principales que aportan al proyecto y justifican su uso, así como sacrificios o déficits que implica.


### **2.2. Descripción de componentes principales:**

> Describe los componentes más importantes, incluyendo la tecnología utilizada

### **2.3. Descripción de alto nivel del proyecto y estructura de ficheros**

> Representa la estructura del proyecto y explica brevemente el propósito de las carpetas principales, así como si obedece a algún patrón o arquitectura específica.

### **2.4. Infraestructura y despliegue**

> Detalla la infraestructura del proyecto, incluyendo un diagrama en el formato que creas conveniente, y explica el proceso de despliegue que se sigue

### **2.5. Seguridad**

> Enumera y describe las prácticas de seguridad principales que se han implementado en el proyecto, añadiendo ejemplos si procede

### **2.6. Tests**

> Describe brevemente algunos de los tests realizados

---

## 3. Modelo de Datos

### **3.1. Diagrama del modelo de datos:**

> Recomendamos usar mermaid para el modelo de datos, y utilizar todos los parámetros que permite la sintaxis para dar el máximo detalle, por ejemplo las claves primarias y foráneas.


### **3.2. Descripción de entidades principales:**

> Recuerda incluir el máximo detalle de cada entidad, como el nombre y tipo de cada atributo, descripción breve si procede, claves primarias y foráneas, relaciones y tipo de relación, restricciones (unique, not null…), etc.

---

## 4. Especificación de la API

> Si tu backend se comunica a través de API, describe los endpoints principales (máximo 3) en formato OpenAPI. Opcionalmente puedes añadir un ejemplo de petición y de respuesta para mayor claridad

---

## 5. Historias de Usuario

> Documenta 3 de las historias de usuario principales utilizadas durante el desarrollo, teniendo en cuenta las buenas prácticas de producto al respecto.

Las tres historias son **representativas** y **atómicas**, y forman un único flujo: US-001 deja un aviso *Registrada*, US-002 lo deja *Validada* y US-003 lo deja *Asignada*. No agotan el producto ni lo reducen a un MVP: la ejecución de la intervención, la propuesta de resolución, el cierre, la publicación, los duplicados, la reapertura y el resto de capacidades del [PRD](docs/PRD.md) siguen en el alcance global y se detallarán en historias posteriores.

**Estado:** propuesta pendiente de revisión; nada está implementado ni verificado. Los identificadores (`RF-`, `RN-`, `RNF-`, `SUP-`, `OPEN-`) son los del PRD, que prevalece; las cuestiones abiertas siguen abiertas. Los criterios describen comportamiento observable; la comprobación en servidor se cita solo como restricción de seguridad (RNF-SEG-002). Los títulos de escenario van en inglés por convención. Cada criterio indica su respaldo en el PRD; los marcados **(propuesto)** son inferencias de esta redacción pendientes de aprobación.

**Historia de Usuario 1**

**US-001 — Registrar una incidencia básica**

> Como **ciudadano autenticado**, quiero **registrar una incidencia urbana con categoría, descripción y ubicación confirmada en un municipio habilitado**, para **comunicar un problema y poder seguir su estado**.

- **Precondiciones:** sesión válida; el municipio está habilitado operativamente; existen categorías seleccionables.
- **Incluido:** selección de comunidad autónoma, provincia y municipio (código postal opcional como ayuda, sin determinar la pertenencia); categoría y descripción; ubicación por GPS, búsqueda de dirección o marcador, con confirmación expresa; validación geoespacial básica de pertenencia municipal clara; registro del aviso asociado al ciudadano; consulta privada del aviso.
- **Fuera de alcance (sigue en el producto):** registro e inicio de sesión como funcionalidades independientes; fotografías; validación territorial ambigua (RF-TER-012); sugerencias y vinculación de duplicados; reapertura; publicación pública. Un punto cuyo municipio no se determina con certeza no se registra en esta historia, que no define su tratamiento.

**Criterios de aceptación**

1. **`CitizenRegistersBasicIncident`** — *Given* un ciudadano con sesión válida, un municipio habilitado, una categoría, una descripción y una ubicación confirmada expresamente que la validación sitúa claramente dentro de ese municipio, *When* registra el aviso, *Then* queda registrado («Registrada») y asociado a su cuenta, solo él puede consultarlo y no es visible públicamente. *Respaldo: RF-INC-002, RF-TER-005 a RF-TER-009, RF-CAT-003, RN-PUB-002.*
2. **`UnauthenticatedOrExpiredSessionCannotRegister`** — *Given* un visitante sin sesión o con una sesión caducada o no válida, *When* intenta iniciar o completar el registro, *Then* no se crea ningún aviso y se le ofrece iniciar sesión o crear cuenta; el servidor rechaza la creación sin identidad verificada aunque la interfaz no lo impida. *Respaldo: RF-IDN-002, RF-INC-002, RNF-SEG-002.*
3. **`UnconfirmedLocationIsNotRegistered`** — *Given* una ubicación propuesta por GPS, dirección o marcador sin confirmación expresa, *When* el ciudadano intenta registrar, *Then* no se crea el aviso y se le pide confirmarla; la localización del dispositivo no equivale a confirmación. *Respaldo: RF-TER-008, RN-TER-005.*
4. **`NonEnabledMunicipalityRejectsRegistration`** — *Given* un municipio, seleccionado o al que pertenece claramente el punto confirmado, que no está habilitado, *When* el ciudadano intenta registrar, *Then* no se crea ningún aviso y el municipio no se cambia en silencio. *Respaldo: RN-TER-003, RN-TER-006; el mensaje al ciudadano no está definido (SUP-001).*
5. **`LocationOutsideSelectedMunicipalityRequiresCorrectionConfirmation`** — *Given* un punto confirmado que pertenece claramente a otro municipio, *When* el ciudadano intenta registrar, *Then* se le propone la corrección y el aviso solo se registra si la confirma y el municipio corregido está habilitado; si no la confirma, no se registra. *Respaldo: RF-TER-010, RN-TER-006, RN-TER-003.*

**Trazabilidad al PRD:** RF-INC-002, RF-IDN-002, RF-TER-005 a RF-TER-010, RN-TER-003 a RN-TER-006, RF-CAT-003, RN-PUB-002, RNF-SEG-002.

**Dependencias funcionales (capacidades necesarias para implementar la historia, pero que no forman parte de su alcance funcional):**

- **Catálogo oficial de municipios**, con identificador oficial por municipio; INE es la fuente de referencia considerada (RF-TER-001, RF-TER-002, esta última en estado Previsto).
- **Habilitación operativa**, propia de CityFix y distinta del catálogo y de la pertenencia geográfica (RN-TER-001, RN-TER-002); la gestiona el administrador global (RF-TER-004).
- **Datos geoespaciales de límites municipales**; IGN/CNIG son las fuentes de referencia previstas (RF-TER-002, HIP-004 sin validar).
- **Validación del punto confirmado** frente a la geometría administrativa del municipio (RF-TER-009).
- **Autenticación del ciudadano** (RF-IDN-002) y **catálogo de categorías** (RF-CAT-001).

El formato de importación, el almacenamiento y la actualización de los datos territoriales no se deciden aquí: corresponden al diseño técnico.

**Cuestiones abiertas relevantes:** OPEN-016 (catálogo de categorías). Supuesto SUP-001, a confirmar (criterio 4). OPEN-001 y OPEN-005 afectan al caso ambiguo, fuera de esta historia.

**Historia de Usuario 2**

**US-002 — Validar una incidencia**

> Como **gestor municipal autorizado**, quiero **validar una incidencia registrada de mi municipio tras revisarla**, para **permitir que avance a la fase de asignación**.

- **Precondiciones:** gestor con sesión válida y autorizado en el municipio de la incidencia; incidencia registrada según US-001 que corresponda revisar (los estados previos desde los que puede validarse no están decididos, OPEN-008).
- **Incluido:** consulta de la información necesaria para revisarla; validación administrativa; registro de la decisión en el historial.
- **Fuera de alcance:** clasificación y priorización detalladas; rechazo motivado; solicitudes de información; moderación y publicación; asignación. El PRD no condiciona la validación a clasificar o priorizar previamente, y esta historia no lo añade.

**Criterios de aceptación**

1. **`ManagerValidatesRegisteredIncident`** — *Given* un gestor autorizado en el municipio de una incidencia que corresponde revisar, *When* completa su validación administrativa, *Then* el resultado de la validación correcta es el estado «Validada» y el historial registra la decisión con su autor y fecha. *Respaldo: RF-INC-003, RF-INC-001, RF-INC-008. El PRD aprueba los siete estados («Registrada», «En revisión», «Validada», entre otros) pero no su matriz de transiciones: esta historia no afirma una transición directa «Registrada → Validada» ni fija los estados previos admitidos, que siguen pendientes de OPEN-008.*
2. **`ManagerOutsideMunicipalScopeCannotValidate`** — *Given* un gestor sin permisos sobre el municipio de la incidencia (aunque los tenga en otro), *When* intenta consultarla o validarla, *Then* la operación se deniega, sin cambiar el estado ni revelar sus datos; la comprobación la hace el servidor. *Respaldo: RN-ROL-003, RN-ROL-004, RNF-SEG-001, RNF-SEG-002.*
3. **`AlreadyValidatedIncidentIsNotValidatedTwice`** *(comportamiento propuesto, pendiente de aprobación; no es una regla del PRD)* — *Given* una incidencia ya «Validada», *When* un gestor autorizado intenta validarla de nuevo, *Then* el estado no cambia y no se añade una segunda decisión de validación al historial. *Respaldo: ninguno directo; el PRD no define el comportamiento ante una validación repetida (relacionado con OPEN-008).*
4. **`ValidationDoesNotPublishOrAssign`** — *Given* una incidencia que acaba de validarse, *When* se consulta su situación, *Then* no es visible públicamente y no tiene responsable asignado: sigue pendiente de asignación. *Respaldo: RN-INC-002, RN-PUB-003, RN-PUB-004.*

**Trazabilidad al PRD:** RF-INC-001, RF-INC-003, RF-INC-008, RN-INC-002, RN-PUB-003, RN-PUB-004, RN-ROL-003, RN-ROL-004, RNF-SEG-001, RNF-SEG-002, RNF-AUD-001.

**Dependencias funcionales (no incluidas):** US-001 (aviso registrado); autenticación; alta y permisos del gestor en el municipio (RF-DSH-004); notificación del evento (RF-NOT-005), que se especifica aparte.

**Cuestiones abiertas relevantes:** OPEN-008 (transiciones permitidas y matriz de permisos; p. ej. desde qué estados puede validarse, tratamiento de «En revisión»); OPEN-006 (si un administrador municipal puede ejercer de gestor).

**Historia de Usuario 3**

**US-003 — Asignar una incidencia validada**

> Como **gestor municipal autorizado**, quiero **asignar una incidencia validada a un operario autorizado de mi municipio**, para **que pueda encargarse de su atención**.

- **Precondiciones:** gestor con sesión válida y autorizado en el municipio; incidencia «Validada» según US-002; operarios dados de alta en ese municipio.
- **Incluido:** asignación a un operario autorizado en el ámbito municipal; registro del responsable asignado y de la decisión; estado «Asignada».
- **Fuera de alcance:** ejecución de la intervención; fotografías de trabajo; propuesta de resolución; cierre; reasignación como funcionalidad (cuando exista, RN-INC-008 exige conservar la trazabilidad y las actuaciones anteriores). No se definen reglas de disponibilidad ni de selección de operarios.

**Criterios de aceptación**

1. **`ManagerAssignsValidatedIncident`** — *Given* un gestor autorizado, una incidencia «Validada» y un operario autorizado en el mismo municipio, *When* la asigna a ese operario, *Then* la incidencia pasa a «Asignada», consta el operario como responsable y el historial registra gestor, operario y fecha; la intervención no se inicia. *Respaldo: RF-INC-015, RF-INC-001, RN-INC-008, RF-INC-008.*
2. **`ManagerWithoutMunicipalPermissionCannotAssign`** — *Given* un gestor sin permisos sobre el municipio de la incidencia, *When* intenta asignarla, *Then* la operación se deniega, sin cambios ni datos revelados; la comprobación la hace el servidor. *Respaldo: RN-ROL-003, RN-ROL-004, RNF-SEG-002.*
3. **`AssignmentToOperatorOutsideAuthorizedScopeIsRejected`** — *Given* un operario que no está autorizado en el municipio de la incidencia (por ejemplo, de un municipio vecino), *When* el gestor intenta asignársela, *Then* la asignación se rechaza y la incidencia sigue «Validada» sin responsable. *Respaldo: RN-INC-009, RN-ROL-004.*
4. **`NoAvailableOperatorsKeepsIncidentPendingAssignment`** — *Given* una incidencia «Validada» en un municipio sin operarios disponibles, *When* el gestor intenta asignarla, *Then* permanece pendiente de asignación («Validada»), no se rechaza y no se promete ningún plazo. *Respaldo: RN-INC-011, RN-INC-012, RN-INC-013; el criterio de «disponible» no está definido.*
5. **`NonValidatedIncidentCannotBeAssigned`** *(comportamiento propuesto, pendiente de aprobación; no es una regla general de transiciones)* — *Given* una incidencia que no está «Validada», *When* un gestor autorizado intenta asignarla en el contexto de esta historia, *Then* la asignación no se realiza y el estado no cambia. *Respaldo: solo el alcance de esta historia, que parte de una incidencia validada; qué transiciones al estado «Asignada» son admisibles desde otros estados (p. ej. en una reasignación) sigue pendiente de OPEN-008.*

**Trazabilidad al PRD:** RF-INC-001, RF-INC-015, RF-INC-008, RN-INC-008 a RN-INC-013, RN-ROL-003, RN-ROL-004, RNF-SEG-001, RNF-SEG-002, RNF-AUD-001.

**Dependencias funcionales (no incluidas):** US-002 (incidencia validada); alta de operarios y sus permisos por municipio (RF-DSH-004, RF-DSH-005); notificación al operario (RF-NOT-006), que se especifica aparte.

**Cuestiones abiertas relevantes:** OPEN-008 (transiciones y matriz de permisos). El PRD no define «operario disponible» y no figura como cuestión abierta: se señala para su decisión.

**Evaluación INVEST** (*Sí* / *Parcial* / *No*)

| | Independiente | Negociable | Valiosa | Estimable | Pequeña | Testeable |
|---|---|---|---|---|---|---|
| US-001 | Parcial: requiere cuentas, habilitación municipal y categorías | Sí | Sí | Parcial: OPEN-016 | Parcial: territorio, geovalidación y confirmación conviven; puede dividirse en registro básico y corrección territorial | Sí |
| US-002 | Parcial: necesita un aviso registrado (US-001), aunque puede probarse con datos de partida | Sí | Parcial: su valor completo llega con US-003 | Parcial: OPEN-008 | Sí | Sí |
| US-003 | Parcial: necesita una incidencia validada (US-002) y operarios dados de alta | Sí | Sí | Parcial: falta definir «disponible» y OPEN-008 | Sí | Sí |

Las dependencias entre historias son intencionadas: forman una cadena secuencial, no historias plenamente independientes.

---

## 6. Tickets de Trabajo

> Documenta 3 de los tickets de trabajo principales del desarrollo, uno de backend, uno de frontend, y uno de bases de datos. Da todo el detalle requerido para desarrollar la tarea de inicio a fin teniendo en cuenta las buenas prácticas al respecto. 

**Ticket 1**

**Ticket 2**

**Ticket 3**

---

## 7. Pull Requests

> Documenta 3 de las Pull Requests realizadas durante la ejecución del proyecto

**Pull Request 1**

**Pull Request 2**

**Pull Request 3**

