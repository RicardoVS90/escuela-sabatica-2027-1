# Escuela Sabática · I trimestre 2027 — Grandes profecías apocalípticas

App web para estudiar la lección de Escuela Sabática de forma interactiva. Incluye las 13 lecciones completas (26 de diciembre de 2026 al 26 de marzo de 2027), con:

- **Versículos desplegables:** cada cita de domingo a viernes se abre en una ventana con la Reina-Valera 1960, que se cierra con la ×.
- **Mostrar resumen:** una ayuda en cada pregunta de estudio, de reflexión y para dialogar.
- **Espacio para escribir** en cada pregunta, y **renglones para completar** en los ejercicios de la revista.
- **Texto completo de la lección**, con subrayado en 4 colores.
- **Para memorizar**, con el botón «Practicar de memoria», que tapa el versículo en tres niveles.
- **Biblia completa** (RVR1960), con búsqueda, marcado en colores y versículos favoritos.
- **Barra superior:** A− / A+ para el tamaño de letra, y tema claro u oscuro.
- **Progreso por día**, copia de seguridad de las notas y funcionamiento sin conexión. Se puede instalar en el teléfono.

Desarrollado por **Ricardo Vera · Rickelisoft** — Lambaré, Paraguay — rickelisoft@gmail.com

## Publicar en GitHub Pages

En **R2-D2** (tu notebook), dentro de la carpeta descomprimida:

```bash
cd ~/Descargas/escuela-sabatica-2027-1
git init
git add .
git commit -m "Escuela Sabática I trimestre 2027: 13 lecciones"
gh repo create escuela-sabatica-2027-1 --public --source=. --push
gh api -X POST repos/RicardoVS90/escuela-sabatica-2027-1/pages -f "source[branch]=main" -f "source[path]=/"
```

En uno o dos minutos queda en: `https://ricardovs90.github.io/escuela-sabatica-2027-1/`

## Corregir algo o actualizar

1. Edita `data/L01.json` … `data/L13.json` (textos, resúmenes en el campo `"h"`).
2. **No cambies los `"id"`** de los bloques: las respuestas y los subrayados de los usuarios están ligados a ellos.
3. En `sw.js`, sube la versión: `es2027t1-v1` → `es2027t1-v2`.
4. En **R2-D2**:

```bash
git add .
git commit -m "Corrijo resumen de la lección 4"
git push
```

## Dónde se guardan las notas

En el navegador de cada persona (localStorage). Las respuestas, los subrayados y el progreso usan el prefijo `es2027t1:`. Los favoritos, las marcas de la Biblia, el tamaño de letra y el tema usan `esab:` y se comparten con las demás apps de Escuela Sabática publicadas en el mismo `github.io`. Desde **Notas → Copia de seguridad** cada usuario puede descargar y restaurar un archivo `.json`.

## Estructura

```
index.html              la app completa
manifest.webmanifest    datos para instalarla como app
sw.js                   funcionamiento sin conexión
data/catalogo.json      las 13 lecciones del trimestre
data/L01.json …         contenido y resúmenes de cada lección
data/bible.json         Reina-Valera 1960
img/                    portada e ilustraciones de cada lección
fonts/                  Source Serif 4 y Fira Sans (licencia OFL)
icons/                  íconos de la app
```

Texto bíblico: Reina-Valera 1960® © Sociedades Bíblicas en América Latina, 1960. Renovado © Sociedades Bíblicas Unidas, 1988. Utilizado con permiso.
