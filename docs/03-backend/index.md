# Etapa 3 · Backend

En esta etapa vas a convertir el Tour of Heroes que adaptaste con Plex en una aplicación full stack. Primero construirás una API funcional con datos en memoria y la conectarás con Angular; después incorporarás persistencia con MongoDB. Las [versiones de formación](../recursos/versiones.md) se verificaron para este ejercicio y no son una recomendación general para nuevos sistemas productivos.

## Objetivo

Comprender qué responsabilidades asume un servidor y cómo se comunica con la aplicación Angular que ya desarrollaste.

## Conceptos

En Tour of Heroes, Angular y Plex presentan información, reciben acciones del usuario y administran el estado de la interfaz. Hasta ahora, In-memory Web API simula un servidor. En esta etapa vas a reemplazar esa simulación por una API propia.

El cliente envía solicitudes HTTP; el servidor interpreta esas solicitudes, valida los datos, ejecuta operaciones y devuelve respuestas. La base de datos almacena información de forma persistente. El navegador no debe conectarse directamente a MongoDB.

Node.js permite ejecutar JavaScript fuera del navegador. Express facilita la recepción de solicitudes HTTP. TypeScript aporta tipos durante el desarrollo; MongoDB almacena documentos y Mongoose permite trabajar con ellos desde Node.js mediante modelos.

## Ejemplo

Una solicitud `GET /api/heroes` puede devolver un estado HTTP 200 y un cuerpo JSON como este:

```json
[{ "id": 1, "name": "Bombasto" }]
```

JSON es un formato de intercambio, no una instancia de una clase TypeScript. Las interfaces no validan automáticamente los datos recibidos por HTTP.

## Aplicación en ANDES

La interfaz utiliza Observables y RxJS para comunicarse con la API. En el servidor utilizamos principalmente Promises y `async/await`. Consultá [Programación asíncrona](../01-fundamentos/programacion-asincrona.md) si necesitás repasar esa diferencia.

La API debe validar sus entradas aunque la interfaz ya tenga validaciones: otros clientes también pueden enviar solicitudes.

## Ejercicio opcional

Identificá qué sucede actualmente al editar un héroe: qué componente recibe la acción, qué servicio interviene y qué solicitud se simula. Dibujá cómo cambiaría ese recorrido con un servidor real.

## Conocimientos esperados

Distinguir cliente, servidor y base de datos; reconocer una solicitud HTTP y su respuesta; explicar por qué la validación del servidor es necesaria.

## Capítulos

1. [Preparación del entorno](entorno.md)
2. [Node.js y Express](node-express.md)
3. [API REST](api-rest.md)
4. [MongoDB y Mongoose](mongodb-mongoose.md)
5. [Tour of Heroes full stack](tour-of-heroes-full-stack.md)

Avanzá con la [actividad práctica de Plex](../02-angular/plex/adaptacion-tour-of-heroes.md) terminada. Los capítulos te sirven de consulta durante la actividad integradora; los ejercicios complementarios son opcionales.
