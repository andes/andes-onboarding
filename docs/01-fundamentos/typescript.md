# TypeScript y manipulación de datos

## Objetivo

TypeScript es el lenguaje principal utilizado en el desarrollo de ANDES, tanto en frontend como en backend. Este capítulo reúne conceptos útiles para modelar información, transformar colecciones y detectar errores que no siempre son evidentes durante la compilación.

Está destinado a desarrolladores con conocimientos previos de programación. No pretende ser un curso de sintaxis ni un requisito previo para continuar con Angular. Puede consultarse durante las actividades de capacitación o el desarrollo de funcionalidades.

Los modelos de pacientes y turnos utilizados a continuación son ejemplos educativos simplificados, no interfaces reales de ANDES. Las reglas particulares de cada ejercicio se indican explícitamente.

## Conceptos

### Sistema de tipos y contratos

TypeScript permite detectar incompatibilidades antes de ejecutar el código. Conviene aprovechar la inferencia cuando el tipo es evidente y explicitar los contratos de las funciones cuando ayuda a comprender su propósito.

```typescript
function calcularDisponibilidad(capacidad: number, ocupacion: number): number {
    return capacidad - ocupacion;
}
```

`any` deshabilita gran parte de las comprobaciones sobre un valor; `unknown` obliga a comprobar su tipo antes de utilizarlo. `void` indica que no se espera un resultado útil y `never` representa valores imposibles o funciones que no retornan normalmente.

Utilizar `any` para resolver un error de compilación puede ocultar el problema en lugar de solucionarlo. El contrato de una función tampoco garantiza que sus entradas sean funcionalmente válidas: la función anterior, por ejemplo, admite números negativos.

### Modelado de información

```typescript
type EstadoTurno = 'disponible' | 'asignado' | 'suspendido';

interface Paciente {
    id: string;
    nombre: string;
    apellido: string;
    documento: string;
    fechaNacimiento: string;
}

interface Turno {
    id: string;
    fecha: Date;
    estado: EstadoTurno;
    paciente?: Paciente;
}
```

En este modelo, la fecha de nacimiento se representa como fecha calendario en formato `YYYY-MM-DD`, mientras que la fecha del turno representa un instante. La propiedad opcional permite representar turnos sin paciente, pero no establece qué combinaciones de estado y paciente son válidas en un proceso real.

| Herramienta | Aplicación |
| --- | --- |
| `interface` | Definir estructuras de objetos y extenderlas. |
| `type` | Definir alias, estructuras, uniones e intersecciones. |
| Tipos unión | Restringir alternativas posibles, como los estados de un turno. |
| Propiedades opcionales | Representar información que puede estar ausente. |

Un modelo preciso ayuda a expresar las reglas del dominio, pero no reemplaza las validaciones funcionales. Por ejemplo, para una operación hipotética que solo puede finalizar con éxito o error, una unión discriminada evita representar ambos resultados simultáneamente:

```typescript
type ResultadoOperacion =
    | { exitoso: true; mensaje: string }
    | { exitoso: false; error: string };

function obtenerMensaje(resultado: ResultadoOperacion): string {
    if (resultado.exitoso === true) {
        return resultado.mensaje;
    }
    return resultado.error;
}
```

### Tipos utilitarios

Permiten reutilizar definiciones sin duplicar propiedades.

```typescript
type PacienteResumen = Pick<Paciente, 'id' | 'nombre' | 'apellido'>;
type NuevoPaciente = Omit<Paciente, 'id'>;
type ActualizacionPaciente = Partial<Pick<Paciente, 'nombre' | 'apellido'>>;

const cambios: ActualizacionPaciente = { apellido: 'González' };
```

En este ejemplo hipotético, la actualización solo admite nombre y apellido. Una lista explícita de campos permitidos mediante `Pick` evita ampliar accidentalmente el contrato al agregar propiedades al modelo original. `Partial` también permite un objeto vacío: si la operación exige al menos un cambio, habrá que validarlo.

```typescript
const etiquetas: Record<EstadoTurno, string> = {
    disponible: 'Disponible',
    asignado: 'Asignado',
    suspendido: 'Suspendido'
};

function nombreCompleto(paciente: Readonly<Paciente>): string {
    return `${paciente.apellido}, ${paciente.nombre}`;
}
```

| Utilidad | Propósito |
| --- | --- |
| `Partial<T>` | Hacer opcionales las propiedades. |
| `Pick<T, K>` | Seleccionar propiedades. |
| `Omit<T, K>` | Excluir propiedades del tipo. |
| `Record<K, T>` | Representar valores asociados a claves. |
| `Readonly<T>` | Restringir modificaciones directas a través de una referencia. |

`Record<EstadoTurno, string>` exige contemplar todos los estados definidos. `Readonly` es superficial y no congela objetos. Ninguna de estas utilidades transforma los datos durante la ejecución: `Omit`, por ejemplo, no elimina físicamente propiedades ni protege información sensible al serializar una respuesta.

### Referencias, mutabilidad y efectos secundarios

Asignar un objeto a otra variable no crea una copia independiente.

```typescript
const paciente = { nombre: 'Ana', apellido: 'Pérez' };
const pacienteEditado = paciente;
pacienteEditado.nombre = 'María';
console.log(paciente.nombre); // María
```

Ambas variables referencian el mismo objeto. Esto importa al editar un elemento de un listado: si el formulario modifica directamente el objeto seleccionado, cancelar la edición no restaura sus valores originales.

```typescript
const copia = Object.assign({}, paciente);
```

Esta copia es superficial. Si existen objetos o arrays anidados, sus referencias siguen compartidas. Hay que copiar también las estructuras internas que se pretende modificar o utilizar una estrategia de copia adecuada al modelo. Declarar una variable con `const` impide reasignarla, pero no modificar sus propiedades.

Una función que calcula un resultado sin modificar sus entradas facilita el análisis y las pruebas. Los efectos secundarios no son necesariamente incorrectos: guardar datos o actualizar el estado son operaciones necesarias, pero deben ser intencionales.

| Generan un nuevo array | Modifican el array original |
| --- | --- |
| `map`, `filter`, `slice`, `concat` | `sort`, `reverse`, `splice`, `push`, `pop` |

```typescript
function ordenarPacientes(pacientes: Paciente[]): Paciente[] {
    return pacientes.slice().sort((a, b) => a.apellido.localeCompare(b.apellido));
}
```

`slice()` conserva el orden del array original, pero no copia profundamente sus elementos. Incluso `map` y `filter` pueden producir efectos secundarios si sus callbacks modifican los objetos recibidos.

### Valores opcionales y valores por defecto

```typescript
function etiquetaPaciente(turno: Turno): string {
    return turno.paciente?.nombre ?? 'Sin paciente';
}
```

`?.` evita acceder a una propiedad cuando el valor correspondiente es `null` o `undefined`. `??` utiliza el valor alternativo únicamente ante esos dos valores. `||` también lo utiliza ante valores falsy como cero, `false` o una cadena vacía.

| Valor original | `valor \|\| 20` | `valor ?? 20` |
| --- | --- | --- |
| `0` | `20` | `0` |
| `false` | `20` | `false` |
| `''` | `20` | `''` |
| `null` | `20` | `20` |
| `undefined` | `20` | `20` |

Si cero representa una capacidad válida, reemplazarlo por un valor por defecto puede producir un error funcional. Tampoco conviene utilizar `?.` indiscriminadamente para ocultar la ausencia de datos que deberían ser obligatorios.

### Manipulación de colecciones

| Método | Intención | Resultado sobre un array vacío |
| --- | --- | --- |
| `map` | Transformar cada elemento. | `[]` |
| `filter` | Seleccionar todos los elementos que cumplen una condición. | `[]` |
| `find` | Encontrar el primer elemento coincidente. | `undefined` |
| `some` | Comprobar si existe alguna coincidencia. | `false` |
| `every` | Comprobar si todos cumplen una condición. | `true` |
| `reduce` | Acumular información. | Valor inicial, o error si no se proporciona. |
| `sort` | Ordenar la colección original. | El mismo array vacío. |

```typescript
function existeDisponible(turnos: Turno[]): boolean {
    return turnos.some(turno => turno.estado === 'disponible');
}
```

Utilizar `filter(...).length > 0` también permite comprobar la existencia, pero recorre toda la colección y construye un array innecesario. `some` expresa mejor la intención y puede finalizar al encontrar una coincidencia.

`every` devuelve `true` sobre una colección vacía. Si una regla requiere que exista al menos un turno, debemos comprobarlo explícitamente.

### Comparación de objetos e identificadores

```typescript
const pacienteA = { id: '123', nombre: 'Ana' };
const pacienteB = { id: '123', nombre: 'Ana' };

console.log(pacienteA === pacienteB); // false
console.log(pacienteA.id === pacienteB.id); // true
```

La igualdad entre objetos compara referencias, no sus propiedades. Dos solicitudes HTTP pueden devolver objetos distintos que representan la misma entidad.

```typescript
function estaSeleccionado(pacientes: Paciente[], paciente?: Paciente): boolean {
    return paciente != null && pacientes.some(p => p.id === paciente.id);
}
```

`includes(paciente)` no sería suficiente si las referencias son distintas. En backend, dos instancias de `ObjectId` también pueden representar el mismo identificador de MongoDB. Según el contexto, se puede utilizar `equals()` o comparar representaciones normalizadas como cadenas, comprobando previamente su presencia y tipo. Los ejemplos usan `id` como identificador educativo, no como convención real de ANDES.

### Manejo de fechas

Una instancia válida de `Date` se serializa normalmente como una cadena ISO 8601 en JSON. Recibir esa cadena desde una API no la convierte automáticamente en un objeto `Date`.

```typescript
interface TurnoRespuesta {
    id: string;
    fecha: string;
    estado: EstadoTurno;
}

function convertirTurno(respuesta: TurnoRespuesta): Turno {
    const fecha = new Date(respuesta.fecha);
    if (Number.isNaN(fecha.getTime())) {
        throw new Error('Fecha de turno inválida');
    }
    return { id: respuesta.id, fecha: fecha, estado: respuesta.estado };
}
```

Esta transformación supone que la estructura de la respuesta ya fue comprobada y que el contrato utiliza fechas con zona horaria explícita. La comprobación de `getTime()` detecta fechas no interpretables, pero no valida por sí sola un formato contractual estricto.

```typescript
const fechaA = new Date('2026-12-18T10:30:00-03:00');
const fechaB = new Date('2026-12-18T13:30:00Z');
console.log(fechaA === fechaB); // false
console.log(fechaA.getTime() === fechaB.getTime()); // true
```

| Información | Naturaleza |
| --- | --- |
| Fecha de nacimiento | Fecha calendario. |
| Horario de turno | Fecha y hora interpretadas en la zona correspondiente. |
| Momento de actualización | Instante temporal. |
| Día seleccionado para un reporte | Fecha calendario utilizada como criterio. |

Interpretar una fecha calendario como medianoche UTC y mostrarla en una zona horaria local puede producir el día anterior. Antes de convertir o comparar fechas, hay que identificar qué representan y qué zona horaria corresponde al proceso. Los límites diarios de un reporte también deben construirse según esa definición, no suponiendo que todos los días duran exactamente 24 horas.

### Genéricos y refinamiento de tipos

Los genéricos permiten reutilizar operaciones conservando los tipos concretos de los datos.

```typescript
function buscarPorId<T extends { id: string }>(
    elementos: T[], id: string
): T | undefined {
    return elementos.find(elemento => elemento.id === id);
}

interface ResultadoPaginado<T> {
    total: number;
    elementos: T[];
}
```

La restricción de `T` permite acceder a `id` sin recurrir a `any`. El resultado conserva el tipo de la colección y contempla que no exista una coincidencia. Los genéricos son habituales en servicios HTTP y observables.

El refinamiento de tipos (narrowing) permite reducir las posibilidades mediante comprobaciones:

```typescript
function normalizarDocumento(documento: string | number): string {
    if (typeof documento === 'number') {
        return documento.toString();
    }
    return documento.trim();
}
```

Este ejemplo no valida documentos ni recupera ceros iniciales perdidos al convertirlos previamente a números. Cuando un identificador no tiene naturaleza aritmética, conviene conservar su representación textual.

Una aserción como `respuesta as Paciente` indica al compilador cómo tratar un valor, pero no lo transforma ni valida.

### Modelos y representaciones de datos

La persistencia, el contrato de una API y la presentación pueden necesitar estructuras diferentes. No es necesario duplicar todos los modelos, pero tampoco conviene acoplar todas las capas a una única representación.

```typescript
interface PacienteOpcion {
    id: string;
    label: string;
}

function obtenerOpciones(pacientes: PacienteResumen[]): PacienteOpcion[] {
    return pacientes.map(paciente => ({
        id: paciente.id,
        label: `${paciente.apellido}, ${paciente.nombre}`
    }));
}
```

Este ejemplo prepara información para un selector hipotético. A diferencia de `Pick`, la transformación construye realmente nuevos objetos con las propiedades necesarias.

También es importante distinguir información original de información derivada. Si una pantalla mantiene una colección de turnos, una colección filtrada y un contador independiente, las tres representaciones pueden quedar desactualizadas entre sí. Calcular el resultado a partir de una fuente común o definir explícitamente cómo sincronizarlo reduce ese riesgo. Almacenar información derivada puede justificarse por rendimiento, siempre que se preserve su consistencia.

### Validación durante la ejecución y reglas de negocio

Las interfaces y anotaciones de TypeScript no validan automáticamente los datos externos.

```typescript
// Ejemplo deliberadamente incorrecto.
const paciente: Paciente = JSON.parse('{"nombre":123}');
paciente.nombre.toUpperCase(); // TypeError durante la ejecución.
```

`JSON.parse` devuelve `any`. Una alternativa es tratar los datos desconocidos como `unknown` y comprobar su estructura antes de utilizarlos:

```typescript
function esPacienteResumen(valor: unknown): valor is PacienteResumen {
    if (typeof valor !== 'object' || valor === null) {
        return false;
    }
    const dato = valor as Record<string, unknown>;
    return typeof dato.id === 'string' &&
        typeof dato.nombre === 'string' &&
        typeof dato.apellido === 'string';
}

function leerPacienteResumen(json: string): PacienteResumen {
    const dato: unknown = JSON.parse(json);
    if (!esPacienteResumen(dato)) {
        throw new Error('Estructura de paciente inválida');
    }
    return dato;
}
```

La aserción acotada permite inspeccionar propiedades después de comprobar que el valor es un objeto; no afirma que sea un paciente. El predicado valida únicamente la estructura de resumen, no el modelo completo ni la validez funcional de sus campos. Un JSON mal formado también puede producir un error de análisis que deberá manejar quien invoque la función.

| Nivel | Ejemplo |
| --- | --- |
| Tipado | Un identificador se representa como cadena. |
| Estructura | Los campos requeridos están presentes. |
| Contenido | El identificador no está vacío y cumple su formato. |
| Dominio | El estado actual permite la operación solicitada. |
| Autorización | El usuario tiene permisos para realizarla. |
| Persistencia | La operación preserva la consistencia de los datos. |

El frontend puede anticipar validaciones para mejorar la experiencia de usuario, pero el backend debe verificar sus propias condiciones. Por ejemplo, dos usuarios podrían intentar asignar el mismo turno simultáneamente. Una comprobación previa en la interfaz no garantiza que siga disponible al confirmar la operación; el backend debe resolver esa concurrencia mediante mecanismos adecuados de persistencia.

## Ejemplos

### Filtrado combinado de un listado

```typescript
interface FiltrosTurnos {
    estado?: EstadoTurno;
    apellido?: string;
}

function filtrarTurnos(turnos: Turno[], filtros: FiltrosTurnos): Turno[] {
    const apellido = filtros.apellido?.trim().toLowerCase();

    return turnos.filter(turno => {
        const coincideEstado = !filtros.estado || turno.estado === filtros.estado;
        const coincideApellido = !apellido ||
            (turno.paciente?.apellido.toLowerCase().includes(apellido) ?? false);
        return coincideEstado && coincideApellido;
    });
}
```

La función contempla filtros opcionales y turnos sin paciente. No modifica la colección original y puede probarse independientemente del componente. La búsqueda ignora diferencias de mayúsculas, pero no normaliza acentos.

| Hora | Paciente | Estado |
| --- | --- | --- |
| 08:00 | — | disponible |
| 08:30 | Pérez, Ana | asignado |
| 09:00 | — | suspendido |
| 09:30 | García, Juan | asignado |
| 10:00 | — | disponible |
| 10:30 | Pérez, Laura | asignado |

Con estado `asignado` y apellido `pérez`, el resultado contiene los turnos de las 08:30 y 10:30. Sin filtros, devuelve todos; si no hay coincidencias, devuelve un array vacío.

### Separar información original y derivada

```typescript
interface ResumenTurnos {
    total: number;
    disponibles: number;
    asignados: number;
    suspendidos: number;
}

function resumirTurnos(turnos: Turno[]): ResumenTurnos {
    const cantidades = contarPorEstado(turnos);
    return {
        total: turnos.length,
        disponibles: cantidades.disponible,
        asignados: cantidades.asignado,
        suspendidos: cantidades.suspendido
    };
}
```

La función reutiliza una transformación existente y produce un resumen coherente con la colección recibida. Para el listado anterior, el resultado es total 6, disponibles 2, asignados 3 y suspendidos 1. Si la colección cambia, se debe recalcular el resumen cuando corresponda.

## Aplicación en ANDES

| Situación habitual | Conceptos relacionados |
| --- | --- |
| Listados y selectores | Filtrado, ordenamiento, identidad y transformación de datos. |
| Gestión de turnos | Estados, fechas, validaciones y consistencia. |
| Formularios de edición | Referencias, copias y actualizaciones parciales. |
| Servicios HTTP | Contratos, genéricos, serialización y validación de respuestas. |
| Indicadores de internación | Agrupación, acumulación e información derivada. |
| Gestión de permisos | Evaluación de condiciones y validación de autorizaciones. |

Antes de modificar una funcionalidad, identificar de dónde provienen los datos, qué representan, quién puede modificarlos y qué otros procesos dependen de ellos. Los ejemplos anteriores ilustran patrones generales; las reglas y convenciones concretas deben verificarse en el módulo correspondiente.

## Ejercicios

Actividades opcionales de análisis y práctica. No requieren crear otra aplicación ni realizar una entrega.

### 1. Referencias compartidas

```typescript
const pacientes = [{ id: '1', nombre: 'Ana' }, { id: '2', nombre: 'Juan' }];
const seleccionados = pacientes.filter(paciente => paciente.id === '1');
seleccionados[0].nombre = 'María';
console.log(pacientes[0].nombre);
```

Determinar el resultado y explicar cómo editar el paciente sin modificar el original antes de confirmar. Considerar también un objeto con propiedades anidadas.

### 2. Validación de una colección

```typescript
function todosAsignados(turnos: Turno[]): boolean {
    return turnos.every(turno => turno.estado === 'asignado');
}
```

Analizar el resultado con una colección vacía y adaptar la función a una regla hipotética que exige al menos un turno.

### 3. Agrupación de información

A partir de una colección de turnos, obtener la cantidad de cada estado y el total. Comparar una implementación con varios filtros y otra con un único recorrido. Contemplar colecciones vacías y no modificar los datos originales. Como variante, agrupar por día utilizando una zona horaria explícita.

### 4. Datos externos

```typescript
function obtenerPaciente(respuesta: any): Paciente {
    return respuesta as Paciente;
}
```

Identificar qué garantías ofrece esta función. Proponer una alternativa que contemple datos ausentes, tipos inesperados y valores inválidos según un contrato explícito.

### 5. Transformación y narrowing

```typescript
function obtenerAsignados(turnos: Turno[]): Paciente[] {
    return turnos
        .filter(turno => turno.estado === 'asignado')
        .map(turno => turno.paciente) as Paciente[];
}
```

Identificar el problema que puede ocultar la aserción. Proponer una alternativa que contemple pacientes ausentes y, como variante, elimine duplicados por identificador.

### 6. Selección de operaciones

```typescript
function existePaciente(pacientes: Paciente[], id: string): boolean {
    const encontrados = pacientes.filter(paciente => paciente.id === id);
    if (encontrados.length > 0) {
        return true;
    } else {
        return false;
    }
}
```

Reescribir la función utilizando una operación que exprese mejor su intención. Justificar el cambio.

### 7. Identidad de objetos

Un componente obtiene un listado de pacientes y otro obtiene el paciente seleccionado mediante una solicitud independiente. Explicar por qué `pacientes.includes(paciente)` puede devolver `false` aunque la entidad exista. Contemplar también la ausencia de selección.

### 8. Fechas de una API

Una respuesta JSON contiene `"fecha": "2026-12-18T13:30:00.000Z"`, pero la interfaz declara `fecha: Date`. Explicar por qué `turno.fecha.getHours()` podría compilar y fallar durante la ejecución. Proponer dónde realizar la conversión y cómo contemplar fechas inválidas y zonas horarias.

### 9. Contrato de actualización

```typescript
interface Profesional {
    id: string;
    nombre: string;
    apellido: string;
    matricula: string;
    activo: boolean;
}
```

Para una operación hipotética que solo permite modificar nombre y apellido, definir un tipo reutilizando las propiedades existentes. Contemplar uno o ambos campos y analizar cómo rechazar una actualización vacía durante la ejecución.

### 10. Información derivada

Una pantalla mantiene `turnos: Turno[]`, `turnosDisponibles: Turno[]` y `cantidadDisponibles: number`. Al cambiar el estado de un turno, solo se actualiza la primera colección. Identificar inconsistencias posibles y proponer una organización alternativa, considerando también el costo de recalcular los resultados.

## Conocimientos esperados

- Interpretar contratos y modelar datos mediante tipos, interfaces y utilidades.
- Identificar referencias compartidas y modificaciones involuntarias.
- Contemplar valores ausentes sin confundirlos con valores válidos.
- Seleccionar operaciones adecuadas para consultar, transformar y agrupar colecciones.
- Comparar entidades mediante criterios de identidad apropiados.
- Distinguir fechas calendario, instantes y representaciones serializadas.
- Reutilizar operaciones mediante genéricos y refinar tipos mediante comprobaciones.
- Diferenciar modelos originales, representaciones de vista e información derivada.
- Reconocer los límites del tipado estático y la necesidad de validaciones estructurales y funcionales.
- Analizar código existente y justificar mejoras por claridad, consistencia o rendimiento.

No se espera memorizar todas las características del lenguaje, sino comprender sus consecuencias y consultar las herramientas apropiadas cuando resulten necesarias.
