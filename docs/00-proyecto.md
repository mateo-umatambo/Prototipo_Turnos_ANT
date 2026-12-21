# 00. El proyecto

## Nombre de la aplicación

**Turnos ANT.** En la página se ve el título "Agenda tu turno", con el encabezado "Agencia Nacional de Tránsito · Agendamiento de turnos · Licencias de conducir". El repositorio se llama Prototipo_Turnos_ANT.

**Equipo:** Mateo Umatambo, Ana Pillajo, Alejandro Espinoza y Martín Calderón (HCI, UDLA).

## El problema

Agendar un turno para trámites de licencia de conducir en la web de la Agencia Nacional de Tránsito (ANT, Ecuador). De los 40 encuestados, 33 (82%) ya habían agendado un turno en la web actual de la ANT y 3 lo habían hecho de forma presencial o por teléfono, por lo que pudieron comparar el rediseño con la experiencia real.

La propuesta es un asistente de 4 pasos cortos (identidad, trámite, fecha y confirmación) en el que se puede volver atrás sin perder datos. La iteración actual corrige lo que señalaron la encuesta, las entrevistas y el SUS, aplicando los principios de Tidwell (cap. 1).

## La interfaz original

- **Qué es:** el agendamiento de turnos para licencias de conducir de la web de la ANT. Sin dato registrado: el enlace exacto de la interfaz original.
- **Tareas de prueba del P2:**
  - **T1:** renovar la licencia en la Agencia Matriz (tarea principal).
  - **T2:** elegir una agencia con pocos turnos y un horario en la tarde.
  - **T3:** cambiar la agencia desde el resumen y descargar el comprobante.
- **Captura:** no se guardó una captura de la interfaz original. Las capturas del prototipo están en la presentación de la iteración.

## Qué significa "funcionando" en este proyecto

Estado de los cinco puntos del Progreso 3 al 20 de diciembre de 2026:

| # | Punto | Estado |
|---|---|---|
| 1 | Se abre desde una URL pública en el laboratorio y en un celular | Sí: https://quitonetworks.com/testant, página que se adapta al celular (menos de 640 px) y al computador |
| 2 | Las tareas de prueba se completan de principio a fin con datos que se guardan | Parcial: se completan T1, T2 y T3 con datos simulados, pero no se guarda nada: no usa `localStorage` ni base de datos, y al recargar la página se pierde lo escrito |
| 3 | Cada cambio responde a un hallazgo del P1 o a un dato del P2 | Sí: los cuatro cambios de la iteración tienen su dato de la encuesta (ver [03-figma.md](03-figma.md)) |
| 4 | Accesibilidad cognitiva (W3C COGA) | Parcial: un paso por pantalla, frases cortas, errores que dicen cómo corregir y texto junto al color. Faltan un ajuste de tamaño de letra y un modo de lectura fácil (ver [07-tecnologia.md](07-tecnologia.md)) |
| 5 | Repositorio con el código y declaración de IA | Sí: el código está en [docs/app/website.testant.xml](app/website.testant.xml) y la declaración en [06-ia.md](06-ia.md) |

## Fuera de alcance por ahora

- Cancelar o reprogramar un turno (H12, "No esta vez").
- Envío real de correos o mensajes: la página dice "Prototipo de rediseño con datos simulados. No genera turnos reales."
- Pagos y validación contra sistemas de la ANT o del Registro Civil.

Las historias H3 (funcionario registra turnos), H6 (reserva única) y H10 (medición por tarea) siguen en el backlog sin construirse; ver [04-backlog.md](04-backlog.md).
