# 05. Sprints

Un bloque por sprint. Se actualiza al terminar cada historia y se revisa al cerrar el sprint ([prompts/04-cerrar-sprint.md](../prompts/04-cerrar-sprint.md)). Estados tomados del código publicado al 20 de diciembre de 2026.

## Sprint 1 (semana 12, del 7 al 13 de diciembre)

- **Objetivo:** un ciudadano ingresa su cédula válida y ve agencias con disponibilidad real.
- **Historias:** H1, H2 y H3 de [04-backlog.md](04-backlog.md).
- **Product Owner:** Mateo Umatambo. **Scrum Master:** Ana Pillajo.

### Qué se hizo

| Historia | Qué se construyó | Responsable | Quién la revisó | Commit |
|---|---|---|---|---|
| H1 | Validación de la cédula en tiempo real: contador de dígitos, reglas de provincia (01 a 24 o 30), tercer dígito y dígito verificador (módulo 10), mensaje bajo el campo y visto verde; no avanza si es inválida | Mateo Umatambo | Sin dato registrado | No aplica: el código vive en Odoo |
| H2 | Paso 2: trámite, provincia, cantón y tres agencias con semáforo y texto de disponibilidad; las agencias sin turnos están desactivadas; casilla "Mostrar solo agencias con turnos" | Ana Pillajo | Sin dato registrado | No aplica |
| H3 | No se construyó. La disponibilidad se simula en el navegador: no hay inicio de sesión de funcionario ni base de datos | Alejandro Espinoza y Martín Calderón | No aplica | No aplica |

### Prueba con el equipo vecino (ficha de la clase)

- **¿Terminó la tarea?** Sin dato registrado.
- **Dónde se trabó:** Sin dato registrado.
- **Sugerencia:** Sin dato registrado.

### Diferencias con el Figma y decisión

No hay Figma de referencia. Las diferencias son con el plan del backlog:

| Diferencia | ¿La dejamos o la corregimos? | Dato o razón |
|---|---|---|
| H3 quedó sin construir: la disponibilidad no es real | Sin decisión registrada: pasarla a un sprint posterior o marcarla "No esta vez" | La página es un prototipo con datos simulados ("No genera turnos reales") |

### Fidelidad al cerrar el sprint

- **Cómo se ve:** no aplica, no hay Figma con el cual comparar.
- **Qué hace:** media. Recorre los cuatro pasos y confirma el turno, pero con datos simulados y sin guardar nada.

### Al cerrar: qué sigue y qué nos frena

- **Sigue:** el calendario y los horarios (sprint 2).
- **Nos frena:** construir la disponibilidad real exige un servidor y una base de datos, que el equipo no ha agregado.

## Sprint 2 (semana 13, del 14 al 20 de diciembre)

- **Objetivo:** el ciudadano elige día y hora, y el sistema reserva el turno sin duplicarlo.
- **Historias:** H4, H5 y H6.
- **Product Owner:** Ana Pillajo. **Scrum Master:** Alejandro Espinoza.

### Qué se hizo

| Historia | Qué se construyó | Estado |
|---|---|---|
| H4 | Calendario de hasta dos meses con fines de semana, días pasados y días sin turnos en gris y tachados; punto verde o amarillo según la cantidad de turnos | En curso: faltan los feriados |
| H5 | Horarios de 08:00 a 16:30 en bloques Mañana y Tarde, con filtro "Todo el día", "Mañana" y "Tarde" y conteo de horarios libres | Hecha |
| H6 | No se construyó: los horarios libres se calculan con un valor simulado y no se reservan | Pendiente |

### Adelantado de sprints posteriores

- **H7 (hecha):** enlace "Cambiar" en el resumen y botón "Atrás" sin perder datos.
- **H8 (en curso):** confirmación con correo y celular validados y código del turno; no envía correo.
- **H9 (en curso):** descarga del comprobante, como archivo HTML y no como PDF.
- **H11 (en curso):** letra más grande y más contraste en celular.

### Al cerrar: qué sigue y qué nos frena

- **Sigue:** del 21 de diciembre al 3 de enero no hay sprint. El sprint 3 empieza el 4 de enero (H8, H10 y lo que falte de H6) y el proyecto se expone la primera semana de enero.
- **Nos frena:** H6 y H10 necesitan guardar datos (reserva única y registro de éxito, tiempo y errores), y la página hoy no guarda nada.

## Sprint 3 (semana 14, del 4 al 10 de enero) y sprint 4 (semana 15, del 11 al 17 de enero)

Planeados, todavía sin empezar.

- **Sprint 3:** el ciudadano confirma su turno, puede corregir sus datos y el equipo ya mide cada tarea (H7, H8 y H10). PO: Alejandro Espinoza; SM: Martín Calderón.
- **Sprint 4:** mejorar la lectura en celular, medir con usuarios (10 personas, al menos 5 de 35 años o más) y corregir lo que falle (H9, H11 y pruebas). PO: Martín Calderón; SM: Mateo Umatambo.
