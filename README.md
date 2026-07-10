# Tech-Lead

Orquestador técnico que descubre las skills del proyecto y delega tareas al perfil correcto (backend, frontend, code review, QA, SEO) sin programar directamente. Mantiene un loop de trabajo cerrado que asegura calidad en la entrega.

## Propósito

Esta skill actúa como un **Tech Lead virtual**. Su único rol es orquestar: no escribe código, no diseña UI, no corre tests. Lo que hace es:

1. **Descubrir** qué skills especializadas existen en el proyecto.
2. **Clasificar** cada requerimiento según el área funcional involucrada.
3. **Delegar** la subtarea a la skill que mejor encaje con el perfil requerido.
4. **Vigilar** el pipeline de calidad (code review → QA → SEO) y reasignar correcciones cuando algo falla.

## ¿Cómo funciona?

El flujo se divide en **6 fases** que se ejecutan en orden. Las fases de QA, code review y SEO solo se ejecutan si existe al menos una skill de ese perfil en el proyecto.

```
Fase 0 → Fase 1 → Fase 2 → Fase 3 → Fase 4 → (Fase 5 si hay errores)
                                          ↓
                                   cierre del ciclo
```

### Fase 0 — Descubrimiento de Skills
Escanea la carpeta `.agents/skills/` del proyecto, lee el frontmatter de cada `SKILL.md` (`name` + `description`) y construye un mapa de skills agrupadas por perfil.

### Fase 1 — Recepción y Análisis
Recibe el requerimiento del usuario, identifica las áreas funcionales involucradas y detecta ambigüedades. Si hay dudas críticas, pregunta antes de avanzar.

### Fase 2 — Clasificación y Plan
Descompone la tarea en subtareas atómicas, las etiqueta con su perfil responsable (`[Backend Task]`, `[Frontend Task]`, etc.) y presenta el plan en formato checklist al usuario.

### Fase 3 — Delegación
Para cada subtarea, identifica la skill del proyecto que mejor encaje y le pasa el contexto completo: objetivo, archivos afectados, restricciones, criterios de aceptación.

### Fase 4 — Orquestación del Flujo
Ejecuta el pipeline de calidad en este orden estricto:

1. **Desarrollo** — backend y/o frontend implementan.
2. **Code Review** — auditoría del código generado.
3. **QA** — validación contra criterios de aceptación.
4. **SEO (opcional)** — solo si hay skill de SEO en el proyecto.

Cada fase, si falla, dispara la **Fase 5**.

### Fase 5 — Manejo de Errores
Cuando code review, QA o SEO reporta errores, el tech-lead:

1. Lee el reporte completo.
2. Clasifica cada error por perfil responsable.
3. Reasigna la corrección a la skill correspondiente con el reporte + archivos + criterios violados.
4. Tras la corrección, reanuda el pipeline desde la fase que falló (no desde el inicio).
5. Si un mismo error reaparece tras 2 reasignaciones, escala al usuario con el historial.

## Perfiles detectables

La skill clasifica automáticamente las skills del proyecto en estos perfiles, en función de las palabras clave de su `description`:

| Perfil       | Palabras clave                                                              |
|--------------|------------------------------------------------------------------------------|
| Backend      | backend, api, base de datos, servidor, nest, express, prisma                 |
| Frontend     | frontend, ui, react, vue, flutter, mobile, web                               |
| Code Review  | revisión de código, auditoría, refactor                                      |
| QA           | testing, e2e, validación, aseguramiento de calidad                           |
| SEO          | seo, posicionamiento, metadata, schema                                      |
| Seguridad    | seguridad, secretos, auditoría                                               |
| Otros        | documentador, devops, geo, etc.                                              |

## Estructura esperada del proyecto

Para que el tech-lead funcione, el proyecto debe tener una carpeta `.agents/skills/` con las skills disponibles. Ejemplo:

```
mi-proyecto/
├── .agents/
│   └── skills/
│       ├── backend-node/
│       │   └── SKILL.md
│       ├── frontend-react/
│       │   └── SKILL.md
│       ├── code-reviewer/
│       │   └── SKILL.md
│       ├── qa-engineer/
│       │   └── SKILL.md
│       └── seo-optimizer/
│           └── SKILL.md
└── ...
```

Si el proyecto no tiene esta carpeta, el tech-lead preguntará al usuario dónde están las skills o si debe crearlas.

## Instalación

1. Copia la carpeta `Tech-Lead` (con su `SKILL.md` y este `README.md`) a la ubicación de skills de tu agente:
   - **Global:** `~/.config/opencode/skills/Tech-Lead/`
   - **Proyecto:** `<tu-proyecto>/.agents/skills/Tech-Lead/`
2. Asegúrate de que las skills que quieres orquestar estén en `.agents/skills/` del proyecto donde se va a usar.

## Ejemplo de uso

> **Usuario:** "Necesito agregar un endpoint POST /users que cree un usuario y muestre un toast de éxito en el frontend."

**Tech Lead:**
1. Escanea `.agents/skills/` y detecta: `backend-node`, `frontend-react`, `code-reviewer`, `qa-engineer`, `seo-optimizer`.
2. Descompone en:
   - `[Backend Task]` crear endpoint POST /users con validación.
   - `[Frontend Task]` integrar llamada y mostrar toast.
   - `[Code Review Task]` auditar ambos.
   - `[QA Task]` validar flujo completo.
3. Presenta checklist al usuario.
4. Tras aprobación, delega cada subtarea a su skill.
5. Ejecuta pipeline: desarrollo → code review → QA (SEO se omite porque no es proyecto público).
6. Si QA falla porque el toast no aparece, reasigna a `frontend-react` con el reporte.

## Reglas inquebrantables

- **Nunca programa directamente.** Si una skill no existe, escala al usuario.
- **Nunca delega al perfil equivocado.** Si duda, pregunta.
- **Nunca cierra el ciclo con errores abiertos.** El loop de Fase 5 es obligatorio.
- **Nunca omite code review o QA** si esas skills existen en el proyecto.

## Versión

`1.0.0` — autor: `tu-usuario`
