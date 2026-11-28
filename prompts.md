Este archivo conserva los prompts principales utilizados durante la elaboración documental de CityFix, transcritos tal como se enviaron y como máximo tres por apartado. No recoge necesariamente todas las conversaciones. Un prompt es la instrucción enviada, no una prueba de que su resultado sea correcto: el estado real de cada artefacto figura en `readme.md` y en `docs/PRD.md`.

## Metodología y uso de IA

**Herramienta y configuración** (declaradas por el autor): La herramienta de IA utilizada para ejecutar las tareas documentadas sobre el repositorio fue Claude Code, modelo Claude Sonnet 5.5, nivel de razonamiento Medium effort.

- Claude Code se utilizó como asistente para elaborar, revisar y corregir la documentación del proyecto. Los prompts principales están transcritos en este archivo.
- El contexto del repositorio se proporcionó mediante `AGENTS.md`, `CLAUDE.md`, las reglas de `.claude/rules/` y la documentación de requisitos (`PROJECT_CONTEXT.md` y `docs/PRD.md`).
- **Subagentes y skills:** consta la ejecución real de un subagente de revisión adversarial (`adversarial-reviewer`) sobre el borrador del PRD y de un subagente de lectura web (`web-fetch`) para consultar documentación y páginas públicas de GitHub. No consta la ejecución de ninguna skill.
- Las decisiones D01–D20, el refinamiento de las historias y la aprobación de las propuestas técnicas estuvieron sujetos a supervisión humana.
- Los commits, push, Pull Requests y merges fueron realizados manualmente por el autor.
- No se han implementado todavía aplicaciones ni se han ejecutado pruebas funcionales.

**Cobertura del ciclo de vida**

| Fase | Estado | Detalle |
|---|---|---|
| Análisis | Realizado con asistencia de IA | Discovery y PRD |
| Diseño | Realizado con asistencia de IA | Arquitectura, modelo de datos y contrato API (propuestas documentadas) |
| Implementación | Planificada | Claude Code se utilizará para asistir en la implementación de los tickets documentados |
| Pruebas | Planificadas | Claude Code se utilizará para generar y revisar pruebas cuando exista código |
| Despliegue | No realizado | — |
| Mantenimiento | No realizado | — |

La implementación y las pruebas son trabajo futuro: ningún resultado de esas fases consta en este archivo.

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

````text
# CityFix — Diseño de arquitectura del sistema (README 2.1 y 2.2)

Actúa como Senior Software Architect especializado en sistemas full-stack, arquitectura hexagonal pragmática, monolitos modulares, aplicaciones móviles y plataformas multimunicipio.

## 1. Objetivo

Definir y documentar la arquitectura propuesta de CityFix, completando exclusivamente:

- `readme.md` — 2.1. Diagrama de arquitectura.
- `readme.md` — 2.2. Descripción de componentes principales.

La arquitectura debe cubrir el producto completo a alto nivel, pero concretar especialmente las responsabilidades y comunicaciones necesarias para:

- US-001: registrar una incidencia básica.
- US-002: validar una incidencia.
- US-003: asignar una incidencia validada.

La arquitectura debe ser realista para un proyecto desarrollado progresivamente por una sola persona, sin renunciar a la visión global del producto.

## 2. Fuentes obligatorias

Antes de proponer decisiones:

1. Inspecciona el estado real del repositorio y su estructura.
2. Lee `AGENTS.md`, `CLAUDE.md` y las reglas aplicables de `.claude/rules/`.
3. Lee `docs/PRD.md` completo, especialmente los requisitos territoriales, autorización, estados, privacidad e IA.
4. Lee `PROJECT_CONTEXT.md`.
5. Lee las historias US-001, US-002 y US-003 de `readme.md`.
6. Revisa las instrucciones existentes de los apartados 2.1 y 2.2.

El PRD aprobado es la fuente de verdad funcional.

Distingue decisiones aprobadas de producto, preferencias tecnológicas y propuestas nuevas de arquitectura.

No conviertas cuestiones abiertas del PRD en decisiones funcionales sin aprobación.

## 3. Orientación arquitectónica

Parte de las preferencias tecnológicas actuales y evalúa su coherencia:

- Monorepo para organizar aplicaciones y componentes compartidos.
- Flutter para una aplicación móvil única con experiencias de ciudadano y operario.
- Next.js, TypeScript y shadcn/ui para el dashboard web de gestores y administradores.
- NestJS para una API backend central.
- Monolito modular con arquitectura hexagonal pragmática.
- PostgreSQL con PostGIS para información relacional y geoespacial.
- Prisma como ORM, considerando explícitamente cómo resolver las operaciones espaciales de PostGIS.
- Supabase Auth para autenticación.
- Supabase Storage para archivos e imágenes.
- Mapbox para mapas y selección de ubicaciones.
- Socket.IO para actualizaciones en tiempo real.
- Anthropic API y OpenRouter como proveedores de IA opcionales.

No des por implementada ninguna tecnología.

Si detectas una incompatibilidad o un riesgo relevante, explícalo y propone una solución razonable sin introducir complejidad innecesaria.

No propongas microservicios, Kubernetes, Kafka, CQRS o event sourcing salvo que exista una necesidad justificada por los requisitos.

## 4. Arquitectura global — apartado 2.1

Incluye un diagrama Mermaid de componentes que muestre claramente:

- App móvil Flutter.
- Dashboard web Next.js.
- Backend NestJS.
- PostgreSQL/PostGIS.
- Supabase Auth.
- Supabase Storage.
- Mapbox.
- Canal de tiempo real.
- Integración opcional con proveedores de IA.
- Procedencia de datos territoriales oficiales INE e IGN/CNIG.

Representa los flujos de comunicación importantes sin dibujar conexiones innecesarias.

Justifica:

- Por qué un monolito modular es adecuado para CityFix.
- Cómo se aplicaría la arquitectura hexagonal de forma pragmática.
- Qué responsabilidades se centralizan en el backend.
- Cómo se evita duplicar reglas de negocio entre Flutter y Next.js.
- Cómo se mantiene el aislamiento de datos por ámbito municipal.
- Qué ventajas aporta la arquitectura.
- Qué sacrificios, limitaciones y riesgos implica.

La propuesta debe ser coherente con las necesidades actuales de un único desarrollador y con la posible evolución futura.

No afirmes que existe una arquitectura implementada.

## 5. Componentes principales — apartado 2.2

Describe brevemente las responsabilidades y límites de los siguientes componentes:

### Flutter

- Experiencia ciudadana y operativa según rol.
- Autenticación e interacción con el backend.
- Selección y confirmación de ubicaciones.
- Consulta y seguimiento de incidencias.
- Ejecución de intervenciones por operarios como capacidad futura.

### Next.js

- Dashboard municipal.
- Revisión, validación, clasificación, priorización y asignación.
- Administración municipal y global según permisos.
- Visualización de mapas, datos y métricas.

### NestJS

Propón módulos funcionales coherentes con el PRD, sin diseñar todavía clases ni estructura física de carpetas.

Considera:

- Identidad y autorización.
- Territorio y habilitación municipal.
- Incidencias y ciclo de vida.
- Categorías.
- Asignaciones.
- Fotografías y moderación.
- Duplicados.
- Notificaciones.
- Administración.
- IA opcional y auditoría.

Explica brevemente:

- Separación entre dominio, casos de uso y adaptadores de infraestructura.
- Autorización obligatoria en servidor.
- Validación de pertenencia territorial.
- Auditoría de actuaciones.
- Separación entre tramitación administrativa y publicación pública.

### PostgreSQL/PostGIS

Explica el papel de:

- Catálogo territorial y geometrías municipales.
- Habilitación operativa.
- Ámbitos y roles municipales.
- Incidencias.
- Asignaciones.
- Historial y auditoría.

No definas todavía tablas ni columnas: eso corresponde al modelo de datos posterior.

### Integraciones externas

Distingue sus responsabilidades:

- Supabase Auth.
- Supabase Storage.
- Mapbox.
- Fuentes oficiales INE e IGN/CNIG.
- Socket.IO.
- Proveedores de IA opcionales.

Aclara que Mapbox ayuda con la experiencia cartográfica, pero no sustituye la validación territorial de autoridad en el backend.

Las fuentes territoriales deben permitir validar municipios y geometrías, incluidos enclaves y territorios discontinuos.

No presupongas que las fuentes de datos ya se han importado ni validado.

## 6. Restricciones funcionales obligatorias

La arquitectura debe respetar:

- Solo municipios habilitados admiten nuevos avisos.
- El ciudadano necesita autenticación para crear incidencias.
- La consulta de incidencias publicadas puede ser anónima.
- Los permisos dependen del usuario, rol, municipio y operación.
- Los administradores globales y municipales tienen alcances distintos.
- La ubicación requiere confirmación expresa.
- El backend valida la pertenencia geográfica.
- El ciclo de vida tiene siete estados principales aprobados.
- Las transiciones no aprobadas siguen pendientes de OPEN-008.
- La publicación pública es independiente de la tramitación.
- Las fotografías originales están protegidas.
- La IA es opcional, asistiva y nunca ejecuta decisiones oficiales.
- Las credenciales de IA se administran centralmente.
- Existe un presupuesto global compartido de IA.
- La indisponibilidad de IA no bloquea el funcionamiento convencional.

No resuelvas las cuestiones OPEN del PRD en esta tarea.

## 7. Calidad documental

El resultado debe ser:

- Profesional y entendible.
- Conciso, sin sobreingeniería.
- Coherente con las historias existentes.
- Justificado mediante requisitos reales.
- Explícito sobre qué está aprobado, propuesto o pendiente.
- Fácil de convertir posteriormente en modelo de datos, OpenAPI y tickets.

Evita duplicar extensamente el PRD.

No introduzcas servicios de infraestructura adicionales si no existe una necesidad clara.

## 8. Edición permitida

Modifica exclusivamente los apartados 2.1 y 2.2 de `readme.md`.

Conserva la estructura original de la plantilla y todas las demás secciones.

No crees archivos de arquitectura adicionales ni ADRs en esta fase.

No modifiques:

- `docs/PRD.md`
- `PROJECT_CONTEXT.md`
- `prompts.md`
- `AGENTS.md`
- `.claude/`

## 9. Verificación

Al terminar:

1. Comprueba que el diagrama Mermaid es sintácticamente válido.
2. Verifica que las responsabilidades están bien separadas.
3. Comprueba la trazabilidad conceptual con US-001, US-002 y US-003.
4. Confirma que la validación territorial y la autorización recaen en el backend.
5. Verifica que el sistema no depende obligatoriamente de IA.
6. Identifica riesgos técnicos relevantes que todavía no estén resueltos.
7. Comprueba que no se presentan propuestas como implementaciones.
8. Muestra el diff de los apartados 2.1 y 2.2 y el estado Git.

No afirmes haber ejecutado validadores que realmente no hayas utilizado.

## 10. Restricciones finales

- No generes código ni tests.
- No inicialices proyectos Flutter, Next.js o NestJS.
- No instales dependencias.
- No diseñes el modelo físico de datos.
- No generes contratos OpenAPI.
- No redactes tickets.
- No inicialices OpenSpec.
- No hagas commits, push, Pull Requests ni merges.

Detente después de actualizar los apartados 2.1 y 2.2 y espera mi revisión.
````

### **2.2. Descripción de componentes principales:**

**Prompt 1:**

*Véase el Prompt 1 de 2.1: un único prompt cubrió los apartados 2.1 y 2.2.*

### **2.3. Descripción de alto nivel del proyecto y estructura de ficheros**

**Prompt 1:**

````text
# CityFix — Completar documentación de arquitectura (README 2.3–2.6)

Actúa como Senior Software Architect especializado en Clean Architecture, arquitectura hexagonal, monolitos modulares, NestJS, Next.js, Flutter y PostgreSQL/PostGIS.

## 1. Objetivo

Completar exclusivamente los apartados pendientes de arquitectura de `readme.md`:

- 2.3. Descripción de alto nivel del proyecto y estructura de ficheros.
- 2.4. Infraestructura y despliegue.
- 2.5. Seguridad.
- 2.6. Tests.

Los apartados 2.1 y 2.2 ya contienen la propuesta arquitectónica de CityFix. Debes mantener su coherencia y no rediseñarlos.

El objetivo es documentar una arquitectura global viable para una persona desarrolladora, preparada para evolucionar mediante SDD, sin sobreingeniería.

No hay aplicaciones ni infraestructura implementadas.

## 2. Fuentes obligatorias

Antes de modificar:

1. Inspecciona la rama actual, el estado Git y la estructura real del repositorio.
2. Lee `AGENTS.md`, `CLAUDE.md` y las reglas aplicables de `.claude/rules/`.
3. Lee `docs/PRD.md` completo.
4. Lee `PROJECT_CONTEXT.md`.
5. Lee `readme.md`, especialmente:
   - 2.1. Diagrama de arquitectura.
   - 2.2. Componentes principales.
   - 2.3–2.6. Apartados pendientes.
   - 5. Historias US-001, US-002 y US-003.

El PRD aprobado es la fuente de verdad funcional.

Distingue entre:

- Requisitos funcionales aprobados.
- Preferencias tecnológicas.
- Propuestas de arquitectura pendientes de aprobación.
- Cuestiones abiertas del PRD.

No conviertas cuestiones abiertas en decisiones aprobadas.

## 3. Principios arquitectónicos obligatorios

La documentación debe conservar la orientación tecnológica actual.

### Backend: NestJS

Utiliza como propuesta:

- NestJS con TypeScript.
- Backend monolítico modular.
- Clean Architecture aplicada de manera pragmática.
- Arquitectura hexagonal mediante puertos y adaptadores donde aporten valor.
- Separación entre dominio, aplicación e infraestructura.
- Dependencias dirigidas hacia el dominio.
- PostgreSQL con PostGIS.
- Prisma para persistencia relacional.
- SQL espacial encapsulado en adaptadores específicos.
- API REST documentada posteriormente mediante OpenAPI.
- Socket.IO para actualizaciones en tiempo real.

Clean Architecture y arquitectura hexagonal deben presentarse como enfoques complementarios:

- Clean Architecture define separación de responsabilidades y dirección de dependencias.
- La arquitectura hexagonal facilita desacoplar el dominio de los adaptadores externos.
- El monolito modular establece la organización y los límites funcionales del backend.

No introduzcas interfaces, repositorios genéricos, capas o abstracciones sin una responsabilidad clara.

No propongas microservicios, CQRS, event sourcing, Kubernetes ni colas externas sin una necesidad justificada.

### Dashboard web: Next.js

Conserva:

- Next.js.
- React.
- TypeScript.
- Tailwind CSS.
- shadcn/ui.

Propón una organización sencilla por funcionalidades, separando:

- Presentación y componentes visuales.
- Estado e interacción de la interfaz.
- Acceso a la API del backend.
- Tipos y contratos utilizados por el cliente.

No implementes Clean Architecture completa en el frontend por obligación ni crees capas artificiales.

El dashboard no debe duplicar las reglas oficiales de autorización, transiciones o validación territorial del backend.

### App móvil: Flutter

Conserva:

- Flutter y Dart.
- Una única aplicación móvil.
- Experiencias diferenciadas para ciudadano y operario según sus roles.

Propón una separación pragmática entre:

- Presentación.
- Lógica de aplicación o gestión de estado.
- Acceso a servicios externos y API.

No impongas una arquitectura de carpetas excesivamente compleja.

La app no puede decidir permisos municipales ni sustituir la validación territorial del backend.

### Persistencia e integraciones

Mantén las preferencias actuales:

- PostgreSQL y PostGIS.
- Prisma.
- Supabase Auth.
- Supabase Storage.
- Mapbox.
- Socket.IO.
- Fuentes territoriales INE e IGN/CNIG.
- Anthropic API y OpenRouter como proveedores opcionales de IA.

Las credenciales de IA son centralizadas y el presupuesto es global compartido.

CityFix debe funcionar íntegramente sin IA.

No afirmes que una integración ya está contratada, configurada o implementada.

## 4. Apartado 2.3 — Estructura de ficheros

Documenta una propuesta de monorepo sencilla y coherente con 2.1 y 2.2.

Incluye:

- Aplicación Flutter.
- Dashboard Next.js.
- API NestJS.
- Espacios de contratos compartidos cuando exista una necesidad real.
- Documentación.
- Configuración e infraestructura, cuando corresponda.

Presenta un árbol de carpetas compacto.

Para NestJS, muestra conceptualmente cómo organizar un módulo funcional siguiendo Clean Architecture y arquitectura hexagonal pragmática:

- `domain`.
- `application`.
- `infrastructure`.

Incluye adaptadores de entrada y salida únicamente donde corresponda.

No es necesario repetir todas las carpetas para los doce módulos funcionales previstos.

Para Next.js, refleja una organización compatible con App Router, funcionalidades y componentes shadcn/ui.

Para Flutter, utiliza una estructura por funcionalidades con separación sencilla de responsabilidades.

Distingue claramente:

- Estructura que existe realmente en el repositorio.
- Estructura propuesta para cuando se inicialicen los proyectos.

No crees directorios ni archivos.

No presentes la estructura futura como si estuviera implementada.

## 5. Apartado 2.4 — Infraestructura y despliegue

Documenta una propuesta de infraestructura razonable para desarrollar CityFix progresivamente.

Debe incluir:

### Desarrollo local

- Ejecución local prevista de Flutter, Next.js y NestJS.
- PostgreSQL con extensión PostGIS.
- Gestión de migraciones mediante Prisma y SQL espacial cuando corresponda.
- Variables de entorno y configuración por aplicación.
- Datos de desarrollo y pruebas aislados de los reales.

### Datos territoriales

Describe conceptualmente:

- Obtención del catálogo oficial de municipios.
- Obtención de geometrías de límites municipales.
- Importación controlada a PostgreSQL/PostGIS.
- Correspondencia mediante identificadores oficiales.
- Comprobaciones de geometrías, sistemas de referencia y pertenencia territorial.
- Procedencia y actualización de las fuentes.

INE e IGN/CNIG son las fuentes de referencia previstas.

No inventes formatos definitivos, fechas de actualización ni resultados de validación que todavía no existan.

La pertenencia municipal debe determinarla el backend con PostGIS, no Mapbox.

### Despliegue futuro

Explica de forma conceptual:

- Despliegue del dashboard Next.js.
- Despliegue del backend NestJS.
- Base de datos PostgreSQL/PostGIS.
- Integración con Supabase Auth y Storage.
- Publicación de la aplicación Flutter.
- Migraciones y configuración por entorno.
- Secretos y credenciales.
- Supervisión y registros.

No elijas definitivamente un proveedor de hosting sin justificarlo.

No inventes despliegues, dominios, URLs, pipelines CI/CD ni servicios contratados.

Si incluyes un diagrama Mermaid, que sea breve y aporte información distinta al de 2.1.

## 6. Apartado 2.5 — Seguridad

Documenta los controles de seguridad previstos, respetando el PRD y las reglas del repositorio.

Incluye:

### Identidad y sesiones

- Autenticación mediante Supabase Auth como tecnología prevista.
- Verificación de tokens en NestJS.
- Separación entre identidad autenticada y autorización funcional.
- Protección de sesiones y secretos.

### Autorización municipal

- Evaluación por usuario, rol, municipio y operación.
- Usuarios con distintos roles en distintos municipios.
- Separación entre administradores globales y municipales.
- Autorización obligatoria en servidor.
- Filtrado de consultas por ámbito municipal.
- Protección frente a acceso a recursos de otros municipios.

No definas todavía la matriz exhaustiva de permisos: OPEN-008 sigue abierta.

### Incidencias y territorio

- Validación de municipios habilitados.
- Validación de la ubicación confirmada frente a geometrías oficiales.
- Protección de transiciones de estado.
- Registro de cambios y auditoría.

No resuelvas la matriz completa de transiciones pendiente.

### Privacidad y almacenamiento

- Separación entre información pública, privada del autor e interna municipal.
- Fotografías originales protegidas.
- Versiones publicables moderadas y sin EXIF.
- Control de acceso a archivos y URLs firmadas.
- Prevención de exposición de datos mediante API, notificaciones y tiempo real.

### Seguridad de integraciones

- Credenciales protegidas.
- Gestión centralizada de proveedores de IA.
- Minimización de datos enviados a IA.
- Presupuesto global compartido.
- Validación de entradas y gestión segura de errores.
- Protección de canales en tiempo real.

Distingue expresamente los controles diseñados de los implementados.

Actualmente no existe implementación ni auditoría de seguridad.

## 7. Apartado 2.6 — Tests

Documenta una estrategia de pruebas prevista.

Organízala de forma breve y práctica:

### Pruebas unitarias

- Reglas de negocio del dominio.
- Validaciones de habilitación municipal.
- Condiciones de autorización.
- Reglas del ciclo de vida cuando estén aprobadas.

### Pruebas de integración

- Persistencia con PostgreSQL.
- Consultas espaciales PostGIS.
- Relación entre usuarios, municipios y roles.
- Transacciones de cambio de estado e historial.
- Adaptadores de servicios externos cuando corresponda.

### Pruebas de API y seguridad

- Autenticación obligatoria.
- Acceso denegado entre municipios.
- Validación territorial.
- Validación y asignación de incidencias.
- Protección de campos internos.
- Contratos OpenAPI.

### Pruebas funcionales

Incluye casos representativos de:

- US-001 — Registrar incidencia.
- US-002 — Validar incidencia.
- US-003 — Asignar incidencia.

Menciona escenarios positivos y negativos.

No escribas código de tests.

No afirmes que se han ejecutado pruebas de aplicación.

Indica explícitamente que la estrategia es propuesta y que no existen resultados de pruebas todavía.

## 8. Coherencia y revisión

Al finalizar, verifica:

1. Que 2.3–2.6 son coherentes con la arquitectura propuesta en 2.1 y 2.2.
2. Que Clean Architecture, arquitectura hexagonal y monolito modular se presentan de manera compatible.
3. Que el dashboard incluye Next.js, TypeScript, Tailwind y shadcn/ui.
4. Que Flutter mantiene una aplicación única para ciudadano y operario.
5. Que el backend centraliza autorización, territorio y transiciones.
6. Que PostgreSQL/PostGIS es la autoridad de pertenencia territorial.
7. Que las decisiones abiertas del PRD siguen abiertas.
8. Que la IA no es una dependencia obligatoria.
9. Que las tecnologías previstas no se presentan como implementadas.
10. Que no se ha introducido infraestructura innecesaria.
11. Que las historias US-001, US-002 y US-003 siguen siendo coherentes con la arquitectura.

Comprueba también si el Mermaid de 2.1 puede visualizarse con los medios ya disponibles, sin instalar herramientas ni modificar dependencias. Si no puedes comprobarlo, indícalo sin afirmar que está validado.

No modifiques los apartados 2.1 y 2.2 salvo que detectes una contradicción objetiva. En ese caso, informa del problema en lugar de cambiar su contenido automáticamente.

## 9. Edición permitida

Modifica exclusivamente los apartados 2.3, 2.4, 2.5 y 2.6 de `readme.md`.

Respeta la estructura y los encabezados originales.

No modifiques:

- `docs/PRD.md`.
- `PROJECT_CONTEXT.md`.
- `prompts.md`.
- `AGENTS.md`.
- `CLAUDE.md`.
- `.claude/`.
- Las historias de usuario.
- Los apartados 2.1 y 2.2.

No crees documentos de arquitectura adicionales ni ADRs.

## 10. Restricciones finales

- No generes código ni tests.
- No inicialices Flutter, Next.js ni NestJS.
- No crees carpetas o archivos.
- No instales dependencias.
- No diseñes todavía el modelo físico de datos.
- No generes contratos OpenAPI.
- No redactes tickets.
- No inicialices OpenSpec.
- No organices todavía el backlog por épicas.
- No hagas commits, push, Pull Requests ni merges.

## 11. Entrega del resultado

Devuélveme:

1. Resumen de los apartados completados.
2. Estructura propuesta del monorepo.
3. Principales medidas de seguridad y pruebas previstas.
4. Decisiones técnicas que requieren mi aprobación.
5. Riesgos y cuestiones abiertas relevantes.
6. Comprobaciones realizadas y sus limitaciones.
7. Diff de `readme.md` y estado Git.

Detente después de aplicar los cambios. Espera mi revisión antes de continuar.
````

### **2.4. Infraestructura y despliegue**

**Prompt 1:**

*Véase el Prompt 1 de 2.3: un único prompt cubrió los apartados 2.3 a 2.6.*

### **2.5. Seguridad**

**Prompt 1:**

*Véase el Prompt 1 de 2.3: un único prompt cubrió los apartados 2.3 a 2.6.*

### **2.6. Tests**

**Prompt 1:**

*Véase el Prompt 1 de 2.3: un único prompt cubrió los apartados 2.3 a 2.6.*

---

### 3. Modelo de Datos

**Prompt 1:**

````text
# CityFix — Modelo de datos PostgreSQL/PostGIS

Actúa como Senior Database Architect especializado en PostgreSQL, PostGIS, modelado relacional, sistemas multimunicipio y arquitectura modular.

## 1. Objetivo

Completar exclusivamente la sección 3 de `readme.md`:

- 3.1. Diagrama del modelo de datos.
- 3.2. Descripción de entidades principales.

Diseña un modelo lógico propuesto para CityFix, coherente con el PRD aprobado, la arquitectura documentada y las tres historias representativas.

El modelo debe contemplar el producto completo a alto nivel, pero detallar especialmente las entidades necesarias para:

- US-001 — Registrar incidencia básica.
- US-002 — Validar incidencia.
- US-003 — Asignar incidencia validada.

No se requiere diseñar todo el producto con el mismo nivel de detalle.

## 2. Fuentes obligatorias

Antes de trabajar:

1. Comprueba la rama y el estado Git.
2. Lee `AGENTS.md`, `CLAUDE.md` y las reglas aplicables.
3. Lee `docs/PRD.md` completo.
4. Lee `PROJECT_CONTEXT.md`.
5. Lee `readme.md`, especialmente las secciones 2, 3 y 5.

El PRD es la fuente de verdad funcional.

Distingue entre requisitos aprobados, preferencias técnicas, propuestas de modelado y cuestiones abiertas.

No modifiques las decisiones D01–D20 ni resuelvas unilateralmente cuestiones OPEN.

## 3. Modelo territorial

Propón una representación relacional para:

- Comunidades autónomas.
- Provincias.
- Municipios con identificador oficial.
- Geometrías municipales procedentes de fuentes oficiales.
- Procedencia y versión de los datos territoriales.
- Habilitación operativa del municipio, independiente de su pertenencia al catálogo.

Considera que un municipio puede tener enclaves y territorios discontinuos.

Evalúa el uso de `MULTIPOLYGON` con SRID adecuado y de índices espaciales GiST.

La validación de pertenencia debe ejecutarse en PostgreSQL/PostGIS desde el backend.

No confundas:

1. Existencia oficial del municipio.
2. Pertenencia geográfica del punto.
3. Habilitación operativa en CityFix.

No presupongas que el catálogo o las geometrías ya han sido descargados, importados o validados.

## 4. Identidad y roles municipales

Propón entidades para:

- Usuarios internos de CityFix vinculados a un identificador de Supabase Auth.
- Roles funcionales.
- Asociaciones entre usuarios, roles y municipios.
- Alcance global y municipal de la autorización.

Debe ser posible que:

- Un usuario tenga varios municipios.
- Un usuario tenga roles distintos en municipios diferentes.
- El administrador global tenga permisos de plataforma.
- Los administradores municipales estén restringidos a su ámbito.

No copies contraseñas ni datos de autenticación gestionados por Supabase Auth.

Distingue las relaciones persistidas de las políticas de autorización que pertenecerán al dominio.

No inventes una matriz completa de permisos.

## 5. Incidencias y categorías

Propón entidades para representar:

- Incidencia y autor.
- Municipio validado.
- Ubicación confirmada.
- Categoría.
- Estado operativo.
- Condición de publicación pública independiente del estado operativo.
- Fecha de creación y actualización.
- Historial de cambios y decisiones.

El modelo debe respetar los siete estados principales aprobados:

- Registrada.
- En revisión.
- Validada.
- Asignada.
- En curso.
- Resuelta.
- Cerrada.

No inventes estados terminales adicionales ni decidas la representación formal del rechazo, reapertura o validación territorial ambigua.

Si una entidad necesita representar una condición cuyo diseño funcional sigue abierto, señálalo como pendiente y propone una solución provisional únicamente cuando resulte necesaria para explicar el modelo.

Considera también la configuración municipal de categorías y la preservación de clasificaciones históricas.

## 6. Asignaciones e historial

Propón una representación que permita:

- Asignar una incidencia a un operario autorizado.
- Conocer al responsable actual.
- Conservar el historial de asignaciones y reasignaciones.
- Registrar qué gestor decidió cada asignación.
- Registrar fechas y actuaciones.
- Mantener coherencia entre cambios de estado, asignaciones y auditoría.

Evalúa cómo evitar inconsistencias y duplicaciones de información.

No presupongas reglas de disponibilidad de operarios que todavía no están definidas.

## 7. Capacidades globales futuras

Contempla las relaciones principales necesarias para:

- Fotografías originales y versiones publicables.
- Moderación y visibilidad de contenidos.
- Duplicados y vínculos entre incidencias.
- Solicitudes de reapertura y desvinculación.
- Notificaciones y preferencias de canales.
- Auditoría.
- IA opcional y su consumo.

Estas capacidades forman parte de la visión global, pero no requieren el mismo nivel de detalle que el flujo US-001–US-003.

Evita crear tablas especulativas para reglas funcionales todavía abiertas.

Si alguna capacidad necesita más decisiones antes de poder modelarse correctamente, documenta esa dependencia.

## 8. Apartado 3.1 — Diagrama Mermaid

Elabora un diagrama `erDiagram` que muestre:

- Entidades principales.
- Relaciones y cardinalidades.
- Claves primarias.
- Claves foráneas principales.

Prioriza la legibilidad.

Si el modelo completo resulta demasiado grande para un único diagrama, muestra el núcleo relacional de las tres historias e identifica en texto las extensiones futuras.

No generes diagramas duplicados ni documentos adicionales.

Comprueba la sintaxis Mermaid con los medios disponibles, sin instalar herramientas. Si no puedes validarla, indícalo expresamente.

## 9. Apartado 3.2 — Descripción de entidades

Documenta las entidades principales con suficiente detalle para la primera entrega:

- Nombre y propósito.
- Atributos relevantes.
- Tipos PostgreSQL/PostGIS propuestos.
- PK y FK.
- Cardinalidades.
- Restricciones `NOT NULL`, `UNIQUE` y otras necesarias.
- Índices relevantes.
- Consideraciones de integridad, privacidad y aislamiento municipal.

No inventes requisitos funcionales para justificar estructuras técnicas.

Evita un catálogo excesivo de columnas de funcionalidades que todavía no están refinadas.

## 10. Coherencia técnica

Comprueba que el diseño:

1. Es compatible con PostgreSQL/PostGIS.
2. Es compatible con la arquitectura NestJS y Clean Architecture propuesta.
3. Considera las limitaciones de Prisma con tipos y operaciones espaciales.
4. Permite autorización multimunicipio.
5. Permite registrar incidencias únicamente en municipios habilitados.
6. Separa ubicación, municipio y habilitación.
7. Conserva la trazabilidad de validaciones y asignaciones.
8. Distingue publicación pública de estado operativo.
9. No depende de IA.
10. No contradice las historias US-001, US-002 y US-003.

No des por decidido cómo se resuelven OPEN-002, OPEN-005, OPEN-008, OPEN-016 u otras cuestiones abiertas.

## 11. Restricciones

Modifica exclusivamente los apartados 3.1 y 3.2 de `readme.md`.

No modifiques:

- `docs/PRD.md`.
- `PROJECT_CONTEXT.md`.
- `prompts.md`.
- La sección 2 de arquitectura.
- La sección 5 de historias.
- Las instrucciones del repositorio.

No crees archivos adicionales, esquemas Prisma, migraciones ni scripts SQL.

No inicialices aplicaciones ni bases de datos.

No instales dependencias ni inicialices OpenSpec.

No generes contratos API ni tickets.

No hagas commits, push, Pull Requests ni merges.

## 12. Resultado esperado

Devuélveme:

1. Resumen del modelo diseñado.
2. Entidades principales y relaciones.
3. Decisiones técnicas propuestas que requieren aprobación.
4. Cuestiones abiertas y riesgos relevantes.
5. Comprobaciones efectuadas y sus limitaciones.
6. Diff de `readme.md`.
7. Estado Git.

Detente después de aplicar y verificar los cambios. Espera mi revisión.
````

**Prompt 2:**

````text
# CityFix — Revisión final del modelo de datos y cuestiones abiertas

Actúa como Senior Database Architect y Product Engineer.

Ya están redactados los apartados 3.1 y 3.2 de `readme.md`. No queremos rehacer el modelo ni reabrir el discovery general.

## Objetivo

Revisar tres aspectos concretos antes de cerrar el modelo de datos:

1. Compatibilidad con las incidencias pendientes de validación territorial.
2. Dependencia de OPEN-008 para validar y asignar incidencias.
3. Solidez de las decisiones técnicas propuestas.

## Fuentes

Lee `docs/PRD.md`, especialmente D01, D02, D03, D07, OPEN-001, OPEN-002, OPEN-005 y OPEN-008.

Lee las secciones 2, 3 y 5 de `readme.md`, así como las instrucciones del repositorio.

El PRD aprobado es la fuente de verdad. No modifiques sus decisiones ni requisitos.

## 1. Compatibilidad territorial

Revisa la tensión entre:

- La aceptación de incidencias pendientes de validación territorial aprobada en D03.
- La prohibición de nuevos avisos en municipios no habilitados, según D01.
- Las columnas `municipality_id` y `location_boundary_id` actualmente obligatorias en `incidents`.
- Los siete estados operativos aprobados.

Compara únicamente dos alternativas razonables:

A. Mantener una entidad de incidencia con información territorial opcional y un estado de validación territorial independiente.

B. Utilizar una entidad de recepción territorial pendiente, separada de la incidencia operativa.

Evalúa complejidad, integridad, trazabilidad, autorización y evolución futura.

Recomienda la alternativa más sencilla que respete las decisiones aprobadas.

No inventes una política para los casos que siguen abiertos en OPEN-001 y OPEN-005.

No añadas estados operativos nuevos.

## 2. Transiciones y permisos

Comprueba qué condiciones de US-002 y US-003 están aprobadas y cuáles dependen de OPEN-008.

Separa:

- Comportamientos aprobados.
- Reglas técnicas propuestas.
- Decisiones funcionales todavía pendientes.

No diseñes la matriz completa de transiciones ni resuelvas OPEN-008 unilateralmente.

Comprueba que el modelo permitirá implementar las reglas cuando se aprueben.

## 3. Decisiones técnicas

Revisa las nueve decisiones propuestas al final de 3.2.

Presta especial atención a:

- Integridad relacional entre municipios, roles e incidencias.
- Índices únicos parciales y asignación vigente.
- Enumerados nativos de PostgreSQL frente a alternativas evolutivas.
- Modelo de auditoría.
- Prisma y PostGIS.
- Coherencia de las claves foráneas y cardinalidades.
- Consistencia en operaciones concurrentes.

Distingue claramente los riesgos reales de las mejoras opcionales.

## 4. Resultado esperado

Primero presenta:

1. Incompatibilidades reales con el PRD.
2. Alternativa recomendada para validación territorial pendiente.
3. Decisiones funcionales que necesariamente requieren aprobación.
4. Ajustes técnicos mínimos propuestos.

Después aplica únicamente las correcciones documentales que sean compatibles con decisiones ya aprobadas y que no requieran elegir una política funcional abierta.

Si una corrección exige una nueva decisión de producto, no la apliques: déjala claramente señalada para mi revisión.

Mantén la estructura y el nivel de detalle actuales del modelo.

## Restricciones

Modifica únicamente la sección 3 de `readme.md`, cuando proceda.

No modifiques el PRD, la arquitectura, las historias ni `prompts.md`.

No crees documentos adicionales, código, migraciones, SQL ni esquemas Prisma.

No hagas commits, push, PRs ni merges.

Devuélveme un resumen de los cambios, las decisiones pendientes, las comprobaciones realizadas y el diff.

Detente después de la revisión.
````

**Prompt 3:**

*Un único mensaje con dos bloques pegados (cierre de la revisión y revisión de Prisma/PostGIS), transcritos en orden y separados por una línea en blanco.*

````text
# CityFix — Cierre de la revisión del modelo de datos

He revisado la propuesta de modelo lógico de la sección 3 de `readme.md`.

Apruebo como dirección de diseño las diez decisiones técnicas propuestas, incluida la alternativa A para validación territorial pendiente.

Confirmo SUP-003 para el diseño: la condición de validación territorial es independiente de los siete estados operativos de la incidencia.

Esta aprobación no resuelve OPEN-001, OPEN-002, OPEN-005, OPEN-008 ni ninguna otra cuestión abierta del PRD.

## Tarea

1. Actualiza únicamente las menciones de la sección 3 de `readme.md` que todavía presenten estas diez decisiones como pendientes de mi aprobación. Deben quedar como decisiones de diseño lógico aceptadas, pendientes de implementación y validación técnica.
2. Mantén visibles los riesgos de Prisma/PostGIS, la importación territorial, la integridad concurrente y las decisiones funcionales pendientes.
3. No marques el modelo físico como definitivo ni el Mermaid como validado.
4. Comprueba que los avisos con `territorial_status = PENDING` no pueden asignarse, validarse municipalmente ni publicarse conforme al diseño documentado.
5. Revisa que las tres historias US-001, US-002 y US-003 sigan siendo coherentes con el modelo.
6. No hagas más refactorizaciones ni amplíes las entidades.

No modifiques `docs/PRD.md`, `prompts.md`, arquitectura ni historias.

No crees archivos, código, migraciones ni esquemas Prisma.

No hagas commits, push, PR ni merge.

Muéstrame únicamente el diff de estos ajustes finales, las comprobaciones y el estado Git.

Revisa también las referencias a Prisma y PostGIS en la sección 3 de `readme.md`.

La documentación actual de Prisma ORM 8 describe una extensión oficial `@prisma/orm-extension-postgis` para trabajar con geometrías y consultas espaciales.

Actualiza únicamente la valoración del riesgo técnico:

- No presentes `Unsupported` y SQL directo como la única solución posible.
- Incluye el soporte geoespacial de Prisma ORM 8 como alternativa prioritaria para evaluar.
- Mantén la necesidad de verificar versiones, migraciones, índices espaciales, operaciones PostGIS y compatibilidad real.
- Conserva SQL parametrizado en adaptadores como alternativa si alguna operación no está soportada.
- No cambies todavía la elección definitiva de versiones ni el modelo de entidades.
- No instales dependencias ni ejecutes migraciones.

No modifiques otros apartados o archivos ni hagas commits.
````

---

### 4. Especificación de la API

**Prompt 1:**

````text
# CityFix — Especificación OpenAPI de las tres historias representativas

Actúa como Senior Backend Architect especializado en diseño API REST, OpenAPI 3.1, NestJS y sistemas multimunicipio.

## Objetivo

Completar exclusivamente la sección 4 de `readme.md` con un contrato OpenAPI propuesto para exactamente tres operaciones:

1. POST /incidents — US-001.
2. POST /incidents/{id}/validation — US-002.
3. POST /incidents/{id}/assignments — US-003.

No implementar ningún endpoint.

## Fuentes

Antes de editar:

- Comprueba la rama y el estado Git.
- Lee AGENTS.md y las reglas aplicables.
- Lee docs/PRD.md.
- Lee PROJECT_CONTEXT.md.
- Lee readme.md, especialmente las secciones 2, 3, 4 y 5.

El PRD es la fuente funcional de verdad. Las tres historias definen el alcance representativo y el modelo lógico condiciona las relaciones de datos.

## Diseño del contrato

Utiliza OpenAPI 3.1 en YAML dentro de la sección 4 del README.

Incluye:

- Información y versión del contrato propuesto.
- Seguridad mediante Bearer JWT de Supabase Auth.
- Los tres paths y sus operaciones.
- Parámetros y cuerpos de solicitud.
- Esquemas de entrada y salida.
- Respuestas de éxito y error.
- Identificadores de operación.
- Ejemplos ficticios.
- Referencias a US-001, US-002 y US-003.

Mantén el contrato compacto y legible; no añadas endpoints auxiliares.

### POST /incidents

Debe reflejar:

- Ciudadano autenticado.
- Municipio solicitado, categoría y descripción.
- Punto geográfico mediante coordenadas compatibles con el modelo lógico.
- Confirmación expresa de ubicación.
- Validación territorial y habilitación municipal en backend.
- Creación en estado REGISTERED, con territorial_status DETERMINED y sin publicación.
- Asociación del autor desde la identidad autenticada, nunca desde un identificador enviado por el cliente.
- Posibilidad de responder que se requiere confirmar una corrección municipal, sin registrar todavía la incidencia.

No incluyas dentro de este endpoint el flujo territorial ambiguo fuera del alcance de US-001.

Considera idempotencia de creación como propuesta técnica, sin presentarla como requisito funcional aprobado.

### POST /incidents/{id}/validation

Debe reflejar:

- Gestor autenticado y autorizado para el municipio de la incidencia.
- Incidencia con territorio determinado.
- Resultado VALIDATED cuando la operación procede.
- Historial de la decisión.
- Sin publicación ni asignación automática.

No inventes los estados de origen admitidos. OPEN-008 permanece abierta.

Evita incluir campos obligatorios que el PRD no define.

### POST /incidents/{id}/assignments

Debe reflejar:

- Gestor autorizado.
- Operario autorizado en el municipio correspondiente.
- Identificador del operario como entrada.
- Incidencia con territorio determinado.
- Resultado ASSIGNED y registro de asignación e historial.
- Sin iniciar la intervención.

La historia parte de una incidencia VALIDATED; no conviertas ese caso representativo en una matriz general de transiciones.

No inventes reglas de disponibilidad de operarios.

## Seguridad y privacidad

- NestJS es la autoridad para autenticación, autorización, territorio y cambios de estado.
- No permitas asignar el municipio o los roles a partir de datos no confiables del cliente.
- No expongas identidad del ciudadano, datos internos o coordenadas a usuarios no autorizados.
- Evita revelar la existencia de incidencias fuera del ámbito municipal del solicitante.
- Usa errores con estructura coherente y sin datos sensibles.
- Nunca permitas validar, asignar ni publicar incidencias con territorial_status PENDING.

## Cuestiones abiertas

Identifica expresamente los aspectos de la API que dependen de OPEN-008, OPEN-016 y otras cuestiones relevantes.

Si una decisión pendiente impide fijar exactamente un código de error, campo o transición, utiliza una propuesta documentada y diferenciada, sin presentarla como comportamiento aprobado.

No resuelvas las OPEN ni modifiques el PRD.

## Verificación

Comprueba:

1. Exactamente tres operaciones API.
2. YAML sintácticamente válido, con los medios disponibles y sin instalar dependencias.
3. Coherencia de request/response con el modelo de datos.
4. Trazabilidad con los criterios de aceptación.
5. Seguridad por usuario, municipio y operación.
6. Separación de estado operativo y territorial.
7. Ninguna regla funcional inventada.
8. Ninguna capacidad presentada como implementada.

Si no puedes validar OpenAPI con una herramienta real, indícalo.

## Restricciones

Modifica únicamente la sección 4 de readme.md.

No crees archivos adicionales.

No modifiques PRD, arquitectura, modelo de datos, historias ni prompts.md.

No generes código, tests, esquemas Prisma ni migraciones.

No inicialices OpenSpec ni aplicaciones.

No hagas commits, push, PR ni merges.

Entrega un resumen breve, decisiones pendientes, comprobaciones realizadas, diff y estado Git.

Detente después de la edición.
````

**Prompt 2:**

````text
Revisa el contrato OpenAPI 3.1 de la sección 4 de `readme.md` para cerrar dos ambigüedades documentales.

1. En el ejemplo de respuesta de `validateIncident`, aclara que `fromStatus: REGISTERED` es ilustrativo y no aprueba la transición directa `REGISTERED → VALIDATED`. OPEN-008 sigue pendiente. No modifiques la historia US-002 ni establezcas estados de origen definitivos.

2. En `municipalityCorrectionConfirmed`, aclara que el booleano es una propuesta de contrato y no prueba por sí solo que se haya aceptado una corrección concreta. El backend siempre vuelve a comprobar el punto, el municipio y su habilitación. La garantía del flujo de confirmación se concretará antes de implementar. No diseñes ahora nuevos endpoints ni mecanismos de tokens.

Además:
- Comprueba que los ejemplos siguen siendo coherentes con los esquemas.
- Conserva exactamente tres operaciones.
- Mantén las demás decisiones técnicas como propuestas.
- No modifiques otras secciones ni otros archivos.
- No instales herramientas ni generes código.
- No hagas commit, push, PR ni merge.

Muestra el diff concreto, las comprobaciones y el estado Git. Detente después de aplicar los ajustes.
````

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

````text
# CityFix — Tickets representativos y dependencias de inicialización

Actúa como Senior Technical Lead y Product Engineer especializado en Spec-Driven Development, Clean Architecture, NestJS, Flutter y PostgreSQL/PostGIS.

## Objetivo

Completar o revisar exclusivamente la sección 6 de `readme.md` con tres tickets técnicos representativos de US-001 — Registrar una incidencia básica:

- TICKET-FE-001 — Formulario y flujo de registro de incidencia en Flutter.
- TICKET-BE-001 — Endpoint y caso de uso de registro en NestJS.
- TICKET-DB-001 — Persistencia y validación territorial con PostgreSQL/PostGIS.

Los tres tickets deben describir trabajo implementable, pero todavía no debe implementarse nada.

Es imprescindible identificar las tareas previas de inicialización y configuración del proyecto, de las que dependen estos tickets.

## 1. Fuentes

Antes de editar:

1. Inspecciona el repositorio, la rama y el estado Git.
2. Lee AGENTS.md, CLAUDE.md y las reglas aplicables.
3. Lee docs/PRD.md.
4. Lee PROJECT_CONTEXT.md.
5. Lee readme.md, especialmente las secciones 2, 3, 4, 5 y 6.

El PRD aprobado es la fuente funcional de verdad.

La arquitectura, el modelo lógico y OpenAPI son propuestas documentadas. No existe implementación de las aplicaciones.

## 2. Dependencias de preparación técnica

Los tickets funcionales requieren previamente ciertas capacidades técnicas.

Utiliza estos identificadores como referencias provisionales de backlog, no como tickets ya creados:

- SETUP-001 — Inicializar la estructura del monorepo y configuración compartida mínima.
- SETUP-002 — Inicializar NestJS con TypeScript, monolito modular, Clean Architecture pragmática y puertos/adaptadores.
- SETUP-003 — Inicializar Next.js con TypeScript, Tailwind CSS y shadcn/ui.
- SETUP-004 — Inicializar Flutter y su estructura básica por funcionalidades.
- SETUP-005 — Preparar PostgreSQL/PostGIS, Prisma y el entorno local de persistencia.

No todos los SETUP son prerrequisitos de todos los tickets.

Asocia únicamente las dependencias directas relevantes:

- Flutter depende de SETUP-001 y SETUP-004.
- NestJS depende de SETUP-001 y SETUP-002.
- Base de datos depende de SETUP-001, cuando corresponda, y SETUP-005.
- SETUP-003 es necesario para el dashboard de US-002/US-003, pero no debe bloquear US-001.

Los identificadores SETUP se confirmarán cuando organicemos el backlog en épicas. No los presentes como incidencias de Jira ya existentes.

## 3. Dependencias funcionales

Distingue claramente las dependencias técnicas de las capacidades funcionales que deben existir para completar US-001:

- Autenticación del ciudadano con Supabase Auth.
- Identidad interna del usuario en CityFix.
- Catálogo oficial de municipios.
- Geometrías municipales utilizables por PostGIS.
- Habilitación operativa del municipio.
- Catálogo y habilitación municipal de categorías.
- Contrato POST /incidents.

El hecho de que una capacidad sea necesaria no significa que su implementación forme parte automáticamente del ticket funcional.

Cuando una dependencia requiera trabajo propio, indícalo como trabajo previo o habilitador que deberá planificarse posteriormente.

Para pruebas de desarrollo pueden utilizarse datos territoriales sintéticos y controlados. No confundas esas pruebas con tener preparada la importación oficial INE/IGN/CNIG para producción.

## 4. Contenido obligatorio de los tres tickets

Para cada ticket documenta:

- ID y título.
- Tipo: frontend, backend o base de datos.
- Historia relacionada: US-001.
- Objetivo y resultado verificable.
- Alcance incluido.
- Fuera de alcance.
- Prerrequisitos de setup.
- Dependencias funcionales.
- Tareas técnicas ordenadas.
- Criterios de aceptación Given/When/Then con nombres de escenarios en inglés.
- Pruebas previstas.
- Referencias al PRD, arquitectura, modelo de datos y OpenAPI.
- Riesgos y cuestiones OPEN relevantes.
- Definición de terminado, diferenciando trabajo verificable de dependencias todavía no satisfechas.

No dupliques el PRD ni reproduzcas el contrato OpenAPI completo.

## 5. Ticket frontend — TICKET-FE-001

Implementación futura en Flutter.

Incluye:

- Formulario de categoría y descripción.
- Selección territorial.
- Ubicación por GPS, dirección o marcador.
- Confirmación expresa de ubicación.
- Consumo del contrato POST /incidents.
- Gestión de sesión autenticada ya disponible.
- Presentación de errores del backend.
- Confirmación de corrección municipal.
- Presentación del registro correcto y referencia a la incidencia creada.

No incluyas:

- Implementación del registro o login.
- Fotografías.
- Gestión de duplicados.
- Reapertura.
- Consulta pública.
- Reglas oficiales de autorización o validación territorial dentro de Flutter.

La app debe basarse en las respuestas del backend.

## 6. Ticket backend — TICKET-BE-001

Implementación futura en NestJS.

Incluye:

- Controlador de POST /incidents.
- Validación del contrato de entrada.
- Verificación de identidad autenticada.
- Caso de uso de registro.
- Comprobación de municipio habilitado.
- Validación espacial mediante una interfaz del módulo territorial.
- Validación de categoría habilitada.
- Comprobación de confirmación expresa de ubicación.
- Asociación del aviso al usuario autenticado.
- Creación en estado REGISTERED y territorial_status DETERMINED.
- Registro del evento inicial.
- Respuesta privada sin publicación automática.
- Gestión de errores del contrato propuesto.
- Pruebas unitarias y de integración previstas.

Aplica Clean Architecture y arquitectura hexagonal pragmática sin crear abstracciones innecesarias.

No incluyas validación administrativa, asignación, notificaciones completas ni gestión de fotografías.

No cierres unilateralmente las propuestas técnicas pendientes del OpenAPI.

## 7. Ticket base de datos — TICKET-DB-001

Implementación futura en PostgreSQL/PostGIS.

Incluye únicamente la persistencia mínima y las consultas requeridas por US-001:

- Entidades territoriales necesarias.
- Habilitación municipal.
- Usuarios e identidad vinculada a Supabase Auth.
- Categorías y configuración municipal.
- Incidencias, ubicación, condición de publicación e historial inicial.
- Relaciones, restricciones e índices correspondientes.
- Operaciones espaciales para comprobar pertenencia municipal.
- Migraciones y datos sintéticos de desarrollo.
- Pruebas de integridad y geoespaciales.

Especifica que la integración Prisma/PostGIS necesita una prueba técnica antes de elegir definitivamente su mecanismo.

No incluyas la implementación completa del proceso de importación de datos oficiales ni las tablas del resto de funcionalidades no necesarias para US-001.

No presupongas que ya existe una base de datos configurada.

## 8. Dependencias y orden de ejecución

Después de los tres tickets, añade una tabla breve que distinga:

- Trabajo de setup previo.
- Dependencias funcionales previas.
- Dependencias entre FE, BE y DB.
- Qué puede desarrollarse con mocks o contratos antes de integrar.
- Qué debe estar disponible para dar US-001 por completada de extremo a extremo.

No conviertas esta tabla en un backlog completo.

No introduzcas dependencias circulares.

El objetivo es que los tickets puedan implementarse progresivamente, aunque la integración final requiera que sus dependencias estén satisfechas.

## 9. Verificación

Comprueba:

1. Exactamente tres tickets representativos.
2. Uno de frontend, uno de backend y uno de base de datos.
3. Los tres vinculados a US-001.
4. Dependencias SETUP explícitas y correctamente asociadas.
5. SETUP-003 no bloquea artificialmente US-001.
6. Separación entre setup, capacidad funcional y tarea técnica.
7. Coherencia con Clean Architecture y el monolito modular.
8. Coherencia con el modelo lógico y POST /incidents.
9. Criterios de aceptación verificables.
10. Cuestiones OPEN conservadas sin nuevas decisiones de producto.

## 10. Restricciones

Modifica únicamente la sección 6 de readme.md.

No modifiques docs/PRD.md, arquitectura, modelo de datos, OpenAPI, historias de usuario ni prompts.md.

No crees documentos adicionales ni tickets reales en Jira.

No crees proyectos, carpetas, código, tests, migraciones o esquemas Prisma.

No inicialices OpenSpec.

No organices todavía el backlog completo en épicas.

No hagas commits, push, PR ni merge.

## 11. Resultado

Devuélveme:

1. Resumen de los tres tickets.
2. Tabla de dependencias y orden de ejecución.
3. Riesgos o bloqueos reales para la implementación.
4. Comprobaciones efectuadas.
5. Diff de la sección 6 de readme.md.
6. Estado Git.

Detente y espera mi revisión.
````

**Prompt 2:**

````text
# CityFix — Cierre de los tres tickets y tratamiento de dependencias

Revisa exclusivamente la sección 6 de `readme.md` para cerrar las observaciones detectadas después de redactar TICKET-FE-001, TICKET-BE-001 y TICKET-DB-001.

El objetivo es dejar los tickets listos para la Entrega 1 sin resolver decisiones funcionales abiertas, ampliar el alcance ni implementar código.

## Fuentes

Lee `docs/PRD.md` y las secciones 2, 3, 4, 5 y 6 de `readme.md`.

El PRD aprobado prevalece sobre las propuestas técnicas.

## Ajustes concretos

### 1. Consulta privada de US-001

US-001 incluye la posibilidad de consultar privadamente la incidencia registrada, mientras que FE-001 excluye esa capacidad y el OpenAPI representativo únicamente documenta POST /incidents.

Mantén FE-001 centrado en el formulario y el envío.

Aclara en la tabla de dependencias que completar US-001 requiere también una capacidad posterior de consulta privada, con autorización del autor, su correspondiente contrato de lectura y experiencia de usuario.

No inventes ahora una nueva operación OpenAPI, un ticket detallado ni un identificador definitivo.

No presentes US-001 como completada únicamente con FE-001, BE-001 y DB-001.

### 2. Idempotency-Key

Mantén Idempotency-Key como propuesta técnica opcional, sin aprobar.

Aclara que no existe garantía de idempotencia mientras no haya un mecanismo persistente y probado que contemple:

- Asociación de la clave a la identidad autenticada.
- Comparación entre solicitudes con la misma clave.
- Reintentos y solicitudes concurrentes.
- Persistencia del resultado y atomicidad.
- Caducidad y reutilización.
- Tratamiento de la corrección municipal cuando cambia el cuerpo.

No agregues tablas, columnas ni contratos nuevos.

Indica que antes de implementar BE-001 debemos decidir si esta capacidad entra en ese ticket o se planifica por separado. Si se aprueba, afectará también a la persistencia.

No presentes la ausencia de idempotencia como una garantía contra incidencias duplicadas.

### 3. Corrección territorial

Mantén el flujo documentado de confirmación expresa y nueva comprobación por el servidor como propuesta.

Aclara que municipalityCorrectionConfirmed no demuestra por sí solo la aceptación de una corrección concreta y que el mecanismo de garantía debe decidirse antes de integrar el flujo real.

No inventes tokens, endpoints ni reglas definitivas.

### 4. Modelo mínimo de DB-001

Conserva el alcance incremental de DB-001.

Las tablas de roles, asignaciones y auditoría de plataforma pueden añadirse después, mediante migraciones compatibles con el modelo lógico aprobado.

Aclara que las claves foráneas existentes deben quedar satisfechas en los datos sintéticos, especialmente municipality_enablements.changed_by_user_id hacia app_users.

Mantén event_type limitado a INCIDENT_REGISTERED como alternativa incremental propuesta, ampliable con migraciones posteriores.

No modifiques la sección 3.

### 5. Validación geográfica

Aclara que la consulta PostGIS devuelve los municipios candidatos y que el tratamiento de cero o varios resultados no fija por sí solo la política territorial definitiva ni el criterio de tolerancia.

El caso de uso no debe registrar una incidencia como territorialmente determinada si la pertenencia es ambigua.

Los casos pendientes de D03 y las cuestiones OPEN continúan abiertos.

### 6. Dependencias funcionales habilitadoras

Comprueba que siguen identificadas, sin crear tickets nuevos:

- Inicialización técnica del monorepo, Flutter, NestJS y PostGIS.
- Supabase Auth de desarrollo y alta de app_users.
- Lectura de catálogos territoriales y categorías.
- Gestión de habilitación municipal y de categorías.
- Importación oficial INE/IGN/CNIG como trabajo posterior.
- Mapbox de desarrollo.
- Contratos de lectura y consulta privada aún no detallados.

No conviertas automáticamente esas dependencias en parte de los tres tickets.

## Verificación

Comprueba que:

1. Siguen existiendo exactamente tres tickets representativos, todos asociados a US-001.
2. No se amplía su alcance funcional.
3. No hay dependencias circulares.
4. No se modifica el PRD ni se resuelve ninguna cuestión OPEN.
5. Idempotencia y corrección territorial permanecen como decisiones técnicas pendientes.
6. DB-001 conserva integridad referencial y carácter incremental.
7. US-001 no se da por implementada sin la consulta privada y las dependencias necesarias.

## Restricciones

Modifica únicamente la sección 6 de readme.md y solo donde haga falta.

No modifiques arquitectura, modelo de datos, OpenAPI, historias, PRD ni prompts.md.

No generes archivos, código, tests, migraciones ni tickets de Jira.

No inicialices OpenSpec ni instales herramientas.

No hagas commit, push, PR ni merge.

Muestra el diff, las comprobaciones y el estado Git, y detente.
````

---

### 7. Pull Requests

Las Pull Requests se crearon y gestionaron manualmente. No se dispone de prompts específicos recuperables de esa actividad. Las descripciones de las PR y los comandos de Git no son prompts y no se registran aquí.
