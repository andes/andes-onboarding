# Versiones de referencia

Estas versiones separan los entornos de formación de los repositorios reales de ANDES. La instalación y compilación de la práctica de Plex se validaron con Node.js 20.19.4, pero [Angular 15.2 declara soporte oficial para Node.js 14, 16 y 18](https://angular.dev/reference/versions){: target="_blank" rel="noopener noreferrer" }, no para Node.js 20. [Node.js 20 llegó al fin de su mantenimiento](https://github.com/nodejs/Release){: target="_blank" rel="noopener noreferrer" } y ya no recibe actualizaciones de seguridad del proyecto. El entorno Backend se validó por separado: MongoDB 5.0 y Mongoose 5 son ramas antiguas y estas versiones no constituyen una recomendación general para nuevos sistemas productivos. Las dependencias del portal se fijan por separado en `requirements.txt`.

| Tecnología | Versión | Contexto y estado |
| --- | --- | --- |
| Node.js / npm | 20.19.4 / 10.8.2 | Capacitación Angular y práctica de Plex: instalación, compilación y ejecución verificadas; Node 20 fuera del soporte oficial de Angular 15.2 y sin mantenimiento |
| Angular / Angular CLI / TypeScript | 15.2.10 / 15.2.11 / 4.9.5 | Práctica de Plex: versiones verificadas |
| `@andes/plex` / `@andes/icons` | 9.0.0-beta.8 / 1.1.28 | Práctica de Plex: versiones verificadas |
| `ng2-charts` / Chart.js | 3.1.2 / 3.9.1 | Práctica de Plex: dependencias par compatibles verificadas |
| Angular / TypeScript / Plex | 15.2.10 / 4.9.5 / 9.0.0-beta.8 | Aplicación web ANDES: versiones resueltas en `package-lock.json` |
| Node.js | 18.20.x | Aplicación web ANDES: `.nvmrc` y rango `>=18.20 <19` |
| Node.js / npm | 22.11.0 / 10.9.0 | Capacitación Backend: versiones verificadas en el proyecto temporal |
| TypeScript / Express / Mongoose | 4.4.4 / 4.22.2 / 5.13.23 | Capacitación Backend: instalación limpia con `npm ci`, compilación y API local verificadas |
| `@types/node` / `@types/express` / nodemon | 16.11.68 / 4.17.25 / 3.1.14 | Capacitación Backend: versiones fijadas y verificadas; los tipos de Node 16 no describen todas las APIs de Node 22 |
| MongoDB | 5.0.32 | Capacitación Backend: binario local e instancia aislada verificados; instalación del binario en otros sistemas pendiente de verificar |
| Node.js | 22.11 | API de ANDES: `.nvmrc`; no validada para la práctica de Plex |
| TypeScript / Express / Mongoose / driver MongoDB | 4.4.4 / 4.22.2 / 5.13.23 / 3.7.4 | API de ANDES: paquetes presentes en `node_modules` al realizar el relevamiento |
| MongoDB | 5.0 | API de ANDES: imagen declarada en `docker-compose.yml`; versión del servidor efectivamente utilizado no verificada |

El proyecto Backend emplea CommonJS y target ES2015. Mongoose 5.13.23 incluye sus propios tipos; la práctica no requiere `@types/mongoose`. Cada proyecto conserva su propia versión de Node y su lockfile.
