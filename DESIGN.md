---
version: alpha
name: Sincero
description: Aliado tecnológico de PyMEs en Latam — capacitación empresarial en herramientas digitales como Excel e IA.
colors:
  # Colores de marca
  primary: "#0BB3A4"
  primary-light: "#75C1E7"
  accent: "#0D15B2"
  deep: "#000050"
  neutral: "#353535"
  ink: "#000000"
  surface: "#FFFFFF"
  surface-secondary: "#F5FAFA"
  # Colores semánticos del sistema
  success: "#156B47"
  success-surface: "#E8F5EE"
  error: "#C62828"
  error-surface: "#FFEBEE"
  warning: "#A85500"
  warning-surface: "#FFF3E0"
  disabled-bg: "#E8E8E8"
  disabled-text: "#595959"
typography:
  headline-lg:
    fontFamily: Poppins
    fontSize: 43px
    fontWeight: 600
    lineHeight: 1.1
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Poppins
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: Poppins
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.3
  subtitle:
    fontFamily: Poppins
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.4
  body-lg:
    fontFamily: Poppins
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.6
  body-md:
    fontFamily: Poppins
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.6
  label-md:
    fontFamily: Poppins
    fontSize: 13px
    fontWeight: 500
    lineHeight: 1.4
  label-sm:
    fontFamily: Poppins
    fontSize: 12px
    fontWeight: 500
    lineHeight: 1.4
rounded:
  sm: 6px
  md: 10px
  lg: 16px
  full: 9999px
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 48px
  2xl: 80px
components:
  # --- Botones ---
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.deep}"
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    padding: 12px 20px
  button-primary-hover:
    backgroundColor: "#09A093"
    textColor: "{colors.deep}"
  button-primary-active:
    backgroundColor: "#078A7E"
    textColor: "{colors.ink}"
  button-primary-disabled:
    backgroundColor: "{colors.disabled-bg}"
    textColor: "{colors.disabled-text}"
  button-secondary:
    backgroundColor: "transparent"
    textColor: "{colors.primary}"
    rounded: "{rounded.md}"
    padding: 12px 20px
  button-secondary-hover:
    backgroundColor: "{colors.surface-secondary}"
    textColor: "{colors.ink}"
  button-secondary-disabled:
    backgroundColor: "transparent"
    textColor: "{colors.disabled-text}"
  button-ghost:
    backgroundColor: "transparent"
    textColor: "{colors.neutral}"
    rounded: "{rounded.md}"
    padding: 12px 20px
  button-ghost-hover:
    backgroundColor: "{colors.surface-secondary}"
    textColor: "{colors.ink}"
  button-danger:
    backgroundColor: "{colors.error}"
    textColor: "{colors.surface}"
    rounded: "{rounded.md}"
    padding: 12px 20px
  # --- Inputs y formularios ---
  input:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.neutral}"
    rounded: "{rounded.md}"
    padding: 12px 16px
  input-focus:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
    padding: 12px 16px
  input-error:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
    padding: 12px 16px
  input-disabled:
    backgroundColor: "{colors.disabled-bg}"
    textColor: "{colors.disabled-text}"
    rounded: "{rounded.md}"
    padding: 12px 16px
  select:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.neutral}"
    rounded: "{rounded.md}"
    padding: 12px 16px
  select-focus:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
    padding: 12px 16px
  checkbox:
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.sm}"
    size: 18px
  checkbox-checked:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.deep}"
    rounded: "{rounded.sm}"
    size: 18px
  checkbox-disabled:
    backgroundColor: "{colors.disabled-bg}"
    rounded: "{rounded.sm}"
    size: 18px
  radio:
    backgroundColor: "{colors.surface}"
    size: 18px
  radio-checked:
    backgroundColor: "{colors.primary}"
    size: 18px
  # --- Cards ---
  card:
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.lg}"
    padding: 24px
  card-dark:
    backgroundColor: "{colors.deep}"
    textColor: "{colors.surface}"
    rounded: "{rounded.lg}"
    padding: 24px
  card-course:
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.lg}"
    padding: 20px
  # --- Badges ---
  badge-info:
    backgroundColor: "{colors.primary-light}"
    textColor: "{colors.deep}"
    rounded: "{rounded.full}"
    padding: 4px 10px
  badge-success:
    backgroundColor: "{colors.success-surface}"
    textColor: "{colors.success}"
    rounded: "{rounded.full}"
    padding: 4px 10px
  badge-error:
    backgroundColor: "{colors.error-surface}"
    textColor: "{colors.error}"
    rounded: "{rounded.full}"
    padding: 4px 10px
  badge-warning:
    backgroundColor: "{colors.warning-surface}"
    textColor: "{colors.warning}"
    rounded: "{rounded.full}"
    padding: 4px 10px
  badge-neutral:
    backgroundColor: "{colors.surface-secondary}"
    textColor: "{colors.neutral}"
    rounded: "{rounded.full}"
    padding: 4px 10px
  # --- Alertas ---
  alert-success:
    backgroundColor: "{colors.success-surface}"
    textColor: "{colors.success}"
    rounded: "{rounded.md}"
    padding: 16px
  alert-error:
    backgroundColor: "{colors.error-surface}"
    textColor: "{colors.error}"
    rounded: "{rounded.md}"
    padding: 16px
  alert-warning:
    backgroundColor: "{colors.warning-surface}"
    textColor: "{colors.warning}"
    rounded: "{rounded.md}"
    padding: 16px
  alert-info:
    backgroundColor: "{colors.surface-secondary}"
    textColor: "{colors.accent}"
    rounded: "{rounded.md}"
    padding: 16px
  # --- Navegación ---
  nav-item:
    backgroundColor: "transparent"
    textColor: "{colors.neutral}"
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    padding: 10px 16px
  nav-item-active:
    backgroundColor: "{colors.surface-secondary}"
    textColor: "{colors.deep}"
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    padding: 10px 16px
  nav-item-hover:
    backgroundColor: "{colors.surface-secondary}"
    textColor: "{colors.ink}"
  # --- Tooltip ---
  tooltip:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.surface}"
    rounded: "{rounded.sm}"
    padding: 6px 12px
  # --- Modal ---
  modal:
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.lg}"
    padding: 32px
  modal-overlay:
    backgroundColor: "#00005080"
  # --- Progreso ---
  progress-bar:
    backgroundColor: "{colors.primary}"
    height: 8px
    rounded: "{rounded.full}"
  progress-bar-track:
    backgroundColor: "{colors.surface-secondary}"
    height: 8px
    rounded: "{rounded.full}"
  progress-bar-complete:
    backgroundColor: "{colors.success}"
    height: 8px
    rounded: "{rounded.full}"
  # --- Tabla ---
  table-header:
    backgroundColor: "{colors.surface-secondary}"
    textColor: "{colors.neutral}"
    typography: "{typography.label-md}"
    padding: 12px 16px
  table-row:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    padding: 14px 16px
  table-row-hover:
    backgroundColor: "{colors.surface-secondary}"
  # --- Misc ---
  link:
    textColor: "{colors.accent}"
  link-hover:
    textColor: "{colors.primary}"
  heading:
    textColor: "{colors.ink}"
  divider:
    backgroundColor: "#E0E0E0"
    height: 1px
---

# DESIGN.md — Sincero

## Overview

Sincero es el aliado tecnológico de PyMEs en Latinoamérica. Acompaña a pequeñas y medianas empresas en su adopción de herramientas digitales — desde capacitación práctica en Excel e IA hasta soluciones que hacen el trabajo cotidiano más eficiente.

La identidad visual de Sincero equilibra **profesionalismo accesible** y **calidez latinoamericana**. No es la frialdad corporativa de las grandes consultoras, ni la informalidad de una startup en modo beta. Sincero se siente como un colega experto que habla claro y ayuda a avanzar.

El UI debe sentirse: **limpio, confiable y humano**. Espacios generosos, jerarquía tipográfica clara, y el teal como ancla visual que comunica crecimiento, claridad y confianza.

### Voz de la marca

La voz escrita de Sincero es:

- Conversacional, pero no informal.
- Experta, pero nunca condescendiente.
- Segura, pero no arrogante.
- Directa, pero no brusca.
- Cercana, pero no invasiva.
- Concisa, pero no fría.
- Consultiva, pero sin presionar.

## Colors

La paleta tiene dos capas: los **colores de marca** definidos por el Brand Book, y los **colores semánticos del sistema** necesarios para estados funcionales (errores, éxitos, advertencias).

### Colores de marca

- **Primary (#0BB3A4) — Teal Sincero:** El color de la marca. Reservado para el elemento de acción más importante de cada pantalla: botones primarios, CTAs, íconos activos, barras de progreso activas y checkboxes. Solo debe haber un elemento `primary` por sección.

- **Primary-light (#75C1E7) — Azul cielo:** Complemento del teal para fondos suaves, badges informativos, estados hover y elementos secundarios. Aporta apertura y frescura sin competir con el primario.

- **Accent (#0D15B2) — Azul intenso:** Para links en texto corrido, énfasis especiales y estados activos que requieren alto contraste sobre fondo blanco. Usar con moderación.

- **Deep (#000050) — Azul marino:** Para secciones de alto impacto, fondos de hero, footers y componentes dark. Es además el color de texto del botón primario (garantiza contraste WCAG AA sobre el teal). Nunca usarlo como color de texto sobre fondo blanco general.

- **Neutral (#353535) — Gris profundo:** El color predeterminado para todo el texto de cuerpo, labels, placeholders y elementos de UI sin acción.

- **Ink (#000000) — Negro puro:** Solo para headings de máximo contraste y texto muy pequeño donde la legibilidad es crítica.

- **Surface (#FFFFFF):** Fondo base de todas las páginas y tarjetas.

- **Surface-secondary (#F5FAFA):** Blanco con tinte teal muy sutil — para fondos alternativos, secciones zebra, filas hover en tablas y fondos de nav activa.

### Colores semánticos del sistema

Estos no son colores de marca sino colores funcionales para estados de UI. No deben aparecer en materiales de marketing ni en elementos decorativos.

- **Success (#1B8C5E):** Para estados de completado, validaciones positivas y progreso finalizado.
- **Error (#C62828):** Para errores de formulario, acciones destructivas y alertas críticas.
- **Warning (#D4700A):** Para advertencias no bloqueantes y estados que requieren atención.
- **Disabled-bg (#E8E8E8) / Disabled-text (#A0A0A0):** Para todos los elementos deshabilitados.

## Typography

Poppins es la única tipografía de Sincero. Es geométrica, moderna y altamente legible — perfecta para un producto técnico que debe sentirse accesible. Raleway puede usarse como fuente alternativa de sistema si Poppins no está disponible, pero Poppins debe ser siempre la primera opción.

La jerarquía usa solo tres pesos: **SemiBold (600)** para títulos y énfasis estructural, **Medium (500)** para subtítulos, labels y navegación, y **Regular (400)** para todo el cuerpo de texto. Nunca usar Bold (700) — SemiBold es el máximo permitido.

- **Headline-lg (43px/600):** Títulos de pantalla principal, heroes y portadas de módulos.
- **Headline-md (28px/600):** Encabezados de secciones, modales y cards de alto nivel.
- **Headline-sm (20px/600):** Subtítulos de sección y nombres de componentes.
- **Subtitle (18px/500):** Texto introductorio, descripciones de sección y captions largas.
- **Body-lg (16px/400):** Texto de lectura prolongada — artículos, lecciones, documentación.
- **Body-md (14px/400):** UI general — párrafos en forms, listados, descripciones de items.
- **Label-md (13px/500) / Label-sm (12px/500):** Etiquetas de campos, metadatos, badges y texto de botones.

Nunca combinar más de dos pesos en una misma vista.

## Layout

Sincero sigue un sistema de 8px. Todos los espaciados son múltiplos de 8, con 4px como medio-paso para ajustes finos.

El layout de escritorio usa un grid de máximo 1200px centrado en pantalla, con márgenes laterales de 48px. El contenido interno se divide en columnas de 12 con gutters de 24px.

Los componentes agrupan su contenido con 24px de padding interno. La respiración entre secciones principales es de 48–80px para crear ritmo visual claro. En móvil, los márgenes laterales se reducen a 16px y el grid colapsa a una sola columna.

## Elevation & Depth

Sincero usa profundidad tonal, no sombras pesadas. Las capas se distinguen mediante contraste de color de fondo:

- **Página base:** `surface` (#FFFFFF) — el plano cero.
- **Elementos elevados (cards, dropdowns, selects):** blanco con borde sutil `rgba(0,0,0,0.08)`.
- **Elementos de máxima jerarquía (modales):** blanco con sombra muy suave `0 4px 24px rgba(0,0,0,0.08)`, sobre un overlay `deep` al 50% de opacidad.

Las secciones de contraste oscuro usan `deep` (#000050) como fondo, con texto en blanco y acciones en `primary`.

## Shapes

Las formas de Sincero son **suavemente redondeadas** — no son esquinas vivas (demasiado corporativo) ni píldoras completas (demasiado casual).

- **sm (6px):** Para checkboxes, chips inline y elementos muy pequeños.
- **md (10px):** El radio estándar — botones, inputs, selects, tooltips.
- **lg (16px):** Para cards, panels, modales y contenedores — aporta calidez.
- **full (9999px):** Para badges pillados, avatares, switches y progress bars.

Nunca mezclar esquinas sharp y redondeadas en la misma vista.

## Components

### Botones

Sincero tiene cuatro variantes de botón. En ninguna pantalla deben coexistir más de un botón primario.

**Primary:** Fondo `primary` (#0BB3A4), texto `deep` (#000050), radius 10px, padding 12px / 20px. El texto oscuro sobre teal garantiza contraste WCAG AA. En hover oscurece a `#09A093`, en active a `#078A7E`.

**Secondary:** Fondo transparente, borde 1.5px `primary`, texto `primary`. Mismo radius y padding. En hover adquiere fondo `surface-secondary`. Es la acción de apoyo cuando ya existe un primario en la vista.

**Ghost:** Fondo transparente, sin borde, texto `neutral`. En hover adquiere fondo `surface-secondary` y texto `ink`. Para acciones terciarias poco prominentes (cancelar, volver, saltar).

**Danger:** Fondo `error` (#C62828), texto blanco. Exclusivo para acciones destructivas o irreversibles (eliminar cuenta, borrar progreso). Siempre debe ir acompañado de un modal de confirmación.

**Estado disabled:** Todos los botones deshabilitados usan fondo `disabled-bg` (#E8E8E8) y texto `disabled-text` (#A0A0A0), sin importar la variante. Cursor `not-allowed`.

### Inputs y campos de texto

Los inputs tienen fondo blanco, borde `rgba(0,0,0,0.15)` de 1px, radius 10px y padding 12px / 16px.

En **focus**, el borde cambia a `primary` (#0BB3A4) de 2px. En **error**, el borde cambia a `error` (#C62828) de 1.5px y aparece un mensaje de ayuda en rojo debajo con `label-sm`. En **disabled**, el fondo cambia a `disabled-bg` y el texto a `disabled-text`.

El label del campo va siempre arriba del input en `label-md` / `neutral`. El texto de ayuda (helper text) va debajo en `label-sm` / `neutral`. El mensaje de error reemplaza al helper text.

### Selects y dropdowns

Los selects siguen las mismas reglas de estilo que los inputs. El dropdown desplegado es una card (`surface`, radius `lg`, sombra `0 4px 24px rgba(0,0,0,0.08)`) con ítems de padding 12px / 16px. El ítem activo usa fondo `surface-secondary` y texto `primary`.

### Checkboxes y radios

Los checkboxes tienen 18x18px con radius `sm` (6px). En estado unchecked: borde 1.5px `rgba(0,0,0,0.3)`, fondo blanco. En checked: fondo `primary`, ícono de check en `deep`. En disabled: fondo `disabled-bg`.

Los radios tienen 18x18px circulares. En checked: punto interior `primary` con borde `primary`. La etiqueta de ambos va en `body-md` / `neutral` a la derecha.

### Cards

**Card base:** Fondo blanco, borde `rgba(0,0,0,0.08)` de 1px, radius 16px, padding 24px. Título en `headline-sm`, descripción en `body-md`.

**Card de curso/módulo:** Misma base con una imagen de portada en la parte superior (radius 16px arriba, 0 abajo). Incluye un progress bar en la parte inferior del contenido para mostrar avance.

**Card dark:** Fondo `deep` (#000050), texto blanco, radius 16px, padding 24px. Para CTAs de alto impacto, destacados o secciones hero. Las acciones dentro de esta card usan `button-primary`.

### Badges y chips

Los badges son píldoras de texto en `label-sm`. Siempre van solos, nunca apilados verticalmente.

- **Info (azul cielo):** Para categorías, etiquetas de contenido, niveles de dificultad.
- **Success (verde):** Para estados completados, validaciones positivas.
- **Error (rojo):** Para estados fallidos o errores.
- **Warning (naranja):** Para estados pendientes o advertencias.
- **Neutral (gris):** Para metadatos sin connotación semántica.

### Alertas

Las alertas son banners de feedback que aparecen en la parte superior de una sección o formulario. Tienen radius 10px, padding 16px y un ícono a la izquierda. El texto principal va en `body-md` y el detalle en `label-sm`.

- **Success:** Fondo `success-surface`, texto `success`, ícono de check.
- **Error:** Fondo `error-surface`, texto `error`, ícono de x.
- **Warning:** Fondo `warning-surface`, texto `warning`, ícono de triángulo.
- **Info:** Fondo `surface-secondary`, texto `accent`, ícono de i.

### Tooltips

Fondo `ink` (#000000), texto blanco en `label-sm`, radius `sm` (6px), padding 6px / 12px. Aparecen sobre hover o focus, nunca sobre click. El delay de aparición es 400ms para evitar tooltips accidentales. Máximo 2 líneas de texto.

### Navegación

Los items de navegación usan `label-md` / `neutral`, fondo transparente, radius 10px, padding 10px / 16px. En hover adquieren fondo `surface-secondary` y texto `ink`. El item activo usa fondo `surface-secondary`, texto `primary` y un indicador lateral de 3px en `primary`.

### Modales

Los modales usan fondo blanco, radius `lg` (16px), padding 32px y sombra `0 4px 24px rgba(0,0,0,0.08)`. El overlay de fondo es `deep` (#000050) al 50% de opacidad. El título del modal va en `headline-sm`, el cuerpo en `body-md`. Los botones de acción van alineados a la derecha: el primario a la derecha, el ghost ("Cancelar") a la izquierda.

Los modales nunca deben superarse entre sí. Si una acción dentro de un modal requiere confirmación, usar un toast o inline feedback en lugar de un segundo modal.

### Progress bar

Las barras de progreso tienen 8px de alto y radius `full`. El track de fondo usa `surface-secondary`, el fill activo usa `primary`. Cuando el progreso llega al 100%, el fill cambia a `success` para señalar completado. Siempre acompañar con un label de porcentaje en `label-sm` / `neutral`.

### Tablas

Los encabezados de tabla usan fondo `surface-secondary`, texto `neutral` en `label-md`, padding 12px / 16px. Las filas de datos usan fondo blanco, texto `ink` en `body-md`, padding 14px / 16px y borde inferior `rgba(0,0,0,0.06)`. En hover la fila adquiere fondo `surface-secondary`. Las tablas siempre deben tener header fijo cuando excedan 6 filas visibles.

### Links

Los links en texto corrido usan `accent` (#0D15B2) sin subrayado en reposo. En hover adquieren subrayado y cambian a `primary`. En contextos oscuros (card-dark, secciones con fondo `deep`) los links usan `primary-light`.

## Do's and Don'ts

### Logo — usos correctos

- Usar el logo en color original sobre fondos claros y sin elementos visuales complejos.
- Usar el logo en blanco sobre fondos oscuros o sobre cualquier fondo con tinte verde de al menos 30%.

### Logo — usos incorrectos

- No aplicar sombras externas, sombras internas ni efectos de bisel al logo.
- No crear contornos (outlines) alrededor del logo.
- No cambiar los colores del logo bajo ninguna circunstancia.
- No alterar las proporciones entre el símbolo y el logotipo.
- No rotar el logo en ningún ángulo.
- No distorsionar ni comprimir el logo.
- No reflejar el logo de forma horizontal o vertical.
- No agregar ni quitar elementos al logo.
- No colocar el logo sobre fondos que comprometan su legibilidad.

### Color

- No usar `primary` (#0BB3A4) en más de un elemento de acción por pantalla o sección.
- No usar `deep` (#000050) como color de texto sobre fondo blanco — es exclusivamente para fondos y para texto de botón primario.
- No usar `accent` (#0D15B2) como color de fondo de botones — es solo para links y énfasis en texto.
- No usar los colores semánticos (`success`, `error`, `warning`) con fines decorativos o de marca.
- No usar colores fuera de la paleta oficial en las interfaces de Sincero.

### Tipografía

- No usar más de dos pesos de Poppins en una misma vista.
- No usar fuentes distintas a Poppins (salvo Raleway como fallback de sistema).
- No usar el peso Bold (700) — SemiBold (600) es el máximo permitido.
- No usar `headline-lg` en más de un elemento por pantalla.

### Componentes

- No apilar dos botones primarios en la misma vista.
- No abrir un modal sobre otro modal — usar toasts o feedback inline.
- No usar el botón `danger` sin un modal de confirmación previo.
- No usar badges apilados verticalmente — usar listas o tablas en su lugar.
- No truncar texto en cards sin un tooltip o vista expandida disponible.
