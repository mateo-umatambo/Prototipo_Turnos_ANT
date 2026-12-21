**URL publicada:** https://quitonetworks.com/testant

# Turnos ANT

Rediseño del agendamiento de turnos de licencias de conducir de la Agencia Nacional de Tránsito (ANT, Ecuador), construido como proyecto del Progreso 3 de Interacción Humano-Computador (UDLA). Es un prototipo con datos simulados: no genera turnos reales.

**Equipo:** Mateo Umatambo, Ana Pillajo, Alejandro Espinoza y Martín Calderón.

**Repositorio:** https://github.com/mateo-umatambo/Prototipo_Turnos_ANT

## Qué hace la aplicación

La persona agenda un turno en cuatro pasos cortos y puede volver atrás sin perder sus datos:

1. **Identidad:** escribe su cédula; la página la valida mientras escribe y dice qué regla falla.
2. **Trámite:** elige trámite, provincia y cantón, y ve cada agencia con un semáforo de disponibilidad.
3. **Fecha:** elige el día en un calendario y la hora en bloques de mañana y tarde.
4. **Confirmación:** revisa el resumen (con "Cambiar" en cada dato), deja correo y celular y confirma. Recibe un código y un comprobante.

Se aplican patrones de Tidwell (*Designing Interfaces*, cap. 1): Feedback, Deferred Choices, Instant Gratification, Safe Exploration y restricción de opciones inválidas. La encuesta del P2 (40 respuestas) dio 95% de éxito sin ayuda, satisfacción de 4,6 sobre 5 y SUS de 95 a 100 en tres entrevistas.

## Dónde está cada cosa

| Qué | Dónde |
|---|---|
| Aplicación publicada | https://quitonetworks.com/testant (vista `website.testant` de Odoo 14) |
| Código de la aplicación | [docs/app/website.testant.xml](docs/app/website.testant.xml) |
| Problema, interfaz original y qué es "funcionando" | [docs/00-proyecto.md](docs/00-proyecto.md) |
| Perfil de usuarios, escenario y patrones de Tidwell | [docs/01-persona.md](docs/01-persona.md) |
| Encuesta, SUS y entrevistas | [docs/02-investigacion.md](docs/02-investigacion.md) |
| Pantallas, textos exactos y cambios de la iteración | [docs/03-figma.md](docs/03-figma.md) |
| Historias de usuario, estado y plan de sprints | [docs/04-backlog.md](docs/04-backlog.md) |
| Lo que pasó en cada sprint | [docs/05-sprints.md](docs/05-sprints.md) |
| Declaración de uso de IA | [docs/06-ia.md](docs/06-ia.md) |
| Tecnología, cómo se ejecuta y cómo se publica | [docs/07-tecnologia.md](docs/07-tecnologia.md) |
| Sistema visual | [docs/DESIGN.md](docs/DESIGN.md) |

## Cómo usarla

Abran https://quitonetworks.com/testant en el celular o en el computador. En el paso 1 pueden usar el enlace "Usar una cédula de ejemplo para probar". No hace falta instalar nada.

## Tecnología

HTML, CSS y JavaScript en una sola vista de Odoo 14 del sitio quitonetworks.com, sin librerías ni build y sin guardar datos (todo se simula en el navegador). Los pasos para ejecutarla, publicarla y seguir el proyecto están en [docs/07-tecnologia.md](docs/07-tecnologia.md).

## Estado del backlog

Hechas: H1 (validar cédula), H2 (agencias con disponibilidad), H5 (horarios mañana y tarde) y H7 (volver atrás y cambiar). En curso: H4, H8, H9 y H11. Pendientes: H3, H6 y H10, que necesitan servidor y base de datos. Detalle en [docs/04-backlog.md](docs/04-backlog.md).

## Uso de IA

Se usó Claude (Anthropic) para generar el prototipo, analizar los datos de los encuestados y redactar esta documentación. Qué hizo la IA y qué revisó el equipo está en [docs/06-ia.md](docs/06-ia.md).

## Nota sobre este repositorio

El código de la aplicación vive en Odoo; aquí hay una copia en `docs/app/`. Los archivos `index.html`, `css/`, `js/`, `manifest.json` e `img/` son la plantilla del curso y no son la aplicación publicada.
