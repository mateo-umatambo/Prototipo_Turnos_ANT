---
version: alpha
name: Turnos ANT
description: Institucional, clara y tranquila, un paso corto por pantalla, para personas que quieren sacar un turno de licencia sin perder tiempo.
colors:
  primary: "#003366"
  primary-dark: "#00264d"
  accent: "#0b5cab"
  on-primary: "#ffffff"
  surface: "#ffffff"
  surface-alt: "#f2f4f8"
  on-surface: "#17233a"
  on-surface-muted: "#475467"
  line: "#d9dfe8"
  success: "#1b8a3a"
  success-bg: "#e6f5ea"
  warning: "#f2a900"
  warning-bg: "#fff5d6"
  warning-ink: "#6b4a00"
  error: "#c9302c"
  error-bg: "#fdeaea"
  focus: "#7fb2ee"
typography:
  title:
    fontFamily: Inter
    fontSize: 25.6px
    fontWeight: 700
    lineHeight: 1.5
  step-title:
    fontFamily: Inter
    fontSize: 21.6px
    fontWeight: 700
    lineHeight: 1.5
  body:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  label:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 600
    lineHeight: 1.5
rounded:
  md: 10px
  lg: 12px
  xl: 16px
  pill: 999px
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  touch-target: 44px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label}"
    rounded: "{rounded.md}"
    height: 52px
  button-ghost:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.primary}"
    typography: "{typography.label}"
    rounded: "{rounded.md}"
    height: 52px
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.xl}"
    padding: 32px
  input:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.md}"
    height: 52px
---

# DESIGN.md

Sistema visual de la app, en el formato [DESIGN.md](https://github.com/google-labs-code/design.md). Los valores del encabezado salen del CSS de la aplicación publicada, que está en [docs/app/website.testant.xml](app/website.testant.xml) (variables `--navy`, `--blue`, `--ok`, `--warn` y `--bad` de la clase `.ant-app`). Los archivos `css/tokens.css` e `index.html` de este repositorio son la plantilla del curso y no se usan en la app.

## Overview

La interfaz debe sentirse institucional, clara y tranquila. Está pensada para personas que necesitan un trámite de licencia de conducir y quieren resolver el turno en pocos pasos, sin llenar un formulario largo: un paso por pantalla, preguntas cortas y ayuda bajo cada campo. Se ve bien en el celular (menos de 640 px) y en el computador, con un ancho máximo de 880 px.

## Colors

- `primary` (azul marino): encabezado, barra de pasos, títulos y el botón principal de cada pantalla ("Continuar" y "Confirmar turno"). Una franja amarilla (`warning`) cierra el encabezado.
- `accent`: enlaces, bordes al enfocar un campo y agencias o fechas al pasar el cursor.
- `success`, `warning` y `error`: semáforo de disponibilidad ("Alta disponibilidad", "Pocos turnos", "Sin turnos"), confirmación y errores de validación.
- `focus`: contorno de 3 px visible al navegar con teclado.
- La disponibilidad nunca se comunica solo con color: cada estado lleva texto, y los días y horas sin turnos aparecen en gris y tachados.

## Typography

Inter (400, 500, 600 y 700), cargada desde Google Fonts, con respaldo en Roboto y en la fuente del sistema. Texto base de 16 px; título de página de 25,6 px (20,8 px en celular); títulos de paso de 21,6 px. Hay textos secundarios de 14 a 15 px (insignias, leyendas y días de la semana) que quedan por debajo de los 16 px del criterio de H11.

## Layout

Celular primero, una columna, con un ancho máximo de 880 px y un solo punto de quiebre en 640 px.

**Vista:** `todas`. En celular los botones pasan a ocupar todo el ancho, la barra de pasos muestra solo el nombre del paso activo y los campos de correo y teléfono se apilan en una columna.

## Components

- **Barra de pasos:** cuatro círculos numerados (Identidad, Trámite, Fecha, Confirmación); el activo va relleno y con halo, los terminados llevan un visto.
- **Botón principal:** azul marino, 52 px de alto, un solo botón principal por pantalla, junto a "Atrás" como botón de contorno. Desactivado en gris mientras se confirma ("Confirmando…").
- **Campos:** etiqueta visible, caja de 52 px, ayuda debajo y mensaje de error bajo el campo; borde verde y visto cuando es válido, borde rojo cuando no. El campo de cédula es de 64 px, con letra grande y separación entre dígitos.
- **Agencias:** tarjetas seleccionables (`role="radio"`) con punto de semáforo, nombre, distancia, turnos y una insignia con texto; las "Sin turnos" están desactivadas.
- **Calendario:** cuadrícula de 7 columnas con puntos verde y amarillo; los días no disponibles van en gris y tachados.
- **Horarios:** filtros tipo píldora ("Todo el día", "Mañana", "Tarde") y botones de 44 px de alto agrupados por bloque; los no libres van tachados.
- **Resumen:** tarjeta con cada dato y un enlace "Cambiar".
- **Pantalla de éxito:** círculo verde con visto, código con borde punteado, resumen y dos botones ("Descargar comprobante" y "Agendar otro turno").
- **Alerta:** recuadro rojo con borde izquierdo grueso y `role="alert"`.

## Do's and Don'ts

- Sí: un solo botón principal por pantalla.
- Sí: pedir un dato por paso y dejar el correo y el teléfono para el final.
- Sí: mensajes de error que dicen qué regla falla y cómo corregirla, bajo el campo.
- Sí: objetivos táctiles de 44 px o más y foco visible.
- No: comunicar algo solo con color (agregar texto).
- No: perder los datos al volver atrás o al cambiar un dato del resumen.
- No: usar letra menor a 16 px en textos que la persona necesita para decidir.
