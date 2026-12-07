# Tienda Austro

Catálogo de productos artesanales creado con Astro.

## Ejecutar en local

```sh
npm ci
npm run dev
```

## Crear la versión para publicar

```sh
npm run build
```

Astro genera el sitio estático en la carpeta `dist/`.

## Publicar en GitHub Pages

El workflow de `../.github/workflows/deploy.yml` compila el sitio y publica
`dist/` cuando se actualiza la rama `master`. El análisis PDF está en
`../docs/analisis-semana8.pdf`.

En GitHub, abre **Settings → Pages** y selecciona **GitHub Actions** en
**Build and deployment → Source**. El sitio estará disponible en:

<https://cajamarcatania528-spec.github.io/tiendaastro/>
