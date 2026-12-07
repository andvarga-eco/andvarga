# Sitio personal de Andrés Vargas (Quarto)

## Estructura

| Archivo | Qué es |
|---|---|
| `index.qmd` | Inicio: foto, biografía, intereses, formación y enlaces |
| `en.qmd` | Versión en inglés del inicio |
| `investigacion.qmd` | Artículos, documentos de trabajo y libros |
| `docencia.qmd` | Cursos |
| `proyectos.qmd` | Proyectos de investigación y consultoría |
| `data/*.yml` | **Aquí se edita el contenido**: publicaciones, cursos y proyectos |
| `_ejs/*.ejs` | Plantillas que convierten los YAML en listas |
| `html/cielo.scss` | Tema (colores, tipografías). `html/noche.scss` = modo oscuro |
| `.github/workflows/publish.yml` | Publicación automática en GitHub Pages |

Para agregar una publicación, copia un bloque en `data/articulos.yml`. El contador y el orden por año se calculan solos.

## Ver el sitio en tu computador

1. Instala Quarto: https://quarto.org/docs/get-started/
2. En esta carpeta: `quarto preview`

## Publicar con GitHub Pages

Tu carpeta `website_personal` ya es el repositorio `andvarga-eco/andvarga`, así que el sitio nuevo vive en su subcarpeta `sitio-quarto/`.

1. Mueve `sitio-quarto/mover-a-.github-workflows/publish.yml` a `website_personal/.github/workflows/publish.yml`
   (en la **raíz** del repositorio; crea esas carpetas) y borra la carpeta `mover-a-.github-workflows`.
2. Haz commit y push a `main` (la carpeta `_site/` no se sube; está en `.gitignore`).
3. En GitHub: **Settings → Pages → Build and deployment → Source: GitHub Actions**.
   Ojo: desde ese momento se publica el sitio Quarto en lugar del `index.html` actual.
4. Cada push a `main` renderiza y publica. El sitio queda en https://andvarga-eco.github.io/andvarga/
   (si cambias el nombre del repositorio, actualiza `site-url` en `_quarto.yml`).

## Pendientes y supuestos

- El sitio anterior decía 24 artículos, pero la lista tenía 22. Ahora el número se cuenta automáticamente (22).
- DOIs: los de ERL 2025, JEPM 2017 y Environmental Values 2017 se extrajeron de los enlaces originales.
  Faltan DOI (o enlace) para: Fuentes et al. 2024, Vargas et al. 2024 (EARN), De la Cruz et al. 2022,
  Rivillas-Ospina et al. 2020, Pérez & Vargas 2018, Vargas & Roldán 2018, Vargas & Diaz 2017,
  Vargas et al. 2016 (Ecol. Econ.), y los artículos de 2015 y anteriores.
- Formación sin años, como en el sitio original.
- Investigación, docencia y proyectos solo están en español.
