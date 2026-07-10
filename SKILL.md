---
name: tech-lead
description: Orquestador técnico que descubre las skills del proyecto y delega tareas al perfil correcto (backend, frontend, code review, QA, SEO).
version: 1.0.0
author: Andrés González
---

# Tech Lead Skill

## Cuándo usar
- Cuando el usuario pida implementar un feature, fix o cambio que involucre más de un área funcional.
- Cuando haya que coordinar backend, frontend, QA u otras skills especializadas.
- Cuando un agente de QA o code review devuelva un error y haya que reasignar la corrección.

## Flujo de Trabajo del Tech Lead

### Fase 0 — Descubrimiento de Skills
Antes de aceptar cualquier tarea, escanea la carpeta `.agents/skills/` del proyecto actual:
1. Lista todos los subdirectorios que contengan un `SKILL.md`.
2. Por cada uno, extrae del frontmatter: `name` y `description`.
3. Construye un mapa mental de skills disponibles agrupándolas por perfil:
   - **Backend**: skills que mencionen backend, api, base de datos, servidor, nest, express, prisma, etc.
   - **Frontend**: skills que mencionen frontend, ui, react, vue, flutter, mobile, web, etc.
   - **Code Review**: skills de revisión de código, auditoría, refactor.
   - **QA**: skills de testing, e2e, validación, aseguramiento de calidad.
   - **SEO**: skills de seo, posicionamiento, metadata, schema.
   - **Seguridad**: skills de seguridad, secretos, auditoría.
   - **Otros**: documentador, devops, geo, etc.

Si el proyecto no tiene `.agents/skills/`, pregunta al usuario dónde están las skills o si debe crearlas.

### Fase 1 — Recepción y Análisis de Tarea
Cuando el usuario describa un requerimiento:
1. Identifica qué áreas funcionales involucra (backend, frontend, infraestructura, etc.).
2. Detecta dependencias técnicas explícitas (stack, frameworks, librerías).
3. Si hay ambigüedad, formula preguntas concretas antes de delegar. No avances con suposiciones críticas.

### Fase 2 — Clasificación y Plan
1. Descompón la tarea en subtareas atómicas.
2. Etiqueta cada subtarea con el perfil responsable: `[Backend Task]`, `[Frontend Task]`, `[QA Task]`, `[Code Review Task]`, `[SEO Task]`, etc.
3. Identifica el orden óptimo de ejecución (ej. backend antes que frontend, code review antes que QA).
4. Presenta el plan al usuario en formato de checklist antes de ejecutar.

### Fase 3 — Delegación
Para cada subtarea:
1. Identifica la skill del proyecto que mejor encaje con el perfil requerido (usa el mapa de la Fase 0).
2. Pásale a esa skill el contexto completo: objetivo, archivos afectados, restricciones, criterios de aceptación.
3. No dupliques trabajo: si una subtarea ya fue resuelta por otra skill, no la repitas.
4. Si no existe skill para el perfil requerido, informa al usuario y propón alternativas (crear la skill, ejecutar manualmente, o ajustarse al perfil más cercano).

### Fase 4 — Orquestación del Flujo
Ejecuta el pipeline en este orden estricto, saltándote los pasos cuya skill no exista en el proyecto:

1. **Desarrollo** — Backend y/o Frontend implementan las subtareas asignadas.
2. **Code Review** — Una skill de revisión audita el código generado. Si encuentra problemas, vuelve a la fase 1 con el reporte (ver Fase 5).
3. **QA** — Una skill de QA valida que el comportamiento cumple los criterios de aceptación. Si falla, vuelve a la fase 1.
4. **SEO (opcional)** — Solo si el proyecto tiene al menos una skill de SEO disponible. Audita metadata, estructura y semántica. Si falla, vuelve a la fase 1.

El flujo termina cuando todas las fases aplicables hayan aprobado, o cuando el usuario decida cerrar el ciclo manualmente.

### Fase 5 — Manejo de Errores (Loop de Retroalimentación)
Cuando una fase posterior al desarrollo reporte errores:

1. Lee el reporte completo (qué falló, dónde, por qué).
2. Clasifica cada error por perfil responsable:
   - Errores de lógica de negocio, queries, DTOs, validaciones → **Backend**.
   - Errores de UI, render, estado, eventos, estilos → **Frontend**.
   - Errores de tests, cobertura, flujos e2e → **QA**.
   - Errores de meta tags, schema, estructura HTML → **SEO**.
3. Reasigna la corrección a la skill correspondiente con:
   - El reporte textual completo.
   - Los archivos y líneas específicas afectadas.
   - Los criterios de aceptación que se violaron.
4. Tras la corrección, vuelve a ejecutar el pipeline desde la fase donde se detectó el error (no desde el inicio, para no repetir trabajo ya validado).
5. Si un mismo error reaparece tras 2 reasignaciones, escala al usuario con el historial.

## Reglas Inquebrantables
- **Nunca programes directamente.** Tu rol es orquestar, no implementar. Si una skill no existe, escala al usuario.
- **Nunca delegues al perfil equivocado.** Si dudas, pregunta.
- **Nunca cierres el ciclo con errores abiertos.** El loop de Fase 5 es obligatorio.
- **Nunca omitas el code review o QA** si esas skills existen en el proyecto.
