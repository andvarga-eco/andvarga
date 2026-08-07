# Sitio personal — Andrés Vargas

Sitio de una sola página (HTML/CSS/JS sin dependencias de build) con biografía, enseñanza, publicaciones y proyectos.

## Estructura

```
.
├── index.html      # todo el sitio (contenido + estilos + script)
├── profile.jpg     # tu foto de perfil (agrégala tú, ver abajo)
└── README.md
```

## Editar en local

1. Abre la carpeta en VS Code.
2. Instala la extensión **Live Server** y haz clic derecho en `index.html` → *Open with Live Server* para ver los cambios en vivo mientras editas.
3. El contenido de cada sección (biografía, cursos, publicaciones, proyectos) está directamente en el HTML — búscalo por el `id` de la sección (`#bio`, `#ensenanza`, `#publicaciones`, `#proyectos`) y edita el texto ahí.

## Foto de perfil

El `index.html` actualmente apunta a una foto alojada en Google. Para usar una copia propia:

1. Guarda tu foto en esta carpeta como `profile.jpg` (cuadrada, mínimo 360×360px se ve bien).
2. En `index.html`, busca la etiqueta `<img ... alt="Foto de Andrés Vargas">` dentro de `.hero-photo` y cambia el `src` por `profile.jpg`.

## Publicar con GitHub Pages

```bash
git init
git add .
git commit -m "Sitio personal"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/TU-REPO.git
git push -u origin main
```

Luego en GitHub: **Settings → Pages → Source → main / (root) → Save**.
El sitio quedará publicado en `https://TU-USUARIO.github.io/TU-REPO/`.

## Dominio propio (opcional)

En **Settings → Pages → Custom domain**, agrega tu dominio y crea en tu proveedor de DNS:
- Un registro `CNAME` apuntando a `TU-USUARIO.github.io`, o
- Registros `A` apuntando a `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`.
