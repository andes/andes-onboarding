# Actividad práctica: adaptar Tour of Heroes con Plex

Trabajá en **tu repositorio individual de Tour of Heroes ya completado**. La actividad consiste en conservar su comportamiento, adaptar la interfaz con Plex y ampliar algunas funciones. No crees otra aplicación. Antes de comenzar, seguí la [instalación y configuración](instalacion.md) y consultá la [guía de componentes](componentes.md) cuando necesites revisar una API.

## Objetivos de aprendizaje

Al terminar, deberías poder:

- Integrar una biblioteca visual en una aplicación Angular existente sin perder sus rutas ni operaciones.
- Elegir componentes de Plex adecuados para una lista, un formulario y una vista de detalle.
- Modelar una clasificación y combinar criterios de filtrado sin resultados ambiguos.
- Manejar validación, confirmación, carga y errores de forma observable para quien usa la aplicación.
- Explicar tus decisiones técnicas y comprobar el funcionamiento de principio a fin.

## Requisitos funcionales

### Adaptación de la interfaz

- Conservá las funcionalidades originales de Tour of Heroes: navegación, consulta, creación, edición y eliminación de héroes según el alcance del tutorial que completaste.
- Organizá las pantallas principales con `plex-layout` y, donde aporte claridad, `plex-layout-main` y `plex-layout-sidebar`.
- Reemplazá encabezados, botones y campos de texto de las vistas involucradas por `plex-title`, `plex-button` y `plex-text`.
- Presentá el listado de héroes mediante `plex-table`.
- Permití consultar el detalle de un héroe seleccionado desde el listado en un panel lateral, sin perder el contexto de búsqueda.
- Permití ordenar el listado por nombre en sentido ascendente y descendente con las capacidades de `plex-table`.
- Incorporá iconografía de ANDES con nombres presentes en la fuente instalada.
- Adaptá la pantalla de detalle y edición sin perder la posibilidad de regresar al listado ni de guardar cambios.

### Ampliación funcional

- Incorporá una clasificación de héroes elegida mediante `plex-select`. Definí valores ficticios coherentes y cómo se conservan en el modelo.
- Permití filtrar el listado **a la vez** por nombre y clasificación. Los filtros deben poder usarse por separado, en conjunto y limpiarse.
- Validá los datos obligatorios antes de guardar. Una entrada inválida no debe generar una operación de guardado.
- Solicitá confirmación antes de eliminar. Cancelar debe dejar el héroe y el listado sin cambios.
- Evitá operaciones duplicadas de guardado o eliminación mientras haya una operación en curso.
- Mostrá notificaciones de éxito y de error para las operaciones que lo requieran. Un fallo no debe comunicarse como éxito.
- Diferenciá el estado de carga de un listado que terminó de cargar sin resultados.

La clasificación, los mensajes y los estados son parte del análisis de la actividad. Elegí dónde ubicarlos y justificá la decisión; los [ejemplos de componentes](componentes.md) muestran APIs aisladas, no una implementación de estos requisitos.

## Criterios de aceptación

- Las rutas y operaciones previas de Tour of Heroes siguen funcionando después de incorporar Plex.
- El listado y la vista de detalle usan componentes Plex; los estilos y la iconografía cargan en el navegador.
- Al seleccionar un héroe, su detalle aparece en un panel lateral y los filtros y resultados de búsqueda permanecen disponibles.
- El orden por nombre cambia entre ascendente y descendente, manteniendo los filtros activos.
- Los filtros por nombre y clasificación producen resultados correctos tanto individualmente como combinados. Al limpiarlos, vuelve a mostrarse el listado completo.
- La clasificación elegida aparece de forma consistente en la edición y en la consulta posterior de un héroe.
- La validación impide guardar datos obligatorios incompletos y permite guardar al corregirlos.
- La eliminación ocurre únicamente tras confirmar; al cancelar no se elimina ningún elemento.
- Las acciones de guardar y eliminar no disparan solicitudes duplicadas mientras la operación correspondiente sigue en curso.
- Las operaciones exitosas y fallidas muestran mensajes acordes con el resultado real.
- La carga y el listado vacío se reconocen como situaciones distintas.
- Las compilaciones de desarrollo y producción terminan correctamente y el flujo principal se puede demostrar en el navegador.

## Entrega

Trabajá en una rama independiente de tu repositorio individual de Tour of Heroes y presentá los cambios mediante un Pull Request. Acompañalo con una descripción breve de las modificaciones y las comprobaciones realizadas. Actualizá el README con las versiones, los comandos de instalación y ejecución y cualquier decisión necesaria para repetir la prueba. Prepará una demostración al equipo que recorra el listado, los filtros, la edición, la eliminación y los estados de carga y error. Explicá qué conservaste del tutorial, cómo usaste Plex y qué comprobaciones realizaste.
