# 01. Persona y hallazgos del Progreso 1

## Persona

El equipo no definió una persona con nombre. El perfil sale de las 40 respuestas de la encuesta (14 y 15 de noviembre de 2026) y de 3 entrevistas con SUS (22 de noviembre).

| Campo | Contenido |
|---|---|
| Nombre y edad | Sin persona con nombre. Edad de los encuestados: menos de 18, 3; de 18 a 24, 19 (48%); de 25 a 34, 7; de 35 o más, 11 |
| Ocupación y contexto | Personas que necesitan un trámite de licencia de conducir (renovación, primera vez, duplicado o canje de licencia extranjera) y piden turno en la web de la ANT |
| Objetivo con la interfaz | Conseguir un turno en la agencia, el día y la hora que les sirvan, y saber que quedó agendado |
| Frustraciones | Lo que pidieron mejorar (38 respondieron): validación de datos, 11; colores y legibilidad, 10; calendario, 8; selección de agencia, 7; textos, 6. El único comentario abierto negativo fue "Tamaño de textos" |
| Dispositivo y habilidades | Celular: 28 de 40 (70%); computador: 12 de 40. Ya habían agendado en la web de la ANT: 33 de 40 (82%); nunca: 4 de 40 |
| De dónde sale | Encuesta de 40 respuestas y 3 entrevistas ([02-investigacion.md](02-investigacion.md)) |

## Escenario

Una persona necesita renovar su licencia. Abre la página en su celular y ve "Agenda tu turno" con cuatro pasos. Escribe solo su cédula y, mientras escribe, la página le dice cuántos dígitos lleva y le marca en verde cuando es válida. En el paso 2 elige "Renovación de licencia", su provincia y su cantón, y ve cada agencia con un semáforo y un texto: "Alta disponibilidad", "Pocos turnos" o "Sin turnos". Elige una agencia con turnos y en el paso 3 toca un día del calendario, donde los días sin turnos están en gris y tachados. Ve los horarios en bloques de Mañana y Tarde, y elige una hora. En el paso 4 revisa un resumen donde puede tocar "Cambiar" en cualquier dato, escribe su correo y su celular y toca "Confirmar turno". La pantalla le dice "¡Tu turno está confirmado!", le da un código (por ejemplo, ANT-123456) y le deja descargar el comprobante.

## Hallazgos de la evaluación heurística (Nielsen)

Sin dato registrado: la tabla de hallazgos heurísticos del Progreso 1 (heurística, pantalla y gravedad de 0 a 4) no se copió a este repositorio.

## Patrones de Tidwell que usaron

Cada patrón con la valoración de la encuesta (escala de 1 a 5, n = 40):

| Patrón | Dónde se aplica | Valoración |
|---|---|---|
| Feedback | Barra de progreso de cuatro pasos (Identidad, Trámite, Fecha, Confirmación) | 4,60 |
| Deferred Choices | Solo se pide la cédula al inicio; correo y teléfono al final. En la iteración se agregó el texto guía "¿Por qué solo pedimos la cédula?" | 4,50 |
| Feedback | Contador de dígitos de la cédula y visto verde cuando es válida | 4,58 |
| Instant Gratification | Semáforo de disponibilidad de cada agencia, con texto | 4,60 |
| Restricción de opciones inválidas | Días y horas en gris o tachados cuando no están disponibles | 4,60 |
| Safe Exploration | Botón "Atrás" y enlace "Cambiar" en el resumen; cédula de ejemplo para probar | 4,53 |
| Feedback | Pantalla final con código y comprobante | 4,55 |
