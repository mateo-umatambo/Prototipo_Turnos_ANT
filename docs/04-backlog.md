# 04. Backlog (Taller ágil, semana 11)

Backlog del Taller ágil del equipo, con las correcciones de la revisión INVEST. La columna Estado refleja el código publicado al 20 de diciembre de 2026 ([docs/app/website.testant.xml](app/website.testant.xml)).

- **Product Owner y Scrum Master:** los roles rotan cada sprint (tabla al final).

| Id | Historia (Como..., quiero..., para...) | Criterio de aceptación (Dado..., cuando..., entonces...) | Origen (dato o hallazgo, con su n) | MoSCoW | Talla | Sprint | Estado |
|---|---|---|---|---|---|---|---|
| H1 | Como ciudadano, quiero que el sistema valide mi cédula al escribirla para corregir errores antes de continuar. | Dado que estoy en el paso 1, cuando escribo una cédula con código de provincia 25 o con dígito verificador incorrecto, entonces veo un mensaje que dice qué regla falla y no puedo avanzar. | Requisito del caso (paso 1) y encuesta: validación de datos, 11 de 38 menciones. | Debe | S | 1 | Hecha |
| H2 | Como ciudadano, quiero ver las agencias de mi cantón con su disponibilidad para decidir a cuál ir. | Dado que elegí trámite, provincia y cantón, cuando paso al paso 2, entonces veo cada agencia con su semáforo y un texto de disponibilidad, y las agencias sin turnos no se pueden elegir. | Requisito del caso (paso 2) y encuesta: selección de agencia, 7 menciones. | Debe | M | 1 | Hecha |
| H3 | Como funcionario de la agencia, quiero registrar los turnos disponibles por día y hora para que lo que ve el ciudadano sea real. | Dado que inicié sesión como funcionario, cuando registro 10 turnos para el lunes a las 09:00, entonces el ciudadano ve 10 turnos libres en ese horario. | Requisito del caso: la app debe funcionar con disponibilidad real. | Debe | M | 1 | Pendiente |
| H4 | Como ciudadano, quiero un calendario que solo me deje elegir días con turnos para no perder tiempo en días no disponibles. | Dado que elegí una agencia, cuando abro el calendario, entonces los fines de semana, feriados y días sin turnos aparecen en gris y no se pueden seleccionar. | Requisito del caso (paso 3) y encuesta: calendario, 8 menciones. | Debe | M | 2 | En curso |
| H5 | Como ciudadano, quiero ver los horarios en bloques de mañana y tarde, con un filtro, para encontrar rápido mi hora. | Dado que elegí un día, cuando pulso Tarde, entonces solo veo los horarios de la tarde y cuántos quedan libres. | Encuesta: la Tarea 2 (agencia con pocos turnos y horario en la tarde) tuvo la facilidad más baja, 4.35/5. | Debería | S | 2 | Hecha |
| H6 | Como ciudadano, quiero que mi horario quede reservado al confirmar para que nadie más lo tome. | Dado que dos personas eligen el mismo horario, cuando la primera confirma, entonces la segunda ve un aviso de que ya no está disponible y puede elegir otro. | Requisito del caso: un turno por horario. | Debe | L | 2 | Pendiente |
| H7 | Como ciudadano, quiero volver atrás o cambiar un dato del resumen sin perder lo escrito para corregir sin empezar de nuevo. | Dado que llegué al resumen, cuando pulso Cambiar en la fecha y elijo otra hora, entonces vuelvo al resumen con mis demás datos intactos. | Requisito del caso: patrón Safe Exploration de Tidwell. | Debe | S | 3 | Hecha |
| H8 | Como ciudadano, quiero confirmar mi turno con mi correo y celular para recibir el código y el comprobante. | Dado que revisé el resumen, cuando ingreso un correo y un celular válidos y pulso Confirmar, entonces veo mi código de turno y recibo un correo con los datos. | Requisito del caso (paso 4, confirmación). | Debe | M | 3 | En curso |
| H9 | Como ciudadano, quiero descargar mi comprobante en PDF para presentarlo en la agencia. | Dado que mi turno está confirmado, cuando pulso Descargar comprobante, entonces obtengo un PDF con código, trámite, agencia, fecha y hora. | Requisito del caso (pantalla de éxito). | Podría | S | 4 | En curso |
| H10 | Como investigador del equipo, quiero que la app registre éxito, tiempo y errores por tarea para medirla con usuarios. | Dado que un participante hace la Tarea 1, cuando termina o abandona, entonces queda guardado si tuvo éxito, el tiempo en segundos y el número de errores. | Requisito del Progreso 3: medir la app con usuarios. | Debe | M | 3 | Pendiente |
| H11 | Como ciudadano que usa el celular, quiero textos grandes y buen contraste para leer sin esfuerzo. | Dado que abro la app en un celular de 390 px de ancho, cuando recorro los 4 pasos, entonces ningún texto es menor a 16 px y el contraste es de al menos 4.5:1. | Encuesta: colores y legibilidad, 10 de 38 menciones; el 70% usó celular. | Debería | S | 4 | En curso |
| H12 | Como ciudadano, quiero cancelar o reprogramar mi turno para liberar el cupo si no puedo ir. | Dado que tengo un turno confirmado, cuando lo cancelo, entonces el horario vuelve a quedar libre y recibo un correo que confirma la cancelación. | Requisito del caso (gestión del turno); no se usó en las pruebas con usuarios. | No esta vez | L | — | No esta vez |

Estados: Pendiente, En curso, Hecha (cumple su criterio y está publicada), No esta vez.

## Estado en detalle (código publicado al 20 de diciembre)

- **H1, H2, H5, H7: hechas.** La validación rechaza el código de provincia 25 (acepta de 01 a 24 y 30) y el dígito verificador incorrecto; las agencias "Sin turnos" están desactivadas; el filtro Tarde muestra solo ese bloque con los horarios libres; el enlace "Cambiar" del resumen lleva al paso del dato sin perder los demás.
- **H4: en curso.** Los fines de semana, los días pasados y los días sin turnos están en gris y no se pueden elegir. Faltan los feriados.
- **H8: en curso.** Valida correo y celular y muestra el código, pero no envía ningún correo: la página es un prototipo con datos simulados.
- **H9: en curso.** Descarga el comprobante como archivo HTML (`comprobante-ANT-123456.html`), no como PDF.
- **H11: en curso.** La letra base es de 16 px y sube en celular, pero algunos textos pequeños (insignias, leyendas y días de la semana) son de 14 a 15 px. No se midió el contraste con una herramienta.
- **H3, H6 y H10: pendientes.** La disponibilidad, los horarios y el código del turno se simulan en el navegador; no hay funcionario, base de datos, reserva única ni registro de éxito, tiempo y errores.

## Plan de sprints

| Sprint | Semana | Objetivo en una frase | Historias |
|---|---|---|---|
| 1 | 12 (lun 7 al dom 13 dic) | Un ciudadano ingresa su cédula válida y ve agencias con disponibilidad real. | H1, H2, H3 |
| 2 | 13 (lun 14 al dom 20 dic) | El ciudadano elige día y hora, y el sistema reserva el turno sin duplicarlo. | H4, H5, H6 |
| 3 | 14 (lun 4 al dom 10 ene) | El ciudadano confirma su turno, puede corregir sus datos y el equipo ya mide cada tarea. | H7, H8, H10 |
| 4 | 15 (lun 11 al dom 17 ene) | Mejorar la lectura en celular, medir con usuarios y corregir lo que falle. | H9, H11 y pruebas |

H12 queda fuera de los cuatro sprints ("No esta vez"). Del 21 de diciembre al 3 de enero no hay sprint.

## Roles (rotan cada sprint)

| Sprint | Product Owner | Scrum Master |
|---|---|---|
| 1 | Mateo Umatambo | Ana Pillajo |
| 2 | Ana Pillajo | Alejandro Espinoza |
| 3 | Alejandro Espinoza | Martín Calderón |
| 4 | Martín Calderón | Mateo Umatambo |

## Por qué cada historia "Debe" lo es

- **H1:** sin una cédula válida no se identifica al ciudadano, y la validación fue la mejora más pedida.
- **H2:** elegir la agencia con disponibilidad real es el centro del caso.
- **H3:** sin turnos registrados no hay disponibilidad real que mostrar.
- **H4:** sin calendario no se puede elegir la fecha.
- **H6:** sin reserva única, dos personas podrían tener el mismo turno.
- **H7:** evita que el usuario pierda sus datos al corregir.
- **H8:** sin confirmación no existe el turno.
- **H10:** sin medición no se cumple el Progreso 3, que pide medir la app con usuarios.

## Revisión INVEST

Se corrigieron errores de HCI en las historias a partir de las quejas de los encuestados: validación de datos (H1), selección de agencia con disponibilidad (H2), calendario solo con días disponibles (H4), filtro de horarios (H5) y legibilidad y contraste en celular (H11). Punto a vigilar: H6 es la única historia de tamaño L; si en el sprint 2 no cabe, se divide en "bloquear el horario al elegirlo" y "avisar si ya fue tomado".

Tamaño: S = 1 día, M = 2 a 3 días, L = 4 a 5 días de una persona.
