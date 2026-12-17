# oriol-colomer, para Claude

La web de Oriol Colomer Delgado, hecha por meowrhino con la receta del estudio
([meowrhino/JAMstack](https://github.com/meowrhino/JAMstack)). Se habla en
castellano. Cómo está hecha: [README.md](README.md); lo que edita Oriol:
[GUIA.md](GUIA.md).

## Si el build falla (la web no se ha publicado)

Cuando falla, la web se queda como estaba. Para arreglarlo:

1. **El error**, en uno de estos sitios:
   - En las dos copias (la nuestra, `meowrhino/oriol-colomer`, y la de Oriol),
     la Action abre un issue con la etiqueta `build` y el mensaje dentro:
     `gh issue list --label build` y `gh issue view <n>` (en la suya, con
     `-R ics-de/web`). El registro entero: `gh run list -L 3` y
     `gh run view <id> --log-failed`.
2. **Reprodúcelo aquí**: `npm ci && node build/build.mjs`. Es el mismo build que
   en la nube y dice lo mismo: cada línea con ✗ trae el fichero y qué pasa.
3. **Arréglalo donde dice**, casi siempre en `data/*.json` o en
   `projects/<slug>/project.json`:
   - "no es un JSON valido (linea 12…)": una coma de más o de menos, o unas
     comillas sin cerrar, cerca de esa línea.
   - "no es un campo de aquí", "falta…", "no tiene la forma que toca": lo dice
     el esquema (`schema/<tipo>.json`); el mensaje lleva cómo va el campo.
   - "no hay ningun 3.webp … en projects/<slug>/img/": una foto de `photos`
     que no está en `img/`. Pregunta si falta subirla; si no, quítala de
     `photos` y dilo.
   - "la lista … dice …, pero no hay ninguna carpeta": el slug de
     `data/site.json` → `lists` y el nombre de la carpeta no son iguales.
4. **Comprueba**: `node build/build.mjs` sin ✗ (los ⚠ no paran nada).

No cambies el build, las plantillas ni el esquema para que pase: si el dato
está bien y el build se queja, es un fallo del build, y hay que decírselo a
manu. No borres fotos ni proyectos.

Commit y push solo cuando te lo pidan: mensaje en castellano diciendo qué se
arregla. Cuando el build vuelve a pasar, la Action cierra el issue sola.

## Lo que nuestra copia tiene distinto de la de Oriol

Las dos copias son iguales salvo `CLAUDE.md`, `TRASPASO.md` y el `README.md`
(el suyo es otro), que son solo nuestros. Para ponerlas al día («Al día con la
copia de Oriol»): sus `projects/` y `data/` mandan (es donde edita él); el
código (`build/`, `css/`, `js/`, `schema/`) lo cambiamos aquí y se lo pasamos.
