# s23ultra

Playground de experimentos, editado casi siempre desde el celular.

## Cómo está armado

Sitio estático sin build ni dependencias: todo lo que está en `public/` se
publica tal cual en Vercel al pushear.

```
public/
  index.html    hub con las tarjetas de cada experimento
  <nombre>.html un experimento por página
vercel.json     outputDirectory + cleanUrls
```

## Agregar algo nuevo

1. Creá `public/<nombre>.html` (HTML, CSS y JS en el mismo archivo).
2. Sumá una tarjeta en `public/index.html` apuntando a `/<nombre>`.

`cleanUrls` sirve las páginas sin la extensión: `public/notas.html` → `/notas`.

## Reglas de la casa

- Nada de build step ni `npm install`: un archivo que abre en el navegador y listo.
- Sin CDNs ni recursos externos; todo autocontenido en la página.
- Mobile primero: viewport, safe-area y targets de 44px para arriba.
- Claro y oscuro vía `prefers-color-scheme`.
