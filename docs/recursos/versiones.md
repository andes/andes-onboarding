# Versiones de referencia

Estas versiones separan el entorno de la práctica de Plex de los repositorios reales de ANDES. La instalación y compilación de la práctica se validaron con Node.js 20.19.4, pero [Angular 15.2 declara soporte oficial para Node.js 14, 16 y 18](https://angular.dev/reference/versions){: target="_blank" rel="noopener noreferrer" }, no para Node.js 20. [Node.js 20 llegó al fin de su mantenimiento](https://github.com/nodejs/Release){: target="_blank" rel="noopener noreferrer" } y ya no recibe actualizaciones de seguridad del proyecto. Las dependencias del portal se fijan por separado en `requirements.txt`.

| Tecnología | Versión | Contexto y estado |
| --- | --- | --- |
| Node.js / npm | 20.19.4 / 10.8.2 | Capacitación Angular y práctica de Plex: instalación, compilación y ejecución verificadas; Node 20 fuera del soporte oficial de Angular 15.2 y sin mantenimiento |
| Angular / Angular CLI / TypeScript | 15.2.10 / 15.2.11 / 4.9.5 | Práctica de Plex: versiones verificadas |
| `@andes/plex` / `@andes/icons` | 9.0.0-beta.8 / 1.1.28 | Práctica de Plex: versiones verificadas |
| `ng2-charts` / Chart.js | 3.1.2 / 3.9.1 | Práctica de Plex: dependencias par compatibles verificadas |
| Angular / TypeScript / Plex | 15.2.10 / 4.9.5 / 9.0.0-beta.8 | Aplicación web ANDES: versiones resueltas en `package-lock.json` |
| Node.js | 18.20.x | Aplicación web ANDES: `.nvmrc` y rango `>=18.20 <19` |
| Node.js | 22.11 | API de ANDES: `.nvmrc`; no validada para la práctica de Plex |
| Express | Por verificar | No fijar aún |
| MongoDB | Por verificar | No fijar aún |
| Mongoose | Por verificar | No fijar aún |

Las versiones pendientes se comprobarán en los repositorios y entornos pertinentes antes de preparar sus ejercicios.
