# s23ultra

Playground de experimentos. Se edita casi siempre desde el celular (Samsung
S23 Ultra), así que la prioridad es que todo funcione sin herramientas locales.

## Restricciones duras

- **Sin build step.** Nada de npm, bundlers, transpiladores ni frameworks que
  necesiten instalación. Si hace falta un `npm install` para ver el cambio, no
  va en este repo.
- **Sin recursos externos.** Ni CDNs, ni fuentes, ni imágenes remotas. Cada
  página se autocontiene: HTML, CSS y JS en el mismo archivo, imágenes como
  data URI.
- **Una página por experimento**, en `public/<nombre>.html`. Al agregar una,
  sumar su tarjeta en `public/index.html` apuntando a `/<nombre>`.

## Convenciones de las páginas

- Mobile primero: `<meta viewport>` con `viewport-fit=cover`, padding con
  `env(safe-area-inset-*)`, targets tocables de 44px o más.
- Claro y oscuro con `prefers-color-scheme`; los colores se definen como
  variables CSS en `:root` y se redefinen en el bloque dark.
- Stack de fuentes del sistema (`system-ui`), sin webfonts.
- El ancho de lectura se limita con `max-width` en `main`, no en `body`.

## Deploy

Vercel, estático y sin build. `vercel.json` fija `outputDirectory: public` y
`cleanUrls: true`, así `public/notas.html` se sirve en `/notas`. Push a la
rama y Vercel publica.

## Git

Rama de trabajo: `claude/rename-repo-gckeat`. No pushear a `main` sin permiso.
El contenido viejo de GeoTrack (dashboard de fiscalización de la MDA) se
eliminó en el commit 508c8c0; sigue recuperable desde de9c5e9 si alguna vez
se necesita.

## Nota sobre el nombre

El repo en GitHub todavía se llama `geotrack-mda`; el nombre nuevo es
`s23ultra` y el rename lo tiene que hacer el usuario desde Settings.
