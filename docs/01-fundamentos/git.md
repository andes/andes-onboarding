# Git

## Objetivo

Comprender el flujo de trabajo con Git necesario para desarrollar en equipo, mantener cambios independientes y participar en la revisión de código. Este capítulo es material de consulta: no pretende cubrir todos los comandos de Git.

## Conceptos

### Área de trabajo, staging y commits

Git permite registrar versiones del código. El área de trabajo contiene los archivos que estamos editando; el staging contiene los cambios seleccionados para el próximo commit; el commit registra esos cambios en el historial local.

- `git status`: consultar el estado de los archivos y la rama actual.
- `git diff`: revisar cambios que todavía no están en staging.
- `git add <archivo>`: seleccionar cambios para el próximo commit.
- `git diff --cached`: revisar lo que se va a commitear.
- `git commit`: registrar los cambios localmente.
- `git log --oneline`: consultar el historial resumido.

Un commit debería representar un cambio coherente y tener un mensaje que describa su propósito. No es necesario incluir todos los archivos modificados en un mismo commit.

### Ramas

Una rama permite trabajar sobre una tarea sin modificar directamente la rama principal. Antes de crear una rama de trabajo, verificá cuál es la rama base del repositorio y actualizá siempre su copia local para no comenzar desde una versión desactualizada.

```bash
git checkout master
git pull --ff-only origin master
git checkout -b filtro-heroes
```

Este ejemplo usa `master`, como `app` y `api`; en el portal de onboarding se usa `main`. `--ff-only` impide crear un merge inesperado en la rama base si los historiales divergieron. El nombre de la rama de trabajo debe respetar las convenciones del equipo.

Ambas sintaxis siguen siendo válidas en Git:

| Acción | Sintaxis tradicional | Sintaxis actual |
| --- | --- | --- |
| Cambiar de rama | `git checkout master` | `git switch master` |
| Crear y cambiar a una rama | `git checkout -b filtro-heroes` | `git switch -c filtro-heroes` |
| Descartar cambios no preparados de un archivo versionado | `git checkout -- archivo` | `git restore archivo` |

En la última fila, ambos comandos restauran el archivo desde el staging y descartan sus modificaciones no preparadas. Revisá el diff antes de usarlos.

### Repositorios remotos

`git fetch origin` descarga referencias y commits del remoto sin integrar los cambios en la rama actual. `git pull` descarga e integra cambios; su comportamiento depende de la configuración y las opciones utilizadas. `git pull --ff-only` evita crear un merge automático si los historiales divergieron.

`git push` publica commits locales. Un commit no implica que los cambios ya estén publicados.

### Merge y rebase

Ambos permiten integrar cambios de distintas ramas, pero producen historiales diferentes.

- `merge` integra los historiales y puede generar un commit de merge.
- `rebase` vuelve a aplicar los commits de una rama sobre otra base, generando nuevos identificadores para los commits reaplicados.

Para actualizar una rama de trabajo propia con los cambios recientes de la rama base remota:

```bash
git switch filtro-heroes
git fetch origin
git rebase origin/master
```

Así se utiliza la referencia remota actualizada sin depender de si la rama `master` local está al día. En el onboarding, la referencia equivalente es `origin/main`.

`git pull --rebase origin master` suele combinar la descarga de `master` y el rebase sobre esa rama, como en la secuencia anterior. Sin argumentos, `git pull --rebase` utiliza la rama remota asociada a la rama actual, que podría ser la propia rama de trabajo.

Antes de hacerlo, verificá que el área de trabajo esté limpia. No hagas rebase de ramas compartidas sin coordinarlo. Si ya publicaste la rama, el rebase puede impedir un push normal: consultá el procedimiento del equipo antes de sobrescribir el historial remoto.

### Restablecer una rama local

Si necesitás dejar una rama local exactamente en el estado de su contraparte remota, verificá primero la rama actual y sus cambios con `git status`. Por ejemplo, para restablecer `master`:

```bash
git status
git switch master
git fetch origin
git status
git reset --hard origin/master
```

`reset --hard` mueve la rama al commit remoto y descarta los commits locales que no estén allí, además de los cambios preparados y no preparados en archivos versionados. Los archivos no versionados generalmente permanecen, aunque Git puede sobrescribirlos si impiden restaurar un archivo versionado. Usalo solo después de confirmar que no necesitás conservar esos cambios y que estás en la rama correcta. En el onboarding, reemplazá `master` por `main` y `origin/master` por `origin/main`.

### Conflictos

Un conflicto aparece cuando Git no puede integrar automáticamente determinados cambios. No significa necesariamente que alguno de los cambios sea incorrecto.

Revisá las versiones involucradas y el propósito funcional de cada cambio. No elijas una versión completa automáticamente sin comprender qué se perdería.

Durante un rebase:

```bash
git status
# Editar los archivos en conflicto y verificar el resultado.
git add archivo-en-conflicto.ts
git rebase --continue
```

Si necesitás cancelar el proceso, `git rebase --abort` permite volver al estado previo al rebase. Durante un merge, los comandos correspondientes son `git merge --continue` y `git merge --abort`.

Después de resolver conflictos, ejecutá las validaciones del proyecto: una integración sin conflictos de Git no garantiza que el código funcione correctamente.

### Pull Requests

Un Pull Request (PR) propone integrar los cambios de una rama en otra. Permite revisar el diff, discutir decisiones y ejecutar verificaciones automáticas antes de integrar el código.

Una descripción útil explica qué problema se resolvió, qué cambió, cómo se verificó y qué limitaciones quedan. Cuando corresponda, incluí capturas y pasos de prueba. Respetá la plantilla del repositorio.

## Ejemplos

### Desarrollar una mejora en Tour of Heroes

Supongamos que queremos agregar un filtro por clasificación de héroes en un repositorio cuya rama base es `master`. Actualizamos la base local y creamos una rama específica para la tarea.

```bash
git switch master
git pull --ff-only origin master
git switch -c filtro-heroes
```

Luego de implementar y probar la mejora, revisamos y registramos los cambios. Las rutas siguientes son ilustrativas: utilizá las que correspondan a tu aplicación.

```bash
git status
git diff
git add src/app/heroes/heroes.component.ts src/app/heroes/heroes.component.html
git diff --cached
git diff --cached --check
git commit -m "feat: agregar filtro por clasificación de héroes"
git push -u origin filtro-heroes
```

Desde GitHub, creamos un PR hacia `master`. Si la revisión solicita modificaciones, podemos agregar nuevos commits a la misma rama y publicarlos; el PR se actualizará automáticamente.

### Continuar una tarea después de integrar otra mejora

Mientras trabajamos en el filtro, se integra otro PR en `master`. Para incorporar esos cambios a nuestra rama propia, hacemos `git fetch origin` y `git rebase origin/master` como se mostró anteriormente. Revisamos los conflictos si aparecen y volvemos a probar la aplicación.

Una vez integrado nuestro PR, volvemos a la rama principal y la actualizamos:

```bash
git switch master
git pull --ff-only origin master
```

## Aplicación en ANDES

ANDES está compuesto por distintos repositorios. Antes de comenzar una tarea, identificá dónde corresponde realizar el cambio y verificá las instrucciones, la rama base y las herramientas de validación de ese repositorio.

Este portal usa `main` como rama base; `app` y `api` usan `master`. El prefijo `feat:` del ejemplo es ilustrativo, no una convención única de commits: revisá el historial del repositorio antes de elegir un mensaje.

Trabajá en una rama por tarea, mantené los cambios acotados y revisá el diff antes de publicar. Si una tarea requiere cambios en más de un repositorio, explicitá las dependencias entre los PR y cómo probarlos juntos.

Las plantillas de PR de `app` y `api` piden contexto del requerimiento y de los cambios; la de `api` también permite seleccionar pruebas de integración. Completarlas según el repositorio ayuda a revisar el trabajo y coordinar dependencias. Las verificaciones automáticas también difieren: este portal compila la documentación en los PR, `app` ejecuta lint y compilación en push, y `api` ejecuta lint, TypeScript y pruebas en push. Revisá qué controles corresponden antes de publicar.

No incluyas credenciales, configuraciones personales, dependencias instaladas ni archivos generados que el proyecto no requiera versionar. Revisá las reglas de `.gitignore`: agregar allí un archivo ya versionado no deja de rastrearlo automáticamente.

Los resultados de las verificaciones automáticas complementan la revisión funcional y de código; no la reemplazan. No integres cambios directamente en la rama principal ni omitas las revisiones requeridas.

## Ejercicios

Los ejercicios son opcionales y pueden realizarse en tu repositorio de Tour of Heroes.

1. Creá una rama para una mejora pequeña. Revisá los cambios antes y después de agregarlos al staging y registrá un commit descriptivo.
2. Publicá la rama y prepará un PR con una descripción y pasos de prueba. Incorporá una corrección posterior mediante otro commit.
3. En un repositorio de práctica, generá dos cambios incompatibles en una misma línea desde ramas distintas. Resolvé el conflicto y explicá por qué elegiste el resultado final.
4. Explicá qué diferencias existen entre un cambio local, un commit, un push y un PR, y entre `fetch`, `merge` y `rebase`.

## Conocimientos esperados

- Interpretar el estado del repositorio y revisar los cambios antes de commitear.
- Crear ramas y mantenerlas actualizadas sin perder cambios propios o ajenos.
- Comprender las diferencias entre merge y rebase y resolver conflictos básicos.
- Preparar PR claros y participar en la revisión de código.
- Reconocer cuándo consultar al equipo antes de realizar operaciones que alteren el historial compartido.
