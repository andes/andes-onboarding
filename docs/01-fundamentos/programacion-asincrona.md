# Programación asíncrona

## Objetivo

Comprender cómo coordinar operaciones que no producen un resultado inmediato, tanto en Angular como en el backend. El objetivo no es memorizar operadores, sino poder decidir cuándo esperar, cuándo ejecutar tareas concurrentemente, cómo manejar errores y cómo evitar que una respuesta tardía o una acción repetida genere inconsistencias.

En ANDES, el frontend Angular utiliza habitualmente Observables, RxJS y suscripciones; el backend utiliza principalmente Promises y `async/await`. Los ejemplos muestran cada mecanismo en su contexto, no como alternativas intercambiables por preferencia personal.

Este capítulo es material de consulta. Los ejemplos utilizan TypeScript y RxJS 7, con modelos y servicios educativos simplificados que no representan necesariamente las interfaces reales de ANDES.

## Conceptos

### 1. Ejecución síncrona y asíncrona

Una operación síncrona debe terminar antes de que continúe la ejecución de las instrucciones siguientes. Una operación asíncrona permite continuar mientras se espera un resultado, por ejemplo, una respuesta HTTP o una consulta a una base de datos.

```typescript
console.log('Inicio');
setTimeout(() => console.log('Respuesta'), 100);
console.log('Fin');
```

El orden será `Inicio`, `Fin`, `Respuesta`. El temporizador no garantiza una ejecución exactamente a los 100 ms: indica un tiempo mínimo aproximado antes de que su callback pueda ejecutarse.

Asincronía no significa necesariamente paralelismo. Varias operaciones de entrada/salida pueden estar pendientes al mismo tiempo sin que el código JavaScript se ejecute simultáneamente en varios hilos. Una tarea de cálculo intensivo puede bloquear la ejecución aunque esté dentro de una función `async`.

### 2. Event loop

El entorno de ejecución coordina la pila de llamadas y las tareas pendientes. Cuando la pila queda libre, pueden ejecutarse callbacks pendientes. Las reacciones de promesas se procesan como microtareas, antes de pasar a la siguiente tarea ordinaria, como la de un temporizador.

```typescript
console.log('A');
setTimeout(() => console.log('B'), 0);
Promise.resolve().then(() => console.log('C'));
console.log('D');
```

El orden esperado es `A`, `D`, `C`, `B`. Un temporizador con demora cero no interrumpe el código actual. Este modelo simplificado es suficiente para interpretar muchos comportamientos del navegador y Node.js; no describe todas las fases internas del event loop de Node.js.

### 3. Promesas

Una `Promise<T>` representa el resultado futuro de una operación. Puede estar pendiente, cumplida con un valor o rechazada con un motivo. Una vez cumplida o rechazada, su estado no vuelve a cambiar.

```typescript
function obtenerCantidad(): Promise<number> {
    return Promise.resolve(5);
}

obtenerCantidad()
    .then(cantidad => cantidad * 2)
    .then(total => console.log(total))
    .catch(error => console.error(error));
```

Cada `then` devuelve una nueva promesa. Si el callback devuelve otra promesa, la cadena espera su resultado. Si lanza un error, la nueva promesa se rechaza. Un error frecuente es iniciar una operación dentro de `then` sin devolverla: la cadena deja de esperar esa operación.

Una promesa no es, por sí misma, un mecanismo de cancelación. Algunas APIs permiten cancelar la operación subyacente mediante mecanismos específicos, como `AbortController`.

En el backend, si una operación ya devuelve una promesa, se puede devolver o esperar directamente: envolverla en `new Promise` agrega complejidad y puede dificultar la propagación de errores. Crear una promesa sí puede ser necesario para adaptar una API que solo ofrece callbacks y no tiene una alternativa basada en promesas. En ese caso, el callback debe resolver el resultado o rechazar el error; la adaptación se realiza una vez en el límite con esa API.

### 4. async/await

`async` hace que una función devuelva una promesa. `await` suspende la continuación de esa función hasta que se resuelve el valor esperado, sin bloquear por sí mismo todo el hilo de JavaScript.

Para los siguientes ejemplos de backend se utilizan estos contratos educativos:

```typescript
interface Paciente {
    id: string;
    nombre: string;
}

interface Profesional {
    id: string;
    nombre: string;
}

interface Organizacion {
    id: string;
    nombre: string;
}

interface ServicioDatos {
    obtenerPacientes(): Promise<Paciente[]>;
    obtenerProfesionales(): Promise<Profesional[]>;
    obtenerOrganizaciones(): Promise<Organizacion[]>;
    guardarPaciente(paciente: Paciente): Promise<void>;
}
```

```typescript
async function obtenerNombres(servicio: ServicioDatos): Promise<string[]> {
    const pacientes = await servicio.obtenerPacientes();
    return pacientes.map(paciente => paciente.nombre);
}
```

El resultado sigue siendo una promesa. El código que llama a esta función debe decidir si espera su resultado, devuelve la promesa a otra capa o maneja explícitamente su finalización y sus errores.

### 5. Manejo y propagación de errores

```typescript
async function guardar(servicio: ServicioDatos, paciente: Paciente): Promise<void> {
    try {
        await servicio.guardarPaciente(paciente);
    } catch (error) {
        console.error('No se pudo guardar el paciente', error);
        throw error;
    } finally {
        console.log('Operación finalizada');
    }
}
```

`catch` permite manejar el rechazo; `finally` se ejecuta tanto ante éxito como ante error. Si el error se captura y no se vuelve a lanzar, la función puede terminar como exitosa aunque la operación haya fallado. Esto puede ser correcto si existe una recuperación explícita, pero no si simplemente se oculta el problema.

En TypeScript estricto, el error capturado puede ser `unknown`. Antes de acceder a propiedades específicas, corresponde comprobar su tipo, por ejemplo con `error instanceof Error`.

En una capa de acceso a datos suele ser apropiado propagar el error; en una capa de interfaz puede corresponder mostrar un mensaje y recuperar el estado de la pantalla. Evitar registrar datos clínicos o personales innecesarios en los logs.

### 6. Ejecución secuencial y concurrente

Si una operación depende del resultado de otra, la ejecución secuencial es natural. Si son independientes, puede ser conveniente iniciarlas juntas.

Evitar `await` consecutivos para operaciones independientes cuando ese orden no aporta nada: serializarlas aumenta la espera total.

```typescript
async function cargarDatos(servicio: ServicioDatos) {
    const [pacientes, profesionales, organizaciones] = await Promise.all([
        servicio.obtenerPacientes(),
        servicio.obtenerProfesionales(),
        servicio.obtenerOrganizaciones()
    ]);
    return { pacientes, profesionales, organizaciones };
}
```

`Promise.all` conserva el orden de entrada en sus resultados y rechaza si alguna promesa rechaza. No cancela automáticamente las demás operaciones ni revierte efectos ya realizados.

```typescript
async function cargarResultados(servicio: ServicioDatos) {
    const resultados = await Promise.allSettled([
        servicio.obtenerPacientes(),
        servicio.obtenerProfesionales()
    ]);
    return resultados;
}
```

`Promise.allSettled` espera todos los resultados, identificando cada uno mediante `status: 'fulfilled'` o `status: 'rejected'`. Es útil cuando se admite un resultado parcial. No implica que todos los resultados sean exitosos.

Iniciar demasiadas operaciones simultáneas también puede saturar el servidor o sus dependencias. Para colecciones grandes conviene establecer un límite de concurrencia o procesar por lotes, según las garantías que necesite el proceso.

| Necesidad | Alternativa |
| --- | --- |
| Una operación depende de otra | `await` secuenciales |
| Todas son independientes y necesarias | `Promise.all` |
| Se necesita conocer cada resultado, incluso ante errores | `Promise.allSettled` |
| Hay muchas operaciones o límites del servidor | Concurrencia limitada o procesamiento por lotes |

### 7. Asincronía y colecciones

El siguiente fragmento es deliberadamente incorrecto si se pretende esperar todos los guardados:

```typescript
async function guardarPacientesIncorrecto(servicio: ServicioDatos, pacientes: Paciente[]) {
    pacientes.forEach(async paciente => {
        await servicio.guardarPaciente(paciente);
    });
    console.log('Proceso finalizado');
}
```

`forEach` no espera las promesas devueltas por sus callbacks. La función puede finalizar antes de los guardados y los rechazos pueden quedar sin manejar.

Para esperar cada operación en orden:

```typescript
async function guardarEnOrden(servicio: ServicioDatos, pacientes: Paciente[]) {
    for (const paciente of pacientes) {
        await servicio.guardarPaciente(paciente);
    }
}
```

Para iniciar operaciones independientes concurrentemente:

```typescript
async function guardarConcurrentemente(servicio: ServicioDatos, pacientes: Paciente[]) {
    await Promise.all(pacientes.map(paciente => servicio.guardarPaciente(paciente)));
}
```

`map` con un callback asíncrono devuelve un array de promesas, no un array de resultados resueltos. Antes de elegir concurrencia, evaluar volumen, dependencias, límites del servidor y qué sucede si una parte del proceso falla. Estos ejemplos no implementan una transacción ni garantizan atomicidad.

### 8. Observables

Un `Observable<T>` representa una fuente que puede emitir cero, uno o varios valores, finalizar o emitir un error. Es especialmente útil para eventos de interfaz, cambios de formularios y composición de solicitudes HTTP.

```typescript
import { of } from 'rxjs';

const estados$ = of('disponible', 'asignado', 'suspendido');
estados$.subscribe({
    next: estado => console.log(estado),
    error: error => console.error(error),
    complete: () => console.log('Finalizado')
});
```

El sufijo `$` es una convención frecuente para identificar Observables, no una exigencia de TypeScript.

| Promesa | Observable |
| --- | --- |
| Un resultado o rechazo | Cero, uno o múltiples valores, error o finalización |
| La operación suele comenzar al crear la promesa | Una fuente fría suele comenzar al suscribirse |
| Sin cancelación propia | Permite cancelar la suscripción |
| `then`, `catch`, `await` | `pipe`, operadores y `subscribe` |

No todos los Observables son fríos: una fuente caliente puede emitir independientemente de una suscripción individual. Los Observables de `HttpClient` de Angular normalmente son fríos; suscribirse dos veces puede generar dos solicitudes. Cancelar una suscripción no garantiza deshacer efectos que el servidor ya realizó.

En el frontend de ANDES, los servicios Angular que devuelven Observables se componen y consumen como tales; no hace falta convertirlos a promesas para manejar una solicitud HTTP.

### 9. Introducción a RxJS

`pipe` permite componer operadores sin modificar la fuente original. `map` transforma cada emisión y `filter` decide qué emisiones continúan.

```typescript
import { of, map, filter } from 'rxjs';

of(0, 2, 5).pipe(
    filter(cantidad => cantidad > 0),
    map(cantidad => `Cantidad: ${cantidad}`)
).subscribe(console.log);
```

A diferencia de `Array.map`, el operador `map` de RxJS trabaja sobre las emisiones de una fuente. Si cada emisión es un array, se puede utilizar `Array.map` dentro del operador para transformar sus elementos.

Cuando una emisión inicia otra operación asíncrona, los operadores de aplanamiento permiten decidir cómo coordinarla.

| Operador | Comportamiento | Ejemplo de uso |
| --- | --- | --- |
| `switchMap` | Se desuscribe de la operación anterior al recibir una nueva emisión | Búsquedas por texto |
| `concatMap` | Espera que termine la operación anterior y procesa las siguientes en orden | Actualizaciones que deben respetar un orden |
| `mergeMap` | Permite operaciones internas concurrentes | Consultas independientes con concurrencia controlada |
| `exhaustMap` | Ignora nuevas emisiones mientras la operación interna está activa | Ignorar clics repetidos durante un guardado |

`switchMap` no es una solución general para escrituras: dejar de escuchar una respuesta no implica que el servidor deje de procesarla. `concatMap` encola emisiones, no elimina duplicados. `exhaustMap` descarta emisiones durante el procesamiento, no las conserva para después.

Cuando una operación del frontend depende de otra, conviene componer los Observables con el operador adecuado y mantener una sola suscripción al flujo resultante, en lugar de anidar llamadas a `subscribe`.

`catchError` permite sustituir una fuente que falla por otra o propagar el error. Su ubicación importa: si se coloca dentro de la operación interna de una búsqueda, puede recuperarse de un error sin finalizar el flujo de búsquedas completo.

### 10. Gestión de suscripciones

Una suscripción a una fuente de larga duración puede continuar después de que un componente desaparezca. Esto puede provocar trabajo innecesario, actualizaciones inesperadas o retención de recursos.

En Angular 15, cuando solo se necesita mostrar valores en una plantilla, `AsyncPipe` permite gestionar automáticamente la suscripción. Para suscripciones explícitas a fuentes persistentes puede utilizarse `takeUntil` junto con el ciclo de vida del componente.

```typescript
import { OnDestroy, OnInit } from '@angular/core';
import { Observable, Subject, takeUntil } from 'rxjs';

class EjemploCicloDeVida implements OnInit, OnDestroy {
    private destroy$ = new Subject<void>();

    constructor(private cambios$: Observable<string>) {}

    ngOnInit(): void {
        this.cambios$.pipe(takeUntil(this.destroy$)).subscribe(valor => {
            console.log(valor);
        });
    }

    ngOnDestroy(): void {
        this.destroy$.next();
        this.destroy$.complete();
    }
}
```

Este fragmento ilustra el patrón de ciclo de vida; no es un componente Angular completo. `takeUntil` finaliza la suscripción cuando el notificador emite, no simplemente cuando se completa. Las solicitudes HTTP normalmente finalizan por sí solas, aunque cancelar una solicitud pendiente al abandonar una pantalla puede ser útil. Evitar suscripciones anidadas cuando los operadores permiten componer el flujo.

### 11. Condiciones de carrera

El orden de inicio de las operaciones no garantiza su orden de finalización. Si una búsqueda por `Mar` tarda más que una búsqueda posterior por `Maria`, la primera podría sobrescribir los resultados de la segunda.

También puede ocurrir que dos usuarios intenten modificar el mismo recurso o que un usuario presione dos veces un botón. No todos estos problemas se resuelven en la interfaz: la consistencia de las escrituras requiere controles en el servidor, por ejemplo actualizaciones atómicas, restricciones de unicidad o mecanismos de idempotencia según el caso.

### 12. Estados de una operación

Una interfaz debería distinguir entre una operación pendiente, una respuesta exitosa sin resultados y un error. Un array vacío no representa necesariamente un fallo, y una pantalla sin datos no necesariamente terminó de cargar.

```typescript
type EstadoCarga<T> =
    | { estado: 'inicial' }
    | { estado: 'cargando' }
    | { estado: 'exito'; datos: T }
    | { estado: 'error'; mensaje: string };
```

Estos estados describen una operación de interfaz, no los estados de un turno de ANDES. El uso de una unión discriminada ayuda a evitar combinaciones contradictorias, como mostrar simultáneamente una carga y un resultado definitivo.

En promesas, `finally` permite limpiar indicadores de carga. En RxJS, `finalize` ejecuta una acción al completar, fallar o cancelar una suscripción. Si existen varias operaciones simultáneas, un único booleano compartido puede ser insuficiente para representar su estado.

## Ejemplos

### Búsqueda de pacientes con respuestas fuera de orden

```typescript
import { Observable, debounceTime, distinctUntilChanged, map, switchMap, catchError, of, startWith } from 'rxjs';

interface BusquedaPacientes {
    buscar(texto: string): Observable<Paciente[]>;
}

function resultadosBusqueda(
    texto$: Observable<string>,
    servicio: BusquedaPacientes
): Observable<EstadoCarga<Paciente[]>> {
    return texto$.pipe(
        map(texto => texto.trim()),
        debounceTime(300),
        distinctUntilChanged(),
        switchMap((texto): Observable<EstadoCarga<Paciente[]>> => {
            if (!texto) {
                return of({ estado: 'inicial' });
            }
            return servicio.buscar(texto).pipe(
                map((datos): EstadoCarga<Paciente[]> => ({ estado: 'exito', datos })),
                catchError(() => of<EstadoCarga<Paciente[]>>({
                    estado: 'error', mensaje: 'No se pudo realizar la búsqueda'
                })),
                startWith<EstadoCarga<Paciente[]>>({ estado: 'cargando' })
            );
        })
    );
}
```

`debounceTime` espera una pausa en la escritura; `distinctUntilChanged` evita repetir búsquedas consecutivas iguales; `switchMap` mantiene activa únicamente la última búsqueda que llegó a ese operador. Durante la ventana de debounce todavía podría emitirse el resultado anterior: si la interfaz requiere invalidarlo inmediatamente al cambiar el texto, hay que ajustar el flujo. El error se maneja dentro de la búsqueda para que el usuario pueda seguir escribiendo. Un resultado vacío se representa como éxito con un array vacío.

### Evitar guardados repetidos

```typescript
import { Observable, finalize } from 'rxjs';

interface ServicioGuardado {
    guardarPaciente(paciente: Paciente): Observable<void>;
}

class GuardadoPaciente {
    guardando = false;
    mensaje = '';

    constructor(private servicio: ServicioGuardado) {}

    guardar(paciente: Paciente): void {
        if (this.guardando) {
            return;
        }
        this.guardando = true;
        this.mensaje = '';
        this.servicio.guardarPaciente(paciente).pipe(
            finalize(() => { this.guardando = false; })
        ).subscribe({
            next: () => { this.mensaje = 'Paciente guardado'; },
            error: () => { this.mensaje = 'No se pudo guardar el paciente'; }
        });
    }
}
```

Este ejemplo simplifica la lógica de una interfaz Angular: el servicio devuelve un Observable y `finalize` restablece el indicador al terminar la suscripción. La interfaz puede utilizar `guardando` para deshabilitar el botón. La comprobación dentro del método protege también contra invocaciones repetidas desde otros eventos de la misma instancia. No protege contra solicitudes provenientes de otras pestañas, usuarios o reintentos de red. La protección definitiva depende de las reglas de negocio y del backend.

## Aplicación en ANDES

En el frontend Angular, las solicitudes y eventos se trabajan habitualmente con Observables, operadores de RxJS y suscripciones; convertirlos a promesas sin necesidad dificulta la composición y la cancelación. En el backend predominan Promises y `async/await`, con ejecución concurrente cuando las operaciones son independientes y con límites cuando el volumen lo requiere. Estas convenciones responden al contexto de cada repositorio.

| Situación | Aspecto a considerar |
| --- | --- |
| Búsqueda de pacientes o profesionales | Respuestas fuera de orden, debounce y cancelación de suscripciones |
| Carga de datos de una pantalla | Dependencias entre consultas, concurrencia y estados de carga |
| Guardado de formularios | Errores, acciones repetidas y recuperación de la interfaz |
| Procesamiento de registros en el backend | Orden, límites de concurrencia y resultados parciales |
| Navegación entre pantallas | Ciclo de vida y liberación de suscripciones |
| Modificación concurrente de recursos | Validación y consistencia en el servidor |

Estas situaciones sirven para relacionar los conceptos con el trabajo cotidiano. Antes de modificar un flujo real, revisar cómo se implementa actualmente, qué permisos y reglas de negocio intervienen y qué garantías ofrece el backend.

## Ejercicios

Las siguientes actividades son opcionales. No requieren una entrega; sirven para comprobar la comprensión y experimentar con los ejemplos.

1. **Orden de ejecución.** Predecir la salida del ejemplo del event loop antes de ejecutarlo. Agregar una segunda reacción de promesa y explicar el nuevo orden.
2. **Promesa no retornada.** Analizar el siguiente fragmento. ¿Cuándo se imprime el mensaje? ¿Qué ocurre si falla el guardado? Proponer una modificación que preserve la cadena de promesas.

    ```typescript
    function procesar(servicio: ServicioDatos, paciente: Paciente) {
        return Promise.resolve().then(() => {
            servicio.guardarPaciente(paciente);
        }).then(() => console.log('Finalizado'));
    }
    ```

3. **Consultas independientes.** Comparar tres consultas secuenciales con una ejecución concurrente. ¿Qué cambiaría si la segunda necesita un identificador obtenido en la primera?
4. **Resultados parciales.** Una de tres consultas falla. Comparar qué información recibe el consumidor con `Promise.all` y `Promise.allSettled`. ¿Qué mostrarías en una pantalla que admite resultados parciales?
5. **Colecciones asíncronas.** Revisar `guardarPacientesIncorrecto`. Proponer una variante secuencial y otra concurrente. Analizar qué ocurre si falla el segundo guardado y si hay miles de pacientes.
6. **Búsquedas fuera de orden.** Simular dos búsquedas con demoras diferentes. Comparar el comportamiento de `mergeMap`, `concatMap` y `switchMap`. ¿Cuál refleja mejor la intención del usuario?
7. **Recuperación de errores.** Mover `catchError` fuera del `switchMap` del ejemplo de búsqueda y provocar un error. Analizar qué sucede al escribir nuevamente.
8. **Suscripciones.** Imaginar una pantalla que se suscribe a una fuente persistente cada vez que se abre. ¿Qué podría ocurrir después de abrirla y cerrarla varias veces? Proponer una estrategia de limpieza.
9. **Guardado duplicado.** Comparar la protección con un booleano y un flujo con `exhaustMap`. ¿Qué ocurre si dos usuarios envían simultáneamente una solicitud equivalente? ¿Qué debería resolver el servidor?
10. **Estados de carga.** Diseñar los estados de una pantalla que consulta dos recursos independientes y permite mostrar resultados parciales. Considerar éxito, error, respuesta vacía y cancelación.

## Conocimientos esperados

Al finalizar este capítulo, se espera que puedas:

- Interpretar el orden de ejecución de operaciones síncronas y asíncronas.
- Componer promesas y utilizar `async/await` sin perder la propagación de errores.
- Elegir entre ejecución secuencial, concurrente y resultados parciales.
- Identificar problemas al combinar funciones asíncronas con colecciones.
- Diferenciar promesas y Observables y reconocer cuándo utilizar cada mecanismo.
- Comprender los operadores básicos de RxJS y elegir una estrategia de composición según la intención del flujo.
- Gestionar suscripciones de acuerdo con el ciclo de vida de los componentes.
- Detectar respuestas fuera de orden, operaciones duplicadas y estados de interfaz inconsistentes.
- Distinguir las responsabilidades de la interfaz y del backend frente a problemas de concurrencia y consistencia.
