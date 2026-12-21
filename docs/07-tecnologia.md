# 07. Tecnología

## Qué usamos y por qué

- **Tecnología:** una sola vista de Odoo 14 Community llamada `website.testant` (con el diseño `website.layout`) del sitio quitonetworks.com. Contiene el HTML, el CSS y el JavaScript de la aplicación, sin librerías ni paso de build. La única dependencia externa es la tipografía Inter, que se carga desde Google Fonts con `@import`.
- **Herramienta de IA:** Claude (Anthropic), ver [06-ia.md](06-ia.md).
- **Dónde se publica:** https://quitonetworks.com/testant
- **Ventaja:** es un solo archivo sin dependencias y se publica en el sitio que el equipo ya administra, sin crear un hosting nuevo.
- **Limitación:** no guarda nada. Los datos (agencias, disponibilidad, horarios y código del turno) se simulan en el navegador y viven en una variable de JavaScript, así que al recargar la página se pierde lo escrito. Tampoco hay servidor ni base de datos.

## Cómo se ejecuta

No hace falta instalar nada. Abrir https://quitonetworks.com/testant en cualquier navegador, en el celular o en el computador. En el paso 1 se puede usar "Usar una cédula de ejemplo para probar" (1712345675).

Para ver el código en local, el archivo [docs/app/website.testant.xml](app/website.testant.xml) es la vista completa. Para abrirla fuera de Odoo basta con copiar lo que hay entre `<style>` y `</script>` a un `.html` con la estructura mínima (`<html lang="es">`, `<meta charset="utf-8">` y una etiqueta viewport).

## Cómo se publica

1. Entrar al sitio quitonetworks.com como administrador y activar el modo desarrollador de Odoo.
2. Ir a Ajustes → Técnico → Interfaz de usuario → Vistas y abrir `website.testant`.
3. Pegar el contenido de [docs/app/website.testant.xml](app/website.testant.xml) en el campo Arquitectura y guardar.
4. Recargar https://quitonetworks.com/testant para ver el cambio.

## Qué tendría que saber otra persona para seguir

- **Dónde está cada parte:** todo está en `docs/app/website.testant.xml`. Los estilos van en el bloque `<style>` con la clase raíz `.ant-app`; el HTML tiene una `<section class="ant-step" data-step="N">` por pantalla (pasos 1 a 4 y la pantalla de éxito, paso 5); la lógica está en el `<script>` al final.
- **Cómo se guardan los datos:** en un objeto `S` dentro del script (cédula, trámite, provincia, cantón, agencia, fecha, hora, correo, teléfono y código). No se usa `localStorage` ni servidor.
- **Datos simulados:** las provincias y cantones están en el objeto `GEO` (Pichincha, Guayas, Azuay, Manabí y Loja); las tres agencias (Matriz, Sur y Norte) rotan su nivel de disponibilidad según el cantón; los horarios libres salen de la función `rnd`, un valor pseudoaleatorio fijo por fecha; el código del turno es `ANT-` más seis dígitos al azar.
- **Validación de la cédula:** función `validarCedula`; acepta provincia 01 a 24 o 30, tercer dígito menor a 6 y dígito verificador por módulo 10.
- **Accesibilidad que ya tiene:** etiquetas en todos los campos, errores con `role="alert"` y `aria-invalid`, avisos con `aria-live`, foco visible, foco al título de cada paso, `aria-current` en el paso activo, `aria-label` con la disponibilidad en cada día del calendario, teclado con Enter en la cédula y respeto de `prefers-reduced-motion`.
- **Accesibilidad pendiente:** no hay ajuste de tamaño de letra ni modo de lectura fácil (W3C COGA); algunos textos son de 14 a 15 px; no se midió el contraste con una herramienta. La etiqueta viewport la pone el diseño de Odoo (no está en esta vista); al leer la página publicada, parece desactivar el zoom del usuario (`user-scalable=no`), conviene revisarla.
- **Pendiente de construir:** H3, H6 y H10 del backlog necesitan servidor y base de datos ([04-backlog.md](04-backlog.md)).
- **Este repositorio:** guarda la documentación en `docs/` y una copia del código en `docs/app/`. Los archivos `index.html`, `css/`, `js/`, `manifest.json` e `img/` son la plantilla del curso y no son la aplicación publicada.
- **Encabezado de Odoo:** encima de la aplicación aparece el menú del sitio quitonetworks.com y un botón flotante de WhatsApp; no forman parte de esta vista.

Este repositorio y esta documentación no contienen claves, tokens ni contraseñas.
