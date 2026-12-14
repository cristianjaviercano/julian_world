# Julian World · ¡Super Julián Estudia!

Plataforma de estudio de Julián. Este repositorio se publica solo en Vercel (proyecto `julian-world`) con cada `git push` a `main`.

Mientras los archivos originales de "¡Super Julián Estudia!" no estén en el repositorio, `src/vercel.json` los toma
del sitio anterior (**estudiojulian.vercel.app**) mediante *rewrites*: `/estudio/` muestra su portada y `/math`, `/english`,
`/literature` y `/social_studies` sus materias.

## Estructura

```
src/                      ← carpeta raíz que publica Vercel (Root Directory = src)
├── index.html            ← inicio de Julian World (tarjetas hacia cada sección)
├── vercel.json           ← cleanUrls + rewrites al sitio anterior
├── math/  social_studies/  english/  literature/   ← materias del Periodo III (pendiente de subir)
└── zona_aventuras/       ← módulo nuevo
    ├── index.html        ← Música (piano, guitarra, acordeón, acordes, oído, ritmo),
    │                       Lectura (9 cuentos + cronómetro), Escritura, English,
    │                       Sistema Solar (explorar, tamaños, Ordena, ¿Quién soy?, Misión cohete),
    │                       Copa de penaltis
    └── cuadernillo_escritura.pdf   ← 27 hojas para imprimir
```

## Pendiente

1. Subir el contenido original de "¡Super Julián Estudia!" a `src/estudio/` (portada y carpetas de materias).
2. Quitar de `src/vercel.json` los rewrites hacia estudiojulian.vercel.app.

## Datos que guarda el navegador

Estrellas, diario, historial de lectura, planetas visitados y configuración del acordeón se guardan en el navegador del dispositivo
(`zonaAventurasStars2`, `zonaDiario`, `zonaLecturaPPM`, `zonaPlanetas`, `zonaAcordeon`).

Datos del Sistema Solar: NASA Science, https://science.nasa.gov/solar-system/
