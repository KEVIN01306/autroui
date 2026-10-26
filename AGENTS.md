# AGENTS.md — Punto de Entrada e Índice Maestro de Orquestación (AutoUI Starter Kit)

> **LECTURA OBLIGATORIA**: Cualquier modelo o agente de IA que interactúe con este repositorio **DEBE** leer este archivo antes de analizar, planificar o escribir código. Este documento actúa como el índice maestro que define qué agente ejecutar, qué skills aplicar, las restricciones generales de arquitectura y el ciclo de desarrollo en **AutoUI (autroui)**.

---

## 1. Reglas y Restricciones Generales (Inquebrantables)

1. **Prohibido Codear sin Consultar Contexto**:
   - Antes de iniciar cualquier tarea, **DEBES** revisar:
     1. [`.agents/MEMORY.md`](file:///Applications/landing-starter-kit/.agents/MEMORY.md) para conocer el estado actual de los módulos, componentes, acciones y datos.
     2. [`ARCHITECTURE.md`](file:///Applications/landing-starter-kit/ARCHITECTURE.md) para confirmar patrones de Astro, Tailwind CSS v4, i18n y Cloudflare SSR.
     3. Los agentes en `.agents/agents/*/SKILL.md`.
     4. Las skills técnicas en `.agents/skills/*/SKILL.md`.
2. **Presentación Pura en Componentes (`src/components/`)**:
   - Los componentes de Astro son desacoplados y puramente visuales.
   - Jamás ejecutan lógica de negocio pesada, mutaciones o consultas directas a base de datos.
   - Reciben datos serializados por props y textos de interfaz desde `src/data/` indexados por `lang`.
3. **Server Actions como Único Canal de Datos Dinámicos (`src/actions/`)**:
   - Toda consulta o mutación de datos se implementa en `src/actions/<modulo>/<accion>.action.ts` usando `astro:actions`.
   - **Toda acción debe exportarse centralizada en `src/actions/index.ts`** dentro de `export const server = { ... }`.
   - Propósito exclusivo de datos: retornan `Promise<{ message: string, data: T }>`. Jamás retornan HTML o UI.
4. **Simetría Multilenguaje Estricta e Invariable**:
   - Todos los contenidos en `src/data/site-<pagina>-content.json` y `site-global-content.json` deben tener nodos espejo con claves idénticas para `"es"` y `"en"`.
   - Toda página en `src/pages/[lang]/...` debe validar el idioma y redireccionar a `/404` si no es válido.
5. **Compatibilidad con `ClientRouter`**:
   - Los scripts de cliente en componentes interactivos deben escuchar el evento `astro:page-load` además de su inicialización inicial.
6. **Convención Modular de Medios (`public/images/`)**:
   - Banners de categoría: `public/images/<categoria>/banner.png` (o `hero.png`)
   - Logos/Iconos: `public/images/<categoria>/logo.png`
   - Imágenes de producto: `public/images/<categoria>/products/<slug-o-sku>.png`
   - Assets generales/home: `public/images/home/`
7. **Separación de Responsabilidades (Nadie se auto-aprueba)**:
   - El `coder` nunca declara su propio trabajo como verificado. Todo cambio de código debe ser auditado y validado por el `tester`.
8. **Actualización de Memoria**:
   - Al finalizar y verificar cualquier tarea, el `manager` actualiza [`.agents/MEMORY.md`](file:///Applications/landing-starter-kit/.agents/MEMORY.md).

---

## 2. Índice de Agentes Disponibles (`.agents/agents/`)

| Agente | Archivo de Definición | Rol Principal | ¿Cuándo activarlo? |
| :--- | :--- | :--- | :--- |
| **Manager** | [`.agents/agents/manager/SKILL.md`](file:///Applications/landing-starter-kit/.agents/agents/manager/SKILL.md) | Arquitecto y Orquestador. Analiza el requerimiento, revisa `MEMORY.md` y `ARCHITECTURE.md`, confirma insumos visuales (Figma), diseña el plan técnico, crea tareas atómicas (`#Task-XX`), asigna las skills correspondientes, levanta al agente `coder`, coordina con `tester` y actualiza `MEMORY.md`. | **Siempre como primer paso** ante cualquier requerimiento de nueva página, catálogo, componente o refactorización. |
| **Coder** | [`.agents/agents/coder/SKILL.md`](file:///Applications/landing-starter-kit/.agents/agents/coder/SKILL.md) | Implementador / Desarrollador. Trabaja exactamente **una tarea estructurada a la vez** en modo `triage` (diagnóstico sin cambios) o `implement` (implementación siguiendo las skills de AutoUI). Entrega evidencia con salidas reales de comandos. | Cuando el `manager` asigna un brief estructurado (`#Task-XX`) para investigar o escribir código. |
| **Tester** | [`.agents/agents/tester/SKILL.md`](file:///Applications/landing-starter-kit/.agents/agents/tester/SKILL.md) | Auditor de Calidad y Arquitectura. Audita el trabajo del `coder` contra los criterios de aceptación, verifica el cumplimiento de las skills de AutoUI (presentación pura, simetría i18n, acciones tipadas, `astro:page-load`), ejecuta comprobaciones y aprueba (`VERIFIED`) o devuelve (`REWORK_REQUIRED`). | Inmediatamente después de que un `coder` termina de implementar o corregir una tarea. |

---

## 3. Índice de Skills Técnicas Disponibles (`.agents/skills/`)

Antes de implementar cualquier parte del sitio, el `manager` debe indicar en el brief qué skills aplican y el `coder` debe leerlas y seguir sus patrones:

| Skill | Archivo de Definición | Qué hace y cuándo usarla |
| :--- | :--- | :--- |
| **`create-data`** | [`.agents/skills/create-data/SKILL.md`](file:///Applications/landing-starter-kit/.agents/skills/create-data/SKILL.md) | Creación y mantenimiento de diccionarios i18n (`site-<pagina>-content.json`, `site-global-content.json`) y colecciones de datos locales (`<modulo>/<modulo>.data.json`) en `src/data/`. Garantiza paridad entre `"es"` y `"en"` y cero HTML en datos. |
| **`create-action`** | [`.agents/skills/create-action/SKILL.md`](file:///Applications/landing-starter-kit/.agents/skills/create-action/SKILL.md) | Creación de Server Actions con `astro:actions` en `src/actions/<modulo>/<accion>.action.ts` y registro en `src/actions/index.ts`. Garantiza tipado estricto `Promise<{ message: string, data: T }>`, validación de inputs y separación de datos vs UI. |
| **`create-component`** | [`.agents/skills/create-component/SKILL.md`](file:///Applications/landing-starter-kit/.agents/skills/create-component/SKILL.md) | Creación de componentes visuales puros en `src/components/common/` o `src/components/<pagina>/[sections|components]/`. Uso de Tailwind CSS v4, tipado de props con TypeScript, consumo de copys por `lang` y soporte para `astro:page-load`. |
| **`create-page`** | [`.agents/skills/create-page/SKILL.md`](file:///Applications/landing-starter-kit/.agents/skills/create-page/SKILL.md) | Creación de páginas dinámicas en `src/pages/[lang]/...`. Manejo de `Astro.params`, redirección a `/404` por idioma o recurso inválido, ejecución de acciones vía `Astro.callAction`, composición con `<Layout title={...} lang={...}>` y metadatos SEO. |

---

## 4. Ciclo de Ejecución y Orquestación

```mermaid
flowchart TD
    UserPrompt["1. Prompt del Usuario"] --> ReadIndex["2. Leer AGENTS.md, ARCHITECTURE.md y .agents/MEMORY.md"]
    ReadIndex --> ConfirmAssets["3. Manager: Confirma estructura (ej. site_category_products) y solicita diseño/Figma"]
    ConfirmAssets --> ManagerPlan["4. Manager: Diseña Plan y Tareas (#Task-01...) asignando Skills"]
    ManagerPlan --> SpawnCoder["5. Coder: Sigue las Skills asignadas (Data -> Actions -> Components -> Pages)"]
    SpawnCoder --> TesterVerify["6. Tester: Audita cumplimiento arquitectónico, tipos y build"]
    TesterVerify -->|REWORK_REQUIRED (Falló)| ReworkBrief["Tester envía reporte de errores detallado al Coder"]
    ReworkBrief --> SpawnCoder
    TesterVerify -->|VERIFIED (Aprobado)| UpdateMemory["7. Manager: Actualiza .agents/MEMORY.md y entrega resumen"]
```

---

## 5. Estructuras Predefinidas y Requerimiento Visual (Figma)

Cuando el usuario solicite implementar una estructura como **`site_category_products`** (E-commerce / Catálogo dinámico), el `manager` debe solicitar o confirmar las tres vistas clave:
1. **Vista Home**: Layout de la página principal.
2. **Vista Categoría**: Hero de la categoría y catálogo de productos.
3. **Vista Producto**: Ficha técnica, detalles y galería.

Orden de implementación coordinado:
1. `public/images/`: Imágenes organizadas por categoría y producto.
2. `src/data/`: JSONs de contenido (`site-home-content.json`, `categories.data.json`, `products.data.json`).
3. `src/actions/`: Server Actions para obtener categorías y productos.
4. `src/components/`: Secciones y tarjetas con Tailwind CSS v4.
5. `src/pages/[lang]/`: Vistas de Home, Categoría y Detalle de Producto.
