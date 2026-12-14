# Julian World · ¡Super Julián Estudia!

Plataforma de estudio de Julián (1°–2° de primaria), publicada en Vercel en **estudiojulian.vercel.app** (proyecto `estudio_julian`).

## Estructura

```
src/                      ← carpeta raíz que publica Vercel (Root Directory = src)
├── index.html            ← portada con las 4 materias (pendiente de subir)
├── vercel.json           ← cleanUrls
├── math/  social_studies/  english/  literature/   ← materias del Periodo III (pendiente de subir)
└── zona_aventuras/       ← módulo nuevo
    ├── index.html        ← Música (piano, guitarra, acordeón, acordes, oído, ritmo),
    │                       Lectura (9 cuentos + cronómetro), Escritura, English, Copa de penaltis
    └── cuadernillo_escritura.pdf   ← 25 hojas para imprimir
```

## Pendiente

1. Subir el contenido original de `src/` (portada y carpetas de materias) desde el computador.
2. Agregar en `src/index.html` el botón hacia `zona_aventuras/`.
3. Conectar el proyecto `estudio_julian` de Vercel a este repositorio
   (Settings → Git → Connect Git Repository, rama `main`, Root Directory `src`).

Desde ese momento, cada `git push` a `main` publica el sitio automáticamente.

## Datos que guarda el navegador

Estrellas, diario, historial de lectura y configuración del acordeón se guardan en el navegador del dispositivo
(`zonaAventurasStars2`, `zonaDiario`, `zonaLecturaPPM`, `zonaAcordeon`).
