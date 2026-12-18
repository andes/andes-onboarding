# ANDES | Onboarding

Portal de incorporación y capacitación técnica para integrantes del equipo de desarrollo de [ANDES](https://github.com/andes). La documentación se escribe en Markdown y se publica con MkDocs y Material for MkDocs.

## Índice

- [Organización](#organización)
- [Requisitos e instalación](#requisitos-e-instalación)
- [Ejecución y validación local](#ejecución-y-validación-local)
- [Cómo contribuir](#cómo-contribuir)
- [Validación y publicación](#validación-y-publicación)
- [Recursos externos del sitio](#recursos-externos-del-sitio)

## Organización

Las páginas del portal viven en `docs/`. Cada carpeta numerada representa una etapa; cada capítulo tiene su propio archivo Markdown. `mkdocs.yml` define el orden y los títulos de navegación. La página `docs/recursos/versiones.md` separa las versiones confirmadas de las pendientes de verificar. Esta primera iteración contiene introducciones y marcadores, no tutoriales completos.

## Requisitos e instalación

- [uv](https://docs.astral.sh/uv/) (método recomendado) o Python 3.11 con `venv` y `pip`.
- Acceso a PyPI para instalar las versiones fijadas en `requirements.txt`.

Desde la raíz del repositorio, preparar el entorno con uv:

```bash
uv python install 3.11
uv venv --python 3.11
uv pip install -r requirements.txt
```

El archivo `.python-version` indica la versión de Python del portal. `requirements.txt` sigue siendo la fuente de dependencias. No se necesitan Node.js, Angular ni MongoDB para ejecutar el portal. Sus versiones de capacitación se documentan por separado en [Versiones de referencia](docs/recursos/versiones.md).

Como alternativa, crear un entorno con Python, venv y pip:

```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

En Debian/Ubuntu, si la alternativa tradicional no dispone de Python 3.11 o `venv` informa que falta `ensurepip`, un administrador del sistema debe instalar `python3.11` y `python3.11-venv` (por ejemplo, `sudo apt install python3.11 python3.11-venv`, si esos paquetes están en los repositorios configurados). No se requiere instalar paquetes Python globalmente.

## Ejecución y validación local

Con uv:

```bash
uv run --no-project mkdocs build --strict
uv run --no-project mkdocs serve
```

Como alternativa, con el entorno tradicional activado:

```bash
python -m mkdocs build --strict
python -m mkdocs serve
```

Abrir <http://127.0.0.1:8000/andes-onboarding/>. La URL local incluye el subdirectorio configurado para GitHub Pages. La compilación estricta comprueba configuración, navegación y enlaces internos.

La salida se genera en `site/` y no se versiona.

## Cómo contribuir

Agregar un archivo `.md` corto en la etapa correspondiente, incorporarlo a `nav` en `mkdocs.yml` y enlazar otras páginas con rutas relativas. Mantener instrucciones verificables, lenguaje accesible y ejemplos sin datos sensibles. Proponer cambios mediante Pull Requests. No introducir plazos de capacitación; el avance depende de objetivos cumplidos.

## Validación y publicación

El workflow `.github/workflows/docs.yml` ejecuta `mkdocs build --strict` en Pull Requests, en cambios integrados a `main` y manualmente. Solo los eventos `push` a `main` y la ejecución manual desde esa rama publican el artefacto generado mediante GitHub Pages. Los Pull Requests no despliegan.

Para habilitar la publicación, una persona con permisos de administración debe abrir **Settings → Pages → Build and deployment → Source** en `andes/andes-onboarding` y elegir **GitHub Actions**. No hace falta una rama con archivos generados. La URL prevista es <https://andes.github.io/andes-onboarding/>.

## Recursos externos del sitio

El tema, los iconos, la búsqueda y los scripts principales de Material se empaquetan con las dependencias de Python y se sirven desde el propio sitio. `font: false` usa fuentes del sistema y evita solicitudes a Google Fonts. No se agregan CSS, JavaScript, analítica ni CDN propios.

Material carga Mermaid desde un CDN cuando una página contiene un bloque `mermaid`; por eso los diagramas requieren conexión del navegador a ese recurso. El resto de las páginas no depende de Mermaid. Los enlaces a GitHub y al tutorial externo Tour of Heroes solo se solicitan cuando el lector los abre. Si el portal debe funcionar sin conexión, habrá que empaquetar Mermaid localmente en una iteración posterior.
