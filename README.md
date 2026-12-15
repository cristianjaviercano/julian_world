# Julian World

Zona de estudio completa de Julián. Este repositorio está conectado al proyecto `estudio_julian` de Vercel:
cada `git push` a `main` publica el sitio en **https://estudiojulian.vercel.app**.

## Estructura

```
(raíz del repositorio)        ← Vercel publica la raíz tal cual
├── index.html               ← inicio de Julian World (tarjetas hacia cada sección)
├── vercel.json              ← cleanUrls
├── colegio/index.html       ← Colegio · Periodo III: Matemáticas, Sociales, English (Units 6–7) y Lenguaje,
│                              con las lecciones de las guías y juegos para cada tema
└── zona_aventuras/
    ├── index.html           ← Música (piano, guitarra, acordeón, acordes, oído, ritmo), Lectura (9 cuentos + cronómetro),
    │                          Escritura, English con canciones, Sistema Solar y Copa de penaltis
    └── cuadernillo_escritura.pdf   ← 27 hojas para imprimir
```

## Instalar como aplicación

El sitio es una app web instalable (PWA): `manifest.webmanifest`, `icons/` y `sw.js` (funciona sin internet después de la primera visita).
Al cambiar archivos grandes, sube la versión `CACHE` en `sw.js`.

## Pendiente

- Subir a `colegio/recursos/` las evaluaciones imprimibles y PDF originales del Periodo III
  (están en `~/Documents/estudio_julian` del computador y en el despliegue anterior de Vercel).

## Datos que guarda el navegador

Estrellas, diario, historial de lectura, planetas visitados y configuración del acordeón se guardan en el navegador
del dispositivo (`zonaAventurasStars2`, `colegioStars`, `zonaDiario`, `zonaLecturaPPM`, `zonaPlanetas`, `zonaAcordeon`).

Datos del Sistema Solar: NASA Science, https://science.nasa.gov/solar-system/
