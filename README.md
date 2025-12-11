## Actividad #5: Resolución de Ejercicios
**Autor:** KENING GALLARDO SANCHEZ
**Universidad:** Universidad Técnica de Manabí
**Objetivo:** Diseño y desarrollo de una biblioteca UI modular y escalable usando CSS avanzado.

---

## 1. Componentes Incluidos (Mínimo 6)

Esta biblioteca incluye los siguientes 8 componentes, todos responsivos y estilizados con Variables CSS, Flexbox, Grid, Transiciones y Animaciones:

1.  **ui-button:** Botones Estelares (Primario, Secundario, Disabled).
2.  **ui-card:** Tarjeta de Navegación con efecto translúcido.
3.  **ui-form:** Campos de formulario estilizados (Input, Checkbox, Select).
4.  **ui-navbar:** Menú de Exploración responsivo (Usa `backdrop-filter`).
5.  **ui-modal:** Ventana emergente con animación de entrada (`@keyframes`).
6.  **ui-badge:** Píldoras/Etiquetas de estado.
7.  **ui-accordion:** Sistema de Acordeón para contenido oculto.
8.  **ui-tooltip:** Tooltip/Alerta contextual.

## 2. Convención de Nombres (BEM)

Se ha utilizado una convención de nombres similar a BEM para asegurar la claridad y evitar colisiones de estilos: `ui-[Bloque]__[Elemento]--[Modificador]`.

## 3. Guía de Uso Rápida

Para integrar Astro-UI en cualquier proyecto HTML:

### Paso 1: Enlazar los Estilos

Añade la siguiente línea en la sección `<head>` de tu documento HTML:

```html
<link rel="stylesheet" href="path/to/Astro-UI/styles/main.css">