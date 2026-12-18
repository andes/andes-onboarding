# Componentes Plex para consultar

Esta página reúne las APIs necesarias para la actividad. Cada ejemplo es pequeño e independiente: **no representa la solución de Tour of Heroes** ni un modelo real de ANDES. Los nombres de entradas y salidas se contrastaron con `@andes/plex` 9.0.0-beta.8. Antes de usar los ejemplos, completá la [instalación](instalacion.md).

## Estructura de la aplicación

| Componente | Uso habitual | API que conviene recordar |
| --- | --- | --- |
| `plex-app` | Barra principal y contenido enrutado | Contiene su propio `router-outlet`; proyecta `[main-menu]` |
| `plex-layout` | Distribución de una pantalla | `main` indica cuántas de las 12 columnas ocupa el área principal |
| `plex-layout-main` | Contenido principal | Puede recibir `type="invert"` |
| `plex-layout-sidebar` | Panel lateral | Puede recibir `type="invert"` |
| `plex-title` | Encabezado de sección | `titulo`, `size` y salida `(back)` |

En un proyecto enrutado, `<plex-app>` va en la plantilla raíz y las vistas se renderizan en su outlet. No agregues otro outlet para esas rutas. El menú existente puede ir dentro de `<nav main-menu>`. Un layout con panel lateral se expresa así:

```html
<plex-layout [main]="8">
  <plex-layout-main>
    <plex-title titulo="Elementos de ejemplo"></plex-title>
    <p>Área principal.</p>
  </plex-layout-main>
  <plex-layout-sidebar type="invert">
    <plex-title titulo="Detalle" size="md"></plex-title>
    <p>Área secundaria.</p>
  </plex-layout-sidebar>
</plex-layout>
```

`main="12"` deja todo el ancho al área principal. Usá el panel lateral cuando ayude a relacionar una lista con su detalle, no solo por uniformidad visual.

## Acciones y formularios

`plex-button` admite `label`, `type`, `icon`, `size` y `[disabled]`. El evento `(click)` se utiliza como en el resto de Angular. `plex-text` implementa un control de formulario; dentro de `<form>`, agregá `name` cuando uses `ngModel`.

```html
<form #formulario="ngForm">
  <plex-text name="descripcion" label="Descripción"
             [(ngModel)]="descripcion" required></plex-text>
  <plex-button type="success" label="Comprobar"
               [disabled]="formulario.invalid"
               (click)="comprobar()"></plex-button>
</form>
```

El ejemplo supone una propiedad `descripcion: string` y un método `comprobar()` en el componente. `plex-button` también admite `[validateForm]` para marcar controles como modificados al pulsarlo, pero sigue siendo responsabilidad de la vista decidir si puede ejecutar la acción.

`plex-select` recibe datos locales por `[data]` y se integra con `ngModel`. Por defecto identifica cada objeto por `id` y muestra `nombre`; si tus datos usan otros campos, configurá `idField` y `labelField`. El valor del modelo suele ser **el objeto seleccionado**, no solo su identificador:

```typescript
interface Opcion {
  id: number;
  nombre: string;
}

opciones: Opcion[] = [
  { id: 1, nombre: 'Sector ficticio A' },
  { id: 2, nombre: 'Sector ficticio B' }
];
opcion: Opcion | null = null;
```

```html
<form>
  <plex-select name="opcion" label="Sector de ejemplo"
               [data]="opciones" [(ngModel)]="opcion"></plex-select>
</form>
```

Para opciones obtenidas bajo demanda existe `(getData)`. Ese evento entrega una consulta y un callback; empezá por `[data]` cuando los valores ya están disponibles. Probá también el valor vacío y una selección precargada.

## Listados, estados e iconos

`plex-table` recibe `[columns]`; sus filas se proyectan como `<tr>` y cada celda puede asociarse con `*plTableCol` mediante la clave de la columna. Este ejemplo usa datos ficticios, sin resolver filtros ni acciones de la actividad:

```typescript
columnas = [
  { key: 'nombre', label: 'Nombre' },
  { key: 'estado', label: 'Estado' }
];
elementos = [
  { nombre: 'Elemento A', estado: 'Disponible' }
];
```

```html
<plex-table [columns]="columnas">
  <tr *ngFor="let elemento of elementos">
    <td *plTableCol="'nombre'">{{ elemento.nombre }}</td>
    <td *plTableCol="'estado'">{{ elemento.estado }}</td>
  </tr>
</plex-table>
```

Una columna puede declarar `sorteable: true` y una función `sort`. La demo de Plex utiliza `#table="plTable"` y el pipe `plSort:table` para ordenar datos; la tabla no sustituye la lógica de búsqueda, filtrado ni carga de la vista.

`plex-badge` sirve para estados breves; `type` admite valores como `success`, `warning` o `danger`. `plex-icon` usa iconos ANDES con prefijo `adi` por defecto; verificá cada nombre en la [iconografía](https://www.andes.gob.ar/andes-font-icon/){: target="_blank" rel="noopener noreferrer" }. `plex-loader` ofrece, entre otros, `ball-pulse` y `linear`. Mostralo según un estado de carga real:

```html
<plex-badge type="success">Disponible</plex-badge>
<plex-icon name="paciente" size="lg"></plex-icon>
<plex-loader *ngIf="cargando" type="ball-pulse"></plex-loader>
```

El ejemplo supone una propiedad booleana `cargando`. También necesitás un mensaje claro cuando la carga termine sin resultados; el loader no reemplaza ese estado.

## Notificaciones y confirmaciones

El servicio `Plex` se obtiene por inyección cuando el módulo raíz importa `PlexModule.forRoot()`. `toast` muestra un aviso breve, `info` abre un mensaje modal y `confirm` devuelve una promesa que indica la decisión. Los tipos más usados son `success`, `info`, `warning` y `danger`:

```typescript
import { Plex } from '@andes/plex';

constructor(private plex: Plex) {}

mostrarResultado(): void {
  this.plex.toast('success', 'Operación de ejemplo completada', 'Ejemplo');
}

mostrarError(): void {
  this.plex.info('danger', 'No se pudo completar la operación', 'Ejemplo');
}

async pedirConfirmacion(): Promise<void> {
  const aceptado = await this.plex.confirm('¿Continuar con el ejemplo?', 'Confirmación');
  if (aceptado) {
    this.plex.toast('info', 'Decisión confirmada', 'Ejemplo');
  }
}
```

En la [actividad práctica](adaptacion-tour-of-heroes.md) tendrás que decidir en qué operaciones usar cada mecanismo y cómo evitar mensajes de éxito cuando una operación falle.
