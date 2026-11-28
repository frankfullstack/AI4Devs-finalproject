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

**Estado:** propuesta de arquitectura pendiente de revisión. Nada está implementado, inicializado ni verificado: ningún proyecto, servicio, integración ni dato territorial existe todavía.

| Categoría | Contenido | Fuente |
|---|---|---|
| Requisito aprobado | Reglas funcionales que la arquitectura debe respetar: territorio y habilitación, autorización por rol y municipio, privacidad, siete estados, IA opcional | [`docs/PRD.md`](docs/PRD.md) (D01–D20) |
| Preferencia tecnológica | Monorepo, Flutter, Next.js, NestJS, PostgreSQL/PostGIS, Prisma, Supabase Auth y Storage, Mapbox, Socket.IO, Anthropic/OpenRouter | `PROJECT_CONTEXT.md` §6; RES-003 y RES-004 (estado *Previsto*) |
| Propuesta de arquitectura | Todo lo demás en 2.1 y 2.2: módulos, reparto de responsabilidades, flujos y mitigaciones | Este documento; requiere aprobación |
| Pendiente | Cuestiones `OPEN-` citadas y decisiones técnicas aplazadas (PRD 16.4) | PRD §16 |

```mermaid
flowchart TB
    subgraph CL["Clientes"]
        MOB["App móvil Flutter<br/>ciudadano y operario"]
        WEB["Dashboard web Next.js<br/>gestor y administrador"]
        VIS["Visitante anónimo<br/>consulta pública"]
    end

    subgraph BE["Backend NestJS - monolito modular"]
        API["Adaptadores de entrada<br/>API REST OpenAPI + autorización"]
        RT["Canal de tiempo real<br/>Socket.IO"]
        CORE["Casos de uso y dominio<br/>módulos funcionales"]
        OUT["Adaptadores de salida<br/>persistencia, archivos, identidad,<br/>notificaciones, IA"]
    end

    DB[("PostgreSQL + PostGIS<br/>datos de negocio y geometrías")]
    AUTH["Supabase Auth<br/>identidad y sesiones"]
    STO["Supabase Storage<br/>fotografías"]
    MAP["Mapbox<br/>mapas y geocodificación"]
    NOTI["Push y correo<br/>proveedor por decidir"]
    AI["Proveedores de IA opcionales<br/>Anthropic / OpenRouter"]
    IMP["Importación territorial<br/>proceso controlado, por diseñar"]
    SRC["Fuentes oficiales<br/>INE e IGN/CNIG"]

    MOB -->|"REST + JWT"| API
    WEB -->|"REST + JWT"| API
    VIS -.->|"sin sesión (superficie: OPEN-004)"| API
    MOB <-.->|"WebSocket autenticado"| RT
    WEB <-.->|"WebSocket autenticado"| RT
    MOB -->|"login y sesión"| AUTH
    WEB -->|"login y sesión"| AUTH
    MOB & WEB -->|"mapas y búsqueda de dirección"| MAP
    MOB -.->|"subida con URL firmada"| STO

    API --> CORE
    RT --> CORE
    CORE --> OUT
    OUT -->|"SQL y consultas espaciales"| DB
    OUT -->|"verifica el JWT"| AUTH
    OUT -.->|"URLs firmadas"| STO
    OUT -.->|"envío"| NOTI
    OUT -.->|"propuestas, con límites"| AI

    SRC -.->|"carga y actualización"| IMP
    IMP -.-> DB
```

Línea continua: comunicación habitual. Línea discontinua: opcional, asíncrona, pendiente de decisión o fuera del flujo de solicitudes. Los clientes no acceden nunca a PostgreSQL ni a las fuentes oficiales; Mapbox lo usan solo los clientes.

**Patrón: monolito modular con arquitectura hexagonal pragmática (propuesta; RES-004 lo prefiere).**

- **Por qué un monolito modular.** Una sola persona desarrolla de forma incremental; un único despliegue, una única base de datos y transacciones locales bastan para el volumen previsible (sin objetivos cuantitativos, OPEN-019) y cuestan menos (RNF-COS-001). Los cambios de estado, el historial y las notificaciones de US-002 y US-003 se confirman en una sola transacción, algo que con servicios separados exigiría coordinación distribuida. Los módulos mantienen fronteras claras por si una parte debiera separarse más adelante; ningún requisito lo exige hoy, por lo que no se proponen microservicios, colas externas, CQRS ni *event sourcing*.
- **Hexagonal sin exceso.** El dominio y los casos de uso no dependen de NestJS, Prisma ni proveedores. Solo se crean puertos donde hay variabilidad o aislamiento real: persistencia (la implementa Prisma más SQL espacial), almacenamiento de archivos, verificación de identidad, canales de notificación y proveedores de IA (hay al menos dos). No se abstrae lo que no varía.
- **Qué centraliza el backend.** Autorización, pertenencia territorial, habilitación municipal, ciclo de vida y transiciones, historial y auditoría, visibilidad pública/privada/interna, protección de fotografías, notificaciones y toda la IA con sus credenciales y presupuesto. Los clientes presentan y recogen datos; no deciden.
- **Cómo se evita duplicar reglas entre Flutter y Next.js.** Flutter (Dart) y Next.js (TypeScript) no pueden compartir código de dominio, así que no lo tienen: el contrato OpenAPI del backend es la única referencia y los clientes lo consumen (la generación de clientes es una opción a decidir). Las validaciones de los clientes son de experiencia de usuario (campos obligatorios, mensajes) y nunca sustituyen a las del servidor. Para no copiar la matriz de transiciones y permisos (OPEN-008), se propone que el backend indique en cada respuesta qué acciones permite al usuario sobre esa incidencia, y que la interfaz solo muestre o no los botones.
- **Aislamiento por ámbito municipal.** Supabase Auth solo prueba *quién* es el usuario. *Qué puede hacer* y *en qué municipios* se lee de la base de datos de CityFix en cada solicitud, y no de datos del token ni de un «municipio actual» enviado por el cliente (un usuario puede tener roles distintos en varios municipios, RN-ROL-001 a RN-ROL-004). El municipio de un recurso se resuelve en el servidor. Los listados se filtran por el conjunto de municipios autorizados en la propia consulta, y un recurso fuera de ámbito se comporta como inexistente. Las proyecciones pública, privada e interna son distintas para evitar filtraciones (RIE-005). El mismo control aplica a imágenes, exportaciones, notificaciones y tiempo real.

**Flujos de las historias representativas (US-001, US-002 y US-003).**

| Historia | Cliente | Responsabilidad del backend | Estado resultante |
|---|---|---|---|
| US-001 Registrar | Flutter: mapa y búsqueda de dirección (Mapbox), propuesta de ubicación y confirmación expresa | Verifica identidad; exige la declaración de confirmación; comprueba que el municipio existe y está habilitado; valida el punto contra la geometría oficial (si pertenece a otro municipio devuelve la corrección propuesta, sin cambiar nada); crea el aviso asociado a su autor y abre el historial | Registrada; privada, no publicada |
| US-002 Validar | Next.js: listado y detalle de los municipios del gestor | Autoriza (usuario, gestor, municipio de la incidencia, validar); aplica la transición con una escritura condicional para que una validación repetida o simultánea no duplique la decisión; registra autor y fecha | Validada; sin publicar ni asignar |
| US-003 Asignar | Next.js: elección de operario | Autoriza; comprueba que la incidencia esté «Validada» y que el operario tenga ese rol en el mismo municipio; registra responsable y decisión en una transacción | Asignada; intervención no iniciada |

Cada uno de estos flujos queda a la espera de OPEN-008 (transiciones y permisos), OPEN-016 (categorías) y, en el caso de US-001, de la política para puntos ambiguos (RF-TER-012, fuera de esa historia pero no excluida por la arquitectura). La notificación de cada evento (RF-NOT-005, RF-NOT-006) se especifica aparte.

**Ventajas.**

- Coste y complejidad operativos bajos, adecuados a un único desarrollador.
- Reglas críticas (autorización, territorio, ciclo de vida) en un único lugar, comprobables con pruebas sin cliente ni proveedor.
- Coherencia transaccional entre estado, historial y eventos.
- Dependencias externas reemplazables en las zonas donde importan (identidad, archivos, IA).
- La IA queda aislada del flujo convencional, que funciona íntegramente sin ella (RN-IA-001, RN-IA-003).
- Camino abierto a evolucionar sin reescribir.

**Sacrificios y limitaciones.**

- Un único despliegue y una única base de datos: un fallo o una sobrecarga afectan a todo, y la escala se alcanza solo en vertical y con réplicas del backend.
- Las fronteras entre módulos dependen de disciplina y, cuando exista código, de comprobaciones automáticas de dependencias; no las impone el despliegue.
- Tres aplicaciones y dos lenguajes (Dart y TypeScript) para una persona, y un contrato API que mantener.
- Dependencia de un proveedor para identidad y archivos (Supabase) y de otro para mapas (Mapbox).
- Prisma no resuelve por sí solo las operaciones espaciales (véase riesgos).

**Riesgos técnicos relevantes sin resolver (propuestos para revisión).**

| Riesgo | Mitigación propuesta | Pendiente |
|---|---|---|
| **Prisma y PostGIS.** Prisma no modela de forma nativa los tipos geométricos ni las funciones espaciales. | Prisma para lo relacional; geometrías declaradas como tipo no soportado y consultas espaciales (pertenencia, proximidad) como SQL directo encapsulado en un único adaptador, con migraciones de SQL revisadas a mano. Se reevalúa si resulta incómodo; el alcance espacial es pequeño. | Verificar en el momento de implementar qué admite la versión de Prisma elegida, y el soporte de PostGIS en el alojamiento de la base de datos. |
| **Calidad y sistemas de referencia de INE e IGN/CNIG** (HIP-004, RIE-006); enclaves, territorios discontinuos y puntos junto a los límites. | Geometría completa del municipio (multipolígono), no centroides ni cajas envolventes; tres resultados posibles (dentro, claramente otro, indeterminado); conservar fuente y fecha de cada carga. | Diseño de importación y actualización; licencias de los datos; comparación de sistemas de referencia con el GPS y Mapbox; validar con casos reales. |
| **Mapbox no es la autoridad territorial.** | Mapbox solo ayuda a ubicar. Los límites que se muestran proceden de la geometría oficial servida por el backend (RF-TER-011), no de las del mapa base. | Condiciones de uso y coste de la geocodificación; si se pueden conservar resultados de búsqueda; control del token en cliente. |
| **Fallos de autorización multimunicipio** (RIE-002) y **fugas de campos internos** (RIE-005). | Autorización en cada caso de uso, consultas filtradas por ámbito, proyecciones separadas y pruebas negativas por municipio y rol. | OPEN-008 y OPEN-005 (avisos sin municipio validado). No se propone *row level security* ahora: el backend es el único acceso a datos y añadirlo sería complejidad; se puede reconsiderar. |
| **Tiempo real.** Fuga de eventos, ausencia de notificaciones con la app en segundo plano y escalado de Socket.IO con varias instancias. | Autenticar la conexión y reautorizar cada suscripción; enviar avisos mínimos que obliguen a pedir el dato por la API; no usarlo como único canal (RN-NOT-005). Una sola instancia al inicio. | Proveedores de push y correo (RF-NOT-002, RF-NOT-003); si hará falta un adaptador de difusión. |
| **Envíos de notificaciones y trabajos en segundo plano** (push, correo, IA) sin añadir infraestructura. | Registrar el evento en la misma transacción y enviarlo después, con reintentos sobre una tabla de PostgreSQL. | Si esto basta cuando haya volumen; decidir entonces una cola. |
| **Fotografías.** Anonimizar y retirar EXIF consume CPU y debe ser trazable. | Original privado; versión publicable generada al aprobarla (RN-FOT-002, RN-FOT-003); URLs firmadas de corta duración emitidas tras autorizar. | Técnica de anonimización (aplazada, PRD 16.4) y plazos de conservación (OPEN-018). |
| **Presupuesto y privacidad de IA** (RIE-003). | Todo uso de IA pasa por un único punto que comprueba habilitación del municipio, presupuesto, minimización y tiempo de espera. | Mecanismo de contabilización y límites técnicos (aplazado); OPEN-014 y OPEN-015. |
| **Duplicidad de peticiones desde móvil** con red inestable. | Clave de idempotencia al crear avisos. | Definir al diseñar la API. |
| **Dependencia de Supabase.** | Identidad y archivos tras puertos propios; el modelo de usuarios y roles es de CityFix. | Plan, límites y alojamiento de la base de datos (apartado 2.4). |

### **2.2. Descripción de componentes principales:**

> Describe los componentes más importantes, incluyendo la tecnología utilizada

Los componentes y sus límites son una propuesta; ninguno existe todavía.

#### Flutter — app móvil única (ciudadano y operario)

- **Responsabilidad:** experiencia del ciudadano y, como capacidad futura, la del operario (RF-INC-007, RF-DSH-007), con la misma aplicación adaptada al rol que le devuelve el servidor.
- **Hace:** inicio de sesión con Supabase Auth; selección encadenada de comunidad, provincia y municipio; mapa con GPS, búsqueda de dirección y marcador; **confirmación expresa** de la ubicación; creación y consulta de los avisos propios; consulta pública; notificaciones; para el operario, consulta y registro de actuaciones.
- **No hace:** decidir permisos, estados ni pertenencia territorial, ni tomar la geolocalización del dispositivo como ubicación confirmada (RN-TER-005). Consume el backend por API REST con el JWT del usuario y no accede a la base de datos.
- **Pendiente:** superficie de la consulta pública (OPEN-004).

#### Next.js — dashboard web (gestores y administradores)

- **Tecnología:** Next.js, React, TypeScript, Tailwind CSS y shadcn/ui.
- **Responsabilidad:** dashboard municipal (RF-DSH-001): revisión, validación, clasificación, priorización y asignación de incidencias (US-002, US-003), administración municipal y global según permisos, y visualización de mapas, listados, métricas y exportaciones autorizadas.
- **Límites:** no contiene reglas de negocio ni consulta la base de datos o Supabase para datos de negocio; usa el contrato del backend y muestra solo las acciones que este declara permitidas. Que la interfaz oculte una opción no la protege: el servidor vuelve a comprobarla (RNF-SEG-002).
- **Pendiente:** si la consulta pública y la administración se sirven desde esta aplicación u otra superficie (OPEN-004).

#### NestJS — API backend central (monolito modular)

Tecnología: NestJS y TypeScript, API REST (contrato OpenAPI) y Socket.IO. Es el único componente que accede a la base de datos y a las credenciales.

**Módulos funcionales propuestos** (nombres de documentación; la estructura de carpetas y las clases se definen después):

| Módulo | Responsabilidad | Referencias |
|---|---|---|
| Identidad y autorización | Relaciona la identidad verificada con el usuario de CityFix; municipios y roles por usuario; política de permisos por usuario, rol, municipio y operación | RF-ROL-*, RN-ROL-*, RF-IDN-* |
| Territorio y habilitación | Catálogo oficial, geometrías, pertenencia geográfica, habilitación operativa (conceptos separados), ambigüedades y correcciones territoriales | RF-TER-*, RN-TER-* |
| Incidencias | Registro, ciclo de vida de siete estados, transiciones (en un único punto, pendientes de OPEN-008), rechazo, reapertura e historial | RF-INC-*, RN-INC-* |
| Categorías | Catálogo global y configuración municipal | RF-CAT-*, RN-CAT-* |
| Asignaciones | Responsable de la incidencia y trazabilidad de reasignaciones | RF-INC-015, RN-INC-008 a RN-INC-013 |
| Fotografías y moderación | Originales protegidas, aprobación individual, versiones publicables sin EXIF | RF-FOT-*, RN-FOT-* |
| Publicación | Decide qué incidencias, textos e imágenes son públicos, separado de la tramitación | RN-PUB-*, RF-PUB-* |
| Duplicados | Sugerencia por proximidad sin IA; vinculación decidida por el gestor | RF-DUP-*, RN-DUP-* |
| Notificaciones y tiempo real | Centro de notificaciones, canales externos configurables y avisos por Socket.IO | RF-NOT-*, RN-NOT-*, RF-DSH-006 |
| Administración | Usuarios, equipos, permisos y habilitación según alcance global o municipal | RF-DSH-004, RF-DSH-005 |
| IA opcional | Proveedores, modelos y credenciales centralizados, habilitación por municipio, presupuesto compartido y propuestas | RF-IA-*, RN-IA-* |
| Auditoría | Registro inmutable de actuaciones relevantes, incluidas las de IA | RNF-AUD-001, RF-IA-006, RN-IA-013 a RN-IA-016 |

**Cómo se organizan:**

- **Dominio, casos de uso y adaptadores.** El dominio contiene reglas puras (transiciones, elegibilidad de asignación, reglas de visibilidad); los casos de uso (registrar, validar, asignar…) coordinan autorización, dominio y puertos y fijan la transacción; los adaptadores implementan HTTP, Socket.IO, Prisma y SQL espacial, Supabase, proveedores de IA y canales de notificación (el backend no usa Mapbox). Las dependencias apuntan hacia el dominio; los tipos de Prisma o de los proveedores no entran en él.
- **Autorización obligatoria en servidor.** Todo caso de uso, consulta, imagen, notificación y suscripción en tiempo real exige identidad (salvo la consulta pública) y una decisión de la política de autorización.
- **Pertenencia territorial.** El caso de uso de registro valida el punto confirmado con el módulo Territorio; el municipio de una incidencia ya registrada es el que consta en el servidor, nunca el que envía el cliente. Asignar exige que gestor y operario tengan permisos en ese mismo municipio (RN-INC-009).
- **Auditoría.** Cada cambio de estado, decisión, asignación o moderación queda en el historial con autor, fecha y motivo cuando se exige, escrito en la misma transacción que el cambio. Los registros se añaden y no se editan. El historial distingue lo público de lo interno (RF-PUB-002; criterios en OPEN-009).
- **Tramitación y publicación separadas.** Validar, asignar o cerrar no publican, y publicar no cambia el estado (RN-INC-002, RN-PUB-004). Son módulos y decisiones distintos, y la publicación requiere revisión del gestor (RN-PUB-003, RN-PUB-006).
- **IA.** Las salidas de la IA se guardan como propuestas (datos), no pueden invocar casos de uso oficiales y se tratan como entrada no confiable. Una persona autorizada decide mediante el caso de uso convencional, con sus mismos permisos (RN-IA-002, RN-IA-004).

#### PostgreSQL con PostGIS

Base de datos única y fuente de la verdad. Papel de cada área, sin definir todavía tablas ni columnas (modelo de datos, apartado 3):

- **Catálogo territorial y geometrías municipales:** municipios con su identificador oficial y su geometría (multipolígono, para enclaves y territorios discontinuos), con la procedencia de cada carga. Es la base de la validación de pertenencia y de la visualización de límites.
- **Habilitación operativa:** dato propio de CityFix, independiente del catálogo y de la geometría (RN-TER-002).
- **Ámbitos y roles municipales:** relaciones usuario–municipio–rol de las que depende toda decisión de autorización, incluido el alcance global.
- **Incidencias:** estado operativo, ubicación confirmada, autor, categoría y condición de publicación, que es independiente del estado.
- **Asignaciones:** responsable actual y asignaciones anteriores.
- **Historial y auditoría:** registro cronológico de solo añadir, con diferenciación público/interno y registros de IA.

Las consultas de proximidad (duplicados) y de pertenencia usan funciones espaciales de PostGIS con índices espaciales. Los datos del PRD sobre conservación (RN-DAT-*) condicionarán el diseño y no están resueltos.

#### Integraciones externas

| Integración | Responsabilidad | Límite |
|---|---|---|
| **Supabase Auth** | Registro, inicio y renovación de sesión, y emisión de tokens. | Solo identidad. No guarda los roles ni los municipios de CityFix. El backend verifica cada token. Las comunicaciones de autenticación son independientes (RN-NOT-002). |
| **Supabase Storage** | Almacén de fotografías originales (privadas) y de versiones publicables. | El acceso lo concede el backend con URL firmadas tras autorizar; no hay lectura pública de originales (RN-FOT-001). |
| **Mapbox** | Mapas, búsqueda de direcciones y selección de ubicación en los clientes. | Ayuda a la experiencia cartográfica; **no decide la pertenencia municipal**. Esa validación es del backend con la geometría oficial (RF-TER-009). El backend no depende de Mapbox. |
| **INE e IGN/CNIG** | Fuentes de referencia del catálogo de municipios con su identificador oficial (INE) y de los límites municipales (IGN/CNIG). | No se consultan en tiempo de ejecución: se cargan en PostGIS mediante un proceso controlado, versionado y auditable. No se presupone que estén importadas ni validadas (HIP-004). Deben permitir validar municipios y geometrías, incluidos enclaves y territorios discontinuos. |
| **Socket.IO** | Actualizaciones en tiempo real para dashboard y app, desde una pasarela del backend. | Complementa a las notificaciones, no las sustituye (RN-NOT-005). Conexión autenticada y filtrada por ámbito; no transporta información interna a quien no puede verla. |
| **Push y correo** | Canales externos de notificación (RF-NOT-002, RF-NOT-003). | Proveedores aún no decididos. Los eventos esenciales constan siempre en el centro de notificaciones (RN-NOT-001). |
| **Anthropic API y OpenRouter** (opcionales) | Propuestas de clasificación, prioridad, duplicados, resúmenes y borradores (RF-IA-001). | Solo desde el backend, con credenciales centrales cifradas y no expuestas (RNF-IA-001), un presupuesto global compartido y datos minimizados. Si no están disponibles o el presupuesto se agota, la tramitación convencional sigue (RN-IA-001, RN-IA-003, RN-IA-011). |

### **2.3. Descripción de alto nivel del proyecto y estructura de ficheros**

> Representa la estructura del proyecto y explica brevemente el propósito de las carpetas principales, así como si obedece a algún patrón o arquitectura específica.

**Estado:** propuesta pendiente de revisión. Solo la estructura de «Hoy» existe en el repositorio; la de «Propuesta» no está creada y no se inicializa ningún proyecto en esta fase.

**Hoy (verificado en el repositorio):** solo documentación y configuración de agentes.

```text
.
├── readme.md              documento principal
├── PROJECT_CONTEXT.md     visión inicial del producto
├── docs/PRD.md            requisitos de producto
├── AGENTS.md, CLAUDE.md   instrucciones para agentes de código
├── .claude/               reglas, agentes y configuración de Claude Code
├── prompts.md             registro de prompts
└── .gitignore, .mcp.json
```

(`DISCOVERY*.md` son borradores sin seguimiento en Git, no fuente de requisitos.)

**Propuesta (cuando se inicialicen los proyectos):**

```text
.
├── apps/
│   ├── api/        NestJS: backend monolítico modular
│   ├── web/        Next.js: dashboard de gestores y administradores
│   └── mobile/     Flutter: app única de ciudadano y operario
├── packages/       solo si hay necesidad real (p. ej. tipos o cliente TypeScript
│                   generados del contrato OpenAPI para web); no se crea por adelantado
├── docs/           PRD y documentación técnica enlazada desde readme.md
├── infra/          configuración de desarrollo local y despliegue, cuando corresponda
└── (documentos y configuración actuales de la raíz)
```

Flutter (Dart) queda fuera del espacio de trabajo de paquetes TypeScript; las tres aplicaciones solo comparten el **contrato de la API** (OpenAPI, posterior), nunca código de dominio. El gestor de paquetes y la herramienta de monorepo son decisiones pendientes.

**Cómo encajan los enfoques (propuesta).** Son complementarios y no se solapan: el *monolito modular* decide la organización y las fronteras funcionales del backend (un módulo por capacidad); *Clean Architecture* fija la separación en capas dentro de cada módulo y que las dependencias apunten hacia el dominio; la *arquitectura hexagonal* se aplica solo en los bordes donde hay un servicio externo o una tecnología que aislar (puertos de salida y adaptadores de entrada y salida). No se añaden interfaces ni repositorios genéricos sin una responsabilidad clara.

**NestJS — un módulo funcional (ejemplo conceptual: Incidencias).** No se repite para los doce módulos; cada uno solo incluye las carpetas que necesita.

```text
apps/api/src/
├── modules/
│   └── incidents/
│       ├── domain/            reglas puras: entidades, estados y transiciones, errores de dominio.
│       │                      Sin NestJS, Prisma ni proveedores.
│       ├── application/       casos de uso (registrar, validar, asignar...), autorización y transacción;
│       │                      puertos de salida que esos casos necesitan
│       ├── infrastructure/
│       │   ├── http/          adaptador de entrada: controladores, DTO de validación, guardas
│       │   ├── realtime/      adaptador de entrada: pasarela Socket.IO (si aplica)
│       │   └── persistence/   adaptador de salida: repositorios con Prisma y SQL espacial
│       └── incidents.module.ts   composición e inyección de dependencias; API pública del módulo
├── shared/                    núcleo mínimo común: errores, configuración, tipos transversales
├── main.ts
└── prisma/                    esquema y migraciones (modelo físico: apartado 3, aún sin diseñar)
```

- **Dependencias:** `infrastructure → application → domain`. El dominio no importa nada externo. Los puertos se declaran en `application`, donde los necesita el caso de uso, y los adaptadores los implementan.
- **Entre módulos:** un módulo usa a otro solo por su API pública (por ejemplo, Incidencias pide a Territorio la validación de pertenencia), sin importar sus carpetas internas ni sus tablas. Conviene comprobarlo con una regla automática de dependencias cuando exista código.
- **SQL espacial:** vive en adaptadores de `persistence` de Territorio (pertenencia) y Duplicados (proximidad), no en el dominio ni en los casos de uso.
- Los módulos más simples (Categorías, Administración) pueden omitir puertos o adaptadores de entrada propios.

**Next.js — App Router por funcionalidades.**

```text
apps/web/src/
├── app/               rutas y layouts (App Router); componentes de servidor por defecto
├── features/<x>/      p. ej. incidents, assignments: components/ (presentación),
│                      hooks/ (estado e interacción de la UI), api/ (llamadas al backend), types/
├── components/ui/     componentes shadcn/ui y presentación común
└── lib/               cliente HTTP, gestión de sesión, utilidades
```

Organización sencilla, sin Clean Architecture completa. La UI no contiene reglas oficiales: pinta el resultado del backend y las acciones que este declara permitidas. Los tipos del cliente se derivan del contrato de la API cuando exista.

**Flutter — funcionalidades con separación sencilla.**

```text
apps/mobile/lib/
├── app/               arranque, navegación por rol, tema
├── core/              cliente de la API, autenticación (Supabase), configuración
└── features/<x>/      p. ej. report_incident, my_incidents, operator_tasks:
                       presentation/ (pantallas), application/ (estado y lógica de pantalla),
                       data/ (acceso a la API y servicios)
```

Una única aplicación: la navegación y las pantallas visibles dependen de los roles que declara el backend (ciudadano u operario), que no decide la app. La librería de gestión de estado es una decisión pendiente.

### **2.4. Infraestructura y despliegue**

> Detalla la infraestructura del proyecto, incluyendo un diagrama en el formato que creas conveniente, y explica el proceso de despliegue que se sigue

**Estado:** propuesta conceptual. No existe infraestructura, despliegue, dominio, cuenta contratada ni *pipeline*. Nada de lo siguiente se ha ejecutado.

```mermaid
flowchart LR
    subgraph LOC["Desarrollo local - propuesta"]
        L1["Flutter, Next.js y NestJS<br/>en la máquina del desarrollador"]
        L2[("PostgreSQL + PostGIS local<br/>datos sintéticos")]
        L3["Supabase local opcional<br/>Auth y Storage de prueba"]
    end

    subgraph PRO["Entorno desplegado - futuro, proveedores por decidir"]
        P1["Hosting del dashboard<br/>Next.js"]
        P2["Hosting del backend<br/>proceso Node persistente"]
        P3[("PostgreSQL + PostGIS<br/>gestionado")]
        P4["Supabase<br/>Auth y Storage"]
        P5["Tiendas de aplicaciones<br/>app Flutter"]
    end

    SEC["Secretos por entorno<br/>fuera del repositorio"]
    OBS["Registros y supervisión<br/>sin datos sensibles"]

    L1 -.->|"migraciones y despliegue<br/>manuales o automáticos, por decidir"| P2
    SEC -.-> P2
    SEC -.-> P1
    P2 --> OBS
    P1 --> OBS
```

La vista complementa a 2.1: muestra dónde se ejecuta cada pieza y no repite las comunicaciones de aplicación.

#### Desarrollo local (previsto)

- **Aplicaciones:** Flutter en emulador o dispositivo, Next.js y NestJS en modo desarrollo, cada una con su configuración propia.
- **Base de datos:** PostgreSQL con la extensión PostGIS en local (contenedor o instalación; por decidir). Las migraciones se gestionan con Prisma; lo que Prisma no modela (extensión PostGIS, columnas geométricas, índices espaciales) se escribe como SQL revisado a mano dentro de las migraciones. Qué admite la versión elegida de Prisma está por verificar.
- **Supabase:** se puede usar una instancia local de pruebas o un proyecto de desarrollo separado, nunca el de datos reales.
- **Configuración:** variables de entorno por aplicación, con archivos de ejemplo que contengan solo marcadores (`<API_KEY>`) y los reales fuera de Git (`.gitignore`). El token de Mapbox de los clientes es público y restringido; los secretos nunca van en los clientes.
- **Datos:** de desarrollo y pruebas sintéticos o anonimizados; sin fotografías, coordenadas ni personas reales (reglas del repositorio).

#### Datos territoriales (conceptual)

Proceso controlado y repetible, ejecutado fuera de las solicitudes de usuarios, que aún no está diseñado ni ejecutado:

1. **Catálogo de municipios:** obtención de la fuente oficial de referencia (INE) con el identificador oficial de cada municipio.
2. **Geometrías de límites:** obtención de las de IGN/CNIG, incluidas península, Baleares, Canarias, Ceuta y Melilla.
3. **Importación a PostgreSQL/PostGIS:** carga a tablas propias, asociando catálogo y geometría **por identificador oficial** y registrando procedencia, versión y fecha de cada carga. Los formatos concretos y la frecuencia de actualización no se fijan aquí.
4. **Comprobaciones:** geometrías válidas, municipios sin geometría o geometrías sin municipio, enclaves y territorios discontinuos (multipolígonos), sistema de referencia de origen frente al usado para validar y mostrar, y casos de puntos junto a los límites. Los resultados de estas comprobaciones no existen todavía (HIP-004, RIE-006).
5. **Uso:** **el backend determina la pertenencia municipal con PostGIS** sobre esa geometría; Mapbox solo ayuda a ubicar y no decide. La habilitación operativa es un dato aparte de CityFix (RN-TER-002). Una nueva carga no debe alterar silenciosamente avisos ya registrados (la política queda abierta, relacionada con OPEN-010).

Las condiciones de uso de las fuentes están por verificar.

#### Despliegue futuro (conceptual; sin proveedor elegido)

| Pieza | Criterio de elección | Observaciones |
|---|---|---|
| Dashboard Next.js | Plataforma que sirva Next.js con coste bajo | Cualquier alojamiento compatible; no se fija |
| Backend NestJS | **Proceso persistente** (no funciones sin estado), por Socket.IO; una instancia al inicio | Contenedor en una plataforma gestionada o servidor; escalado horizontal exigiría adaptar Socket.IO (pendiente) |
| PostgreSQL/PostGIS | PostGIS disponible, copias de seguridad y región en la UE | Puede ser la base de Supabase u otra gestionada; por verificar y decidir |
| Supabase Auth y Storage | Proyecto Supabase propio por entorno | Origen y plan por decidir; Storage con acceso privado |
| App Flutter | Publicación en las tiendas de Android e iOS | Requiere cuentas de desarrollador y revisión de las tiendas; no existe ninguna |

- **Entornos:** se propone local y un entorno desplegado, y añadir un entorno intermedio antes de manejar datos reales de ciudadanos. A decidir.
- **Migraciones y configuración:** las migraciones se aplican de forma controlada antes de arrancar la nueva versión del backend. La configuración se inyecta por entorno.
- **Secretos:** en el almacén del proveedor elegido o variables de entorno del entorno, nunca en el repositorio ni en clientes. Las credenciales de IA las administra el administrador global y se guardan cifradas (clave de cifrado fuera de la base de datos).
- **Supervisión y registros:** registros estructurados y comprobación de estado básica, sin tokens, fotografías, coordenadas ni datos personales. Herramientas por decidir.
- **Integración y entrega continuas:** no se ha definido ni existe ninguna; se decidirá cuando haya código.

### **2.5. Seguridad**

> Enumera y describe las prácticas de seguridad principales que se han implementado en el proyecto, añadiendo ejemplos si procede

**Estado:** todos los controles de este apartado están **diseñados (propuestos)**; ninguno está implementado y no ha habido auditoría de seguridad. Derivan de RNF-SEG-001, RNF-SEG-002, RNF-PRI-001, RNF-PRI-002, RNF-IA-001 y las reglas del repositorio. No constituyen una validación jurídica de protección de datos (RES-006).

#### Identidad y sesiones

- **Supabase Auth** como tecnología prevista de autenticación. NestJS verifica en cada solicitud la firma, la caducidad y el emisor del token; sin identidad verificada no se crea ningún aviso (US-001, `UnauthenticatedOrExpiredSessionCannotRegister`). Solo la consulta pública es anónima.
- **Identidad ≠ autorización:** el token prueba quién es el usuario; sus roles y municipios se leen de la base de datos de CityFix, no del token.
- **Sesiones y secretos:** el almacenamiento seguro de sesión en cada cliente sigue las prácticas de Flutter y Next.js; la clave de servicio de Supabase solo existe en el backend; los secretos van por entorno, nunca en el repositorio ni en los clientes.

#### Autorización municipal

- Cada operación se evalúa por **usuario, rol, municipio y operación** (RN-ROL-003); un usuario puede tener roles distintos en municipios distintos y no adquiere permisos en otro por trabajar en uno (RN-ROL-004).
- El administrador global y el municipal tienen alcances diferenciados (RF-ROL-002); el municipal nunca ejerce facultades globales (RF-DSH-004).
- **Siempre en el servidor:** el municipio del recurso se resuelve en el backend, no a partir de lo que envía el cliente. Los listados se filtran por los municipios autorizados dentro de la propia consulta, y un recurso de otro municipio se comporta como inexistente, sin revelar datos (US-002, `ManagerOutsideMunicipalScopeCannotValidate`; US-003, `ManagerWithoutMunicipalPermissionCannotAssign`).
- Asignar exige que el operario esté autorizado en el mismo municipio (RN-INC-009).
- Pendiente: la matriz exhaustiva de permisos (OPEN-008), la separación de funciones del administrador municipal (OPEN-006) y los permisos sobre avisos sin municipio validado (OPEN-005).

#### Incidencias y territorio

- **Habilitación:** solo se aceptan avisos en municipios habilitados (RN-TER-003), comprobado en el servidor.
- **Ubicación:** el servidor exige la declaración de confirmación expresa y valida el punto frente a la geometría oficial en PostGIS; no cambia el municipio en silencio (RN-TER-006). Limitación: el servidor solo puede comprobar que la confirmación consta, no que el usuario la haya entendido.
- **Transiciones:** una sola pieza del dominio decide qué cambios de estado son válidos y el cambio se aplica con escritura condicional, para evitar saltos de estado o decisiones repetidas por solicitudes simultáneas. La matriz completa sigue pendiente (OPEN-008).
- **Auditoría:** cada cambio de estado, decisión, asignación y moderación se registra con autor y fecha en la misma transacción y no se edita después (RNF-AUD-001).

#### Privacidad y almacenamiento

- **Tres niveles de información** (pública, privada del autor, interna municipal; RN-PUB-002), con proyecciones distintas en la API para que un listado no filtre campos internos (RIE-005). La identidad del denunciante nunca es pública (RN-PUB-001).
- **Fotografías:** originales en almacenamiento privado; solo se publica una versión moderada, aprobada individualmente y sin EXIF (RN-FOT-001 a RN-FOT-003). El acceso se concede con **URL firmadas de corta duración**, emitidas por el backend tras autorizar.
- **Notificaciones y tiempo real:** el contenido se calcula por destinatario según su permiso; no incluyen notas internas ni datos privados de otros ciudadanos (RN-NOT-004). Las exportaciones respetan el rol (RN-DSH-001).
- Los metadatos de una foto no sustituyen la ubicación confirmada (RN-TER-005). Coordenadas y fotografías son datos sensibles y no se incluyen en registros ni ejemplos reales.
- Pendiente: precisión de las coordenadas publicadas (OPEN-007) y plazos de conservación (OPEN-018).

#### Integraciones, entradas y errores

- **Credenciales de IA** administradas centralmente por el administrador global (no BYOK): cifradas en reposo, enmascaradas al mostrarlas y excluidas de registros, errores, auditoría y clientes.
- **IA opcional y acotada:** minimización de datos y sin fotografías, personas ni coordenadas exactas salvo autorización (RN-IA-006, RN-IA-007; OPEN-014); presupuesto global compartido, que al agotarse suspende solo la IA (RN-IA-011); los textos de los usuarios y las salidas de la IA se tratan como no confiables, y una propuesta solo se convierte en acción por un caso de uso convencional con los permisos de una persona (RN-IA-002, RN-IA-004).
- **Entradas:** validación en la frontera de la API (formato, tamaño, tipos) y de nuevo las invariantes en el dominio; consultas SQL parametrizadas, también en el SQL espacial. Límites de tamaño y tipo de archivo en las subidas.
- **Errores:** respuestas con mensaje genérico y sin trazas, rutas internas, tokens ni consultas; el detalle queda en registros sin datos sensibles.
- **API y tiempo real:** CORS restringido a los orígenes propios, limitación de tasa (por definir) y conexiones Socket.IO autenticadas en el *handshake*, con reautorización al suscribirse a cada sala por ámbito y mensajes mínimos que obliguen a pedir el dato por la API.
- **Mapbox:** token de cliente público y restringido; ningún secreto en los clientes.
- **Dependencias y copias de seguridad:** revisión de vulnerabilidades de dependencias y reglas de caducidad de copias (RN-DAT-005) cuando existan; no definidas.

### **2.6. Tests**

> Describe brevemente algunos de los tests realizados

**Estado:** estrategia **propuesta**. No existe código ni pruebas, no se ha ejecutado ninguna y no hay resultados. Las herramientas concretas se decidirán al inicializar cada proyecto. Los datos de prueba son sintéticos (geometrías inventadas, incluidos un enclave y un territorio discontinuo; usuarios y fotografías ficticios).

| Nivel | Qué cubre | Notas |
|---|---|---|
| **Unitarias** (backend) | Reglas del dominio sin base de datos ni red: elegibilidad de asignación por municipio, habilitación municipal, política de autorización (usuario, rol, municipio, operación), invariantes de las incidencias | Las transiciones del ciclo de vida se prueban solo cuando estén aprobadas (OPEN-008); hasta entonces, únicamente las que las historias fijan |
| **Integración** | Persistencia en PostgreSQL real; consultas PostGIS (punto dentro, fuera, en otro municipio, en enclave, en territorio discontinuo, junto al límite); relación usuario–municipio–rol; transacción que une cambio de estado, historial y evento; adaptadores de Supabase, almacenamiento e IA con dobles o entornos de prueba | Base de datos de pruebas con PostGIS, aislada de cualquier dato real |
| **API y seguridad** | Autenticación obligatoria; denegación entre municipios; validación territorial; validar y asignar; no filtrar campos internos; no revelar la existencia de recursos ajenos; el contrato OpenAPI coincide con el comportamiento | El contrato se generará después; pruebas negativas por rol y municipio |
| **Funcionales de extremo a extremo** | Los recorridos de US-001, US-002 y US-003 a través de los clientes | Pocas y representativas; pruebas de widgets en Flutter y de componentes en Next.js para la interacción de la interfaz |
| **Arquitectura** | Que el dominio no importa frameworks ni Prisma y que los módulos solo usan la API pública de otros | Regla automática, cuando exista código |

**Escenarios representativos** (nombres de los criterios de aceptación de la sección 5; los marcados *(propuesto)* siguen pendientes de aprobación de la historia):

| Historia | Positivos | Negativos |
|---|---|---|
| **US-001** | `CitizenRegistersBasicIncident`: el aviso queda «Registrada», asociado al autor, privado y no publicado | `UnauthenticatedOrExpiredSessionCannotRegister`; `UnconfirmedLocationIsNotRegistered`; `NonEnabledMunicipalityRejectsRegistration`; `LocationOutsideSelectedMunicipalityRequiresCorrectionConfirmation` (sin confirmar, no se registra; confirmada y habilitado, sí) |
| **US-002** | `ManagerValidatesRegisteredIncident`: estado «Validada» con autor y fecha en el historial; `ValidationDoesNotPublishOrAssign` | `ManagerOutsideMunicipalScopeCannotValidate` (sin cambio ni datos revelados); `AlreadyValidatedIncidentIsNotValidatedTwice` *(propuesto)*, incluida la validación simultánea |
| **US-003** | `ManagerAssignsValidatedIncident`: «Asignada», responsable e historial con gestor, operario y fecha | `ManagerWithoutMunicipalPermissionCannotAssign`; `AssignmentToOperatorOutsideAuthorizedScopeIsRejected`; `NoAvailableOperatorsKeepsIncidentPendingAssignment`; `NonValidatedIncidentCannotBeAssigned` *(propuesto)* |

Comprobaciones transversales previstas: ningún campo interno en respuestas a ciudadanos, notificaciones ni tiempo real; usuarios con roles distintos en municipios distintos; y que el sistema convencional funcione con la IA desactivada o sin presupuesto. La validación de datos reales INE/IGN/CNIG es una comprobación controlada y aparte, no una prueba automática.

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

