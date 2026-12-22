# Node.js y Express

## Objetivo

Comprender cómo se organiza una API pequeña y cómo procesa solicitudes.

## Rutas y controladores

Una ruta relaciona un método HTTP y una URL con una función. Un controlador recibe la solicitud, coordina la operación y construye la respuesta. No es necesario crear una capa adicional por cada función: separá responsabilidades cuando aporten claridad.

La [estructura del proyecto](entorno.md#estructura-del-proyecto) usa `src/index.ts` como punto de entrada. Desde la primera operación de héroes, separá `hero.routes.ts`, que recibe las solicitudes, de `hero.controller.ts`, que realiza la operación. Incorporá el esquema y la conexión al llegar a MongoDB. Esta organización pequeña toma la separación por dominio de ANDES sin copiar toda su arquitectura. Si necesitás repasar importaciones y exportaciones, consultá [Módulos](../01-fundamentos/modulos.md).

Ejemplo independiente de router:

```typescript
import * as express from 'express';

const router = express.Router();
router.get('/', (req, res) => {
    res.json({ message: 'API disponible' });
});
export { router };
```

Al montar ese router con `app.use('/api/status', router)`, la ruta `/` pasa a responder en `/api/status`.

## Middlewares

Un middleware puede inspeccionar o transformar una solicitud, terminarla con una respuesta o llamar a `next()` para continuar. El orden importa: `app.use(express.json())` debe registrarse antes de las rutas que reciben JSON.

## Asincronía y errores

Express 4 no propaga automáticamente todos los rechazos de handlers asíncronos. Utilizá `try/catch` y `next(error)` cuando una operación pueda fallar.

```typescript
import { Request, Response, NextFunction } from 'express';

async function obtenerEstado(req: Request, res: Response, next: NextFunction) {
    try {
        const estado = await Promise.resolve({ status: 'OK' });
        res.json(estado);
    } catch (error) {
        next(error);
    }
}
```

La Promise del ejemplo solo simula una operación asíncrona. En la API real podría ser una consulta. No envíes dos respuestas para una misma solicitud. [Programación asíncrona](../01-fundamentos/programacion-asincrona.md) desarrolla el comportamiento de Promises y `async/await`; en el frontend Angular se usan habitualmente Observables y RxJS.

Registrá un middleware de errores después de las rutas. Express lo identifica por sus cuatro parámetros:

```typescript
import { Request, Response, NextFunction } from 'express';

function manejarError(error: unknown, req: Request, res: Response, next: NextFunction) {
    if (res.headersSent) {
        return next(error);
    }
    console.error(error);
    res.status(500).json({ message: 'Error interno' });
}
```

Es un ejemplo mínimo: distinguí errores de entrada (incluido JSON malformado) de errores inesperados al completar la actividad. No devuelvas trazas internas al cliente.

El [contrato de API REST](api-rest.md) define las respuestas esperadas de las rutas de héroes.

## Aplicación en ANDES

ANDES agrupa rutas, controladores y esquemas por dominio. La aplicación educativa adopta esa separación sin copiar mecanismos internos como ResourceBase, conexiones múltiples o autenticación.

## Ejercicio opcional

Creá un router de estado independiente y montalo desde el servidor. Comprobá qué ocurre si cambiás su prefijo.

## Conocimientos esperados

Comprender el recorrido de una solicitud, el orden de middlewares, la separación de responsabilidades y la propagación de errores.
