---
name: senior-friendly-ui
description: Guía de diseño de interfaces optimizadas para personas mayores de 55 años. Prioriza la legibilidad, objetivos de clic amplios, retroalimentación clara y simplificación de procesos cognitivos.
---

# Senior-Friendly UI (Usuarios 55+) - Buenas Prácticas

Esta skill define los estándares de diseño y accesibilidad para aplicaciones dirigidas a adultos mayores, enfocándose en compensar la disminución natural de la visión, capacidad motriz y procesamiento de información compleja.

## 1. Tipografía y Legibilidad (Visión)

*   **Tamaño Mínimo:** NUNCA usar fuentes menores a `14px` (`text-sm`) para contenido relevante. Etiquetas y micro-copy deben ser al menos de `12px` (`text-xs`) con peso `font-bold`.
*   **Contraste:** Mantener un ratio de contraste alto. Evitar grises claros sobre blanco. Preferir `text-gray-700` o `text-gray-900` para texto de lectura.
*   **Jerarquía:** Usar encabezados claros y negritas para resaltar palabras clave. Los usuarios senior suelen escanear buscando términos conocidos.

## 2. Interactividad y Motricidad (Target Size)

*   **Objetivos de Clic:** Los botones y elementos interactivos deben tener un tamaño mínimo de `44x44` píxeles.
*   **Checkboxes & Radios:** Aumentar su escala (mínimo `w-5 h-5` o preferiblemente `w-6 h-6`).
*   **Espaciado:** Incrementar el `padding` y el `gap` entre elementos para evitar clics accidentales.

## 3. Feedback y Control (Cognición)

*   **Confirmación:** Siempre solicitar confirmación para acciones críticas (agendar, eliminar, enviar).
*   **Resúmenes Persistentes:** Si el proceso implica selección múltiple, mostrar un resumen fijo (Sticky) con los totales.
*   **Iconos + Texto:** NUNCA dejar iconos solos. Los iconos deben ir acompañados de una etiqueta de texto que explique su función.

## 4. Estructura y Navegación

*   **Flujo Lineal:** Indicar pasos claros (Paso 1, 2, 3). Evitar navegación compleja o menús ocultos.
*   **Estado del Sistema:** El usuario debe saber siempre dónde está y qué ha seleccionado.

## Ejemplo de Implementación (Tailwind CSS)

```tsx
// ❌ MAL (Difícil para seniors)
<button className="text-[10px] p-1"><span className="material-symbols-outlined">send</span></button>

// ✅ BIEN (Senior Friendly)
<button className="flex items-center gap-3 px-6 py-4 bg-primary text-white rounded-xl active:scale-95">
    <span className="text-base font-bold uppercase tracking-wide">AGENDAR PAGOS</span>
    <span className="material-symbols-outlined text-2xl">send</span>
</button>
```
