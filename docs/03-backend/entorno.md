# Preparación del entorno

## Objetivo

Crear un proyecto backend independiente de Angular, reproducible y compatible con el stack de referencia de ANDES.

## Versiones

Las versiones exactas y su estado de verificación están en [Versiones de referencia](../recursos/versiones.md). Son versiones de formación alineadas con la API existente, no una recomendación para nuevos sistemas productivos. MongoDB 5.0 y Mongoose 5 son ramas antiguas: utilizalas exclusivamente en un entorno local aislado de práctica.

El frontend conserva su propia versión de Node y su configuración. Abrí terminales independientes y ejecutá `nvm use` en cada proyecto.

## Instalación

Desde un directorio nuevo para la API (sin modificar el proyecto Angular), seleccioná Node 22.11.0 con nvm. Si esa versión aún no está disponible en tu equipo, instalala con `nvm install 22.11.0` antes de continuar:

```bash
nvm use 22.11.0
node -v
npm -v
printf '22.11.0\n' > .nvmrc
npm init -y
npm install --save-exact express@4.22.2 mongoose@5.13.23
npm install --save-dev --save-exact typescript@4.4.4 nodemon@3.1.14 @types/express@4.17.25 @types/node@16.11.68
mkdir -p src
```

Si npm no es 10.9.0, podés instalar esa versión bajo el Node activo de nvm con `npm install -g npm@10.9.0`. No uses `sudo` ni fuerces la resolución de dependencias. `@types/node` 16.11.68 es compatible con TypeScript 4.4.4, pero no describe todas las APIs de Node 22. Mongoose incluye sus propios tipos: no instales `@types/mongoose`.

Agregá a `package.json` (conservando las dependencias generadas):

```json
{
  "private": true,
  "packageManager": "npm@10.9.0",
  "engines": { "node": "22.11.0" },
  "scripts": {
    "build": "tsc",
    "serve": "node dist/index.js",
    "dev": "nodemon --watch src --ext ts --exec \"npm run build && npm run serve\""
  }
}
```

Creá `tsconfig.json`:

```json
{
  "compilerOptions": {
    "target": "ES2015",
    "module": "commonjs",
    "moduleResolution": "node",
    "outDir": "dist",
    "rootDir": "src",
    "strict": true,
    "skipLibCheck": true
  },
  "include": ["src/**/*.ts"]
}
```

Versioná `package-lock.json`. En instalaciones posteriores desde un clon utilizá `npm ci`. Excluí `node_modules/`, `dist/`, `.env` y directorios de datos locales mediante `.gitignore`. El proyecto Angular conserva sus propias dependencias, lockfile y versión de Node.

## Estructura del proyecto

Esta estructura es una referencia educativa inspirada en la organización por dominio de ANDES. Podés crear los archivos a medida que avances; no necesitás copiar la arquitectura completa de la API real.

```text
tour-of-heroes-api/
├── src/
│   ├── modules/
│   │   └── heroes/
│   │       ├── hero.routes.ts
│   │       ├── hero.controller.ts
│   │       └── hero.schema.ts
│   ├── middlewares/
│   ├── connections.ts
│   └── index.ts
├── .nvmrc
├── .gitignore
├── package.json
├── package-lock.json
├── tsconfig.json
└── README.md
```

`src/` contiene el código TypeScript; `modules/heroes/` reúne el recurso de héroes. `hero.routes.ts` define las rutas HTTP y delega las operaciones a `hero.controller.ts`. Separá ambos desde la primera operación de héroes. El controlador puede trabajar con datos en memoria sin imponer un archivo específico para almacenarlos.

`src/index.ts` configura Express, registra middlewares y rutas e inicia el servidor. `middlewares/` permite ubicar funciones compartidas, como el manejo de errores o CORS, cuando necesites separarlas. `hero.schema.ts` define el esquema y modelo; `connections.ts` configura la conexión: incorporá estos dos archivos recién en la [etapa de persistencia](tour-of-heroes-full-stack.md#etapa-4-persistencia).

`.nvmrc` selecciona Node; `.gitignore` excluye archivos generados y datos locales; `package.json` declara dependencias y scripts; `package-lock.json` fija el árbol instalado; `tsconfig.json` configura la compilación; `README.md` documenta cómo instalar, ejecutar y comprobar el proyecto.

## Primera ejecución

Para comprobar el arranque antes de implementar los héroes, creá `src/index.ts`:

```typescript
import * as express from 'express';

const app = express();
app.get('/api/status', (req, res) => {
    res.json({ status: 'OK' });
});
app.listen(3182, '127.0.0.1');
```

```bash
npm run build
npm run dev
```

En otra terminal: `curl -i http://127.0.0.1:3182/api/status`. Esperá una respuesta 200 con `{"status":"OK"}`. El servidor permanece activo hasta detenerlo con Ctrl+C. `dev` recompila y reinicia al cambiar archivos TypeScript. En esta primera ejecución todavía no se requiere MongoDB; lo incorporarás en la [etapa de persistencia](tour-of-heroes-full-stack.md#etapa-4-persistencia).

## MongoDB local

Para la etapa de persistencia necesitás el binario `mongod` 5.0.32 compatible con tu sistema. Consultá al equipo si no está instalado: no agregues repositorios de otra distribución ni bibliotecas antiguas a la fuerza. La instalación del binario depende del sistema operativo; no fue validada desde cero en todos los equipos.

```bash
mongod --version
mkdir -p "$HOME/.local/share/heroes-training-db"
mongod --dbpath "$HOME/.local/share/heroes-training-db" --bind_ip 127.0.0.1 --port 27182
```

La URI educativa será `mongodb://127.0.0.1:27182/heroes_training`. Mantené MongoDB limitado a loopback, sin datos reales ni conexiones a ANDES. No borres el directorio de datos al detenerlo: lo necesitarás para comprobar la persistencia.

Continuá con [Node.js y Express](node-express.md) y consultá [Herramientas de desarrollo](../01-fundamentos/herramientas.md) si necesitás repasar el uso de la terminal.

## Conocimientos esperados

Poder instalar dependencias, compilar, iniciar y detener el servidor; distinguir errores de instalación, compilación y ejecución; identificar la configuración de cada proyecto.
