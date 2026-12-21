# 03. Pantallas del prototipo (sin Figma)

- **Enlace al archivo de Figma:** no aplica. El prototipo se construyó directamente en código, por eso `docs/figma/` no tiene capturas. Las capturas del prototipo están en la presentación de la iteración.
- **Aplicación publicada:** https://quitonetworks.com/testant
- **Código de la pantalla:** [docs/app/website.testant.xml](app/website.testant.xml)
- **Flujo principal** (en orden): Identidad → Trámite → Fecha → Confirmación → Turno confirmado

Encabezado de todas las pantallas: logo "ANT", "Agencia Nacional de Tránsito" y "Agendamiento de turnos · Licencias de conducir". Título: "Agenda tu turno". Subtítulo: "Completa 4 pasos cortos. Puedes volver atrás sin perder tus datos." Barra de pasos: "Identidad", "Trámite", "Fecha", "Confirmación". Pie: "Prototipo de rediseño con datos simulados. No genera turnos reales."

## Pantallas

### Pantalla 1: Identidad

- **Para qué sirve:** empezar pidiendo solo un dato.
- **Textos exactos:** "¿Cuál es tu número de cédula?"; "Solo necesitamos este dato para empezar."; "¿Por qué solo pedimos la cédula? Para que veas primero los turnos disponibles. El correo y el teléfono los pediremos al final, cuando ya tengas tu turno elegido."; etiqueta "Cédula de identidad"; campo con "10 dígitos"; ayuda "Escribe los 10 dígitos, sin guiones ni espacios."; enlace "Usar una cédula de ejemplo para probar"; botón "Continuar".
- **Mensajes de validación (en tiempo real):**
  - "Llevas N de 10 dígitos. Te faltan M." (o "Te falta 1.")
  - "Los dos primeros dígitos (XX) no son un código de provincia válido. Deben estar entre 01 y 24, o ser 30 si naciste en el exterior."
  - "El tercer dígito debe ser menor a 6. Con 6 o más no corresponde a una cédula de persona natural."
  - "El último dígito no coincide con el que corresponde a esta cédula. Revisa que no haya un número equivocado."
  - "Escribe solo números, sin letras, guiones ni espacios." (si se escribe otro carácter)
  - "Cédula válida", con un visto verde.
- **Qué pasa al tocar cada botón:** "Continuar" lleva al paso 2 solo si la cédula es válida; si no, deja el cursor en el campo con el error visible. El enlace de ejemplo escribe la cédula de prueba 1712345675 (válida según el módulo 10). La tecla Enter equivale a "Continuar".

### Pantalla 2: Trámite y agencia

- **Para qué sirve:** elegir qué trámite hacer y dónde, viendo la disponibilidad.
- **Textos exactos:** "¿Qué trámite necesitas y dónde?"; "Mira la disponibilidad de cada agencia antes de decidir."; "Tipo de trámite" con "Selecciona un trámite", "Renovación de licencia", "Licencia por primera vez", "Duplicado de licencia" y "Canje de licencia extranjera"; "Provincia" (Pichincha, Guayas, Azuay, Manabí, Loja) y "Cantón" (por ejemplo, Quito, Cayambe y Mejía para Pichincha); "Agencias en este cantón"; casilla "Mostrar solo agencias con turnos"; tres agencias (Agencia Matriz, Agencia Sur, Agencia Norte) con distancia y cantidad de turnos; leyenda "Alta disponibilidad", "Pocos turnos", "Sin turnos"; botones "Atrás" y "Continuar".
- **Mensajes de error:** "Elige el tipo de trámite para continuar." y "Elige una agencia con turnos disponibles (verde o amarillo) para continuar."
- **Qué pasa al tocar cada botón:** "Atrás" vuelve al paso 1. "Continuar" lleva al paso 3 si hay trámite y agencia elegidos. Las agencias "Sin turnos" están desactivadas ("Sin cupos en los próximos 60 días"). La casilla oculta esas agencias.

### Pantalla 3: Fecha y hora

- **Para qué sirve:** elegir el día y la hora.
- **Textos exactos:** "Elige el día y la hora"; "[Agencia] · [Cantón]. Los días en gris no están disponibles."; calendario con mes y botones "Mes anterior" y "Mes siguiente" (hasta dos meses adelante); leyenda "Muchos turnos" y "Pocos turnos"; "Selecciona un día disponible para ver los horarios."; al elegir un día: "Horarios para el [fecha]", "Muchos turnos este día: N horarios libres" (o "Pocos turnos"), filtros "Todo el día", "Mañana" y "Tarde", bloques con "N de M horarios libres" y horas de 08:00 a 16:30 cada 30 minutos; botones "Atrás" y "Continuar".
- **Mensajes de error:** "Elige un día disponible en el calendario para continuar." y "Elige una hora para el [fecha] para continuar." Si un bloque no tiene horarios: "No quedan horarios en la [mañana o tarde]. Prueba con la [tarde o mañana]."
- **Qué pasa al tocar cada botón:** "Atrás" vuelve al paso 2 conservando lo elegido. "Continuar" lleva al paso 4 si hay día y hora. Los fines de semana y los días sin turnos aparecen en gris, tachados y sin poder elegirse.

### Pantalla 4: Revisar y confirmar

- **Para qué sirve:** revisar el turno, dejar un contacto y confirmar.
- **Textos exactos:** "Revisa y confirma tu turno"; "Solo falta un contacto para enviarte el comprobante."; resumen con Cédula, Trámite, Agencia, Fecha y Hora, cada uno con el enlace "Cambiar"; "Correo electrónico" (ejemplo "nombre@correo.com") y "Teléfono celular" (ejemplo "0991234567"); botones "Atrás" y "Confirmar turno".
- **Mensajes de validación:**
  - Correo: "Escribe tu correo electrónico.", "El correo no puede tener espacios.", "Falta el símbolo @ en el correo.", "Falta el nombre antes del @.", "Falta el dominio después del @, por ejemplo gmail.com.", "Revisa el dominio: debe verse como gmail.com o espe.edu.ec." y "Correo válido".
  - Teléfono: "Escribe tu número de celular.", "El celular debe empezar con 09.", "Llevas N de 10 dígitos. Te faltan M." y "Teléfono válido".
- **Qué pasa al tocar cada botón:** "Cambiar" lleva al paso donde está ese dato, sin perder lo demás. "Atrás" vuelve al paso 3. "Confirmar turno" valida correo y celular, muestra "Confirmando…" durante casi un segundo y lleva a la pantalla de éxito.

### Pantalla 5: Turno confirmado

- **Para qué sirve:** dar la certeza de que el turno quedó agendado.
- **Textos exactos:** "¡Tu turno está confirmado!"; "Enviamos el comprobante a [correo]"; código con formato ANT-123456; "Presenta este código y tu cédula en la agencia."; resumen del turno; botones "Descargar comprobante" y "Agendar otro turno".
- **Qué pasa al tocar cada botón:** "Descargar comprobante" baja un archivo `comprobante-ANT-123456.html` con el código, la cédula, el trámite, la agencia, la fecha, la hora, el correo y el teléfono. "Agendar otro turno" borra los datos y vuelve al paso 1.

## Cambios de la iteración respecto a la versión evaluada

Cada cambio responde a un dato de la encuesta (n = 40):

| Cambio | Dato que lo justifica | Pantalla |
|---|---|---|
| Letra más grande y más contraste en celular | 10 de 38 pidieron mejorar colores y legibilidad, 6 de 38 los textos, y el único comentario negativo fue "Tamaño de textos". 28 de 40 (70%) probaron desde celular | Todas |
| Validación descriptiva en tiempo real, con el error bajo el campo | 11 de 38 señalaron la validación de datos como la principal mejora; 6 de 40 (14%) cometieron al menos un error | 1 y 4 |
| Horarios en bloques Mañana y Tarde, filtro de agencias y texto junto al semáforo | Calendario (8 de 38) y selección de agencia (7 de 38) fueron las áreas más señaladas; la Tarea 2 tuvo la facilidad más baja, 4,35 de 5 | 2 y 3 |
| Texto guía "¿Por qué solo pedimos la cédula?" | "Solo pedir la cédula al inicio" fue el patrón peor valorado (4,50 de 5) y 2 de 40 (5%) necesitaron ayuda | 1 |
