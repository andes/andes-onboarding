# API REST

## Objetivo

Diseñar un contrato HTTP claro para consultar y modificar recursos.

## Métodos y respuestas

| Método | Ruta | Resultado esperado |
| --- | --- | --- |
| GET | `/api/heroes` | 200, listado |
| GET | `/api/heroes/:id` | 200, recurso; 404 si no existe |
| GET | `/api/heroes?name=...` | 200, listado filtrado |
| POST | `/api/heroes` | 201, recurso creado |
| PUT | `/api/heroes/:id` | 200, recurso actualizado; 404 si no existe |
| DELETE | `/api/heroes/:id` | 204, sin cuerpo; 404 si no existe |

PUT se utilizará para actualizar la representación editable completa del héroe, incluida su clasificación. Una búsqueda sin coincidencias devuelve un array vacío, no un error. La clasificación y el orden pueden seguir resolviéndose en Angular si conservan el comportamiento requerido en la [actividad de Plex](../02-angular/plex/adaptacion-tour-of-heroes.md); la búsqueda por nombre debe pasar por la API.

`req.params` contiene parámetros de ruta, `req.query` parámetros de consulta y `req.body` el cuerpo recibido. Todos son datos externos y requieren validación. Un 400 indica una entrada inválida, 404 un recurso inexistente y 500 un fallo inesperado. Conservá esas respuestas al cambiar el almacenamiento en memoria por MongoDB.

Definí con tu modelo qué campos editables viajan en POST y PUT y qué campos devuelve la API. El `id` del Tour of Heroes original es numérico durante la etapa en memoria. Al incorporar MongoDB, el cliente recibirá un `id` textual derivado de `_id`: se conserva el nombre público del campo y cambia su tipo, sin guardar dos identificadores independientes. Adaptá las comparaciones y los tipos del frontend en esa etapa; [MongoDB y Mongoose](mongodb-mongoose.md#identificadores) explica la diferencia.

## Validación

Por ejemplo, una función que valida un nombre recibido sin confiar en su tipo declarado:

```typescript
function nombreValido(value: unknown): value is string {
    return typeof value === 'string' && value.trim().length > 0;
}
```

Definí los campos admitidos y no copies indiscriminadamente el cuerpo recibido a un documento. Validá también la clasificación según las opciones de tu aplicación. En memoria, verificá que el identificador numérico sea válido y único; en MongoDB cambiará su representación.

## Probar la API

```bash
curl -i http://127.0.0.1:3182/api/heroes
curl -i 'http://127.0.0.1:3182/api/heroes?name=bat'
curl -i -X POST http://127.0.0.1:3182/api/heroes \
  -H 'Content-Type: application/json' \
  -d '{"name":"Bat","classification":"ejemplo"}'
```

El último cuerpo es ilustrativo: ajustá la clasificación y sus valores al modelo de tu Tour of Heroes. Probá también entradas inválidas, identificadores malformados y recursos inexistentes. Antes de conectar Angular, comprobá los seis casos con la [API en memoria](tour-of-heroes-full-stack.md#etapa-2-crud-en-memoria).

## Comunicación con Angular

El navegador aplica restricciones de origen. Si Angular se ejecuta en `http://localhost:4200` y la API en otro puerto, configurá CORS antes de las rutas. Un middleware puede enviar `Access-Control-Allow-Origin` solo para ese origen, declarar `Content-Type` y los métodos GET, POST, PUT, DELETE y OPTIONS, y responder 204 a OPTIONS. Una solicitud desde otro origen no debe recibir la cabecera que habilita CORS. Si usás otro origen local, ajustá la configuración explícitamente. CORS no es autenticación ni protege por sí solo la API de otros clientes.

En Angular conservá `HttpClient`, Observables, RxJS y suscripciones. Eliminá el registro de In-memory Web API cuando pases al servidor real. Configurá la URL base en un lugar central y respetá los estados de carga, éxito y error de la interfaz. La [actividad full stack](tour-of-heroes-full-stack.md) reúne las comprobaciones de integración.

## Ejercicio opcional

Diseñá una tabla de casos de prueba con método, URL, cuerpo, estado esperado y resultado. Incluí operaciones exitosas y fallidas.

## Conocimientos esperados

Distinguir métodos, parámetros, cuerpos y estados HTTP; definir un contrato y probarlo sin depender del frontend.
