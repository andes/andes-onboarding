# Módulos

## Objetivo

Comprender cómo se organiza el código en archivos y módulos, cómo se comparten sus elementos y cómo se establecen dependencias entre distintas partes de una aplicación. El objetivo no es memorizar todas las variantes de importación, sino poder navegar, comprender y modificar proyectos existentes sin generar dependencias innecesarias.

## Conceptos

### Importaciones y exportaciones

Un módulo permite definir elementos que otros archivos pueden utilizar explícitamente. Los elementos que no se exportan quedan dentro del ámbito del módulo.

```typescript
// paciente.ts
export interface Paciente {
    id: string;
    nombre: string;
}

export function nombrePaciente(paciente: Paciente): string {
    return paciente.nombre.trim();
}
```

```typescript
// listado.ts
import { Paciente, nombrePaciente } from './paciente';

const paciente: Paciente = { id: '1', nombre: 'Ana' };
console.log(nombrePaciente(paciente));
```

Las exportaciones nombradas permiten compartir varios elementos desde un archivo. Se importan utilizando sus nombres, aunque es posible asignarles un alias con `as`.

Una exportación por defecto (`export default`) permite exportar un único elemento como valor principal del módulo. Se importa sin llaves y el nombre local puede ser diferente del original.

```typescript
// configuracion.ts
export default { limite: 20 };
```

```typescript
import configuracion from './configuracion';
```

Al trabajar sobre código existente, respetá las convenciones del repositorio. No es necesario cambiar el tipo de exportación de un archivo si no existe una razón concreta para hacerlo.

Importá únicamente los elementos que necesitás. Cuando una dependencia se utiliza exclusivamente como tipo, TypeScript también permite expresarlo mediante `import type`. Estas importaciones se eliminan del JavaScript generado.

### ES Modules y CommonJS

Son dos sistemas de módulos que podemos encontrar en el ecosistema JavaScript.

| Sistema | Importación | Exportación |
| --- | --- | --- |
| ES Modules (ESM) | `import` | `export` |
| CommonJS (CJS) | `require()` | `module.exports` |

En Angular trabajamos con la sintaxis `import` y `export` de TypeScript. En Node.js podemos encontrar ambos sistemas, especialmente al trabajar con aplicaciones y dependencias de distintas generaciones.

La sintaxis utilizada en un archivo TypeScript no determina por sí sola el formato del JavaScript generado. También intervienen la configuración del compilador (`tsconfig.json`), las herramientas de construcción y, en Node.js, la configuración del paquete (`package.json`) y las extensiones de archivo.

Por eso, antes de copiar una importación de otro proyecto o cambiar su configuración, conviene verificar cómo está preparado el entorno actual. No es necesario migrar un proyecto de CommonJS a ESM para incorporar una funcionalidad.

### Rutas y resolución de módulos

Una importación indica de dónde proviene un elemento:

| Importación | Origen |
| --- | --- |
| `./paciente` | Archivo o módulo cercano al archivo actual. |
| `../models/paciente` | Ruta relativa a un directorio superior. |
| `@angular/core` | Paquete instalado. |
| `@andes/plex` | Biblioteca instalada de ANDES. |

Las herramientas del proyecto resuelven estas rutas según su configuración. Los alias definidos mediante `paths` en TypeScript pueden simplificar importaciones, pero deben ser compatibles con las herramientas de construcción o ejecución: TypeScript no reescribe automáticamente esas rutas en el JavaScript emitido.

Si una importación falla, revisá el nombre exportado, la ruta, las mayúsculas y minúsculas, las dependencias instaladas y la configuración del proyecto antes de modificarla.

### Archivos `index.ts` y reexportaciones

Un archivo `index.ts` puede actuar como punto de entrada de un conjunto de archivos y exponer únicamente los elementos que otros módulos necesitan utilizar.

```typescript
// pacientes/index.ts
export type { Paciente } from './paciente';
export { nombrePaciente } from './paciente';
```

Esto permite agrupar importaciones desde un punto común cuando el sistema de resolución del proyecto admite esa ruta.

No es necesario crear un `index.ts` en cada directorio. Las reexportaciones indiscriminadas pueden dificultar el seguimiento de las dependencias y favorecer ciclos entre módulos. En particular, evitá importar desde el propio punto de entrada de un conjunto de archivos cuando podés utilizar una dependencia interna directa.

### Organización y dependencias circulares

Separar archivos tiene sentido cuando ayuda a distinguir responsabilidades. Por ejemplo, un modelo puede describir datos, un servicio puede encargarse de consultarlos y un componente puede presentarlos e interactuar con el usuario.

Una dependencia circular aparece cuando un módulo depende directa o indirectamente de otro que vuelve a depender del primero. No todos los ciclos producen un error inmediato, pero pueden provocar problemas de inicialización, dificultar las pruebas y hacer más complejo el mantenimiento.

Si dos archivos necesitan compartir un tipo o una función independiente, puede ser conveniente extraer ese elemento a un tercer archivo. No conviene crear un archivo genérico de utilidades simplemente para trasladar allí cualquier dependencia problemática.

### Módulos de TypeScript y módulos de Angular

Aunque comparten el nombre, cumplen funciones diferentes.

- Un módulo de TypeScript organiza elementos de código mediante importaciones y exportaciones.
- Un `NgModule` de Angular organiza componentes, directivas, pipes y dependencias mediante metadatos de Angular.

```typescript
import { NgModule } from '@angular/core';
import { CommonModule } from '@angular/common';

@NgModule({
    imports: [CommonModule]
})
export class PacientesModule {}
```

La instrucción `import` permite utilizar `CommonModule` en el archivo. La propiedad `imports` del decorador configura su incorporación al módulo de Angular. Son operaciones distintas.

En el entorno Angular 15 del onboarding trabajamos con `NgModule`. Angular también ofrece componentes standalone, pero no es necesario cambiar la arquitectura de una aplicación existente para utilizar este mecanismo.

## Ejemplos

### Separar responsabilidades

Una organización educativa posible para una funcionalidad de pacientes es:

```text
pacientes/
├── paciente.ts
├── paciente.service.ts
├── paciente-listado.component.ts
└── pacientes.module.ts
```

El modelo describe los datos; el servicio concentra las consultas; el componente utiliza el servicio para presentar la información; y el módulo configura los elementos de Angular que forman parte de la funcionalidad.

Esta estructura es ilustrativa, no una reproducción de la organización real de ANDES. Antes de agregar archivos, revisá cómo están organizadas las funcionalidades similares del repositorio.

### Identificar una dependencia circular

Supongamos que `paciente.service.ts` importa una función de `paciente-listado.component.ts` y que el componente, a su vez, importa el servicio. Si la función realiza una transformación independiente de la interfaz, extraerla a un archivo específico puede permitir que ambos la utilicen sin depender entre sí.

El objetivo es resolver la dependencia conceptual, no solamente conseguir que el compilador deje de informar un problema.

## Aplicación en ANDES

| Situación | Criterio |
| --- | --- |
| Incorporar un componente Plex | Utilizar las exportaciones públicas de `@andes/plex`, evitando rutas internas no documentadas. |
| Agregar una funcionalidad Angular | Revisar la organización y los módulos existentes antes de crear otros nuevos. |
| Reutilizar tipos o funciones | Identificar una ubicación coherente con su responsabilidad y evitar duplicaciones. |
| Trabajar en la API | Verificar la configuración de módulos y las convenciones propias del repositorio. |
| Resolver errores de importación | Revisar rutas, exportaciones y configuración antes de recurrir a cambios globales. |

Las convenciones del frontend y del backend pueden ser diferentes. La documentación histórica del equipo sirve como referencia complementaria, pero deben priorizarse las configuraciones vigentes y las implementaciones recientes de cada repositorio.

## Ejercicios

Las siguientes actividades son opcionales y están orientadas a practicar la lectura y organización del código.

1. Elegí un componente de tu Tour of Heroes e identificá cuáles de sus importaciones corresponden a dependencias externas y cuáles a archivos del proyecto.
2. Identificá un tipo o una función exportada y seguí su recorrido hasta los archivos que la utilizan. ¿Tiene sentido que esté ubicada allí?
3. Revisá un `NgModule` de tu aplicación y explicá la diferencia entre las instrucciones `import` del archivo y la propiedad `imports` del decorador.
4. Imaginá que dos servicios dependen entre sí para utilizar una función de transformación de datos. Proponé una organización que elimine el ciclo sin duplicar la función.

## Conocimientos esperados

Al finalizar este capítulo, se espera que puedas:

- Leer y escribir importaciones y exportaciones de TypeScript.
- Reconocer las diferencias básicas entre ES Modules y CommonJS.
- Interpretar rutas de importación y localizar el origen de una dependencia.
- Comprender el propósito de las reexportaciones y reconocer posibles dependencias circulares.
- Diferenciar los módulos de TypeScript de los `NgModule` de Angular.
- Incorporar código respetando la organización y las convenciones del repositorio en el que trabajás.
