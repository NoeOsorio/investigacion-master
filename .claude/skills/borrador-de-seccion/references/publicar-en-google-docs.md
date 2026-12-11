# Publicar un borrador en Google Docs

Antes de tocar Google Docs, carga la skill `anthropic-skills:google-workspace` y lee su `references/docs.md`. Las cuentas y carpetas son las de osorionoe@gmail.com.

## Dónde está todo

| Qué | ID |
|---|---|
| Carpeta «Practicas de Campo I» | `14eVW3wTY13yhqNrihTTsaED96ke7x5nU` |
| Carpeta «Borradores por sección» | `1yB6NIBBydLa-DWAD-9Jr1U22K9lG_-cc` |
| Documento maestro (solo Noe, nunca escribir) | `199GjTM5qWseHm0qb-eyY_7h2NDukV1WseRq4ObcWDtY` |
| «Marco teórico, borrador 1» | `15_6qEoqQRHuGau_4apwHWvZxqYm_P0W-nOb38TsxOSI` |
| «Método y evaluación, borrador 1» | `1cUFzIiliNYGwsfvoJdseNj-vtXvLm4196AtuBgkBDsE` |
| «Avance completo, borrador 1» | `1FxJ2MwGpDMmAq2K5z1HijzRhdMiiUKxJLWCd2IcBbi8` |
| Ensayo en Essay Studio del marco teórico | `e1c46e3f-0064-4e11-8a45-ce01401c7e0d` |

Si aparece un borrador o un ensayo nuevo, agrégalo a esta tabla.

## Crear un borrador nuevo

- El maestro ya tiene texto de Noe: nunca lo copies. Copia un borrador que ya tenga los estilos APA (por ejemplo «Marco teórico, borrador 1») y vacía su cuerpo antes de escribir. Si el maestro estuviera vacío, también podrías copiarlo con Drive `copy_file` a la carpeta «Borradores por sección», con el nombre «<Sección>, borrador 1». La copia trae los estilos APA (Texto normal, Título, Encabezados 1 a 3 y Subtítulo), los márgenes y el número de página.
- Si el maestro ya tiene texto de Noe, no lo copies: crea el documento subiendo la plantilla vacía `assets/plantilla-apa.docx` de esta skill con Drive `create_file` (`contentMimeType` de Word, `base64Content`) en la misma carpeta. Al convertirse, conserva los estilos.

## Escribir el texto

Prepara las peticiones con un script a partir de un JSON con las secciones y las referencias. Así los índices no se calculan a mano. Los índices de Google Docs están en UTF-16.

- `deleteContentRange` del índice 1 al final del cuerpo menos 1, si el documento ya tiene texto.
- `insertText` en el índice 1 con todo el texto, un párrafo por línea.
- `updateTextStyle` con `italic: false` sobre todo el texto. No reinicies la negrita: los títulos la toman de su estilo, y una negrita en falso los dejaría sin ella.
- `updateParagraphStyle` por párrafo, con `namedStyleType`:
  - `HEADING_1`: el título de la sección y «Referencias» (este último con `pageBreakBefore: true`).
  - `HEADING_2`: cada apartado.
  - `NORMAL_TEXT`: los párrafos. El primero después de un título lleva `indentFirstLine` en 0; los demás, en 36 pt.
  - `SUBTITLE`: cada referencia, con `indentStart` en 36 y `indentFirstLine` en 0 (sangría francesa).
- `updateTextStyle` con `italic: true` en el nombre de la revista y el volumen de cada referencia.
- Manda todo en un solo `update_doc` con `writeControl.requiredRevisionId` tomado de un `read_doc` hecho justo antes.

## Tablas

- Escribe un marcador de una línea (`[[T1]]`) donde va cada tabla e inserta las tablas con `docs_index.py new-table --at <endIndex - 1 del marcador>`, de la última a la primera en una sola petición.
- Google no deja borrar el párrafo que queda justo antes de una tabla. Para quitar el marcador, borra desde el salto de línea del título de la tabla hasta el final del texto del marcador: el título se une al párrafo del marcador. Antes, pon `keepWithNext` en el párrafo del marcador.
- Formato APA: con `updateTableCellStyle`, todos los bordes en 0 y luego 1 pt arriba y abajo del encabezado y abajo de la última fila. Interlineado sencillo dentro de la tabla. Ajusta el ancho de las columnas con `updateTableColumnProperties`.

- Otra forma, sin marcador: escribe el título de la tabla y el párrafo que sigue (la nota o el texto) como un solo párrafo e inserta la tabla en el punto donde se unen. La tabla los separa y no queda ningún párrafo vacío.
- La tabla hereda la sangría del párrafo: las columnas deben sumar 420 pt como máximo para no salirse del margen.
- `pageBreakBefore` no se puede cambiar en un rango que incluya tablas.

## Comprobar

- Exporta con Drive `download_file_content` y `exportMimeType: application/pdf`.
- Convierte a imagen una página del cuerpo y la de Referencias (`pdftoppm -jpeg -r 50 -f N -l N`) y míralas: letra Times New Roman, doble espacio, títulos en negrita, sangrías y cursiva.
- Busca el carácter punto medio en el texto exportado (`pdftotext archivo.pdf - | grep -c $'\xc2\xb7'` debe dar 0).

## Essay Studio

- Lee el ensayo con `get_document` para tener la revisión y el tamaño del documento.
- Guarda una versión con `create_version`.
- Reemplaza todo con `edit_document`, operación `rich_replace`, desde 0 hasta el tamaño del documento, con encabezados de nivel 2 y párrafos; la cursiva de las referencias va como marca `italic`.
- Cierra con `finish_work`.
