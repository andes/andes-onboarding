# Instalar Plex en tu Tour of Heroes

Trabajá sobre el repositorio donde ya completaste Tour of Heroes. Esta guía incorpora Plex a **ese proyecto** y conserva sus rutas, servicios y datos.

## 1. Verificá el punto de partida

Desde la raíz del proyecto, comprobá que existan `package.json` y `package-lock.json`. El lockfile permite repetir la instalación sin resolver versiones nuevas. Si ya tenés un `.nvmrc`, leelo antes de modificarlo: si indica otra versión, acordá cómo alinearlo con esta práctica. Si no existe, crealo con:

```bash
printf '20.19.4\n' > .nvmrc
```

Seleccioná la versión indicada en `.nvmrc`:

```bash
export NVM_DIR="$HOME/.nvm"
. "$NVM_DIR/nvm.sh"
nvm install
nvm use
node -v
npm -v
npm ci
npm ls @angular/core @angular/cli typescript rxjs zone.js
```

Debés obtener Node.js **20.19.4** y npm **10.8.2**. La combinación probada con Plex usa Angular **15.2.10**, Angular CLI **15.2.11** y TypeScript **4.9.5**. El entorno verificado también resolvió RxJS **7.8.2** y `zone.js` **0.11.4**. Consultá las [versiones de referencia](../../recursos/versiones.md).

!!! warning "Compatibilidad de Node.js"

    La instalación, la compilación y la interfaz se probaron con Node.js 20.19.4. [Angular 15.2 declara soporte oficial para Node.js 14, 16 y 18](https://angular.dev/reference/versions){: target="_blank" rel="noopener noreferrer" }, no para Node.js 20. Además, [Node.js 20 llegó al fin de su mantenimiento](https://github.com/nodejs/Release){: target="_blank" rel="noopener noreferrer" } y ya no recibe actualizaciones de seguridad del proyecto. Se utiliza aquí como entorno de capacitación validado para esta actividad.

Una versión distinta de la combinación probada no implica por sí sola una incompatibilidad: comprobá sus rangos de dependencias par y el soporte de Angular, sin asumir que esa combinación ya fue validada. Si los rangos son incompatibles o fallan la compilación y las pruebas, acordá cómo resolverlo antes de instalar Plex. No actualices ni reviertas Angular por seguir estos comandos. Si falta el lockfile o `npm ci` falla antes de instalar Plex, resolvé primero ese estado del proyecto.

Antes de incorporar Plex, establecé un punto de partida: ejecutá `npm run build -- --configuration development` y `npm start`. En el navegador, recorré las rutas y comprobá el listado, el detalle y las operaciones que completaste en Tour of Heroes. Detené el servidor con `Ctrl+C`; si algo falla ahora, resolvelo antes de atribuirlo a Plex.

## 2. Instalá dependencias compatibles

Con el proyecto verificado, instalá desde su raíz las versiones probadas. El comando fija Plex, su fuente de iconos y las dependencias cuya resolución causó conflictos:

```bash
npm install --save-exact @andes/plex@9.0.0-beta.8 @andes/icons@1.1.28 @angular/cdk@15.2.9 @angular/material@15.2.9 ng2-charts@3.1.2 chart.js@3.9.1 rxjs@7.8.2 zone.js@0.11.4
npm ls @andes/plex @andes/icons @angular/cdk @angular/material ng2-charts chart.js rxjs zone.js
```

`@andes/plex` declara otras dependencias par, como Bootstrap, Selectize y SweetAlert2. npm 10 las resolvió automáticamente en la instalación verificada. El árbol debe mostrar `ng2-charts` **3.1.2** y Chart.js **3.9.1**: Plex beta.8 declara `ng2-charts` 3.x. Conservá el `package-lock.json` generado y comprobá que se pueda reinstalar:

```bash
npm ci
npm ls @andes/plex ng2-charts chart.js
```

No utilices `--force` ni `--legacy-peer-deps`: pueden ocultar conflictos que aparezcan al compilar o ejecutar. Si tu proyecto ya incluye otras versiones de estas bibliotecas, inspeccioná sus consumidores antes de cambiarlas.

## 3. Registrá Plex en Angular

En el módulo raíz de tu aplicación, agregá los imports necesarios. `PlexModule.forRoot()` registra el servicio `Plex`; `FormsModule` permite usar `ngModel` en los controles. Conservá los demás módulos de Tour of Heroes.

```typescript
import { BrowserAnimationsModule } from '@angular/platform-browser/animations';
import { FormsModule } from '@angular/forms';
import { PlexModule } from '@andes/plex';

// Dentro de imports de AppModule:
BrowserModule,
BrowserAnimationsModule,
FormsModule,
PlexModule.forRoot(),
AppRoutingModule,
```

El fragmento corresponde a un proyecto basado en `AppModule`; no reemplaza sus declaraciones, proveedores ni rutas. Importá `PlexModule.forRoot()` **una sola vez** en el módulo raíz. En módulos de funcionalidad, importá `PlexModule` sin `forRoot()`. No hace falta agregar `Plex` a `providers`. Tour of Heroes puede conservar `HttpClientModule` si sus servicios HTTP lo usan; la pantalla mínima de Plex no lo necesita.

## 4. Cargá estilos e iconos

Creá `src/plex.scss` con el import probado:

```scss
@import '@andes/plex/styles/index';
```

En `build.options.styles` de `angular.json`, agregá el CSS de iconos y el archivo nuevo. **Conservá** los estilos de Tour of Heroes; `src/styles.css` representa aquí su archivo existente, que también puede ser `src/styles.scss`:

```json
"styles": [
  "node_modules/@andes/icons/css/andes-icons.css",
  "src/plex.scss",
  "src/styles.css"
]
```

Si ejecutás pruebas de componentes con Karma, agregá las dos primeras entradas también a `test.options.styles`. El import de Plex ya incluye estilos de Bootstrap, Material y MDI; no dupliques esas hojas sin revisar el resultado. `<plex-icon name="paciente">` usa el prefijo `adi` por defecto.

## 5. Integrá `plex-app` con tus rutas

`<plex-app>` dibuja la barra y contiene un `<router-outlet>` propio. En el componente raíz, trasladá los enlaces de navegación existentes al espacio `main-menu` y evitá un segundo outlet para las mismas rutas:

```html
<plex-app>
  <nav main-menu>
    <!-- Conservá aquí los enlaces routerLink existentes. -->
  </nav>
</plex-app>
```

Conservá `AppRoutingModule` y las rutas de Tour of Heroes. Abrí una ruta existente y comprobá que su vista aparezca dentro de Plex. Las notificaciones `toast` se muestran desde `plex-app`.

## 6. Ajustá el presupuesto y comprobá la integración

La CLI genera un límite de **1 MB** para el bundle inicial de producción. En la prueba independiente, Plex y sus estilos produjeron **2,05 MB** y superaron ese valor. En `angular.json`, cambiá **solo** el presupuesto `initial` de `build.configurations.production.budgets`:

```json
{
  "type": "initial",
  "maximumWarning": "3mb",
  "maximumError": "5mb"
}
```

El presupuesto sigue alertando si el bundle crece; mantené los demás límites del proyecto.

Para comprobar Plex sin resolver todavía la actividad, colocá temporalmente en una vista existente un título, un icono y un botón:

```html
<plex-title titulo="Plex conectado"></plex-title>
<plex-icon name="paciente" size="lg"></plex-icon>
<plex-button type="success" label="Probar aviso" (click)="probarAviso()"></plex-button>
```

```typescript
import { Plex } from '@andes/plex';

constructor(private plex: Plex) {}

probarAviso(): void {
  this.plex.toast('success', 'La interfaz responde', 'Prueba');
}
```

Ejecutá `npm run build -- --configuration development`, `npm run build -- --configuration production` y `npm start`. Confirmá que las rutas anteriores siguen funcionando, el icono se ve y el botón muestra la notificación. Quitá esta comprobación temporal cuando comiences la [actividad práctica](adaptacion-tour-of-heroes.md).

## Problemas frecuentes

??? question "npm informa ERESOLVE o un árbol de dependencias inválido"

    Revisá `npm ls @angular/core @angular/cli typescript ng2-charts chart.js zone.js` y `package.json`. Plex beta.8 pide `ng2-charts` 3.x; Chart.js 3.9.1 fue la combinación verificada. Si otra parte del proyecto usa versiones distintas, acordá el cambio antes de instalar.

??? question "Angular no reconoce una etiqueta plex o ngModel"

    Revisá que el módulo de la vista importe `PlexModule` y `FormsModule`. `forRoot()` corresponde al módulo raíz. Una vista declarada en otro módulo necesita sus propios imports.

??? question "La vista no aparece o hay dos áreas de navegación"

    `plex-app` ya contiene `router-outlet`. Comprobá las rutas existentes, retirale al componente raíz el outlet duplicado y mové los enlaces actuales a `main-menu`.

??? question "Los componentes se ven sin estilo o no aparece un icono"

    Comprobá `styles`, `src/plex.scss` y `@andes/icons`. Verificá el nombre en la [iconografía](https://www.andes.gob.ar/andes-font-icon/){: target="_blank" rel="noopener noreferrer" } y buscá errores de carga de fuentes en el navegador.

??? question "Falla el build de producción por tamaño o muestra avisos CommonJS"

    Comprobá que el presupuesto modificado sea `initial`. Plex beta.8 utiliza algunas dependencias CommonJS y Angular puede advertir sobre optimización; esos avisos aparecieron en la compilación validada. Investigá cualquier **error** adicional.
