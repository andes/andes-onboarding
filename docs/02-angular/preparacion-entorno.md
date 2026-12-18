# Preparación del entorno Angular

## Objetivo

Prepará un entorno capaz de crear, ejecutar y compilar una aplicación Angular con las versiones usadas en esta capacitación. Si ya completaste Tour of Heroes en un proyecto funcional, **conservá ese proyecto** y seguí la ruta de verificación indicada más abajo; no hace falta crearlo de nuevo. Después continuarás con [Tour of Heroes](tour-of-heroes.md) y, sobre la misma aplicación, con [Plex](plex/index.md).

## Herramientas necesarias

| Herramienta | Para qué se usa | Comprobación |
| --- | --- | --- |
| [Git](https://git-scm.com/downloads){: target="_blank" rel="noopener noreferrer" } | Conservar y compartir los cambios de tu proyecto | `git --version` |
| [VS Code](https://code.visualstudio.com/download){: target="_blank" rel="noopener noreferrer" } | Editar el proyecto y revisar errores | `code --version`, si el comando está disponible |
| [nvm](https://github.com/nvm-sh/nvm){: target="_blank" rel="noopener noreferrer" } | Seleccionar la versión de Node.js por proyecto | `command -v nvm` |
| Node.js y npm | Ejecutar Angular CLI, instalar dependencias y compilar | `node -v` y `npm -v` |

Instalá Git, VS Code y nvm siguiendo las instrucciones oficiales de tu sistema si todavía no los tenés. npm se instala junto con Node.js. No necesitás instalar Angular CLI globalmente.

## Node.js y versiones de referencia

La combinación **validada en una aplicación Angular independiente** fue Node.js **20.19.4**, npm **10.8.2**, Angular **15.2.10**, Angular CLI **15.2.11** y TypeScript **4.9.5**. Las versiones se centralizan en [Versiones de referencia](../recursos/versiones.md).

!!! warning "Alcance de la validación"

    [Angular 15.2 declara soporte oficial para Node.js 14, 16 y 18](https://angular.dev/reference/versions){: target="_blank" rel="noopener noreferrer" }, no para Node.js 20. Además, [Node.js 20 llegó al fin de su mantenimiento](https://github.com/nodejs/Release){: target="_blank" rel="noopener noreferrer" } y ya no recibe actualizaciones de seguridad del proyecto. Se usa aquí como entorno de capacitación validado para esta actividad; que haya funcionado en la prueba no cambia el soporte oficial.

Inicializá nvm en la terminal, instalá la versión indicada y comprobala:

```bash
export NVM_DIR="$HOME/.nvm"
. "$NVM_DIR/nvm.sh"
nvm install 20.19.4
nvm use 20.19.4
node -v
npm -v
```

Una vez dentro del repositorio de la actividad, guardá la versión en `.nvmrc` para que `nvm use` la seleccione automáticamente. Si ya existe ese archivo, leelo antes de cambiarlo; no lo sobrescribas sin revisar por qué usa otra versión:

```bash
cat .nvmrc
nvm use
node -v
npm -v
```

Si el archivo todavía no existe, crealo primero con `printf '20.19.4\n' > .nvmrc` y repetí los comandos de comprobación.

## Si necesitás crear el proyecto

Desde el directorio donde guardás tus proyectos, generá **tu propio Tour of Heroes** con la CLI específica de la actividad. `npm exec` descarga y ejecuta esa versión sin una instalación global. `--routing` crea el módulo de rutas y `--style=scss` prepara SCSS; Angular CLI 15.2.11 genera una arquitectura basada en `AppModule`.

```bash
npm exec --yes --package=@angular/cli@15.2.11 -- ng new tour-of-heroes --routing --style=scss --skip-install --defaults
cd tour-of-heroes
printf '20.19.4\n' > .nvmrc
nvm use
```

`--skip-install` permite fijar las dependencias **antes** de instalarlas. La CLI 15.2.11 genera rangos de versiones en `package.json`: fijar la CLI no garantiza por sí solo Angular 15.2.10, TypeScript 4.9.5 ni `zone.js` 0.11.4. En el proyecto recién creado, instalá las versiones usadas en la validación:

```bash
npm install --save-exact @angular/animations@15.2.10 @angular/common@15.2.10 @angular/compiler@15.2.10 @angular/core@15.2.10 @angular/forms@15.2.10 @angular/platform-browser@15.2.10 @angular/platform-browser-dynamic@15.2.10 @angular/router@15.2.10 rxjs@7.8.2 tslib@2.8.1 zone.js@0.11.4
npm install --save-dev --save-exact @angular-devkit/build-angular@15.2.11 @angular/cli@15.2.11 @angular/compiler-cli@15.2.10 typescript@4.9.5
npm ls @angular/core @angular/cli @angular/compiler-cli typescript rxjs zone.js
```

Comprobá las versiones **instaladas**, no solo las declaradas en `package.json`. Conservá el `package-lock.json` resultante. `npm ci` debe poder reconstruir las dependencias desde ese archivo. No uses `--force` ni `--legacy-peer-deps` para ocultar conflictos.

## Si ya tenés Tour of Heroes

Entrá en tu repositorio existente. Revisá `.nvmrc` si existe, seleccioná Node.js 20.19.4 para esta práctica y comprobá las versiones **antes** de modificar dependencias:

```bash
node -v
npm -v
npm ci
npm ls @angular/core @angular/cli typescript
npm run build -- --configuration development
npm start
```

Abrí la dirección local que indique Angular CLI, recorré las rutas y comprobá las operaciones que ya completaste. Detené el servidor con `Ctrl+C`. Si tu proyecto tiene otra combinación de Angular, CLI o TypeScript, no presupongas que está validada ni la cambies automáticamente: revisá compatibilidad y resolvé primero cualquier fallo del proyecto original. La [instalación de Plex](plex/instalacion.md) retoma esta comprobación antes de incorporar la biblioteca.

## Archivos principales del proyecto

| Archivo o carpeta | Función |
| --- | --- |
| `package.json` y `package-lock.json` | Declaran dependencias y fijan su resolución reproducible |
| `.nvmrc` | Indica la versión de Node.js del proyecto |
| `angular.json` | Configura compilación, estilos, recursos y ejecución |
| `src/main.ts` y `src/index.html` | Inician la aplicación y contienen su página base |
| `src/app/app.module.ts` | Declara componentes e importa módulos en la arquitectura `NgModule` |
| `src/app/app-routing.module.ts` | Define las rutas creadas con `--routing` |
| `src/app/app.component.*` | Componente raíz: lógica, plantilla y estilos |
| `src/styles.scss` | Estilos globales de la aplicación |

Ubicá en un componente la lógica de su vista y en servicios el acceso a datos o el estado compartido. Esta distinción te ayudará a conservar la estructura de Tour of Heroes al incorporar Plex.

## Comprobación final

En un proyecto recién creado, ejecutá `npm start` y verificá que la página inicial se abra en el navegador. Después, compilá ambas configuraciones:

```bash
npm run build -- --configuration development
npm run build -- --configuration production
```

La compilación debe terminar sin errores. Las advertencias deben revisarse según su causa; el éxito de `ng serve` por sí solo no comprueba la compilación de producción. Cuando el entorno funcione, continuá con [Tour of Heroes](tour-of-heroes.md).

## Problemas frecuentes

??? question "nvm no está disponible o se selecciona otra versión"

    Comprobá su instalación y volvé a cargar `$NVM_DIR/nvm.sh`. Revisá `.nvmrc`, ejecutá `nvm use` desde la raíz del proyecto y verificá `node -v` y `npm -v`.

??? question "La CLI global muestra otra versión"

    Usá el comando `npm exec --yes --package=@angular/cli@15.2.11 -- ng new ...` para crear el proyecto y los scripts del `package.json` para ejecutarlo. No necesitás modificar una instalación global.

??? question "npm informa un conflicto o npm ci no encuentra un lockfile"

    Revisá `package.json`, `package-lock.json` y `npm ls`. `npm ci` requiere un lockfile coherente; en un proyecto existente no cambies versiones para superar el error sin entender qué dependencia lo provoca.

??? question "La aplicación no abre o el puerto ya está ocupado"

    Leé la dirección que informa `npm start` y verificá que el proceso siga activo. Cerrá otro servidor que ocupe el puerto o elegí un puerto local libre para esa ejecución.

??? question "La compilación falla aunque el servidor haya iniciado"

    Revisá el primer error de la salida de `npm run build`, la versión instalada de TypeScript y las rutas de importación. Corregí la causa antes de continuar con el tutorial.
