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

Francisco José Reyes Peralta

### **0.2. Nombre del proyecto:**

CityFix

### **0.3. Descripción breve del proyecto:**

CityFix es una plataforma, actualmente en fase de definición, para comunicar y gestionar incidencias en espacios públicos de España (baches, farolas averiadas, aceras dañadas, limpieza, contenedores, parques o señalización), facilitando su aviso, seguimiento y resolución entre ciudadanos, gestores, operarios y administradores.

### **0.4. URL del proyecto:**

Todavía no hay ninguna aplicación desplegada ni URL funcional del proyecto. La URL se indicará cuando exista un despliegue.

### 0.5. URL o archivo comprimido del repositorio

https://github.com/frankfullstack/AI4Devs-finalproject


---

## 1. Descripción general del producto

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

El diseño visual y las interfaces se desarrollarán posteriormente. Todavía no existen capturas ni vídeos funcionales. La experiencia prevista se describe a nivel funcional en el [PRD](docs/PRD.md) y en las historias US-001, US-002 y US-003 de la [sección 5](#5-historias-de-usuario). Las evidencias visuales se incorporarán cuando existan prototipos o funcionalidades.

### **1.4. Instrucciones de instalación:**
El proyecto está en fase documental y todavía no es ejecutable. Flutter, Next.js, NestJS y PostgreSQL/PostGIS no están inicializados; el trabajo previo de preparación técnica (SETUP-001 a SETUP-005) está documentado, como referencias provisionales de backlog, en la [sección 6](#6-tickets-de-trabajo). Las instrucciones de instalación reales se incorporarán cuando los proyectos estén inicializados y verificados.

---

## 2. Arquitectura del Sistema

### **2.1. Diagrama de arquitectura:**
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
- **Hexagonal sin exceso.** El dominio y los casos de uso no dependen de NestJS, Prisma ni proveedores. Solo se crean puertos donde hay variabilidad o aislamiento real: persistencia (su mecanismo con Prisma y PostGIS está por decidir, véase riesgos), almacenamiento de archivos, verificación de identidad, canales de notificación y proveedores de IA (hay al menos dos). No se abstrae lo que no varía.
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
- La integración de Prisma con PostGIS no está verificada y su mecanismo está por decidir (véase riesgos).

**Riesgos técnicos relevantes sin resolver (propuestos para revisión).**

| Riesgo | Mitigación propuesta | Pendiente |
|---|---|---|
| **Prisma y PostGIS.** El soporte de Prisma para tipos geométricos y consultas espaciales no está verificado en este proyecto. | Ninguna estrategia está aprobada. **Opción prioritaria a evaluar:** el soporte geoespacial de Prisma ORM 8 mediante `@prisma/orm-extension-postgis`, sujeto a comprobación real. **Alternativa de reserva:** columnas `Unsupported` con SQL parametrizado encapsulado en adaptadores de persistencia. En ambos casos las migraciones que Prisma no exprese se escriben como SQL revisado a mano, y el dominio y los casos de uso no dependen de Prisma ni de PostGIS. | La elección definitiva depende de la prueba de concepto de TICKET-DB-001 (sección 6): tipos geométricos, `ST_Covers`, inserción de puntos, migraciones, índices GiST, restricciones y compatibilidad con el alojamiento de la base de datos. Detalle en 3.2. |
| **Calidad y sistemas de referencia de INE e IGN/CNIG** (HIP-004, RIE-006); enclaves, territorios discontinuos y puntos junto a los límites. | Geometría completa del municipio (multipolígono), no centroides ni cajas envolventes; tres resultados posibles (dentro, claramente otro, indeterminado); conservar fuente y fecha de cada carga. | Diseño de importación y actualización; licencias de los datos; comparación de sistemas de referencia con el GPS y Mapbox; validar con casos reales. |
| **Mapbox no es la autoridad territorial.** | Mapbox solo ayuda a ubicar. Los límites que se muestran proceden de la geometría oficial servida por el backend (RF-TER-011), no de las del mapa base. | Condiciones de uso y coste de la geocodificación; si se pueden conservar resultados de búsqueda; control del token en cliente. |
| **Fallos de autorización multimunicipio** (RIE-002) y **fugas de campos internos** (RIE-005). | Autorización en cada caso de uso, consultas filtradas por ámbito, proyecciones separadas y pruebas negativas por municipio y rol. | OPEN-008 y OPEN-005 (avisos sin municipio validado). No se propone *row level security* ahora: el backend es el único acceso a datos y añadirlo sería complejidad; se puede reconsiderar. |
| **Tiempo real.** Fuga de eventos, ausencia de notificaciones con la app en segundo plano y escalado de Socket.IO con varias instancias. | Autenticar la conexión y reautorizar cada suscripción; enviar avisos mínimos que obliguen a pedir el dato por la API; no usarlo como único canal (RN-NOT-005). Una sola instancia al inicio. | Proveedores de push y correo (RF-NOT-002, RF-NOT-003); si hará falta un adaptador de difusión. |
| **Envíos de notificaciones y trabajos en segundo plano** (push, correo, IA) sin añadir infraestructura. | Registrar el evento en la misma transacción y enviarlo después, con reintentos sobre una tabla de PostgreSQL. | Si esto basta cuando haya volumen; decidir entonces una cola. |
| **Fotografías.** Anonimizar y retirar EXIF consume CPU y debe ser trazable. | Original privado; versión publicable generada al aprobarla (RN-FOT-002, RN-FOT-003); URLs firmadas de corta duración emitidas tras autorizar. | Técnica de anonimización (aplazada, PRD 16.4) y plazos de conservación (OPEN-018). |
| **Presupuesto y privacidad de IA** (RIE-003). | Todo uso de IA pasa por un único punto que comprueba habilitación del municipio, presupuesto, minimización y tiempo de espera. | Mecanismo de contabilización y límites técnicos (aplazado); OPEN-014 y OPEN-015. |
| **Duplicidad de peticiones desde móvil** con red inestable. | Propuesta, sin aprobar: clave de idempotencia al crear avisos (`Idempotency-Key`, sección 4). No hay garantía de idempotencia hasta que se diseñe, apruebe e implemente un mecanismo persistente. | Decidir si entra en TICKET-BE-001 o se planifica aparte (sección 6). |
| **Dependencia de Supabase.** | Identidad y archivos tras puertos propios; el modelo de usuarios y roles es de CityFix. | Plan, límites y alojamiento de la base de datos (apartado 2.4). |

### **2.2. Descripción de componentes principales:**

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

- **Dominio, casos de uso y adaptadores.** El dominio contiene reglas puras (transiciones, elegibilidad de asignación, reglas de visibilidad); los casos de uso (registrar, validar, asignar…) coordinan autorización, dominio y puertos y fijan la transacción; los adaptadores implementan HTTP, Socket.IO, la persistencia (Prisma y, si hace falta, SQL espacial; mecanismo por decidir), Supabase, proveedores de IA y canales de notificación (el backend no usa Mapbox). Las dependencias apuntan hacia el dominio; los tipos de Prisma o de los proveedores no entran en él.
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
│       │   └── persistence/   adaptador de salida: repositorios (mecanismo Prisma/PostGIS por decidir)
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
- **Base de datos:** PostgreSQL con la extensión PostGIS en local (contenedor o instalación; por decidir). Las migraciones se proponen con Prisma (preferencia, sin verificar). La extensión PostGIS, las columnas geométricas, los índices espaciales y las restricciones que el mecanismo elegido no exprese se escribirían como SQL revisado a mano dentro de las migraciones. El mecanismo Prisma/PostGIS está por decidir: el soporte geoespacial de Prisma ORM 8 (`@prisma/orm-extension-postgis`) es la opción prioritaria a evaluar y `Unsupported` con SQL parametrizado en adaptadores, la alternativa de reserva; la prueba de concepto de TICKET-DB-001 decidirá y debe comprobar tipos geométricos, `ST_Covers`, inserción de puntos, migraciones, índices GiST, restricciones y compatibilidad con el alojamiento. Qué admite la versión elegida de Prisma está por verificar.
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

**Estado:** modelo **lógico**; sus diez decisiones técnicas (listadas al final de 3.2) están **aceptadas como dirección de diseño lógico**, pendientes de implementación y validación técnica. El modelo físico no es definitivo. No existe esquema Prisma, migración, script SQL ni base de datos, y ningún dato territorial está descargado, importado ni validado. Los requisitos funcionales son los del [PRD](docs/PRD.md), que prevalece; las cuestiones `OPEN-` siguen abiertas y el modelo no resuelve ninguna (véase 3.2, «Cuestiones abiertas que condicionan el modelo»).

El diagrama muestra el **núcleo relacional** de US-001, US-002 y US-003: territorio y habilitación, identidad y roles municipales, categorías, incidencias, asignaciones, historial y auditoría. Las capacidades globales futuras (fotografías, duplicados, reapertura, notificaciones, IA) no se dibujan para mantener la legibilidad; sus relaciones principales y sus dependencias se describen en 3.2, «Extensiones futuras».

```mermaid
erDiagram
    autonomous_communities ||--o{ provinces : "agrupa"
    provinces ||--o{ municipalities : "contiene"
    territorial_loads ||--o{ municipalities : "origen del catálogo"
    territorial_loads ||--o{ municipality_boundaries : "origen de la geometría"
    municipalities ||--o{ municipality_boundaries : "versiones de límite"
    municipalities ||--o| municipality_enablements : "habilitación operativa"

    app_users ||--o{ user_role_assignments : "tiene"
    roles ||--o{ user_role_assignments : "se concede como"
    municipalities |o--o{ user_role_assignments : "ámbito municipal"

    categories ||--o{ municipal_categories : "se habilita en"
    municipalities ||--o{ municipal_categories : "configura"
    municipal_categories ||--o{ local_subcategories : "subcategorías locales"

    app_users ||--o{ incidents : "autor"
    municipalities |o--o{ incidents : "municipio validado, NULL si pendiente"
    categories ||--o{ incidents : "clasifica"
    local_subcategories |o--o{ incidents : "detalla"
    municipality_boundaries |o--o{ incidents : "límite usado al validar"
    incidents ||--|| incident_publications : "condición de publicación"
    incidents ||--o{ incident_assignments : "historial de asignaciones"
    app_users ||--o{ incident_assignments : "operario asignado"
    app_users ||--o{ incident_assignments : "gestor que decide"
    incidents ||--o{ incident_events : "historial"
    app_users ||--o{ incident_events : "actor"
    incident_assignments |o--o{ incident_events : "origina"
    app_users |o--o{ audit_events : "actor"
    municipalities |o--o{ audit_events : "ámbito"

    territorial_loads {
        uuid id PK
        text source "INE, IGN_CNIG"
        text source_version
        integer source_srid "SRS de origen"
        timestamptz loaded_at
    }
    autonomous_communities {
        uuid id PK
        char(2) ine_code UK
        text name
    }
    provinces {
        uuid id PK
        char(2) ine_code UK
        text name
        uuid autonomous_community_id FK
    }
    municipalities {
        uuid id PK
        char(5) ine_code UK "identificador oficial, a verificar"
        text name
        uuid province_id FK
        uuid source_load_id FK
    }
    municipality_boundaries {
        uuid id PK
        uuid municipality_id FK
        uuid source_load_id FK
        geometry(MultiPolygon) geom "SRID 4326"
        boolean is_current
    }
    municipality_enablements {
        uuid municipality_id PK, FK
        boolean is_enabled
        timestamptz changed_at
        uuid changed_by_user_id FK
    }
    app_users {
        uuid id PK
        uuid auth_user_id UK "id en Supabase Auth"
        text display_name
        boolean is_active
        timestamptz created_at
    }
    roles {
        text code PK
        text scope "PLATFORM o MUNICIPAL"
    }
    user_role_assignments {
        uuid id PK
        uuid user_id FK
        text role_code FK
        text scope FK
        uuid municipality_id FK "NULL si es de plataforma"
        timestamptz granted_at
        timestamptz revoked_at
    }
    categories {
        uuid id PK
        text code UK
        text name
        boolean is_active
    }
    municipal_categories {
        uuid municipality_id PK, FK
        uuid category_id PK, FK
        boolean is_enabled
    }
    local_subcategories {
        uuid id PK
        uuid municipality_id FK
        uuid category_id FK
        text name
        boolean is_active
    }
    incidents {
        uuid id PK
        uuid reporter_user_id FK
        uuid municipality_id FK "NULL si pendiente"
        text territorial_status "DETERMINED o PENDING"
        uuid category_id FK
        uuid local_subcategory_id FK
        text description
        incident_status status
        geometry(Point) location "SRID 4326"
        timestamptz location_confirmed_at
        uuid location_boundary_id FK "NULL si pendiente"
        timestamptz created_at
        timestamptz updated_at
    }
    incident_publications {
        uuid incident_id PK, FK
        boolean is_published
        uuid decided_by_user_id FK
        timestamptz decided_at
    }
    incident_assignments {
        uuid id PK
        uuid incident_id FK
        uuid assignee_user_id FK
        uuid assigned_by_user_id FK
        timestamptz assigned_at
        timestamptz ended_at "NULL si es la vigente"
    }
    incident_events {
        uuid id PK
        uuid incident_id FK
        text event_type
        uuid actor_user_id FK
        timestamptz occurred_at
        incident_status from_status
        incident_status to_status
        uuid assignment_id FK
        text reason
        visibility_level visibility
        jsonb details
    }
    audit_events {
        uuid id PK
        timestamptz occurred_at
        uuid actor_user_id FK
        uuid municipality_id FK
        text action
        text target_type
        uuid target_id
        jsonb details
    }
```

Notación: `PK` clave primaria, `FK` clave foránea, `UK` única. Algunas claves foráneas hacia `app_users` (`changed_by_user_id`, `decided_by_user_id`) y hacia `municipalities` no se dibujan como línea para no saturar el diagrama; constan como atributo `FK` y se describen en 3.2. Los tipos `incident_status` y `visibility_level` son enumerados nativos; `event_type` y `territorial_status` son `text` con `CHECK` (3.2). La validación territorial pendiente (`territorial_status`, `municipality_id` y `location_boundary_id` opcionales) es una decisión de diseño lógico aceptada, compatible con D03 y con SUP-003 confirmado para el diseño (3.2, «Validación territorial pendiente»). Esa confirmación vale solo como dirección del diseño lógico de CityFix: `docs/PRD.md` §16.1 mantiene SUP-003 en «A confirmar», el PRD prevalece y OPEN-002 sigue abierta.

**Validación de la sintaxis:** no ha podido comprobarse con un intérprete de Mermaid (no hay ninguno instalado en el entorno y no se ha instalado). La revisión ha sido manual y estructural; conviene previsualizarlo en el renderizador de GitHub antes de darlo por válido.


### **3.2. Descripción de entidades principales:**

**Estado:** modelo lógico con tipos PostgreSQL/PostGIS y decisiones de diseño aceptadas, pendientes de implementación y validación técnica; nada está creado ni verificado. Detalla las entidades de US-001, US-002 y US-003; el resto de la visión global se resume en «Extensiones futuras».

#### Criterios de modelado

- **Claves y tiempos:** `uuid` como clave primaria (`gen_random_uuid()`) y `timestamptz` para toda fecha; los códigos oficiales (INE) son claves únicas, no primarias, porque pueden cambiar. Nombres en inglés, `snake_case`.
- **Qué impone la base de datos y qué el caso de uso.** La base garantiza lo **estructural**: claves, unicidad, no nulos, `CHECK` de una sola fila y un único responsable vigente por incidencia. Las reglas **entre tablas** que dependen de decisiones abiertas (operario con rol en el municipio de la incidencia, categoría habilitada en ese municipio, punto dentro del límite, coherencia estado–asignación, transiciones válidas) las comprueba el caso de uso dentro de la transacción y se cubren con pruebas de integración. No se proponen todavía claves foráneas compuestas ni *triggers* para ellas: el endurecimiento queda como opción cuando se cierren OPEN-008 y OPEN-010, porque una corrección territorial o un cambio de reglas los volvería rígidos.
- **Las relaciones se persisten; la política de autorización no.** Se guardan quién tiene qué rol y en qué municipio (`user_role_assignments`). Qué puede hacer cada rol sobre cada operación (OPEN-008) es política del dominio en el backend, sin tabla de permisos.
- **Nada se borra físicamente en el flujo normal.** Las claves foráneas son `ON DELETE RESTRICT`; la baja es lógica (`is_active`, `revoked_at`, `is_enabled`). La conservación y supresión de datos personales (RN-DAT-002, OPEN-018) se decide aparte.
- **Historial de solo añadir.** `incident_events` y `audit_events` no se actualizan ni se borran (permisos de la aplicación y, si se acuerda, un *trigger* de bloqueo).
- **Enumerados:** criterio propuesto: enumerado nativo solo para conjuntos cerrados y aprobados; `text` con `CHECK` para los que van a crecer. `incident_status` = `REGISTERED`, `IN_REVIEW`, `VALIDATED`, `ASSIGNED`, `IN_PROGRESS`, `RESOLVED`, `CLOSED` (los siete estados de RF-INC-001, sin otros) y `visibility_level` = `PUBLIC`, `AUTHOR_PRIVATE`, `INTERNAL` (RN-PUB-002) son enumerados nativos. `incident_events.event_type` (`INCIDENT_REGISTERED`, `INCIDENT_VALIDATED`, `INCIDENT_ASSIGNED`, solo los de las tres historias) y `incidents.territorial_status` son `text` con `CHECK`, porque cada capacidad aprobada añadirá valores. Añadir un valor a un enumerado nativo es posible pero solo hacia delante (no se puede quitar sin recrear el tipo) y obliga a una migración; por eso `incident_status`, el más expuesto a OPEN-002, es la única opción que conviene revisar si esa cuestión añadiera estados (alternativa: `text` con `CHECK`).

#### Territorio y habilitación

El modelo separa tres conceptos (RN-TER-002): **existencia oficial** (`municipalities`), **pertenencia geográfica** (`municipality_boundaries`, consultada con PostGIS) y **habilitación operativa** (`municipality_enablements`).

**`territorial_loads`** — procedencia y versión de cada carga de datos territoriales (INE, IGN/CNIG). Entidad de apoyo del proceso de importación, que aún no está diseñado.

| Columna | Tipo | Restricciones | Notas |
|---|---|---|---|
| `id` | `uuid` | PK | |
| `source` | `text` | NOT NULL | Fuente de referencia (`INE`, `IGN_CNIG`) |
| `source_version` | `text` | NOT NULL | Versión o fecha publicada por la fuente |
| `source_srid` | `integer` | NULL | Sistema de referencia original, a confirmar con los datos reales |
| `loaded_at` | `timestamptz` | NOT NULL, default `now()` | |

Es solo un registro de procedencia. La **vigencia** de una geometría la marca únicamente `municipality_boundaries.is_current`; no se duplica en la carga (catálogo INE y límites IGN/CNIG son cargas distintas) y el proceso de activación está por diseñar.

**`autonomous_communities`** y **`provinces`** — jerarquía de selección de RF-TER-005. `provinces.autonomous_community_id` → `autonomous_communities` (N:1, NOT NULL). Ambas con `ine_code char(2)` UNIQUE NOT NULL y `name text` NOT NULL.

**`municipalities`** — catálogo de municipios con identificador oficial (RF-TER-001, RF-TER-002).

| Columna | Tipo | Restricciones | Notas |
|---|---|---|---|
| `id` | `uuid` | PK | |
| `ine_code` | `char(5)` | UNIQUE NOT NULL, `CHECK (ine_code ~ '^[0-9]{5}$')` | Identificador oficial propuesto (formato a verificar con INE e IGN/CNIG) |
| `name` | `text` | NOT NULL | |
| `province_id` | `uuid` | FK → `provinces`, NOT NULL | N:1 |
| `source_load_id` | `uuid` | FK → `territorial_loads`, NOT NULL | Procedencia del catálogo |

Índices: el de `ine_code` (UNIQUE), `province_id` y `lower(name)` para la búsqueda. Contiene **solo existencia oficial**: no dice nada de habilitación ni de geometría. Fusiones o segregaciones municipales que cambien códigos no están modeladas (HIP-004, RIE-006).

**`municipality_boundaries`** — límites oficiales versionados.

| Columna | Tipo | Restricciones | Notas |
|---|---|---|---|
| `id` | `uuid` | PK | |
| `municipality_id` | `uuid` | FK → `municipalities`, NOT NULL | 1:N: un municipio tiene una versión vigente y las anteriores |
| `source_load_id` | `uuid` | FK → `territorial_loads`, NOT NULL | |
| `geom` | `geometry(MultiPolygon, 4326)` | NOT NULL, `CHECK (ST_IsValid(geom))` | `MULTIPOLYGON` para enclaves y territorios discontinuos |
| `is_current` | `boolean` | NOT NULL, default `false` | |

Índices: **GiST** sobre `geom`; índice único parcial `(municipality_id) WHERE is_current` (una sola vigente). La activación de una carga cambia `is_current` en una transacción. Una versión usada para validar un aviso **no se borra** (se referencia desde `incidents`).

Consideraciones espaciales (propuesta): SRID 4326 porque coincide con GPS, Mapbox y GeoJSON. Las fuentes oficiales suelen usar ETRS89/REGCAN95: la reproyección y la diferencia con WGS84 deben verificarse con datos reales y no se dan por despreciables. La pertenencia es `ST_Covers(geom, punto)` (los puntos en el límite cuentan como dentro); los tres resultados de RF-TER-009/010 (dentro, claramente otro municipio, indeterminado) requieren un criterio de tolerancia que **no se fija aquí**. Las distancias de los duplicados (OPEN-017) pueden calcularse con `geography` o con un CRS proyectado: pendiente.

**`municipality_enablements`** — habilitación operativa, dato propio de CityFix e independiente del catálogo y de la geometría (RN-TER-001, RF-TER-004).

| Columna | Tipo | Restricciones | Notas |
|---|---|---|---|
| `municipality_id` | `uuid` | PK, FK → `municipalities` | Relación 1:0..1 |
| `is_enabled` | `boolean` | NOT NULL | |
| `changed_at` | `timestamptz` | NOT NULL | |
| `changed_by_user_id` | `uuid` | FK → `app_users`, NOT NULL | Administrador global |

Un municipio **sin fila** se considera no habilitado. Habilitar o deshabilitar lo modifica solo el administrador global y queda en `audit_events`. Una importación de catálogo o de geometrías **no toca** esta tabla. Qué ocurre con avisos y personal al deshabilitar es OPEN-010: el modelo solo guarda el estado actual, no un ciclo de vida.

#### Identidad y roles municipales

**`app_users`** — usuario interno de CityFix. Supabase Auth prueba *quién* es; esta tabla y la siguiente dicen *qué puede hacer y dónde*.

| Columna | Tipo | Restricciones | Notas |
|---|---|---|---|
| `id` | `uuid` | PK | Identificador interno, el que usa el resto del modelo |
| `auth_user_id` | `uuid` | UNIQUE NOT NULL | Identificador en Supabase Auth (`sub` del token). Sin clave foránea a su esquema, para no acoplar la base de datos al proveedor |
| `display_name` | `text` | NULL | Nombre visible mínimo; es dato personal (RN-IDN-001) |
| `is_active` | `boolean` | NOT NULL, default `true` | Baja lógica |
| `created_at`, `updated_at` | `timestamptz` | NOT NULL | |

No se copian contraseñas, sesiones, ni credenciales de autenticación. **El correo y el teléfono permanecen en Supabase Auth**: si el canal de correo (RF-NOT-003) exigiera guardarlo aquí, sería una decisión de privacidad aparte. La fila se crea en el primer acceso con un token verificado. Nunca es público: ninguna proyección pública ni ajena al autor lo enlaza con una incidencia (RN-PUB-001).

**`roles`** — catálogo de roles funcionales (datos de referencia que formarían parte de las migraciones).

| Columna | Tipo | Restricciones | Notas |
|---|---|---|---|
| `code` | `text` | PK | `GLOBAL_ADMIN`, `MUNICIPAL_ADMIN`, `MANAGER`, `OPERATOR` |
| `scope` | `text` | NOT NULL, `CHECK` en (`PLATFORM`, `MUNICIPAL`) | `GLOBAL_ADMIN` es `PLATFORM`; el resto, `MUNICIPAL` |
| | | UNIQUE (`code`, `scope`) | Destino de la clave foránea compuesta de abajo |

El **ciudadano no se persiste como rol**: se propone que lo sea todo `app_users` activo (propuesta alternativa: rol de plataforma `CITIZEN`). Si el rol existiera, un operario seguiría pudiendo avisar como ciudadano con la misma cuenta.

**`user_role_assignments`** — asociación usuario–rol–municipio (RN-ROL-001 a RN-ROL-004).

| Columna | Tipo | Restricciones | Notas |
|---|---|---|---|
| `id` | `uuid` | PK | |
| `user_id` | `uuid` | FK → `app_users`, NOT NULL | |
| `role_code`, `scope` | `text` | FK compuesta (`role_code`, `scope`) → `roles` (`code`, `scope`), NOT NULL | `scope` duplica el del rol, pero la clave foránea impide que diverja |
| `municipality_id` | `uuid` | FK → `municipalities`, NULL | `NULL` solo para alcance `PLATFORM` |
| `granted_at` | `timestamptz` | NOT NULL, default `now()` | |
| `revoked_at` | `timestamptz` | NULL | Baja lógica: el historial de asignaciones puede apuntar a usuarios cuyo rol ya no está vigente |

Restricciones: `CHECK ((scope = 'PLATFORM') = (municipality_id IS NULL))`; `UNIQUE (user_id, role_code, municipality_id)` y un único parcial `(user_id, role_code) WHERE municipality_id IS NULL` (en PostgreSQL los `NULL` no colisionan en una unicidad normal). Volver a conceder un rol revocado limpia `revoked_at` y se audita.

Índices: `(user_id) WHERE revoked_at IS NULL` (cada solicitud lee los ámbitos del usuario) y `(municipality_id, role_code) WHERE revoked_at IS NULL` (operarios y gestores de un municipio).

Cómo cubre la autorización: un usuario con varios municipios tiene varias filas; con roles distintos por municipio, filas con `role_code` distinto; el administrador global tiene una fila `PLATFORM` sin municipio; el administrador municipal, una `MUNICIPAL_ADMIN` por municipio autorizado, sin facultades fuera de él. El backend lee estas filas en cada solicitud y no confía en el token ni en un «municipio actual» del cliente. Que una misma persona pueda ser gestor y administrador municipal a la vez lo **permite el modelo** (varias filas) pero **no lo decide** (OPEN-006).

#### Categorías

**`categories`** — catálogo global (RF-CAT-001, RN-CAT-001): `id uuid` PK; `code text` UNIQUE NOT NULL (estable); `name text` NOT NULL; `is_active boolean` NOT NULL default `true`; fechas. «Otros» es una fila más (RF-CAT-003). Desactivar una categoría **no la borra** ni cambia las incidencias ya clasificadas (RN-CAT-002). El contenido del catálogo es OPEN-016.

**`municipal_categories`** — categorías habilitadas por municipio (RF-CAT-002): PK compuesta (`municipality_id`, `category_id`), ambas FK; `is_enabled boolean` NOT NULL. Las filas no se borran, se desactivan. Registrar exige que la categoría esté habilitada en el municipio del aviso (el caso de uso lo comprueba).

**`local_subcategories`** — subcategorías locales: `id uuid` PK; FK compuesta (`municipality_id`, `category_id`) → `municipal_categories`; `name text` NOT NULL; `is_active boolean`; UNIQUE (`municipality_id`, `category_id`, `name`). Estructura mínima: su contenido y uso en la clasificación son OPEN-016.

La clasificación vigente de una incidencia está en `incidents.category_id`; su **historial de reclasificaciones** se registra en `incident_events` (RF-CAT-004) cuando exista esa capacidad.

#### Incidencias

**`incidents`** — aviso registrado por un ciudadano.

| Columna | Tipo | Restricciones | Notas |
|---|---|---|---|
| `id` | `uuid` | PK | |
| `reporter_user_id` | `uuid` | FK → `app_users`, NOT NULL, `RESTRICT` | Autor; privado salvo para él y el personal autorizado |
| `municipality_id` | `uuid` | FK → `municipalities`, NULL | **Municipio validado** (el confirmado por el ciudadano tras la validación); nunca lo decide el cliente. `NULL` solo si `territorial_status = 'PENDING'` |
| `territorial_status` | `text` | NOT NULL, default `'DETERMINED'`, `CHECK` en (`DETERMINED`, `PENDING`) | Condición territorial, **independiente de `status`**. Solo los dos valores que describe el PRD (municipio determinado; pendiente de validación territorial, RF-TER-012). «No tramitable por ubicación» (RF-TER-016) se añadirá cuando OPEN-002 fije su representación |
| `category_id` | `uuid` | FK → `categories`, NOT NULL | |
| `local_subcategory_id` | `uuid` | FK → `local_subcategories`, NULL | |
| `description` | `text` | NOT NULL, `CHECK (length(btrim(description)) > 0)` | La longitud máxima la fija el contrato de la API. Texto libre: no es público sin revisión (RN-PUB-006) |
| `status` | `incident_status` | NOT NULL, default `'REGISTERED'` | Estado operativo; solo los siete aprobados |
| `location` | `geometry(Point, 4326)` | NOT NULL, `CHECK (ST_IsValid(location))` | **Ubicación confirmada**. Dato sensible (RNF-PRI-002) |
| `location_confirmed_at` | `timestamptz` | NOT NULL | Fecha de la confirmación expresa (RF-TER-008); ni GPS ni EXIF la sustituyen (RN-TER-005) |
| `location_boundary_id` | `uuid` | FK → `municipality_boundaries`, NULL | Versión del límite con la que se validó el punto; una nueva carga no reinterpreta en silencio el aviso (RN-TER-006). `NULL` solo si `PENDING` |
| `created_at`, `updated_at` | `timestamptz` | NOT NULL, default `now()` | |
| | | `CHECK ((territorial_status = 'DETERMINED') = (municipality_id IS NOT NULL) AND (municipality_id IS NULL) = (location_boundary_id IS NULL))` | Municipio y límite van juntos y dependen de la condición territorial |

Índices: GiST sobre `location` (mapas y proximidad); `(municipality_id, status, created_at DESC)` (listados del gestor, siempre filtrados por municipios autorizados); `(reporter_user_id, created_at DESC)` (avisos propios); `(created_at) WHERE territorial_status = 'PENDING'` (cola de validación territorial); `category_id` cuando haya filtros.

Separación de conceptos: `location` es el **punto confirmado**; `municipality_id` es el **municipio validado** (resultado de comprobar `location` contra `municipality_boundaries` con PostGIS desde el backend); la **habilitación** se consulta en `municipality_enablements` al registrar y **no se copia** en la incidencia. El código postal es ayuda de localización (RN-TER-004) y no se persiste.

**Validación territorial pendiente (alternativa A, aceptada como diseño lógico).** D03 y RF-TER-012 permiten conservar un aviso cuyo municipio no puede determinarse con certeza, y RN-TER-007 impide su asignación municipal y su publicación mientras tanto. Se representa en la misma incidencia con `territorial_status = 'PENDING'`, `municipality_id` y `location_boundary_id` nulos y el `status` operativo sin cambios, conforme a SUP-003 (condición distinta de los siete estados), confirmado para el diseño; la confirmación no resuelve OPEN-002. SUP-003 está confirmado únicamente como dirección del diseño lógico de CityFix: `docs/PRD.md` §16.1 todavía lo mantiene «A confirmar», el PRD prevalece y OPEN-002 sigue abierta. Se mantiene un solo expediente, un solo historial y un solo identificador (RN-TER-008 exige preservar la información original). Efectos de diseño, que **no** deciden OPEN-001 ni OPEN-005:
- *Un aviso `PENDING` no puede validarse, asignarse ni publicarse* (RN-TER-007). Garantías documentadas: (1) validar y asignar exigen un gestor con rol en el municipio de la incidencia, y un municipio nulo no coincide con ninguno; (2) las escrituras condicionales de estado incluyen `AND territorial_status = 'DETERMINED'` y la asignación y la publicación comprueban esa condición con la fila bloqueada, de modo que los casos de uso los rechazan con independencia del rol, incluido el administrador global; (3) la base de datos solo impone la coherencia entre `territorial_status`, municipio y límite (`CHECK`): la prohibición de asignar y publicar es regla del caso de uso, con *trigger* como endurecimiento opcional, y se cubre con pruebas negativas. Cómo sale un aviso de `PENDING` lo decide la resolución territorial (RF-TER-013), no el esquema.
- *Fallo cerrado por construcción:* un aviso sin municipio no coincide con ningún ámbito municipal, así que ningún listado, validación o asignación filtrados por municipios autorizados lo alcanza. Quién puede verlo y con qué datos (el autor, el administrador global que resuelve según RF-TER-013, otros) es OPEN-005 y lo decide la política de autorización, no el esquema.
- *D01:* la base de datos **no** liga la incidencia a la habilitación (se consulta al registrar y no se copia), por lo que no contradice RN-TER-003. Qué ocurre cuando el aviso pendiente acaba en un municipio no habilitado es OPEN-001 y no se modela.
- *Pendientes, sin estructura:* el municipio y el punto originales declarados por el ciudadano (RN-TER-008) y el historial de la corrección irán en `incident_events` y, si hiciera falta una columna, se añade (cambio aditivo); y la regla de categoría cuando aún no hay municipio (la habilitación municipal solo puede comprobarse al determinarlo).
- *Alternativa B descartada* (tabla de recepción separada): mantendría `NOT NULL` y las consultas operativas intactas, pero duplica autor, categoría, descripción y ubicación; obliga a «promover» el aviso a incidencia (cambio de identificador, historial partido en dos tablas, fotografías y notificaciones apuntando a dos entidades); y fija ya que un aviso que acaba «no tramitable» nunca llegó a ser incidencia, lo que adelanta OPEN-002.

**Cambios de estado con escritura condicional:** `UPDATE incidents SET status = :to … WHERE id = :id AND status = ANY(:allowed) AND territorial_status = 'DETERMINED'`; si afecta a 0 filas, otra solicitud ya lo cambió o el estado no lo permite y no se escribe nada más. Así una validación repetida o simultánea no duplica la decisión (US-002). Los estados previos admitidos y la matriz de transiciones son OPEN-008: la tabla **no** los codifica. **Consistencia concurrente:** toda operación que cambie estado, municipio o asignación de una incidencia lo hace en una transacción que bloquea su fila (la propia escritura condicional o `SELECT … FOR UPDATE`), y las comprobaciones de las que depende la decisión (rol del gestor y del operario vigente en el municipio, habilitación) se leen con `FOR SHARE` en esa transacción para que una revocación simultánea no las deje obsoletas.

**`incident_publications`** — condición de publicación, independiente del estado (RN-INC-002, RN-PUB-004).

| Columna | Tipo | Restricciones | Notas |
|---|---|---|---|
| `incident_id` | `uuid` | PK, FK → `incidents`, `RESTRICT` | Relación 1:1; la fila se crea con la incidencia |
| `is_published` | `boolean` | NOT NULL, default `false` | |
| `decided_by_user_id` | `uuid` | FK → `app_users`, NULL | Gestor que decidió |
| `decided_at` | `timestamptz` | NULL | |
| | | `CHECK (NOT is_published OR (decided_by_user_id IS NOT NULL AND decided_at IS NOT NULL))` | No se publica sin decisión de un gestor (RN-PUB-003) |

Índice parcial `(incident_id) WHERE is_published` para la consulta pública. Validar o asignar **no escriben aquí**, y publicar no toca `incidents.status`. Pendiente de decisión y **no modelado**: el texto público revisado (RN-PUB-006), las coordenadas publicables (OPEN-007), la retirada de una publicación y la visibilidad de rechazadas o desvinculadas (OPEN-009). No se publica mientras haya validación territorial (RN-TER-007): al estar la publicación en otra tabla, la base de datos no puede imponerlo con un `CHECK`; es regla del caso de uso (endurecimiento opcional: *trigger*). Una fila ausente equivale a no publicada: la consulta pública usa unión interna, por lo que un olvido al crear la fila no publica nada. Alternativa más simple: un booleano en `incidents`; se separa para que la decisión y su autor no engorden esa tabla y la proyección pública sea una unión explícita.

**`incident_assignments`** — historial de asignaciones y responsable vigente (US-003, RN-INC-008).

| Columna | Tipo | Restricciones | Notas |
|---|---|---|---|
| `id` | `uuid` | PK | |
| `incident_id` | `uuid` | FK → `incidents`, NOT NULL, `RESTRICT` | N:1 |
| `assignee_user_id` | `uuid` | FK → `app_users`, NOT NULL | Operario asignado |
| `assigned_by_user_id` | `uuid` | FK → `app_users`, NOT NULL | Gestor que decidió |
| `assigned_at` | `timestamptz` | NOT NULL, default `now()` | |
| `ended_at` | `timestamptz` | NULL, `CHECK (ended_at IS NULL OR ended_at >= assigned_at)` | `NULL` = responsable vigente |

Índices: **único parcial `(incident_id) WHERE ended_at IS NULL`** (como mucho un responsable vigente; una asignación simultánea falla en la base de datos); `(assignee_user_id) WHERE ended_at IS NULL` (trabajos de un operario); `(incident_id, assigned_at)`.

Evaluación de alternativas: guardar `assigned_operator_id` en `incidents` duplicaría el dato y perdería el historial; un puntero `current_assignment_id` crea una referencia circular. Se propone **derivar el responsable actual de la fila vigente**: nada se copia en `incidents`. Una **reasignación** cierra la fila vigente (`UPDATE … SET ended_at = now() WHERE id = :vigente AND ended_at IS NULL`, comprobando que afecta a una fila) y crea otra en la misma transacción, con la fila de la incidencia bloqueada: como el estado puede no cambiar en una reasignación, la escritura condicional sobre `status` no la protege y son ese cierre condicional y el índice único parcial los que impiden dos responsables vigentes por solicitudes simultáneas; las filas anteriores conservan su operario, gestor y fechas (RN-INC-008). El operario debe tener un `user_role_assignments` `OPERATOR` no revocado en el municipio de la incidencia (US-003, criterio 3): lo comprueba el caso de uso. Una clave foránea compuesta lo impondría en la base de datos, pero bloquearía las correcciones territoriales (OPEN-001, OPEN-010) mientras existan asignaciones, por lo que queda como endurecimiento opcional. No hay columnas de disponibilidad de operarios: «disponible» no está definido. El gestor puede ser un rol distinto de `MANAGER` según OPEN-006, por lo que tampoco se fija por clave. `assigned_by_user_id` y `assigned_at` coinciden por construcción con `actor_user_id` y `occurred_at` del evento (misma transacción y mismo `now()`): es una duplicación aceptada, para que la asignación sea autosuficiente y el evento inmutable. Qué ocurre con las asignaciones vigentes de un operario cuya asignación de rol se revoca no está definido: el modelo lo permite (`revoked_at` no borra nada) y la política es una decisión funcional pendiente. La ejecución y las actuaciones del operario (RF-INC-004, RF-INC-007) no están modeladas aquí.

**`incident_events`** — historial cronológico de cambios, decisiones y actuaciones (RF-INC-008, RN-INC-008).

| Columna | Tipo | Restricciones | Notas |
|---|---|---|---|
| `id` | `uuid` | PK | |
| `incident_id` | `uuid` | FK → `incidents`, NOT NULL, `RESTRICT` | N:1 |
| `event_type` | `text` | NOT NULL, `CHECK` en (`INCIDENT_REGISTERED`, `INCIDENT_VALIDATED`, `INCIDENT_ASSIGNED`) | Se amplía con cada capacidad aprobada (cambio de restricción, no de tipo) |
| `actor_user_id` | `uuid` | FK → `app_users`, NOT NULL | Persona que actúa; la IA nunca figura como actor de una acción oficial (RN-IA-002) |
| `occurred_at` | `timestamptz` | NOT NULL, default `now()` | |
| `from_status`, `to_status` | `incident_status` | NULL | Solo en eventos que cambian el estado; `from_status` es `NULL` en el registro |
| `assignment_id` | `uuid` | FK → `incident_assignments`, NULL | Referencia a la asignación en lugar de copiar operario y gestor |
| `reason` | `text` | NULL | Motivo; será obligatorio en el rechazo (RN-INC-004), que no se modela (OPEN-002) |
| `visibility` | `visibility_level` | NOT NULL, default `'INTERNAL'` | Por defecto, lo más restrictivo; qué eventos son públicos es OPEN-009 |
| `details` | `jsonb` | NULL | Datos propios de cada tipo de evento que no sean relaciones; sin datos personales ni coordenadas |

Índice `(incident_id, occurred_at)`. Solo se añaden filas. La visibilidad se aplica en la consulta (proyección pública, del autor o interna) para evitar fugas (RIE-005).

**Coherencia entre estado, asignación y auditoría.** Cada acción de las historias es **una sola transacción** que escribe: el cambio condicional de `incidents.status`, la fila de `incident_assignments` si procede y el evento de `incident_events` que referencia a ambos. `incident_events` **es** el registro de auditoría de las acciones sobre una incidencia: no se duplica en `audit_events` (propuesta). No se restringe con unicidad que exista un único `INCIDENT_VALIDATED` por incidencia, porque devoluciones o reaperturas (OPEN-008) podrían exigir validar de nuevo; la repetición se evita con la escritura condicional. «Incidencia en `ASSIGNED` ⇒ exactamente una asignación vigente» es un invariante del dominio para US-003; su extensión a `IN_PROGRESS`, `RESOLVED`, `CLOSED` y a las devoluciones depende de OPEN-008 y no se codifica.

#### Auditoría de plataforma

**`audit_events`** — acciones que no pertenecen al historial de una incidencia: habilitación municipal, concesión y revocación de roles, cargas y activaciones territoriales y, más adelante, configuración de IA y correcciones territoriales.

| Columna | Tipo | Restricciones | Notas |
|---|---|---|---|
| `id` | `uuid` | PK | |
| `occurred_at` | `timestamptz` | NOT NULL, default `now()` | |
| `actor_user_id` | `uuid` | FK → `app_users`, NULL | `NULL` para procesos del sistema (por ejemplo, una importación) |
| `municipality_id` | `uuid` | FK → `municipalities`, NULL | Ámbito; `NULL` si es de plataforma. Permite que un administrador municipal consulte solo lo suyo |
| `action` | `text` | NOT NULL | |
| `target_type`, `target_id` | `text`, `uuid` | NOT NULL | Entidad afectada |
| `details` | `jsonb` | NULL | Sin credenciales, datos personales ni coordenadas |

Solo se añaden filas; índices `(municipality_id, occurred_at)` y `(target_type, target_id)`. Conservación proporcionada: OPEN-018.

#### Cómo se reflejan las tres historias

| Historia | Lee | Escribe (una transacción) |
|---|---|---|
| **US-001** | `municipality_enablements.is_enabled`; `municipal_categories.is_enabled`; `municipality_boundaries` vigente (PostGIS `ST_Covers`) | `incidents` (`REGISTERED`, `DETERMINED`, ubicación confirmada, límite usado); `incident_publications` (`is_published = false`); `incident_events` (`INCIDENT_REGISTERED`) |
| **US-002** | `user_role_assignments` del gestor en el municipio de la incidencia | `incidents.status` → `VALIDATED` con escritura condicional (solo `DETERMINED`); `incident_events` (`INCIDENT_VALIDATED`, con autor y fecha). No toca publicación ni asignaciones |
| **US-003** | `user_role_assignments` del gestor y del operario en ese municipio; estado `VALIDATED` | `incidents.status` → `ASSIGNED` (condicional, solo `DETERMINED`); `incident_assignments` (nueva fila vigente); `incident_events` (`INCIDENT_ASSIGNED`, con `assignment_id`) |

Un gestor sin rol en el municipio de la incidencia obtiene el mismo resultado que si no existiera, porque toda consulta se filtra por los municipios autorizados (US-002 y US-003, criterio 2).

#### Qué depende de OPEN-008 en US-002 y US-003

| Condición | Situación | Dónde se refleja |
|---|---|---|
| Solo un gestor autorizado en el municipio de la incidencia valida y asigna; el operario debe estar autorizado en ese mismo municipio; la comprobación es del servidor | **Aprobado** (RF-INC-003, RF-INC-015, RN-ROL-003, RN-ROL-004, RN-INC-009, RNF-SEG-002) | `user_role_assignments`; el caso de uso |
| Validar no publica ni asigna; asignar conserva trazabilidad y reasignaciones; sin operarios, la incidencia sigue validada y pendiente; la falta de personal no rechaza | **Aprobado** (RN-INC-002, RN-PUB-003, RN-PUB-004, RN-INC-008, RN-INC-011, RN-INC-012) | `incident_publications` no se toca; `incident_assignments`; sin restricción nueva |
| Validar deja la incidencia en «Validada» y asignar en «Asignada» | Intención de las historias, sobre estados **aprobados**; la transición formal no está en el PRD | `incidents.status`; escritura condicional |
| Escritura condicional, una sola decisión por validación repetida o simultánea, un único responsable vigente, bloqueo de la fila | **Regla técnica propuesta** | Índice único parcial, `UPDATE … WHERE`, transacción única |
| Desde qué estados se valida y se asigna; si «En revisión» es obligatorio; si el administrador municipal puede ejercer de gestor; reasignación en cursos posteriores; qué estados exigen responsable vigente | **Pendiente** (OPEN-008, OPEN-006) | Se pasan como parámetro (`:allowed`) y no se codifican en tablas ni `CHECK` |

El modelo admite cualquier resultado de OPEN-008: las transiciones y la matriz de permisos viven en el dominio y se aplican con `status = ANY(:allowed)`, los roles están en datos y las asignaciones no dependen del estado. Si OPEN-002 añadiera estados, solo `incident_status` requeriría migración.

#### Extensiones futuras (no detalladas)

Forman parte de la visión global. Se señalan las relaciones principales y lo que impide modelarlas con más detalle; no se crean tablas especulativas para reglas abiertas.

| Capacidad | Relaciones principales propuestas | Depende de |
|---|---|---|
| Fotografías y moderación | `incident_photos` (N:1 con `incidents`; original con clave de almacenamiento privada) y versión publicable 1:0..1 por fotografía, con aprobación individual y autor de la decisión; las decisiones de moderación quedan en `incident_events` | Técnica de anonimización (PRD 16.4), conservación (OPEN-018), texto público (RN-PUB-006) |
| Duplicados y vínculos | `incident_links` entre incidencia principal y vinculada, con autor, motivo y fecha de vínculo y de desvinculación (reversible); no fusiona avisos | OPEN-003, OPEN-012, OPEN-017 |
| Solicitudes de reapertura y desvinculación | Solicitudes N:1 con `incidents`, con autor, motivo estructurado, explicación y decisión motivada del gestor | OPEN-002, OPEN-003 (cómputo de los 30 días y catálogo de motivos sin definir) |
| Notificaciones y preferencias | `notifications` por destinatario con referencia al evento; `notification_preferences` por usuario y canal; envíos externos registrados con reintentos | Catálogo de eventos por rol (especificación posterior), proveedores push y correo |
| IA opcional | Configuración de proveedor y modelo (credencial cifrada, nunca en claro), habilitación por municipio, presupuesto único compartido, registros de consumo por municipio y funcionalidad, y propuestas con decisión humana y resultado aplicado. Sin claves foráneas de IA hacia el flujo oficial: no puede ser requisito de ninguna transición | OPEN-014, OPEN-015, mecanismo de contabilización (PRD 16.4) |
| Departamentos y equipos | Sin estructura propuesta | RF-DSH-005 sin decisiones de detalle |
| Prioridad | Sin columna propuesta | OPEN-016 |
| Avisos con municipio no determinado | Propuesta A: misma incidencia con `territorial_status = 'PENDING'` y municipio y límite nulos (véase `incidents`); US-001 solo registra con municipio validado y no cambia | OPEN-001, OPEN-002, OPEN-005, RF-TER-012, SUP-003 |

#### Cuestiones abiertas que condicionan el modelo

Este modelo **no resuelve** ninguna; las deja abiertas y señala dónde se notarían.

| Cuestión | Efecto en el modelo |
|---|---|
| OPEN-001, OPEN-002, OPEN-005 | El modelo solo permite **conservar** un aviso pendiente (`territorial_status`). Siguen abiertos: su tratamiento si acaba en un municipio no habilitado, la representación del rechazo y de «no tramitable por ubicación» (otro valor de `territorial_status`, un estado o una condición) y quién ve el aviso pendiente. `incident_status` mantiene solo los siete estados |
| Sin identificador `OPEN-` en el PRD | Se señalan para decisión: política ante la revocación de un rol `OPERATOR` con asignaciones vigentes; regla de categoría para un aviso sin municipio; datos originales declarados por el ciudadano en una corrección territorial (RN-TER-008) |
| OPEN-008 | Transiciones y permisos: no hay tabla de transiciones ni de permisos |
| OPEN-009, OPEN-007 | Qué eventos y datos son públicos: `visibility` toma por defecto `INTERNAL`; sin proyección pública de coordenadas |
| OPEN-010 | Qué ocurre al deshabilitar un municipio: solo se guarda el estado actual |
| OPEN-006 | Separación administrador/gestor: el modelo admite varios roles por municipio sin pronunciarse |
| OPEN-016 | Contenido de categorías, subcategorías y escala de prioridad |
| OPEN-003, OPEN-012, OPEN-017 | Duplicados y reapertura de vinculadas |
| OPEN-018 | Plazos de conservación y supresión, que afectan a `reporter_user_id`, `display_name`, fotografías y auditoría |

#### Compatibilidad técnica y riesgos

- **PostgreSQL/PostGIS:** requiere la extensión `postgis`, `geometry(MultiPolygon, 4326)`, `geometry(Point, 4326)`, índices GiST, índices únicos parciales y `CHECK`. Todo se escribe como SQL revisado en las migraciones; su soporte en el alojamiento elegido está por verificar (apartado 2.4).
- **Prisma y PostGIS (riesgo abierto; ninguna opción está elegida ni verificada):**
  - *Alternativa prioritaria a evaluar:* el soporte geoespacial de Prisma ORM 8, que según la documentación indicada por el responsable del producto ofrece la extensión oficial `@prisma/orm-extension-postgis` para geometrías y consultas espaciales. No se ha verificado en este repositorio ni se ha instalado nada.
  - *Alternativa de reserva:* columnas `Unsupported("geometry(...)")` y SQL parametrizado en un único adaptador de persistencia (apartado 2.1), para cualquier operación que la extensión no soporte. Con ella, según la documentación anterior de Prisma, un modelo con un campo `Unsupported` obligatorio no admite crear ni actualizar con el cliente y `incidents.location` lo es; las altas y transiciones de `incidents` irían entonces por SQL directo, o la geometría pasaría a una tabla 1:1.
  - *A verificar antes de cerrar el modelo físico, con una prueba de concepto:* versiones de Prisma y de la extensión; columnas `geometry(MultiPolygon, 4326)` y `geometry(Point, 4326)` en el esquema; migraciones (extensión `postgis`, índices GiST, índices únicos parciales y `CHECK`, que Prisma puede no expresar y causar deriva entre esquema y base de datos); operaciones usadas (`ST_Covers`, inserción de puntos, proximidad); y compatibilidad real con el alojamiento de la base de datos.
- **Arquitectura NestJS y Clean Architecture:** las tablas siguen la frontera de los módulos propuestos (Territorio, Identidad y autorización, Categorías, Incidencias, Asignaciones, Auditoría). Un módulo no lee las tablas de otro: Incidencias pide a Territorio la validación de pertenencia por su API pública. El dominio no depende de Prisma ni de PostGIS.
- **Aislamiento municipal:** toda tabla con ámbito (`incidents`, `incident_events`, `incident_assignments`, `audit_events`) se resuelve por `municipality_id` de la incidencia o directo y se filtra por los municipios del usuario en la propia consulta; con `municipality_id` nulo (aviso pendiente) ningún ámbito municipal coincide, de modo que olvidar el filtro es el riesgo a cubrir con pruebas negativas. No se propone *row level security* ahora, en línea con 2.1.
- **Privacidad:** coordenadas, descripción y autor son datos sensibles o personales; no van a registros ni a ejemplos reales. Las proyecciones pública, del autor e interna se definen en la API y no coinciden con las tablas.
- **Sin IA:** ninguna tabla del núcleo referencia a IA; con ella desactivada, el flujo funciona igual.
- **Sin verificar:** no se ha creado ni ejecutado ningún SQL, no hay esquema ni datos y la calidad de INE e IGN/CNIG (HIP-004) no está validada.

#### Decisiones de modelado aceptadas (diseño lógico)

Aceptadas como dirección de diseño lógico, pendientes de implementación y validación técnica. No resuelven ninguna cuestión `OPEN-` del PRD.

1. `uuid` como clave primaria y códigos INE como claves únicas.
2. SRID 4326 con `MULTIPOLYGON` y GiST, y versión de límite referenciada por la incidencia.
3. Habilitación en tabla propia (`municipality_enablements`) frente a una columna en `municipalities`.
4. Ciudadano implícito (no persistido como rol) y roles con `scope` y `revoked_at`.
5. Responsable vigente derivado de la fila abierta de `incident_assignments`, sin copia en `incidents`.
6. `incident_events` como auditoría de las acciones sobre incidencias y `audit_events` solo para el resto.
7. Publicación en tabla propia (`incident_publications`) frente a una columna en `incidents`.
8. Reglas entre tablas comprobadas por el caso de uso, con bloqueo de la fila de la incidencia y lecturas `FOR SHARE` de los roles, sin claves compuestas ni *triggers* por ahora.
9. Enumerados nativos solo para estado y visibilidad (conjuntos cerrados y aprobados); `text` con `CHECK` para el tipo de evento y la condición territorial.
10. Validación territorial pendiente en la propia incidencia (alternativa A): `territorial_status` independiente del estado, con municipio y límite opcionales, con SUP-003 confirmado para el diseño; no decide OPEN-001, OPEN-002 ni OPEN-005.

---

## 4. Especificación de la API

**Estado:** contrato **propuesto** pendiente de revisión. No existe ningún endpoint, controlador ni servidor; nada está implementado ni verificado. Cubre exactamente tres operaciones, una por historia representativa (sección 5), y no es la API completa de CityFix.

| Categoría | Contenido | Fuente |
|---|---|---|
| Requisito aprobado | Autenticación del ciudadano, confirmación expresa de ubicación, validación territorial y habilitación municipal, autorización por usuario, rol y municipio comprobada en el servidor, historial, separación entre tramitación y publicación | [`docs/PRD.md`](docs/PRD.md) (D01–D20) y criterios de aceptación de US-001 a US-003 |
| Dato de entrada del modelo | Campos y relaciones (`incidents`, `incident_assignments`, `incident_events`, `territorial_status`) | Sección 3 |
| Propuesta técnica | Rutas, nombres de campos, códigos HTTP y de error, `Idempotency-Key`, flujo de confirmación de corrección, rechazo de campos desconocidos y longitud máxima de la descripción | Este apartado; requiere aprobación |
| Pendiente | OPEN-008 (estados de origen y matriz de permisos), OPEN-016 (categorías), OPEN-006, OPEN-005, SUP-001 y «operario disponible» | PRD §16 |

```yaml
openapi: 3.1.0
info:
  title: CityFix API — contrato propuesto de las historias representativas
  version: 0.1.0-draft
  summary: US-001 (registrar), US-002 (validar) y US-003 (asignar). Propuesta, sin implementación.
  description: |
    Contrato PROPUESTO. No hay ningún endpoint implementado ni aprobado.
    NestJS es la autoridad de autenticación, autorización, territorio y cambios de estado.
    El rol y el municipio del usuario se leen de la base de datos de CityFix en cada solicitud;
    nunca del token ni de datos enviados por el cliente. El usuario autor, el gestor y el
    municipio de una incidencia existente se resuelven siempre en el servidor.
    Los ejemplos son ficticios. Las cuestiones OPEN-* citadas siguen abiertas.
servers:
  - url: https://{apiHost}
    variables:
      apiHost:
        default: api.example.invalid
security:
  - supabaseJwt: []
tags:
  - name: Incidents
paths:
  /incidents:
    post:
      tags: [Incidents]
      operationId: registerIncident
      summary: Registrar una incidencia básica (US-001)
      description: |
        Rol y ámbito: cualquier ciudadano autenticado y activo; el ciudadano no es un rol persistido.
        El autor se toma de la identidad verificada; el cliente no puede enviarlo.
        El servidor comprueba, en una sola transacción: confirmación expresa de la ubicación,
        pertenencia del punto a la geometría oficial, habilitación del municipio resultante y
        categoría habilitada en él. Si todo es correcto crea la incidencia en `REGISTERED`, con
        `territorial_status = DETERMINED`, `is_published = false` y el evento `INCIDENT_REGISTERED`.
        Si el punto pertenece claramente a otro municipio habilitado, responde 409
        `MUNICIPALITY_CORRECTION_REQUIRED` sin registrar nada; el ciudadano repite la solicitud
        con `municipalityId` igual al propuesto y `municipalityCorrectionConfirmed: true`.
        Un punto cuyo municipio no puede determinarse con certeza no se registra en esta operación;
        el tratamiento de ese caso (RF-TER-012) queda fuera de US-001 y no se define aquí.
        Criterios: CitizenRegistersBasicIncident, UnauthenticatedOrExpiredSessionCannotRegister,
        UnconfirmedLocationIsNotRegistered, NonEnabledMunicipalityRejectsRegistration,
        LocationOutsideSelectedMunicipalityRequiresCorrectionConfirmation.
      x-user-story: US-001
      x-open-questions: [OPEN-016, SUP-001]
      parameters:
        - name: Idempotency-Key
          in: header
          required: false
          description: |
            PROPUESTA técnica OPCIONAL, pendiente de aprobación; no es un requisito funcional aprobado
            ni una capacidad implementada. Hoy NO existe garantía de idempotencia: repetir una
            petición puede crear otra incidencia.
            Si se adopta, el comportamiento objetivo de este contrato sería: con la misma clave y el
            mismo cuerpo, devolver el resultado original sin crear otra incidencia; con la misma clave
            y otro cuerpo, responder 409 `IDEMPOTENCY_KEY_REUSED`. Exigiría un mecanismo persistente
            y probado (clave asociada a la identidad autenticada, atomicidad, tratamiento de
            concurrencia, persistencia del resultado, caducidad y reutilización) y decidir cómo se
            trata la corrección municipal, que cambia el cuerpo. Ámbito, caducidad y almacenamiento
            sin definir; el modelo lógico no contiene almacenamiento para ello.
          schema:
            type: string
            format: uuid
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RegisterIncidentRequest'
            examples:
              basic:
                summary: Registro básico (datos ficticios)
                value:
                  municipalityId: 7b1f0c52-3c1e-4c8e-9a53-1d2f6a0b9e01
                  categoryId: 0e5d3a40-8d7b-4f6e-b2a1-5c9e4d3f7a02
                  description: Hueco en la calzada junto al paso de peatones.
                  location:
                    latitude: 40.0001
                    longitude: -3.0001
                  locationConfirmed: true
              correctionConfirmed:
                summary: Repetición tras aceptar la corrección propuesta
                value:
                  municipalityId: 3a9c7e11-52b4-4d0f-8a6e-9f1b2c4d5e03
                  categoryId: 0e5d3a40-8d7b-4f6e-b2a1-5c9e4d3f7a02
                  description: Hueco en la calzada junto al paso de peatones.
                  location:
                    latitude: 40.0001
                    longitude: -3.0001
                  locationConfirmed: true
                  municipalityCorrectionConfirmed: true
      responses:
        '201':
          description: Incidencia registrada. Vista privada del autor; no es pública.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/RegisteredIncident'
              example:
                id: c4f2a8d0-6b3e-4e1a-9d57-0a8b7c6d5e04
                status: REGISTERED
                territorialStatus: DETERMINED
                municipality:
                  id: 7b1f0c52-3c1e-4c8e-9a53-1d2f6a0b9e01
                  name: Municipio de Ejemplo
                categoryId: 0e5d3a40-8d7b-4f6e-b2a1-5c9e4d3f7a02
                description: Hueco en la calzada junto al paso de peatones.
                location:
                  latitude: 40.0001
                  longitude: -3.0001
                locationConfirmedAt: '2026-01-15T10:30:00Z'
                isPublished: false
                createdAt: '2026-01-15T10:30:00Z'
        '400':
          $ref: '#/components/responses/ValidationError'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'
        '409':
          description: |
            No se registra nada. Códigos propuestos: `MUNICIPALITY_CORRECTION_REQUIRED` (el punto
            pertenece claramente a otro municipio habilitado; `details.proposedMunicipality`) e
            `IDEMPOTENCY_KEY_REUSED`, este último solo si se aprueba la idempotencia propuesta (sin
            garantía mientras no exista).
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'
              examples:
                correctionRequired:
                  value:
                    code: MUNICIPALITY_CORRECTION_REQUIRED
                    message: La ubicación confirmada pertenece a otro municipio. Confirme la corrección para continuar.
                    requestId: 5d0e9c1a-2b7f-4a63-8e14-7f3a6b2c9d05
                    details:
                      proposedMunicipality:
                        id: 3a9c7e11-52b4-4d0f-8a6e-9f1b2c4d5e03
                        name: Otro Municipio de Ejemplo
        '422':
          description: |
            No se registra nada. Códigos propuestos: `LOCATION_NOT_CONFIRMED`,
            `MUNICIPALITY_NOT_ENABLED` (el seleccionado o el que corresponde al punto; el mensaje
            al ciudadano no está definido, SUP-001), `CATEGORY_NOT_AVAILABLE` (categoría inexistente
            o no habilitada en el municipio; depende de OPEN-016) y `LOCATION_NOT_DETERMINED`
            (punto sin municipio claro; su tratamiento está fuera de US-001).
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'
              example:
                code: LOCATION_NOT_CONFIRMED
                message: Debe confirmar expresamente la ubicación.
                requestId: 5d0e9c1a-2b7f-4a63-8e14-7f3a6b2c9d06
  /incidents/{id}/validation:
    post:
      tags: [Incidents]
      operationId: validateIncident
      summary: Validar una incidencia (US-002)
      description: |
        Rol y ámbito: usuario con rol de gestor no revocado en el municipio de la incidencia
        (RF-INC-003, RN-ROL-003). Si el administrador municipal puede ejercer de gestor depende de OPEN-006.
        El municipio se resuelve en el servidor a partir de la incidencia. Una incidencia inexistente,
        de otro municipio o con `territorial_status = PENDING` es indistinguible de una inexistente
        para quien no tiene ámbito (404); nunca se valida una incidencia `PENDING`.
        Resultado: estado `VALIDATED` y evento `INCIDENT_VALIDATED` con autor y fecha, en una sola
        transacción y con escritura condicional. No publica ni asigna: `incident_publications` y
        `incident_assignments` no se tocan. No hay cuerpo: el PRD no define datos de entrada.
        Los estados de origen admitidos NO están decididos (OPEN-008): el contrato no los enumera;
        `INCIDENT_STATE_NOT_ALLOWED` cubre cualquier estado que la política vigente no permita.
        Criterios: ManagerValidatesRegisteredIncident, ManagerOutsideMunicipalScopeCannotValidate,
        AlreadyValidatedIncidentIsNotValidatedTwice (propuesto), ValidationDoesNotPublishOrAssign.
      x-user-story: US-002
      x-open-questions: [OPEN-008, OPEN-006, OPEN-005]
      parameters:
        - $ref: '#/components/parameters/IncidentId'
      responses:
        '200':
          description: Incidencia validada. Sin publicación ni responsable asignado.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ValidationResult'
              examples:
                illustrative:
                  summary: Ejemplo ilustrativo (datos ficticios)
                  description: |
                    `fromStatus: REGISTERED` es solo ilustrativo: refleja el estado en que US-001 deja
                    la incidencia, pero NO aprueba la transición directa `REGISTERED → VALIDATED`.
                    Los estados de origen admitidos siguen pendientes de OPEN-008 y `fromStatus`
                    registra el estado real previo, sea cual sea el que la política vigente permita.
                  value:
                    incidentId: c4f2a8d0-6b3e-4e1a-9d57-0a8b7c6d5e04
                    status: VALIDATED
                    territorialStatus: DETERMINED
                    isPublished: false
                    hasCurrentAssignment: false
                    historyEvent:
                      id: 9a1b2c3d-4e5f-4a6b-8c7d-0e1f2a3b4c07
                      eventType: INCIDENT_VALIDATED
                      actorUserId: 2f4e6a8c-1b3d-4f5a-9c7e-8d0b2a4c6e08
                      occurredAt: '2026-01-15T11:00:00Z'
                      fromStatus: REGISTERED
                      toStatus: VALIDATED
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'
        '404':
          $ref: '#/components/responses/NotFound'
        '409':
          $ref: '#/components/responses/IncidentStateConflict'
        '400':
          $ref: '#/components/responses/ValidationError'
  /incidents/{id}/assignments:
    post:
      tags: [Incidents]
      operationId: assignIncident
      summary: Asignar una incidencia validada a un operario (US-003)
      description: |
        Rol y ámbito: gestor con rol no revocado en el municipio de la incidencia, y operario con rol
        `OPERATOR` no revocado en ese mismo municipio (RF-INC-015, RN-INC-009). Ambas comprobaciones,
        y el municipio, los resuelve el servidor; el cliente solo envía el identificador del operario.
        Parte de una incidencia `VALIDATED` con `territorial_status = DETERMINED`; nunca se asigna una
        incidencia `PENDING`. Resultado: estado `ASSIGNED`, nueva fila de asignación vigente y evento
        `INCIDENT_ASSIGNED` en una sola transacción. La intervención no se inicia (no pasa a `IN_PROGRESS`).
        Esta operación no es una reasignación ni define una matriz general de transiciones (OPEN-008).
        No hay reglas de disponibilidad de operarios: «disponible» no está definido y el contrato no
        introduce ninguna. Si no se asigna, la incidencia sigue `VALIDATED` y sin responsable.
        Criterios: ManagerAssignsValidatedIncident, ManagerWithoutMunicipalPermissionCannotAssign,
        AssignmentToOperatorOutsideAuthorizedScopeIsRejected, NoAvailableOperatorsKeepsIncidentPendingAssignment,
        NonValidatedIncidentCannotBeAssigned (propuesto).
      x-user-story: US-003
      x-open-questions: [OPEN-008, OPEN-006, OPEN-005]
      parameters:
        - $ref: '#/components/parameters/IncidentId'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/AssignIncidentRequest'
            example:
              assigneeUserId: 6d8f0a2c-4e6b-4a8d-b0c2-1e3f5a7c9d09
      responses:
        '201':
          description: Asignación registrada. La incidencia queda `ASSIGNED`, sin intervención iniciada.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/AssignmentResult'
              example:
                incidentId: c4f2a8d0-6b3e-4e1a-9d57-0a8b7c6d5e04
                status: ASSIGNED
                assignment:
                  id: b7c8d9e0-1f2a-4b3c-8d4e-5f6a7b8c9d10
                  assigneeUserId: 6d8f0a2c-4e6b-4a8d-b0c2-1e3f5a7c9d09
                  assignedByUserId: 2f4e6a8c-1b3d-4f5a-9c7e-8d0b2a4c6e08
                  assignedAt: '2026-01-15T11:30:00Z'
                  endedAt: null
                historyEvent:
                  id: e1f2a3b4-5c6d-4e7f-8a9b-0c1d2e3f4a11
                  eventType: INCIDENT_ASSIGNED
                  actorUserId: 2f4e6a8c-1b3d-4f5a-9c7e-8d0b2a4c6e08
                  occurredAt: '2026-01-15T11:30:00Z'
                  fromStatus: VALIDATED
                  toStatus: ASSIGNED
        '400':
          $ref: '#/components/responses/ValidationError'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'
        '404':
          $ref: '#/components/responses/NotFound'
        '409':
          $ref: '#/components/responses/IncidentStateConflict'
        '422':
          description: |
            No se asigna y la incidencia no cambia. Código propuesto: `ASSIGNEE_NOT_ELIGIBLE`
            (el usuario indicado no es operario autorizado en el municipio de la incidencia). El mensaje
            no distingue entre usuario inexistente y operario de otro municipio.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'
              example:
                code: ASSIGNEE_NOT_ELIGIBLE
                message: El usuario indicado no puede ser asignado a esta incidencia.
                requestId: 5d0e9c1a-2b7f-4a63-8e14-7f3a6b2c9d12
components:
  securitySchemes:
    supabaseJwt:
      type: http
      scheme: bearer
      bearerFormat: JWT
      description: |
        JWT emitido por Supabase Auth. NestJS verifica firma, caducidad y emisor y lo asocia con
        `app_users.auth_user_id`. El token prueba quién es el usuario; sus roles y municipios se
        leen de la base de datos de CityFix.
  parameters:
    IncidentId:
      name: id
      in: path
      required: true
      description: Identificador de la incidencia. El municipio se deduce de ella en el servidor.
      schema:
        type: string
        format: uuid
  schemas:
    IncidentStatus:
      type: string
      description: Los siete estados operativos del PRD (RF-INC-001). Independiente de `territorialStatus` y de la publicación.
      enum: [REGISTERED, IN_REVIEW, VALIDATED, ASSIGNED, IN_PROGRESS, RESOLVED, CLOSED]
    Point:
      type: object
      description: Coordenadas WGS84 (SRID 4326). Dato sensible; solo en respuestas al autor o a personal autorizado. No se registran en logs.
      required: [latitude, longitude]
      additionalProperties: false
      properties:
        latitude:
          type: number
          minimum: -90
          maximum: 90
        longitude:
          type: number
          minimum: -180
          maximum: 180
    MunicipalityRef:
      type: object
      required: [id, name]
      properties:
        id:
          type: string
          format: uuid
        name:
          type: string
    RegisterIncidentRequest:
      type: object
      description: |
        PROPUESTA: se rechazan los campos no declarados (400), de modo que el cliente no pueda enviar
        autor, estado, `territorialStatus` ni publicación.
      required: [municipalityId, categoryId, description, location, locationConfirmed]
      additionalProperties: false
      properties:
        municipalityId:
          type: string
          format: uuid
          description: Municipio solicitado por el ciudadano. Es una solicitud, no un dato fiable; el servidor lo contrasta con el punto.
        categoryId:
          type: string
          format: uuid
          description: Categoría del catálogo global, que debe estar habilitada en el municipio (OPEN-016).
        description:
          type: string
          minLength: 1
          maxLength: 2000
          pattern: '\S'
          description: Texto libre, no público sin revisión (RN-PUB-006). Longitud máxima propuesta, sin aprobar.
        location:
          $ref: '#/components/schemas/Point'
        locationConfirmed:
          type: boolean
          description: Confirmación expresa de la ubicación (RF-TER-008). Debe ser `true`; la geolocalización del dispositivo no equivale a confirmar.
        municipalityCorrectionConfirmed:
          type: boolean
          default: false
          description: |
            PROPUESTA de contrato, no aprobada. Se envía tras un 409 `MUNICIPALITY_CORRECTION_REQUIRED`,
            con `municipalityId` igual al propuesto. Este booleano por sí solo NO prueba que el ciudadano
            haya aceptado una corrección concreta. El servidor siempre vuelve a comprobar el punto, el
            municipio y su habilitación, y no confía en el booleano. La garantía del flujo de confirmación
            se concretará antes de implementar; este contrato no define endpoints ni tokens para ello.
    RegisteredIncident:
      type: object
      description: Vista privada del autor. No incluye identidad del autor ni datos internos.
      required: [id, status, territorialStatus, municipality, categoryId, description, location, locationConfirmedAt, isPublished, createdAt]
      properties:
        id:
          type: string
          format: uuid
        status:
          type: string
          enum: [REGISTERED]
        territorialStatus:
          type: string
          enum: [DETERMINED]
        municipality:
          $ref: '#/components/schemas/MunicipalityRef'
        categoryId:
          type: string
          format: uuid
        description:
          type: string
        location:
          $ref: '#/components/schemas/Point'
        locationConfirmedAt:
          type: string
          format: date-time
        isPublished:
          type: boolean
          enum: [false]
        createdAt:
          type: string
          format: date-time
    AssignIncidentRequest:
      type: object
      required: [assigneeUserId]
      additionalProperties: false
      properties:
        assigneeUserId:
          type: string
          format: uuid
          description: Identificador interno (`app_users.id`) del operario. El municipio, el gestor y los roles no se envían.
    IncidentHistoryEvent:
      type: object
      description: Evento interno de `incident_events` creado por la operación. Información interna municipal (RN-PUB-002).
      required: [id, eventType, actorUserId, occurredAt, fromStatus, toStatus]
      properties:
        id:
          type: string
          format: uuid
        eventType:
          type: string
          enum: [INCIDENT_VALIDATED, INCIDENT_ASSIGNED]
        actorUserId:
          type: string
          format: uuid
        occurredAt:
          type: string
          format: date-time
        fromStatus:
          $ref: '#/components/schemas/IncidentStatus'
        toStatus:
          $ref: '#/components/schemas/IncidentStatus'
    ValidationResult:
      type: object
      required: [incidentId, status, territorialStatus, isPublished, hasCurrentAssignment, historyEvent]
      properties:
        incidentId:
          type: string
          format: uuid
        status:
          type: string
          enum: [VALIDATED]
        territorialStatus:
          type: string
          enum: [DETERMINED]
        isPublished:
          type: boolean
          enum: [false]
        hasCurrentAssignment:
          type: boolean
          enum: [false]
        historyEvent:
          $ref: '#/components/schemas/IncidentHistoryEvent'
    Assignment:
      type: object
      required: [id, assigneeUserId, assignedByUserId, assignedAt, endedAt]
      properties:
        id:
          type: string
          format: uuid
        assigneeUserId:
          type: string
          format: uuid
        assignedByUserId:
          type: string
          format: uuid
        assignedAt:
          type: string
          format: date-time
        endedAt:
          type: [string, 'null']
          format: date-time
          description: '`null` indica el responsable vigente.'
    AssignmentResult:
      type: object
      required: [incidentId, status, assignment, historyEvent]
      properties:
        incidentId:
          type: string
          format: uuid
        status:
          type: string
          enum: [ASSIGNED]
        assignment:
          $ref: '#/components/schemas/Assignment'
        historyEvent:
          $ref: '#/components/schemas/IncidentHistoryEvent'
    ErrorResponse:
      type: object
      description: Estructura común de errores. Sin trazas, consultas, tokens, coordenadas ni datos personales.
      required: [code, message, requestId]
      properties:
        code:
          type: string
          description: Código estable en inglés (valores propuestos, sin aprobar).
        message:
          type: string
          description: Mensaje genérico para el usuario.
        requestId:
          type: string
          format: uuid
          description: Identificador para correlacionar con los registros del servidor.
        details:
          type: object
          additionalProperties: true
          description: Datos adicionales no sensibles, por ejemplo `proposedMunicipality`.
  responses:
    ValidationError:
      description: Solicitud mal formada o con campos no válidos o no declarados. Código propuesto `VALIDATION_ERROR`.
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorResponse'
          example:
            code: VALIDATION_ERROR
            message: La solicitud no es válida.
            requestId: 5d0e9c1a-2b7f-4a63-8e14-7f3a6b2c9d13
    Unauthorized:
      description: Sin identidad verificada (token ausente, caducado o no válido). No se crea ni cambia nada. Código propuesto `UNAUTHENTICATED`.
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorResponse'
          example:
            code: UNAUTHENTICATED
            message: Debe iniciar sesión.
            requestId: 5d0e9c1a-2b7f-4a63-8e14-7f3a6b2c9d14
    Forbidden:
      description: |
        Identidad válida pero sin permiso para esta operación (por ejemplo, cuenta inactiva, o usuario
        que ya puede ver la incidencia pero no tiene el rol necesario). Código propuesto
        `PERMISSION_DENIED`. Quien no tiene ámbito sobre la incidencia recibe 404, no 403.
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorResponse'
          example:
            code: PERMISSION_DENIED
            message: No tiene permiso para realizar esta operación.
            requestId: 5d0e9c1a-2b7f-4a63-8e14-7f3a6b2c9d15
    NotFound:
      description: |
        Incidencia inexistente o fuera del ámbito municipal del solicitante; ambos casos son
        indistinguibles y no revelan datos. Código propuesto `INCIDENT_NOT_FOUND`.
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorResponse'
          example:
            code: INCIDENT_NOT_FOUND
            message: Incidencia no encontrada.
            requestId: 5d0e9c1a-2b7f-4a63-8e14-7f3a6b2c9d16
    IncidentStateConflict:
      description: |
        PROPUESTA. La incidencia no admite la operación y no se escribe nada: ya estaba en el estado
        resultante (validación o asignación repetida o simultánea), su estado actual no la permite
        (OPEN-008) o su `territorial_status` es `PENDING`. Código propuesto `INCIDENT_STATE_NOT_ALLOWED`
        (o `TERRITORIAL_STATUS_PENDING` cuando el solicitante ya puede ver el aviso, OPEN-005). Alternativa
        pendiente de decisión para una validación repetida: respuesta 200 idempotente sin nuevo evento.
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorResponse'
          example:
            code: INCIDENT_STATE_NOT_ALLOWED
            message: La incidencia no admite esta operación en su estado actual.
            requestId: 5d0e9c1a-2b7f-4a63-8e14-7f3a6b2c9d17
```

**Decisiones pendientes y propuestas que dependen de ellas** (ninguna se resuelve aquí; el PRD no se modifica):

| Aspecto de la API | Depende de | Tratamiento en el contrato |
|---|---|---|
| Estados desde los que se valida y se asigna; si «En revisión» es obligatorio; reasignación | OPEN-008 | No se enumeran. 409 `INCIDENT_STATE_NOT_ALLOWED` genérico; la operación de asignar solo documenta el caso `VALIDATED → ASSIGNED` de US-003 |
| Gestor frente a administrador municipal como validador o asignador | OPEN-006, OPEN-008 | Solo se exige rol de gestor; el resto no se decide |
| Quién ve un aviso `PENDING` y con qué datos; distinción 403/404 | OPEN-005 | Fallo cerrado: 404 sin ámbito. `TERRITORIAL_STATUS_PENDING` solo si el solicitante ya puede ver el aviso |
| Categoría requerida, habilitada por municipio, y escala de prioridad | OPEN-016 | `categoryId` obligatorio; error `CATEGORY_NOT_AVAILABLE` propuesto; sin prioridad ni subcategoría local |
| Mensaje ante municipio no habilitado | SUP-001 | Solo se fija que no se registra; el texto es genérico |
| Punto sin municipio claro (RF-TER-012, OPEN-001) | Fuera de US-001 | Solo `LOCATION_NOT_DETERMINED` sin registrar; no se define cómo se conserva |
| «Operario disponible» | Sin identificador `OPEN-` en el PRD | No hay regla ni código de disponibilidad; el criterio `NoAvailableOperatorsKeepsIncidentPendingAssignment` se cumple al no asignar |
| Propuestas técnicas no aprobadas | Aprobación humana | `Idempotency-Key` (opcional; sin garantía de idempotencia hasta que se diseñe e implemente), `municipalityCorrectionConfirmed`, 409 para validación repetida (alternativa: 200 idempotente), rechazo de campos desconocidos, `maxLength: 2000`, nombres de códigos de error |

Las notificaciones de cada evento (RF-NOT-005, RF-NOT-006), la publicación, la consulta de incidencias y el resto de operaciones no forman parte de este contrato.

**Verificación del contrato:** la sintaxis YAML se ha comprobado con el analizador YAML de Ruby (3 operaciones, todas las referencias `$ref` resueltas). **No** se ha validado con un validador OpenAPI 3.1 (Spectral, Redocly, etc.): no hay ninguno instalado y no se ha instalado, por lo que la conformidad con el esquema OpenAPI no está comprobada.

---

## 5. Historias de Usuario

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

**Estado:** propuesta pendiente de revisión. Los tickets describen trabajo **futuro** y ninguno está implementado ni verificado: no existen las aplicaciones, la base de datos ni el contrato aprobado. `TICKET-FE-001`, `TICKET-BE-001` y `TICKET-DB-001` son identificadores propuestos de este documento, no incidencias creadas en ninguna herramienta. Los `SETUP-00x` son referencias **provisionales** de backlog que se confirmarán al organizar las épicas. Los tres tickets son representativos de US-001 (sección 5) y no agotan el producto; **por sí solos no completan US-001**, que requiere además la consulta privada del aviso y las dependencias indicadas más abajo. Fuentes: [PRD](docs/PRD.md) (prevalece), arquitectura (sección 2), modelo lógico (sección 3) y contrato OpenAPI propuesto (sección 4); las tres últimas son propuestas, no decisiones cerradas. Las cuestiones `OPEN-` siguen abiertas y ningún ticket las resuelve.

#### Dependencias de preparación técnica (provisionales)

| Referencia | Trabajo previo | Bloquea |
|---|---|---|
| SETUP-001 | Estructura del monorepo y configuración compartida mínima | FE-001, BE-001 y, cuando corresponda, DB-001 |
| SETUP-002 | NestJS con TypeScript, monolito modular, Clean Architecture pragmática y puertos/adaptadores | BE-001 |
| SETUP-003 | Next.js con TypeScript, Tailwind CSS y shadcn/ui | **Ningún ticket de US-001.** Es necesario para el dashboard de US-002 y US-003 |
| SETUP-004 | Flutter y su estructura básica por funcionalidades | FE-001 |
| SETUP-005 | PostgreSQL/PostGIS, Prisma y entorno local de persistencia | DB-001 |

Observación: si el esquema Prisma vive en `apps/api` (apartado 2.3), su ubicación física depende de SETUP-002; se resolverá al ordenar SETUP-005 y no se añade como dependencia directa de DB-001.

#### Dependencias funcionales de US-001

Una capacidad necesaria **no** forma parte automáticamente del ticket que la usa. «Trabajo previo» indica trabajo propio que deberá planificarse aparte; ninguno está creado.

| Capacidad | Qué incluye el ticket | Trabajo previo o habilitador por planificar |
|---|---|---|
| Autenticación con Supabase Auth | BE-001 verifica el JWT; FE-001 usa una sesión ya disponible | Proyecto Supabase de desarrollo (nunca datos reales) y registro/inicio de sesión en Flutter (fuera de US-001) |
| Identidad interna del usuario | DB-001: tabla `app_users`; BE-001: resolver el usuario activo por `auth_user_id` | Alta de `app_users` en el primer acceso y política si no existe la fila (módulo Identidad) |
| Catálogo oficial de municipios | DB-001: tablas y datos **sintéticos** | Importación oficial INE como proceso controlado, aún por diseñar (HIP-004) |
| Geometrías municipales | DB-001: tabla y consulta espacial probadas con geometrías **sintéticas** | Importación IGN/CNIG, sistemas de referencia, calidad y licencias (HIP-004, RIE-006) |
| Habilitación operativa | DB-001: tabla; BE-001: comprobación | Gestión por el administrador global (RF-TER-004) |
| Categorías y habilitación municipal | DB-001: tablas; BE-001: comprobación | Contenido del catálogo (OPEN-016) y administración municipal (RF-CAT-002) |
| Contrato `POST /incidents` | BE-001 y FE-001 lo implementan y consumen | Aprobar el contrato (hoy propuesta) y decidir la garantía del flujo de confirmación de corrección |
| Lectura de catálogos para el formulario | FE-001 los consume | La sección 4 solo recoge tres operaciones representativas: faltan por especificar la lectura de comunidades, provincias y municipios (con su habilitación) y de las categorías por municipio |
| Consulta privada del aviso registrado (parte de US-001) | **No está en ninguno de los tres tickets.** FE-001 se limita al formulario y al envío | Capacidad posterior, aún sin ticket ni identificador definitivo: autorización del autor sobre sus propios avisos, su contrato de lectura (la sección 4 solo documenta `POST /incidents`) y su experiencia de usuario. US-001 no está completa sin ella |
| Mapas y búsqueda de dirección (Mapbox) | FE-001 los usa | Cuenta y token público restringido de desarrollo, sin secretos en el cliente |

Probar con datos territoriales sintéticos no equivale a tener preparada la importación oficial INE/IGN/CNIG para producción. Estas dependencias (junto con la inicialización técnica de SETUP-001, SETUP-002, SETUP-004 y SETUP-005) quedan **identificadas, no incorporadas** a los tres tickets, y este documento no crea tickets nuevos para ellas.

#### Decisiones técnicas pendientes antes de implementar

Ninguna se resuelve aquí; todas permanecen como propuesta.

- **`Idempotency-Key`:** capacidad técnica opcional, sin aprobar. Antes de implementar BE-001 hay que decidir si entra en ese ticket o se planifica por separado; si se aprueba, afectará también a la persistencia. Mientras no exista un mecanismo persistente y probado, **no hay garantía de idempotencia** y no debe presentarse la ausencia de ella como protección contra incidencias duplicadas por reintentos.
- **Garantía de la corrección municipal:** `municipalityCorrectionConfirmed` no demuestra por sí solo que el ciudadano aceptara una corrección concreta. El mecanismo que lo garantice debe decidirse antes de integrar el flujo real; este documento no define tokens, endpoints ni reglas definitivas.
- **Mecanismo Prisma/PostGIS:** se decidirá tras la prueba de concepto de DB-001.

---

**Ticket 1 — TICKET-FE-001 — Formulario y flujo de registro de incidencia en Flutter**

- **Tipo:** frontend (Flutter). **Historia:** US-001.
- **Objetivo y resultado verificable:** un ciudadano con sesión puede completar el formulario, confirmar expresamente la ubicación, enviar `POST /incidents` y ver el resultado que devuelve el backend. Verificable contra un servidor simulado a partir de los ejemplos del contrato; de extremo a extremo solo cuando BE-001 y DB-001 estén integrados.
- **Incluido:** formulario de categoría y descripción; selección encadenada de comunidad, provincia y municipio; ubicación por GPS, búsqueda de dirección o marcador; control de confirmación expresa; consumo del contrato; sesión autenticada ya disponible; presentación de errores del backend; confirmación de la corrección municipal; pantalla de registro correcto con referencia a la incidencia creada.
- **Fuera de alcance:** registro e inicio de sesión; fotografías; duplicados; reapertura; consulta pública; consulta privada y listado de avisos (capacidad posterior que US-001 sí incluye, véase la tabla de dependencias funcionales); reglas oficiales de autorización o de validación territorial en Flutter (la app muestra lo que responde el backend).
- **Prerrequisitos de setup:** SETUP-001, SETUP-004.
- **Dependencias funcionales:** contrato `POST /incidents` aprobado; sesión autenticada; lectura de catálogos y categorías (sin especificar); Mapbox.
- **Tareas técnicas ordenadas:**
  1. Crear la funcionalidad `report_incident` con la separación `presentation/application/data` del apartado 2.3.
  2. Cliente de `POST /incidents` con los tipos del contrato (generado o manual: decisión pendiente, 2.1). El cliente solo envía los campos del contrato; nunca autor, estado, `territorialStatus` ni publicación.
  3. Selección territorial encadenada (RF-TER-005). El código postal, si se ofrece, solo ayuda a localizar y no se envía (RN-TER-004).
  4. Categoría y descripción con validación de experiencia de usuario (obligatorios; límite propuesto de 2000 caracteres). La del servidor prevalece.
  5. Mapa con GPS, dirección y marcador. Cualquiera de ellos solo **propone** un punto; `locationConfirmed` solo es `true` tras una acción de confirmación expresa del usuario (RF-TER-008, RN-TER-005).
  6. Envío y gestión de estados de carga y reintento. Si se aprueba `Idempotency-Key`, un mismo envío lógico reutiliza la misma clave en sus reintentos.
  7. Mapear respuestas por `code` (201, 400, 401, 403, 409, 422) a mensajes comprensibles; un código desconocido muestra un mensaje genérico. No mostrar ni registrar datos sensibles.
  8. Flujo de corrección: ante 409 `MUNICIPALITY_CORRECTION_REQUIRED` mostrar el municipio propuesto; solo si el ciudadano acepta, repetir el envío con `municipalityId` igual al propuesto y `municipalityCorrectionConfirmed: true`; si rechaza, no se envía nada. El booleano es parte de la propuesta del contrato; el mecanismo que garantice la aceptación de una corrección concreta se decidirá antes de integrar el flujo real.
  9. Pantalla de éxito con el identificador devuelto y el estado que informa el backend, indicando que el aviso es privado.
  10. No registrar en logs ni analítica coordenadas, descripción ni tokens; datos de ejemplo sintéticos.
- **Criterios de aceptación** (los tres primeros derivan de US-001; el resto son propuestos para este ticket):
  1. **`CitizenSubmitsConfirmedLocationAndSeesRegistration`** — *Given* una sesión válida, un formulario completo y una ubicación confirmada, *When* el ciudadano envía y el backend responde 201, *Then* se muestra el registro correcto con la referencia de la incidencia y su carácter privado.
  2. **`DeviceLocationIsOnlyAProposalUntilConfirmed`** — *Given* un punto obtenido por GPS, dirección o marcador sin confirmar, *When* el ciudadano intenta enviar, *Then* no se envía nada y se le pide confirmar. *(RF-TER-008, RN-TER-005)*
  3. **`UnauthenticatedResponseOffersSignIn`** — *Given* una respuesta 401, *When* la app la recibe, *Then* se ofrece iniciar sesión y no se muestra la incidencia como registrada.
  4. **`MunicipalityCorrectionIsSentOnlyAfterExplicitAcceptance`** — *Given* un 409 con municipio propuesto, *When* el ciudadano acepta, *Then* se repite el envío con el municipio propuesto y la confirmación; *When* rechaza, *Then* no se envía nada.
  5. **`BackendErrorsArePresentedWithoutSensitiveData`** — *Given* respuestas 400, 403, 422 y desconocidas, *When* se presentan, *Then* el mensaje es comprensible y no incluye coordenadas, tokens ni datos internos.
  6. **`RequestContainsOnlyContractFields`** — *Given* cualquier envío, *When* se construye la solicitud, *Then* no incluye autor, estado ni condición territorial.
- **Pruebas previstas:** unitarias del estado del formulario y del mapeo de errores; de widgets para la confirmación y el flujo de corrección; del cliente contra un servidor simulado con los ejemplos del contrato. De extremo a extremo (US-001) solo cuando exista el resto.
- **Referencias:** PRD RF-INC-002, RF-IDN-002, RF-TER-005 a RF-TER-010, RF-CAT-003, RN-TER-005, RN-TER-006; arquitectura 2.2 (Flutter) y 2.3; sección 4 (`registerIncident`); sección 5 (US-001).
- **Riesgos y cuestiones abiertas:** OPEN-016 (categorías); SUP-001 (mensaje ante municipio no habilitado); la garantía del flujo de corrección está sin concretar; contratos de lectura de catálogos sin especificar; condiciones de uso y coste de Mapbox sin verificar (2.1).
- **Definición de terminado:**
  - *Verificable con este ticket:* criterios 1 a 6 con pruebas ejecutadas contra el servidor simulado, sin datos reales y sin registrar datos sensibles; revisión del diff.
  - *Pendiente de dependencias:* el recorrido real de US-001 requiere BE-001, DB-001, la sesión, los catálogos y Mapbox; hasta entonces no puede darse por completada la historia.

---

**Ticket 2 — TICKET-BE-001 — Endpoint y caso de uso de registro en NestJS**

- **Tipo:** backend (NestJS). **Historia:** US-001.
- **Objetivo y resultado verificable:** `POST /incidents` registra una incidencia `REGISTERED` / `DETERMINED`, privada y no publicada, asociada al usuario autenticado, con su evento inicial, o la rechaza según el contrato. Verificable con pruebas unitarias y de contrato usando dobles de los puertos; con base de datos real cuando DB-001 esté disponible.
- **Incluido:** controlador; validación del contrato de entrada; verificación de identidad; caso de uso de registro; comprobación de municipio habilitado, de categoría habilitada y de confirmación expresa; validación espacial mediante una interfaz del módulo Territorio; asociación al usuario autenticado; creación del estado inicial, del registro de publicación (no publicada) y del evento `INCIDENT_REGISTERED` en una transacción; respuesta privada; errores del contrato; adaptadores de persistencia sobre lo entregado por DB-001; pruebas.
- **Fuera de alcance:** validación administrativa, asignación, notificaciones completas, fotografías, duplicados, publicación, tratamiento del punto ambiguo (RF-TER-012), importación de datos territoriales, alta de `app_users`.
- **Prerrequisitos de setup:** SETUP-001, SETUP-002.
- **Dependencias funcionales:** contrato aprobado; Supabase de desarrollo para verificar tokens; identidad interna; catálogo, geometrías, habilitación y categorías (sintéticas en pruebas); DB-001 para la integración.
- **Tareas técnicas ordenadas:**
  1. Estructura del módulo `incidents` (`domain`, `application`, `infrastructure`) y declaración **solo** de los puertos necesarios: usuario interno, territorio, habilitación, categorías y persistencia de la incidencia.
  2. DTO y validación del contrato (tipos, rangos de coordenadas, descripción no vacía). El rechazo de campos no declarados y el límite de 2000 caracteres son propuestas del contrato.
  3. Autenticación: adaptador que verifica firma, caducidad y emisor del JWT y resuelve el usuario interno activo por `auth_user_id`. El token prueba quién es; no aporta roles ni municipio. Si no hay usuario interno activo, 403 (propuesta, pendiente del módulo Identidad).
  4. Dominio: creación de la incidencia con estado `REGISTERED`, `territorial_status = DETERMINED`, ubicación confirmada y evento inicial; el dominio no importa NestJS, Prisma ni PostGIS.
  5. Caso de uso `RegisterIncident`. Orden de comprobaciones **propuesto** (el contrato no fija la precedencia entre errores): confirmación expresa; municipio del punto; habilitación; corrección pendiente de confirmar; categoría habilitada en ese municipio; escritura.
  6. Interfaz de Territorio que, dado un punto, devuelve los municipios candidatos cuyo límite vigente lo cubre (ninguno, uno o varios). Si el resultado es cero o varios, el caso de uso **no registra la incidencia como territorialmente determinada**: la rechaza como «no determinado» (propuesta del contrato). Eso no fija la política territorial definitiva ni el criterio de tolerancia, y los casos pendientes de D03 y las cuestiones `OPEN-` siguen abiertos. El municipio enviado por el cliente es solo una solicitud.
  7. Transacción única: `incidents`, `incident_publications` (`is_published = false`) e `incident_events`; las lecturas de habilitación y categoría se hacen dentro de ella (nivel de bloqueo según 3.2).
  8. Adaptadores de persistencia sobre el esquema y las consultas de DB-001, con el mecanismo que decida su prueba de concepto.
  9. Proyección de la respuesta privada (sin identidad del autor ni datos internos) y mapeo de errores de dominio a `ErrorResponse` con `requestId`, sin trazas ni datos sensibles.
  10. `Idempotency-Key` **no forma parte de este ticket mientras no se decida** (véase «Decisiones técnicas pendientes»). Una garantía real exigiría un mecanismo persistente y probado que contemple: asociación de la clave a la identidad autenticada; comparación entre solicitudes con la misma clave; reintentos y solicitudes concurrentes; persistencia del resultado y atomicidad; caducidad y reutilización; y el tratamiento de la corrección municipal cuando cambia el cuerpo. El modelo lógico no contiene almacenamiento para ello y no se añade aquí.
  11. Registros sin coordenadas, descripción ni tokens. Pruebas (ver abajo).
- **Criterios de aceptación** (los cinco primeros son los de US-001; el resto, propuestos):
  1. **`CitizenRegistersBasicIncident`** — *Given* un ciudadano autenticado, un municipio habilitado, una categoría, una descripción y una ubicación confirmada que cae claramente en ese municipio, *When* envía la solicitud, *Then* responde 201 con la incidencia `REGISTERED`, `DETERMINED`, no publicada, asociada a su cuenta y con su evento inicial.
  2. **`UnauthenticatedOrExpiredSessionCannotRegister`** — *Given* un token ausente, caducado o no válido, *When* se envía la solicitud, *Then* responde 401 y no se crea nada.
  3. **`UnconfirmedLocationIsNotRegistered`** — *Given* `locationConfirmed` distinto de `true`, *When* se envía, *Then* se rechaza sin crear nada.
  4. **`NonEnabledMunicipalityRejectsRegistration`** — *Given* un municipio no habilitado (el solicitado o al que pertenece el punto), *When* se envía, *Then* se rechaza sin crear nada y sin cambiar el municipio en silencio.
  5. **`LocationOutsideSelectedMunicipalityRequiresCorrectionConfirmation`** — *Given* un punto que pertenece claramente a otro municipio habilitado, *When* se envía sin confirmar la corrección, *Then* responde con la corrección propuesta y no registra nada; *When* se repite confirmada (con el mecanismo de garantía aún por decidir) y el servidor vuelve a comprobar punto, municipio y habilitación, *Then* se registra.
  6. **`AuthorIsTakenFromVerifiedIdentity`** — *Given* un cuerpo con un autor, estado o publicación, *When* se envía, *Then* se rechaza (propuesta) o se ignora, y el autor es siempre el de la identidad verificada.
  7. **`CorrectionConfirmationFlagIsNeverTrusted`** — *Given* `municipalityCorrectionConfirmed: true` con un punto que no corresponde al municipio indicado, *When* se envía, *Then* el servidor no registra por la sola presencia del booleano.
  8. **`UnavailableCategoryIsRejected`** — *Given* una categoría inexistente o no habilitada en el municipio, *When* se envía, *Then* se rechaza sin crear nada (propuesta; depende de OPEN-016).
  9. **`RegistrationWritesIncidentPublicationAndEventAtomically`** — *Given* un fallo al escribir el evento, *When* se registra, *Then* no queda ninguna fila parcial.
  10. **`ResponseIsPrivateAndNeverPublished`** — *Given* un registro correcto, *When* se devuelve la respuesta, *Then* `isPublished` es `false` y no incluye la identidad del autor.
- **Pruebas previstas:** unitarias del dominio y del caso de uso con dobles de los puertos (sin base de datos ni red); de contrato (respuestas y errores frente al OpenAPI); de integración con PostgreSQL/PostGIS de pruebas cuando exista DB-001; negativas de autenticación; y de arquitectura (dominio sin frameworks).
- **Referencias:** PRD RF-INC-002, RF-IDN-002, RF-TER-008 a RF-TER-010, RN-TER-003, RN-TER-005, RN-TER-006, RN-PUB-002, RNF-SEG-002, RNF-AUD-001; arquitectura 2.1 (flujos) y 2.3; modelo 3.2 (`incidents`, `incident_publications`, `incident_events`); sección 4 (`registerIncident`).
- **Riesgos y cuestiones abiertas:** OPEN-016; SUP-001; criterio de tolerancia para «punto indeterminado» sin fijar (3.2); el contrato y la garantía del flujo de corrección sin aprobar; `Idempotency-Key` sin decidir ni almacenamiento en el modelo; visibilidad del evento inicial (OPEN-009); OPEN-001 y OPEN-005 solo afectan al caso ambiguo, fuera del ticket.
- **Definición de terminado:**
  - *Verificable con este ticket:* criterios 1 a 10 con pruebas ejecutadas con dobles; sin secretos ni datos reales en el repositorio.
  - *Pendiente de dependencias:* integración real con DB-001, Supabase de desarrollo y el módulo Identidad; aprobación del contrato, de la garantía de corrección y de la decisión sobre `Idempotency-Key`; y la consulta privada del aviso. US-001 no puede darse por completada sin ellas.

---

**Ticket 3 — TICKET-DB-001 — Persistencia y validación territorial con PostgreSQL/PostGIS**

- **Tipo:** base de datos (PostgreSQL/PostGIS). **Historia:** US-001.
- **Objetivo y resultado verificable:** una base de datos local, creada desde cero con migraciones revisadas, que almacena lo mínimo de US-001 y responde con PostGIS a qué municipio pertenece un punto, comprobado con datos sintéticos.
- **Incluido:** solo lo que necesita US-001 del modelo 3.2: `territorial_loads`, `autonomous_communities`, `provinces`, `municipalities`, `municipality_boundaries`, `municipality_enablements`, `app_users`, `categories`, `municipal_categories`, `local_subcategories` (estructura mínima, por la clave foránea de `incidents`), `incidents`, `incident_publications` e `incident_events`; sus relaciones, restricciones e índices; la consulta de pertenencia municipal; migraciones; datos sintéticos de desarrollo; pruebas de integridad y geoespaciales.
- **Fuera de alcance:** importación oficial INE/IGN/CNIG; roles y `user_role_assignments`, `incident_assignments`, `audit_events` y la columna `incident_events.assignment_id` (se añadirán después mediante migraciones compatibles con el modelo lógico aprobado, que no se modifica; el `CHECK` de `event_type` se limita a `INCIDENT_REGISTERED` como alternativa incremental propuesta, ampliable con migraciones posteriores; la alternativa es crearlo completo desde el inicio); tablas de otras funcionalidades; almacenamiento de claves de idempotencia; ejecutar nada contra datos reales.
- **Prerrequisitos de setup:** SETUP-005 y, cuando corresponda, SETUP-001. No se presupone ninguna base de datos configurada.
- **Dependencias funcionales:** modelo lógico 3.2; ninguna con BE-001 ni FE-001 para construirse (BE-001 depende de este ticket en la integración).
- **Tareas técnicas ordenadas:**
  1. **Prueba de concepto de Prisma/PostGIS, antes de elegir el mecanismo definitivo:** evaluar con prioridad el soporte geoespacial de Prisma ORM 8 (`@prisma/orm-extension-postgis`) frente a `Unsupported` con SQL parametrizado en un adaptador. Verificar versiones, columnas `geometry(MultiPolygon, 4326)` y `geometry(Point, 4326)`, migraciones, índices GiST y únicos parciales, `CHECK`, deriva entre esquema y base de datos, `ST_Covers`, inserción de puntos y compatibilidad con el alojamiento. Documentar el resultado y obtener decisión humana.
  2. Migración base: extensión `postgis` y enumerados `incident_status` (siete estados) y `visibility_level`.
  3. Tablas territoriales y de habilitación, con las restricciones y los índices de 3.2 (`ine_code` único, un único `is_current` por municipio, GiST sobre `geom`).
  4. `app_users` (con `auth_user_id` único y sin clave foránea al esquema del proveedor) y categorías con su habilitación por municipio.
  5. `incidents` con sus `CHECK` de coherencia territorial y de descripción, `incident_publications` con su `CHECK` de decisión, `incident_events` con visibilidad por defecto `INTERNAL`, e índices; claves foráneas `RESTRICT`.
  6. Consulta de pertenencia: municipios cuyo límite vigente cubre el punto con `ST_Covers` (los puntos en el límite cuentan como dentro). El criterio de tolerancia para «indeterminado» (3.2) **no se fija aquí**: la consulta devuelve los municipios candidatos y la interpretación de cero o varios resultados es del caso de uso; no fija la política territorial definitiva (D03 y las `OPEN-` siguen abiertas).
  7. Permisos del rol de base de datos de la aplicación para que `incident_events` sea de solo añadir (el *trigger* es opcional, 3.2).
  8. Datos sintéticos de desarrollo: geometrías inventadas (municipio sencillo, enclave, territorio discontinuo, punto junto al límite), municipios habilitado y no habilitado, categorías habilitadas y no, y un usuario ficticio que, además, satisfaga las claves foráneas existentes (en especial `municipality_enablements.changed_by_user_id` hacia `app_users`, p. ej. un administrador ficticio). Sin datos reales, claramente marcados como de prueba y nunca cargados fuera de desarrollo y pruebas.
  9. Pruebas de integridad y geoespaciales sobre PostgreSQL real.
- **Criterios de aceptación:**
  1. **`MigrationsApplyOnEmptyDatabaseWithPostgis`** — *Given* una base vacía con PostGIS disponible, *When* se aplican las migraciones, *Then* terminan sin error y el esquema contiene las tablas de este ticket.
  2. **`PointInsideMunicipalityIsCovered`** — *Given* un punto dentro de un municipio sintético, *When* se consulta la pertenencia, *Then* devuelve ese municipio.
  3. **`EnclaveAndDiscontinuousTerritoryAreResolved`** — *Given* puntos en un enclave y en una parte separada de un multipolígono, *When* se consulta, *Then* devuelve el municipio correcto en cada caso.
  4. **`PointOnBoundaryIsCovered`** y **`PointOutsideAllBoundariesMatchesNone`** — *Given* un punto en el límite o fuera de todos, *When* se consulta, *Then* lo cubre o no devuelve ninguno, respectivamente.
  5. **`OnlyOneCurrentBoundaryPerMunicipality`** — *Given* un municipio con un límite vigente, *When* se intenta marcar otro como vigente, *Then* la base de datos lo rechaza.
  6. **`MunicipalityWithoutEnablementRowIsNotEnabled`** — *Given* un municipio sin fila de habilitación, *When* se consulta su habilitación, *Then* se considera no habilitado.
  7. **`IncidentRequiresCoherentTerritorialColumns`** — *Given* una incidencia `DETERMINED` sin municipio o con límite sin municipio, *When* se inserta, *Then* se rechaza por restricción.
  8. **`PublicationCannotBeSetWithoutDecision`** — *Given* una fila de publicación con `is_published = true` sin decisor, *When* se inserta, *Then* se rechaza.
  9. **`IncidentEventsAreAppendOnly`** — *Given* el rol de la aplicación, *When* intenta actualizar o borrar un evento, *Then* se le deniega.
  10. **`SyntheticSeedContainsNoRealData`** — *Given* los datos de desarrollo, *When* se revisan, *Then* son inventados y reconocibles como tales.
  11. **`SyntheticSeedSatisfiesAllForeignKeys`** — *Given* los datos sintéticos, *When* se cargan sobre el esquema de este ticket, *Then* todas las claves foráneas quedan satisfechas, incluida la de `changed_by_user_id`, sin desactivar restricciones.
- **Pruebas previstas:** de integridad (claves, unicidad, `CHECK`, índices parciales) y geoespaciales sobre PostgreSQL/PostGIS real aislado de cualquier dato real; revisión manual de las migraciones SQL; la prueba de concepto de la tarea 1 como entregable verificable.
- **Referencias:** PRD RF-TER-001, RF-TER-009, RN-TER-001 a RN-TER-003, RN-PUB-004, RNF-PRI-002; arquitectura 2.1 (riesgos de Prisma y PostGIS) y 2.4; modelo 3.1 y 3.2; sección 4 (campos de `registerIncident`).
- **Riesgos y cuestiones abiertas:** Prisma/PostGIS sin verificar; calidad y sistemas de referencia de INE e IGN/CNIG (HIP-004, RIE-006); soporte de PostGIS en el alojamiento; criterio de tolerancia sin fijar; OPEN-010 (ciclo de vida de la habilitación), OPEN-018 (conservación) y OPEN-016 (categorías) condicionan el modelo; el almacenamiento de idempotencia no está modelado.
- **Definición de terminado:**
  - *Verificable con este ticket:* criterios 1 a 11 ejecutados en un PostgreSQL/PostGIS local con datos sintéticos; prueba de concepto documentada y decisión de mecanismo aprobada; migraciones revisadas.
  - *Pendiente de dependencias:* la validez territorial con datos reales requiere la importación oficial y su validación (HIP-004), que no forman parte del ticket.

---

#### Dependencias y orden de ejecución

| Aspecto | Detalle |
|---|---|
| Setup previo | FE-001: SETUP-001, SETUP-004. BE-001: SETUP-001, SETUP-002. DB-001: SETUP-005 (y SETUP-001 si corresponde). SETUP-003 no interviene en US-001 |
| Dependencias funcionales previas | Supabase de desarrollo e identidad interna; contrato `POST /incidents` aprobado con la garantía de corrección; lectura de catálogos y categorías; Mapbox; importación oficial solo para producción |
| Entre tickets | DB-001 no depende de BE-001 ni de FE-001. BE-001 integra sobre DB-001. FE-001 integra sobre BE-001. Sin ciclos |
| Con mocks o contratos antes de integrar | DB-001 de forma independiente con datos sintéticos. BE-001: dominio y caso de uso con dobles de los puertos, y pruebas de contrato. FE-001: servidor simulado con los ejemplos del contrato |
| Para dar US-001 por completada de extremo a extremo | **FE-001, BE-001 y DB-001 no bastan.** Además de lo siguiente, hace falta la consulta privada del aviso (capacidad posterior sin ticket). Setup 001, 002, 004 y 005 hechos; DB-001, BE-001 y FE-001 integrados; token y usuario de pruebas en Supabase de desarrollo; datos sintéticos cargados; contrato, garantía de corrección y decisión sobre `Idempotency-Key` aprobados; lectura de catálogos disponible |

Orden sugerido: SETUP → (DB-001 ∥ BE-001 con dobles ∥ FE-001 con simulación) → integración DB → BE → FE → prueba de extremo a extremo.

---

## 7. Pull Requests

Las tres Pull Requests siguientes están fusionadas en el repositorio y son **documentales**: ninguna implementa funcionalidad. Se han elegido, de las diez fusionadas (#1 a #10), por aportar evidencias distintas de la Entrega 1: producto, arquitectura y tickets. Datos verificados en las páginas públicas de GitHub y contrastados con los commits de fusión del repositorio local. No se han consultado comentarios de revisión ni resultados de comprobaciones automáticas de las PR.

**Pull Request 1**

- **Título y número:** «docs: define CityFix product requirements and functional scope» (#2).
- **Enlace:** https://github.com/frankfullstack/AI4Devs-finalproject/pull/2
- **Ramas:** `docs/product-requirements` → `feature/entrega-1-fr`. **Estado:** fusionada el 28/11/2026.
- **Objetivo:** establecer el [PRD](docs/PRD.md) como base funcional de CityFix, con sus cuestiones abiertas.
- **Principales cambios:** crea `docs/PRD.md`; registra los primeros prompts en `prompts.md`; actualiza las secciones 1.1 y 1.2 de `readme.md` y la terminología de `PROJECT_CONTEXT.md` y `.claude/rules/security.md`; añade `.mcp.json`. Un commit, 6 ficheros.
- **Relación con la Entrega 1:** sección 1 (descripción general) y PRD, de los que dependen las secciones 2 a 6.
- **Revisión:** la revisión adversarial previa del PRD consta como prompt en `prompts.md` (sección 1); no se ha verificado ninguna revisión dentro de la propia PR.

**Pull Request 2**

- **Título y número:** «docs: define CityFix system architecture» (#5).
- **Enlace:** https://github.com/frankfullstack/AI4Devs-finalproject/pull/5
- **Ramas:** `docs/system-architecture` → `feature/entrega-1-fr`. **Estado:** fusionada el 28/11/2026.
- **Objetivo:** documentar la arquitectura propuesta del sistema.
- **Principales cambios:** añade a `readme.md` los apartados 2.1 a 2.6 (diagrama, componentes, estructura de ficheros, infraestructura y despliegue, seguridad y estrategia de pruebas). Un commit, un fichero, 392 líneas añadidas.
- **Relación con la Entrega 1:** sección 2. Es una propuesta pendiente de revisión: no existe ningún componente implementado ni pruebas ejecutadas.
- **Revisión:** no hay evidencia verificada de revisión específica de esta PR.

**Pull Request 3**

- **Título y número:** «docs: define representative implementation tickets» (#9).
- **Enlace:** https://github.com/frankfullstack/AI4Devs-finalproject/pull/9
- **Ramas:** `docs/work-tickets` → `feature/entrega-1-fr`. **Estado:** fusionada el 28/11/2026.
- **Objetivo:** definir los tickets técnicos representativos de US-001.
- **Principales cambios:** completa la sección 6 de `readme.md` con TICKET-FE-001, TICKET-BE-001 y TICKET-DB-001, las referencias provisionales SETUP-001 a SETUP-005 y la tabla de dependencias y orden de ejecución. Un commit, un fichero, 166 líneas añadidas y 3 eliminadas.
- **Relación con la Entrega 1:** sección 6, apoyada en las secciones 2 a 5. Describe trabajo futuro; nada está implementado.
- **Revisión:** no hay evidencia verificada de revisión específica de esta PR.

