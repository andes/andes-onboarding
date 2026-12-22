# Tour of Heroes full stack

## Objetivo

Transformar tu Tour of Heroes con Plex en una aplicación cliente-servidor con persistencia real, conservando las funcionalidades que ya desarrollaste.

## Organización del trabajo

Continuá sobre tu repositorio de frontend existente y la [adaptación a Plex](../02-angular/plex/adaptacion-tour-of-heroes.md). Actualizá su rama base antes de crear una rama de trabajo. Creá un proyecto backend independiente; acordá con el equipo dónde versionarlo. No mezcles las dependencias de ambos proyectos. Cada uno debe tener su `.nvmrc`, lockfile y README. Consultá [Fundamentos](../01-fundamentos/index.md) cuando necesites repasar TypeScript, asincronía o Git.

## Etapa 1: primera API

Prepará el [entorno](entorno.md) y creá un endpoint de estado. Tomá como referencia la [estructura del proyecto](entorno.md#estructura-del-proyecto): `index.ts` inicia la API y, desde la primera operación de héroes, las rutas y el controlador van en archivos separados. Todavía no necesitás MongoDB.

**Criterios de aceptación:** `npm run build` termina sin errores; `npm run dev` inicia el servidor y lo reinicia al modificar código; `curl` recibe HTTP 200 y un JSON de estado. El README del backend permite repetir estos pasos.

## Etapa 2: CRUD en memoria

Definí el contrato del héroe a partir de tu aplicación actual, incluyendo clasificación. Implementá los seis casos de la [guía API REST](api-rest.md): listar, obtener, buscar por nombre, crear, actualizar y eliminar. Almacená los héroes en un array del servidor, generá identificadores numéricos únicos y validá las entradas. Probá todas las operaciones sin Angular. Esta API en memoria debe funcionar por sí misma antes de pasar a la integración o a MongoDB.

**Criterios de aceptación:** los seis casos devuelven las respuestas del contrato; una búsqueda sin coincidencias devuelve `[]`; los datos inválidos reciben 400 y los identificadores válidos inexistentes, 404; crear, editar y eliminar cambia lo que devuelve una consulta posterior. Al reiniciar la API, los datos creados en memoria se pierden. Documentá las solicitudes con las que comprobaste cada caso.

## Etapa 3: integrar Angular y Plex

Reemplazá In-memory Web API por tu servidor ya funcional. Configurá CORS y la URL base. Conservá las funciones de Tour of Heroes y de su adaptación a Plex: navegación, consulta, creación, edición, eliminación, clasificación, filtros combinados, ordenamiento, panel de detalle, confirmación de eliminación y estados de carga, éxito y error. Evitá operaciones duplicadas mientras una solicitud está pendiente. Usá Observables y RxJS, sin convertir las solicitudes a Promises.

La búsqueda por nombre debe funcionar mediante la API; la clasificación y el orden pueden resolverse en el cliente si conservan el comportamiento esperado. Verificá que las búsquedas rápidas no muestren resultados de solicitudes anteriores.

**Criterios de aceptación:** el frontend usa la API propia y ya no depende de In-memory Web API; crear, editar, consultar, buscar y eliminar funcionan de extremo a extremo con el almacenamiento en memoria. Los filtros por nombre y clasificación funcionan solos y juntos; al limpiar los filtros vuelve el listado completo. El detalle conserva el contexto del listado, la eliminación cancelada no cambia los datos y las pantallas distinguen carga, vacío, éxito y error. Comprobá también la ausencia de guardados y eliminaciones duplicados.

## Etapa 4: persistencia

Creá el esquema y modelo Hero con [Mongoose](mongodb-mongoose.md). Conectá la API a una base local aislada. Reemplazá el array por consultas al modelo. En las etapas anteriores el `id` era un número generado en memoria; ahora exponé `id` como texto derivado del `_id` de MongoDB. Actualizá tipos, rutas y comparaciones del frontend donde sea necesario. Conservá las operaciones y códigos HTTP de la etapa anterior. No es necesario migrar datos ficticios de la memoria.

Comprobá que los datos permanecen al reiniciar tanto la API como MongoDB usando el mismo directorio de datos. Probá entradas inválidas, identificadores malformados, inexistentes y fallos de conexión. La interfaz debe mostrar errores sin perder innecesariamente el contexto de trabajo.

**Criterios de aceptación:** los seis casos y las funcionalidades de Plex siguen funcionando con MongoDB; el `id` público es textual y corresponde al `_id` del documento, sin un segundo identificador persistido. Las respuestas mantienen los estados acordados, los errores de validación no guardan documentos inválidos y un identificador bien formado pero inexistente devuelve 404. Los datos creados permanecen tras reiniciar la API y MongoDB con el mismo directorio. Una falla de conexión no se presenta como una operación exitosa.

## Criterios de entrega

- Frontend y backend compilan y pueden ejecutarse siguiendo sus README.
- Dependencias y versiones reproducibles, sin credenciales ni datos reales versionados.
- CRUD y búsqueda funcionan con MongoDB; se conservan las funcionalidades Plex.
- Validaciones en servidor y cliente, respuestas HTTP coherentes y manejo de errores.
- Código organizado por responsabilidades, commits descriptivos y cambios revisables.
- Pull Request con descripción, instrucciones de ejecución, casos probados y limitaciones. Adjuntá una demostración breve del flujo completo.

No se requiere autenticación, permisos, Docker, Swagger ni replicar la arquitectura completa de ANDES. No hay una solución única: justificá las decisiones que tomes y consultá Fundamentos cuando lo necesites.
