> Detalla en esta sección los prompts principales utilizados durante la creación del proyecto, que justifiquen el uso de asistentes de código en todas las fases del ciclo de vida del desarrollo. Esperamos un máximo de 3 por sección, principalmente los de creación inicial o  los de corrección o adición de funcionalidades que consideres más relevantes.
Puedes añadir adicionalmente la conversación completa como link o archivo adjunto si así lo consideras


## Índice

1. [Descripción general del producto](#1-descripción-general-del-producto)
2. [Arquitectura del sistema](#2-arquitectura-del-sistema)
3. [Modelo de datos](#3-modelo-de-datos)
4. [Especificación de la API](#4-especificación-de-la-api)
5. [Historias de usuario](#5-historias-de-usuario)
6. [Tickets de trabajo](#6-tickets-de-trabajo)
7. [Pull requests](#7-pull-requests)

---

## 1. Descripción general del producto

**Prompt 1:**

````text
Actúa como Senior Product Manager y Product Engineer especializado en discovery de productos digitales y Spec-Driven Development.

Estamos comenzando la definición funcional de CityFix, un producto greenfield cuya visión inicial está documentada en `PROJECT_CONTEXT.md`.

## Objetivo

Identificar y aclarar las decisiones de producto necesarias antes de redactar un PRD completo, coherente y verificable.

No queremos reducir la visión global del producto ni seleccionar todavía un MVP.

## Fuentes

1. Lee `PROJECT_CONTEXT.md` completamente.
2. Consulta las instrucciones del repositorio y la documentación existente que resulte relevante.
3. Distingue los requisitos explícitos de las preferencias, hipótesis y decisiones pendientes.

El documento de contexto define la visión inicial, pero no debe tratarse como un PRD aprobado.

## 1. Comprensión del producto

Resume brevemente:

- Problema y propuesta de valor.
- Usuarios y necesidades principales.
- Recorrido completo de una incidencia: ciudadano → gestor → operario → seguimiento.
- Principios y restricciones que no debemos perder.
- Capacidades funcionales globales previstas.

No repitas extensamente el contexto ni propongas todavía una arquitectura.

## 2. Identificación de incertidumbres

Analiza las decisiones funcionales aún abiertas.

Presta especial atención a:

- Selección de municipios de toda España y diferencia entre municipios del catálogo y municipios operativamente habilitados.
- Permisos de gestores y operarios sobre uno o varios municipios.
- Visibilidad pública, privada e interna de incidencias, fotografías y eventos.
- Estados, transiciones, responsabilidades, rechazo, resolución, cierre y reapertura.
- Validación de ubicación dentro del término municipal y tratamiento de puntos en límites administrativos.
- Gestión de incidencias duplicadas.
- Captura, publicación y privacidad de fotografías.
- Procesamiento convencional sin IA.
- Uso opcional de agentes IA, aprobación humana y BYOK.
- Notificaciones y seguimiento del ciudadano.
- Conservación y eliminación de datos.

No inventes decisiones para cerrar estas cuestiones.

## 3. Preguntas de discovery

Formula una única ronda de entre cinco y ocho preguntas de alto impacto.

Cada pregunta debe:

- Resolver una incertidumbre real del contexto.
- Explicar brevemente por qué importa.
- Presentar alternativas razonables cuando ayuden a decidir.
- Identificar tu recomendación como propuesta, no como decisión.
- Evitar repetir aspectos que ya estén definidos.

Prioriza las preguntas que afecten a varias capacidades del producto.

No preguntes ahora por nombres de tablas, endpoints, estructura de carpetas, librerías adicionales o detalles de implementación.

## 4. Riesgos y supuestos

Identifica brevemente:

- Hipótesis de producto que todavía no han sido validadas.
- Dependencias funcionales relevantes.
- Riesgos de privacidad, autorización o incoherencia.
- Decisiones que pueden esperar al diseño técnico.

No presentes hipótesis como hechos demostrados.

## 5. Restricciones

- No crees ni modifiques archivos.
- No redactes todavía el PRD.
- No generes historias, tickets ni criterios de aceptación.
- No diseñes arquitectura, modelo de datos ni API.
- No instales dependencias ni generes código.
- No modifiques `PROJECT_CONTEXT.md`, `readme.md` ni `prompts.md`.
- No ejecutes commits, push, Pull Requests ni merges.
- No selecciones un MVP ni elimines capacidades de la visión global.
- No tomes decisiones de producto en mi nombre.

## Resultado esperado

Devuélveme:

1. Resumen breve de tu comprensión de CityFix.
2. Principales incertidumbres funcionales.
3. Entre cinco y ocho preguntas priorizadas, con alternativas y recomendaciones claramente identificadas.
4. Riesgos y supuestos que debamos vigilar.
5. Decisiones que pueden aplazarse.

Espera mis respuestas antes de redactar cualquier documento.
````

**Prompt 2:**

````text
# CityFix — Redacción del primer borrador del PRD

Actúa como Senior Product Manager y Product Engineer especializado en Spec-Driven Development.

Hemos aprobado las decisiones funcionales D01–D20 de CityFix y realizado su revisión de coherencia.

Ahora debes crear el primer borrador completo del Product Requirements Document (PRD).

## Fuentes

Lee y utiliza:

- `AGENTS.md` y las instrucciones aplicables.
- `PROJECT_CONTEXT.md` como visión global inicial.
- Las decisiones aprobadas D01–D20 proporcionadas anteriormente en esta conversación.
- `DISCOVERY_CONSOLIDACION.md`, si existe, como revisión de coherencia.
- `readme.md` y `prompts.md`, únicamente para conocer su estructura.

Si no tienes acceso a las decisiones originales D01–D20, detente y solicítamelas. No las reconstruyas únicamente a partir de un resumen.

## Objetivo

Crear `docs/PRD.md` como documento principal de requisitos de producto de CityFix.

Debe reflejar la visión completa del producto y las decisiones humanas aprobadas, sin reducir el alcance a un MVP ni confundir capacidades previstas con funcionalidades implementadas.

## Contenido

Utiliza la estructura propuesta durante la consolidación, adaptándola para evitar apartados redundantes:

1. Estado, propósito y fuentes del documento.
2. Visión, problema, objetivos e hipótesis.
3. Actores y roles.
4. Alcance funcional global.
5. Territorio, habilitación y validación geoespacial.
6. Ciclo de vida, responsabilidades, asignaciones y reapertura.
7. Visibilidad, privacidad, fotografías y moderación.
8. Duplicados y seguimiento.
9. Identidad y notificaciones.
10. Categorías y priorización.
11. Dashboard, administración, métricas y exportaciones.
12. IA opcional, credenciales centralizadas, presupuesto y auditoría.
13. Conservación de datos.
14. Requisitos no funcionales y restricciones.
15. Reglas de negocio y trazabilidad.
16. Supuestos, riesgos y cuestiones abiertas.

Adapta esta estructura si mejora la claridad, sin perder capacidades de `PROJECT_CONTEXT.md`.

## Reglas de redacción

- Identifica requisitos funcionales, requisitos no funcionales y reglas de negocio mediante IDs estables.
- Mantén trazabilidad con D01–D20 o con la sección correspondiente del contexto inicial.
- Distingue entre requisitos aprobados, capacidades previstas, hipótesis y cuestiones abiertas.
- Utiliza formulaciones verificables cuando existan decisiones suficientes.
- No inventes cifras, plazos, contratos API, estados adicionales ni reglas de autorización.
- No afirmes que existen ayuntamientos clientes, funcionalidades implementadas o integraciones operativas.
- Mantén la IA como capacidad opcional, con funcionamiento convencional independiente.

## Ambigüedades conocidas

Documenta explícitamente, sin decidir unilateralmente:

- Representación formal del rechazo administrativo frente al cierre.
- Estado y plazo de reapertura de avisos vinculados.
- Tratamiento definitivo de avisos territoriales que acaban perteneciendo a municipios no habilitados.
- Superficie exacta de consulta pública sin autenticación.
- Permisos sobre avisos sin municipio validado.
- Separación de funciones administrativas y de gestión.
- Precisión y privacidad de coordenadas publicadas.

Incluye únicamente otras cuestiones abiertas que tengan un impacto funcional real.

## Terminología de IA

Respeta la decisión aprobada:

Las credenciales de proveedores de IA se administran globalmente y el presupuesto es global compartido, sin cuotas municipales.

No describas el funcionamiento como BYOK por municipio o por usuario.

Utiliza una terminología precisa como «credenciales de proveedor configuradas centralmente» y señala que la terminología histórica de BYOK en el contexto inicial necesita actualización posterior.

## Documentación

- Crea únicamente `docs/PRD.md`.
- No crees un documento separado de decisiones D01–D20.
- No copies íntegramente `PROJECT_CONTEXT.md` ni `DISCOVERY_CONSOLIDACION.md`.
- No generes historias de usuario, tickets, modelos de datos ni contratos API todavía.
- No modifiques `PROJECT_CONTEXT.md`, `AGENTS.md`, `CLAUDE.md` ni `.claude/`.
- No actualices todavía `readme.md` ni `prompts.md`: los actualizaremos cuando revisemos el PRD.
- No hagas commits, push, PRs ni merges.

## Verificación

Después de crear el documento:

1. Comprueba que se reflejan correctamente las 20 decisiones aprobadas.
2. Comprueba que ninguna recomendación descartada aparece como requisito.
3. Verifica que no se han perdido capacidades de la visión original.
4. Identifica contradicciones, ambigüedades y puntos sin soporte.
5. Comprueba que los identificadores de requisitos son únicos.
6. Muestra un resumen de las secciones creadas y el estado Git.

No marques el PRD como aprobado: debe permanecer en estado «Borrador — pendiente de revisión».

Detente al terminar y espera mi revisión.
````

**Prompt 3:**

````text
# CityFix — Revisión adversarial del primer PRD

Quiero revisar el borrador `docs/PRD.md` antes de aprobarlo.

Utiliza el subagente `adversarial-reviewer` del repositorio para realizar una revisión crítica e independiente.

## Fuentes

- `docs/PRD.md`
- `PROJECT_CONTEXT.md`
- `AGENTS.md`
- Las instrucciones aplicables del repositorio

El PRD contiene las decisiones funcionales D01–D20 aprobadas durante el discovery.

## Objetivo

Identificar defectos reales de calidad, coherencia, trazabilidad y seguridad.

Prioriza:

1. Contradicciones entre requisitos.
2. Requisitos marcados como aprobados sin respaldo suficiente.
3. Ambigüedades que impiden verificar un comportamiento.
4. Errores de permisos por rol y ámbito municipal.
5. Incoherencias entre los siete estados operativos, el rechazo, la reapertura y la validación territorial.
6. Incoherencias entre duplicados, incidencia principal y avisos vinculados.
7. Riesgos de exposición de datos personales, imágenes y ubicaciones.
8. Referencias de trazabilidad incorrectas o inexistentes.
9. Capacidades de la visión global que se hayan perdido.
10. Redundancias que dificulten mantener el PRD.

Comprueba también si las cuestiones abiertas están correctamente diferenciadas de los requisitos aprobados.

## Criterios

- No inventes nuevos requisitos.
- No conviertas preferencias de diseño en defectos.
- No reabras decisiones explícitamente aprobadas por el responsable del producto.
- No consideres un defecto que un detalle técnico esté pendiente cuando pueda resolverse más adelante.
- No exijas definir un MVP ni una arquitectura técnica.
- No propongas nuevos documentos como solución predeterminada.

## Resultado

Presenta únicamente hallazgos con evidencia:

- Severidad: crítica, alta, media o baja.
- Identificador del requisito o sección afectada.
- Descripción del problema.
- Evidencia concreta en los documentos.
- Impacto.
- Corrección recomendada.

Separa los defectos comprobados de los riesgos hipotéticos.

Al finalizar, proporciona una valoración de si el PRD puede pasar a aprobación tras correcciones menores o requiere una revisión funcional mayor.

No modifiques archivos.

No ejecutes operaciones Git de escritura.

No generes informes adicionales.

Espera mi revisión.
````

---

## 2. Arquitectura del Sistema

### **2.1. Diagrama de arquitectura:**

**Prompt 1:**

**Prompt 2:**

**Prompt 3:**

### **2.2. Descripción de componentes principales:**

**Prompt 1:**

**Prompt 2:**

**Prompt 3:**

### **2.3. Descripción de alto nivel del proyecto y estructura de ficheros**

**Prompt 1:**

**Prompt 2:**

**Prompt 3:**

### **2.4. Infraestructura y despliegue**

**Prompt 1:**

**Prompt 2:**

**Prompt 3:**

### **2.5. Seguridad**

**Prompt 1:**

**Prompt 2:**

**Prompt 3:**

### **2.6. Tests**

**Prompt 1:**

**Prompt 2:**

**Prompt 3:**

---

### 3. Modelo de Datos

**Prompt 1:**

**Prompt 2:**

**Prompt 3:**

---

### 4. Especificación de la API

**Prompt 1:**

**Prompt 2:**

**Prompt 3:**

---

### 5. Historias de Usuario

**Prompt 1:**

````text
# CityFix — Definición de tres historias de usuario representativas

Actúa como Senior Product Owner y Product Engineer especializado en Spec-Driven Development (SDD), refinamiento de historias de usuario y criterios de aceptación verificables.

## 1. Objetivo

Definir y documentar tres historias de usuario representativas de CityFix, conectadas mediante un único flujo funcional:

1. Un ciudadano autenticado registra una incidencia urbana.
2. Un gestor municipal revisa, valida y asigna la incidencia.
3. Un operario asignado ejecuta la intervención, documenta el trabajo y propone la resolución.

Estas historias servirán como referencia para la documentación posterior de arquitectura, modelo de datos, contratos API y tickets.

No representan la totalidad del producto ni reducen la visión global a un MVP.

## 2. Fuentes obligatorias

Antes de redactar:

1. Inspecciona el estado real del repositorio.
2. Lee `AGENTS.md` y las instrucciones aplicables.
3. Lee `docs/PRD.md` completo.
4. Lee `readme.md`, especialmente la sección 5 y su estructura original.
5. Lee `prompts.md`, únicamente para conocer su estructura.
6. Consulta `PROJECT_CONTEXT.md` si necesitas complementar alguna capacidad prevista.

El PRD aprobado prevalece sobre propuestas anteriores del discovery.

No inventes decisiones funcionales ni supongas que existe código implementado.

## 3. Historias que debemos definir

### US-001 — Registrar una incidencia urbana

**Actor:** ciudadano autenticado.

**Objetivo:** comunicar un problema en un espacio público de un municipio habilitado y poder realizar su seguimiento.

Debe contemplar:

- Cuenta y sesión autenticada.
- Selección de comunidad autónoma, provincia y municipio.
- Municipio habilitado operativamente.
- Código postal opcional como ayuda de localización.
- Categoría y descripción de la incidencia.
- Ubicación exacta mediante GPS, búsqueda de dirección o marcador manual.
- Confirmación expresa de la ubicación.
- Validación geoespacial del punto respecto al municipio.
- Fotografías opcionales.
- Asociación del aviso al ciudadano autenticado.
- Registro inicial y seguimiento privado.
- Publicación pública independiente y sujeta a revisión posterior del gestor.

**Autenticación:**

La creación de incidencias exige una sesión válida, conforme a `RF-IDN-002` y `RF-INC-002`.

Un visitante sin sesión puede consultar incidencias públicas, pero no registrar avisos.

Cuando intenta iniciar el registro de una incidencia, la aplicación debe ofrecerle iniciar sesión o crear una cuenta.

Una vez autenticado, puede continuar el flujo.

El backend debe verificar la identidad antes de aceptar la creación, sin confiar únicamente en las restricciones de la interfaz.

El registro de cuentas, la verificación de correo y la recuperación de contraseña son dependencias funcionales independientes; no forman parte del alcance de esta historia.

**Escenarios mínimos a considerar:**

- Registro correcto por ciudadano autenticado.
- Intento de registro sin autenticación.
- Municipio no habilitado.
- Ubicación sin confirmar.
- Discrepancia geoespacial o ubicación territorialmente ambigua, respetando las decisiones aprobadas y las cuestiones abiertas del PRD.

### US-002 — Revisar, validar y asignar una incidencia

**Actor:** gestor municipal autorizado.

**Objetivo:** comprobar que una incidencia registrada procede y asignarla al responsable adecuado para su atención.

Debe contemplar:

- Autenticación y autorización por rol y ámbito municipal.
- Consulta de incidencias correspondientes a sus municipios autorizados.
- Revisión de la información y evidencias aportadas.
- Clasificación y corrección de categoría cuando corresponda.
- Priorización de la incidencia.
- Validación para su tramitación.
- Asignación a un operario o equipo autorizado.
- Conservación del historial de decisiones.
- Separación entre validación administrativa y publicación pública.
- Revisión del contenido antes de publicarlo y aprobación individual de fotografías cuando corresponda.

**Escenarios mínimos a considerar:**

- Validación y asignación correcta.
- Intento de actuación fuera del ámbito municipal autorizado.
- Incidencia con información insuficiente.
- Ausencia de operarios disponibles.
- Rechazo motivado, sin inventar la representación formal del estado terminal que sigue abierta en el PRD.

### US-003 — Ejecutar una intervención y proponer su resolución

**Actor:** operario municipal asignado.

**Objetivo:** realizar el trabajo asignado, registrar las actuaciones y comunicar que la intervención ha terminado.

Debe contemplar:

- Autenticación y autorización del operario.
- Acceso únicamente a las intervenciones que tiene asignadas y a los datos necesarios.
- Consulta de los detalles relevantes para ejecutar el trabajo.
- Inicio de la intervención.
- Registro de actuaciones.
- Incorporación de fotografías de trabajo cuando corresponda.
- Finalización del trabajo y propuesta de resolución.
- Conservación del historial.
- Separación entre propuesta de resolución y cierre administrativo.
- Validación posterior del gestor.
- Fotografías del operario internas por defecto, sin publicación automática.

**Escenarios mínimos a considerar:**

- Intervención correctamente ejecutada y resolución propuesta.
- Operario no asignado que intenta modificar una intervención.
- Registro de actuaciones durante el trabajo.
- Propuesta de resolución con información insuficiente.
- Aclaración de que el operario no puede cerrar administrativamente la incidencia.

## 4. Refinamiento SDD

Para cada historia:

1. Asigna un identificador estable (`US-001`, `US-002`, `US-003`), siempre que no exista un identificador previo incompatible.
2. Redacta la historia con el formato:

   Como [rol], quiero [capacidad], para [beneficio].

3. Define su alcance y sus precondiciones.
4. Identifica los requisitos del PRD que la respaldan.
5. Evalúa INVEST:
   - Independent.
   - Negotiable.
   - Valuable.
   - Estimable.
   - Small.
   - Testable.
6. Redacta entre tres y cinco criterios de aceptación por historia en formato Given/When/Then.
7. Incluye escenarios positivos, negativos y de autorización pertinentes.
8. Comprueba que los criterios describen comportamientos observables.
9. Señala las dependencias funcionales necesarias.
10. Identifica las cuestiones OPEN del PRD que condicionen realmente cada historia.

**Importante:** si alguna historia resulta demasiado amplia para ser implementada de manera independiente, señálalo en el análisis INVEST y propón cómo dividirla posteriormente en historias más pequeñas.

Mantén las tres historias representativas solicitadas en la documentación, sin crear todavía un backlog completo ni realizar esa división automáticamente.

## 5. Reglas de los criterios de aceptación

Los criterios deben:

- Ser verificables y comprensibles para producto y desarrollo.
- Utilizar Given/When/Then.
- Tener un resultado observable.
- Incluir autorización y restricciones municipales cuando corresponda.
- Respetar los estados y las decisiones aprobadas del PRD.
- Distinguir operaciones administrativas de publicación pública.
- No inventar campos obligatorios, plazos, reglas de prioridad o transiciones no aprobadas.

No introduzcas detalles de implementación en los criterios:

- Endpoints.
- Códigos HTTP.
- Tablas.
- Clases.
- Frameworks.
- Componentes UI concretos.

Puedes mencionar comprobaciones del servidor como una restricción de seguridad, pero sin diseñar todavía el contrato API.

Si una cuestión abierta impide formular un criterio verificable, identifica la dependencia y deja el escenario pendiente. No inventes una solución.

Los títulos de los escenarios Given/When/Then deben escribirse en inglés, como los identificadores y los nombres de tests. Las explicaciones funcionales pueden mantenerse en español.

## 6. Utilización del harness

Consulta la skill `.claude/skills/enrich-us/SKILL.md`.

Utiliza sus criterios INVEST y Given/When/Then como referencia metodológica.

Si la skill puede invocarse explícitamente sobre historias existentes, no supongas que ya existen ni inventes archivos de backlog.

No ejecutes el subagente `adversarial-reviewer` automáticamente en esta tarea; realizaremos una revisión separada después.

## 7. Documentación

Actualiza únicamente la sección 5 de `readme.md`, respetando exactamente la estructura original de la plantilla.

Incluye las tres historias representativas con:

- Identificador.
- Título.
- Historia de usuario.
- Alcance y precondiciones.
- Criterios Given/When/Then.
- Trazabilidad a requisitos del PRD.
- Dependencias y cuestiones abiertas relevantes.

Evita extender innecesariamente el README. Prioriza claridad, verificabilidad y trazabilidad.

No crees archivos adicionales de historias, backlog, INVEST o informes.

No modifiques todavía:

- `docs/PRD.md`.
- `prompts.md`.
- `PROJECT_CONTEXT.md`.
- Las instrucciones del harness.

## 8. Verificación

Al finalizar:

1. Comprueba que existen exactamente tres historias documentadas.
2. Verifica sus referencias al PRD.
3. Comprueba que US-001 exige autenticación y que una sesión no válida impide registrar.
4. Verifica que US-002 restringe las actuaciones al ámbito municipal autorizado.
5. Comprueba que US-003 distingue propuesta de resolución y cierre por el gestor.
6. Comprueba que las historias están conectadas funcionalmente.
7. Identifica únicamente las Open Questions realmente relevantes para estas historias.
8. Muestra un análisis INVEST resumido y señala si se necesitará dividir alguna historia al implementar.
9. Muestra el diff de `readme.md` y el estado Git.

No afirmes que se han ejecutado pruebas de aplicación.

## 9. Restricciones

- No inicialices proyectos Next.js, Flutter o NestJS.
- No generes código ni tests.
- No instales dependencias.
- No generes arquitectura ni diagramas.
- No diseñes entidades o contratos API.
- No crees tickets todavía.
- No inicialices OpenSpec.
- No generes un backlog exhaustivo.
- No hagas commits, push, PRs ni merges.

Detente después de actualizar y verificar la sección 5 de `readme.md`.

Espera mi revisión antes de continuar.
````

**Prompt 2:**

````text
# CityFix — Refinamiento de tres historias de usuario atómicas

Actúa como Senior Product Owner y Product Engineer especializado en Spec-Driven Development y refinamiento INVEST.

## Objetivo

Sustituir las tres historias representativas actuales de la sección 5 de `readme.md` por tres historias más pequeñas, independientes en la medida de lo posible, verificables y conectadas entre sí.

El PRD de CityFix ya está aprobado como base funcional y NO debe modificarse.

## Fuentes

Antes de editar:

1. Lee `AGENTS.md` y las instrucciones aplicables.
2. Lee `docs/PRD.md` completo.
3. Lee la sección 5 de `readme.md`.
4. Consulta la estructura original del README para conservarla.
5. Consulta `.claude/skills/enrich-us/SKILL.md` únicamente como referencia metodológica.

El PRD es la fuente de verdad.

No modifiques decisiones, requisitos, identificadores ni cuestiones abiertas.

## Historias definitivas para esta entrega

### US-001 — Registrar una incidencia básica

**Actor:** ciudadano autenticado.

**Historia:**

Como ciudadano autenticado, quiero registrar una incidencia urbana con categoría, descripción y ubicación confirmada en un municipio habilitado, para comunicar un problema y poder seguir su estado.

**Alcance:**

- Sesión autenticada obligatoria.
- Municipio habilitado.
- Selección territorial según las decisiones aprobadas.
- Categoría y descripción.
- Ubicación explícitamente confirmada.
- Validación geoespacial básica de pertenencia municipal clara.
- Registro del aviso asociado al ciudadano.
- Consulta privada del aviso registrado.

**Criterios a contemplar:**

- Registro correcto.
- Intento sin autenticación o con sesión caducada.
- Ubicación no confirmada.
- Municipio no habilitado.
- Ubicación claramente fuera del municipio seleccionado: se requiere confirmación de la corrección antes de registrar.

**Fuera de alcance de esta historia, sin eliminarlo del producto:**

- Registro e inicio de sesión como funcionalidades independientes.
- Fotografías.
- Validación territorial ambigua.
- Sugerencias y vinculación de duplicados.
- Reapertura.
- Publicación pública.

No permitas crear avisos que contradigan RN-TER-003. Los casos territoriales ambiguos quedan para una historia posterior, conforme al PRD.

### US-002 — Validar una incidencia

**Actor:** gestor municipal autorizado.

**Historia:**

Como gestor municipal autorizado, quiero validar una incidencia registrada de mi municipio tras revisarla, para permitir que avance a la fase de asignación.

**Alcance:**

- Gestor autenticado y autorizado para el municipio.
- Incidencia previamente registrada.
- Consulta de la información necesaria para revisarla.
- Validación administrativa.
- Registro de la decisión y trazabilidad.
- La validación no implica publicación pública.

**Criterios a contemplar:**

- Validación correcta de una incidencia registrada y revisada.
- Rechazo de la operación si el gestor no está autorizado para ese municipio.
- Incidencia ya validada: no aplicar dos veces la misma transición.
- La validación no publica automáticamente el aviso.

**Fuera de alcance:**

- Clasificación y priorización detallada.
- Rechazo administrativo motivado.
- Solicitudes de información adicional.
- Moderación y publicación pública.
- Asignación de operarios.

Si la validación requiere clasificación o priorización previas según el PRD, trátalas como precondiciones o dependencias, sin diseñar nuevas reglas.

No inventes una matriz completa de transiciones; OPEN-008 continúa abierta.

### US-003 — Asignar una incidencia validada

**Actor:** gestor municipal autorizado.

**Historia:**

Como gestor municipal autorizado, quiero asignar una incidencia validada a un operario autorizado de mi municipio, para que pueda encargarse de su atención.

**Alcance:**

- Gestor autenticado y autorizado.
- Incidencia validada.
- Operario disponible y autorizado en el ámbito municipal correspondiente.
- Asignación operativa.
- Registro del responsable asignado y trazabilidad.
- Estado de incidencia coherente con los siete estados principales aprobados.

**Criterios a contemplar:**

- Asignación correcta de una incidencia validada.
- Intento de asignación por un gestor sin permisos municipales.
- Intento de asignación a un operario fuera del ámbito autorizado.
- Ausencia de operarios disponibles: la incidencia permanece pendiente de asignación y no se rechaza.
- Una reasignación posterior debe conservar la trazabilidad, si se menciona como condición, pero no amplíes la historia para implementar el flujo de reasignación.

**Fuera de alcance:**

- Ejecución de la intervención.
- Fotografías de trabajo.
- Propuesta de resolución.
- Cierre administrativo.
- Reasignación como funcionalidad independiente.

No inventes reglas de disponibilidad o selección de operarios que no estén aprobadas.

## Refinamiento y criterios

Para cada historia:

1. Mantén los identificadores US-001, US-002 y US-003.
2. Redacta la historia en formato Como/Quiero/Para.
3. Define precondiciones, alcance y exclusiones.
4. Incluye entre tres y cinco criterios de aceptación Given/When/Then verificables.
5. Usa títulos de escenarios en inglés.
6. Identifica los requisitos del PRD que respaldan cada historia.
7. Evalúa INVEST y señala honestamente cualquier dependencia o incumplimiento.
8. Identifica únicamente las Open Questions relevantes.
9. Distingue las dependencias funcionales de las capacidades incluidas en la historia.

Evita introducir detalles de API, tablas, frameworks o implementación.

No conviertas hipótesis o cuestiones abiertas en decisiones aprobadas.

## Documentación

Modifica únicamente la sección 5 de `readme.md`.

Sustituye las tres historias anteriores por estas tres versiones más atómicas.

Conserva las secciones y estructura originales del README.

No dupliques requisitos extensos del PRD.

No crees archivos adicionales.

## Verificación final

Comprueba que:

- Hay exactamente tres historias representativas.
- US-001 exige autenticación y solo permite registrar en municipios habilitados.
- US-002 valida sin publicar ni asignar.
- US-003 asigna sin ejecutar la intervención.
- Las historias forman un flujo coherente.
- Todas las referencias a requisitos existen.
- Ninguna historia contradice el PRD.
- Las Open Questions permanecen abiertas.
- Los criterios son verificables y de alcance pequeño.

Muestra:

1. Resumen de las tres historias.
2. Tabla INVEST.
3. Cuestiones abiertas relevantes.
4. Diff de la sección 5.
5. Estado Git.

## Restricciones

No modifiques:

- `docs/PRD.md`
- `PROJECT_CONTEXT.md`
- `prompts.md`
- `AGENTS.md`
- `.claude/`

No generes arquitectura, código, tests, endpoints ni tickets.

No inicialices proyectos ni OpenSpec.

No hagas commit, push, PR ni merge.

Detente tras la revisión documental y espera mi validación.
````

**Prompt 3:**

````text
# CityFix — Refinamiento final de US-001, US-002 y US-003

Revisa la sección 5 de `readme.md` y contrástala con `docs/PRD.md`, que es la fuente de verdad.

Las tres historias de usuario ya están definidas y deben conservar sus identificadores, su alcance atómico y su conexión funcional.

## Objetivo

Corregir únicamente las afirmaciones que puedan interpretarse como decisiones ya aprobadas cuando todavía dependen de OPEN-008 y aclarar las dependencias territoriales.

## Cambios

### US-001 — Registrar incidencia básica

Conserva sus criterios de aceptación.

En las dependencias funcionales, distingue explícitamente:

- Catálogo oficial de municipios, con identificadores de referencia INE.
- Habilitación operativa propia de CityFix, gestionada por el administrador global.
- Datos geoespaciales de límites municipales, con IGN/CNIG como fuentes de referencia previstas.
- Validación del punto confirmado frente a la geometría municipal.
- Autenticación del ciudadano y catálogo de categorías.

Aclara que son capacidades necesarias para implementar la historia, pero no forman parte de su alcance funcional.

No decidas ahora el formato de importación, almacenamiento ni actualización de datos territoriales. Eso corresponde al diseño técnico.

### US-002 — Validar incidencia

Revisa el criterio `ManagerValidatesRegisteredIncident`.

El PRD aprueba siete estados principales, incluyendo «Registrada», «En revisión» y «Validada», pero no establece todavía su matriz exhaustiva de transiciones.

Reformula el criterio para que:

- El gestor autorizado pueda completar la validación administrativa de una incidencia que corresponda revisar.
- El resultado de una validación correcta sea «Validada».
- La decisión quede registrada con trazabilidad.
- No se afirme que existe una transición directa aprobada desde «Registrada».
- Se indique que los estados previos y las transiciones exactas siguen pendientes de OPEN-008.

No introduzcas una transición automática ni un estado adicional.

Conserva `AlreadyValidatedIncidentIsNotValidatedTwice` como comportamiento propuesto y pendiente de aprobación. Si su redacción actual parece normativa, aclárala.

### US-003 — Asignar incidencia validada

Conserva el objetivo principal de asignar una incidencia previamente validada.

Revisa `NonValidatedIncidentCannotBeAssigned` para dejar explícito que es un comportamiento propuesto, no una regla general ya aprobada para todas las transiciones.

No definas la matriz completa de transiciones ni añadas restricciones nuevas.

Conserva la cuestión pendiente sobre el significado operativo de «operario disponible», sin inventar reglas de disponibilidad.

## Verificación

Comprueba que:

1. Existen exactamente tres historias.
2. US-001 exige sesión autenticada, municipio habilitado y ubicación confirmada.
3. US-002 no da por aprobada la transición directa «Registrada → Validada».
4. US-003 no convierte en regla general una transición todavía pendiente de OPEN-008.
5. Las tres historias conservan su alcance acotado.
6. No se modifican los requisitos ni las decisiones del PRD.
7. Todas las referencias a identificadores del PRD existen.
8. No se introducen nuevas decisiones de producto.

## Restricciones

- Modifica únicamente la sección 5 de `readme.md`.
- No modifiques `docs/PRD.md`.
- No crees archivos adicionales.
- No generes arquitectura, modelo de datos, API, código ni tickets.
- No inicialices proyectos ni OpenSpec.
- No hagas commit, push, PR ni merge.

Muestra el diff de los cambios y una verificación breve.

Detente después de aplicar los ajustes.
````

---

### 6. Tickets de Trabajo

**Prompt 1:**

**Prompt 2:**

**Prompt 3:**

---

### 7. Pull Requests

**Prompt 1:**

**Prompt 2:**

**Prompt 3:**
