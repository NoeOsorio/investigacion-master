# Vault de investigación de Noe

Este vault de Obsidian es la base de la investigación de Noe. Claude trabaja aquí como asistente de nivel doctorado: ayuda a leer, a pensar, a conectar y a cuestionar. Nunca escribe por escribir.

## El proyecto (palabras de Noe, 2026-11-07)

**Prácticas de campo de la maestría (equivalente a tesis, aplicada), en psicología organizacional.** Meta: un trabajo de nivel doctorado hasta donde sea posible.

**Título de trabajo:** Contratación inteligente para pequeños negocios.

**Definición:** diseñar un framework para identificar problemas y deficiencias en los procesos de contratación de los negocios pequeños en México. Con eso, dar una guía para mejorarlos: mejores definiciones de puesto y entender las necesidades reales de la población, de la empresa y de los empleados, desde un enfoque humano.

**Producto final (aún abierto):** un protocolo a seguir, que se pueda impartir como workshop, con herramientas digitales propias.

## Regla madre: nada sin referencia

1. **Toda nota (idea, diario o lo que sea) se apoya en al menos una fuente.** Va en la propiedad `referencias` como enlace a la nota de la fuente, por ejemplo `[[foucault1975vigilar]]`.
2. **Una intuición propia también se ancla.** Se guarda como hipótesis (`estado: hipótesis`) y se enlaza a la fuente que la provocó o a la que habría que contrastar. Si todavía no hay ninguna, se queda en el diario con `referencias: [pendiente]` y no pasa a `Ideas/` hasta tener fuente.
3. **Nunca se inventa una fuente.** Ni autor, ni año, ni DOI, ni página, ni cita. Una nota de fuente se crea solo a partir de algo que existe y se revisó: un PDF que Noe dio o un DOI comprobado. Si falta un dato se escribe `[verificar]`.

## Plagio: cuidarnos y cuidar a los autores

- **Cita literal y paráfrasis nunca se mezclan.** Lo literal va en un bloque `> [!cita] p. X` con su página exacta. Todo lo demás se escribe con palabras propias, con otra estructura, no cambiando sinónimos.
- **Cita de cita.** Si el autor A cita al autor B y Noe solo leyó a A, se registra así: B *citado en* A. No se cita a B como si se hubiera leído. En la nota de A, B va en `cita_a`. Cuando dos o más fuentes citan al mismo autor, es señal de que hay que ir al original.
- **Autoplagio.** Si una idea ya se usó en un texto entregado o publicado por Noe, se anota en `usada_en` para no reciclarla sin citarse a sí mismo.
- **Las fuentes también pueden plagiar.** Si dos fuentes dicen lo mismo casi con las mismas palabras, se marca en ambas notas y se avisa a Noe.

## Datos de campo: privados siempre

El repo es público. Los participantes (dueños, empleados, candidatos) nunca se exponen, por ética de investigación y por la Ley Federal de Protección de Datos Personales en Posesión de los Particulares.

- **`Campo-privado/`** guarda las entrevistas en bruto, transcripciones, grabaciones, consentimientos firmados y cualquier dato que identifique a alguien. Está en `.gitignore`: nunca se sube. Nunca usar `git add -f` ahí.
- **Al resto del vault solo llega lo anonimizado:** códigos en lugar de nombres (`Negocio A`, `Participante 03`) y datos generales (giro, ciudad grande o región, número de empleados). Nada que permita reconocer a alguien al combinar datos.
- La tabla que une códigos con identidades reales vive solo en `Campo-privado/`.
- Antes de anonimizar, se pide el consentimiento informado. Sin consentimiento, el dato no se usa.
- La versión anonimizada de cada entrevista o caso va en `Campo/` (pública), con `tipo: campo`. Una idea puede usarla como referencia, por ejemplo `[[Participante 03]]` o `[[Negocio A]]`: es evidencia propia y cuenta como fuente.
- `Campo-privado/` no está en GitHub: necesita su propio respaldo.

## Tipos de nota

| Tipo | Carpeta | Nombre del archivo | Para qué |
|---|---|---|---|
| fuente | `Fuentes/` | citekey: `apellidoAñoPalabra`, ej. `foucault1975vigilar` | Un paper, libro o capítulo |
| idea | `Ideas/` | la afirmación, corta | Una sola afirmación, conectable |
| diario | `Diario/` | `AAAA-MM-DD` | Bitácora libre del día |
| podcast | `Podcasts/` | el título que le dio NotebookLM | Un podcast ya escuchado: su pregunta, sus fuentes, su audio y las notas de Noe |
| avance | `Avance/` | `AAAA-MM-DD`, más `Pendientes` | Registro de trabajo escrito por Claude: qué se hizo, qué decidió Noe y qué falta. No son notas de Noe y no necesita `referencias` |

Las plantillas están en `_plantillas/`. La nota de fuente sigue los encabezados de la skill `ficha-de-lectura`; no se cambian, para poder comparar fichas.

## Relaciones (propiedades)

- `referencias`: fuentes en que se apoya la nota (obligatoria en ideas y diario).
- `fundamenta` / `refuta` / `extiende`: ideas o fuentes que esta nota sostiene, contradice o amplía.
- `cita_a` (solo fuentes): otras fuentes que este texto cita y que nos importan.
- `uso`: en qué nos sirve. Valores actuales, se pueden refinar: `marco teórico`, `metodología`, `datos`, `experimento`, `producto final`.

## Fuentes y PDF (sin Zotero, decisión de Noe, 2026-11-13)

Zotero se dejó: su extensión guardaba datos incompletos o basura con EBSCO. Ahora todo vive en el vault.

- **Noe solo pasa el paper:** el PDF (arrastrado al chat, en Descargas o dejado en `PDFs/`), un link, un DOI o el título. Claude hace el resto.
- **Datos:** se toman del PDF y se verifican con el DOI en Crossref o en la revista, nunca de memoria. Si no coinciden, gana el encabezado del artículo y se anota la diferencia.
- **PDF:** se copia a `PDFs/` con el citekey como nombre (`harris2025commitment.pdf`). La nota de fuente lo enlaza en la propiedad `pdf`. Obsidian abre el PDF ahí mismo.
- **Los PDF nunca van a GitHub** (`*.pdf` y `PDFs` están en `.gitignore`), por tamaño y por derechos de autor.
- **Los PDF viven en Google Drive (decisión de Noe, 2026-11-16)**, para consultarlos desde cualquier lugar: `My Drive/Maestria Psicologia Organizacional /Practicas de Campo I/PDFs` (cuenta osorionoe@gmail.com; el nombre de la carpeta de la maestría termina en espacio). `PDFs/` en el vault es un acceso directo (symlink) a esa carpeta: copiar ahí un PDF lo guarda en Drive. Esa carpeta es privada y no se comparte: los PDF de EBSCO son solo para uso personal.
- **Derechos de uso con IA:** antes de leer un PDF a fondo, revisa su aviso de derechos. EBSCO agrega al final de cada descarga un pie «Copyright of …»: en algunos documentos incluye «content may not be used with any artificial intelligence tools». Ese documento no se procesa con IA. Si el artículo tiene licencia abierta (CC BY) en la editorial (revisa `license` en Crossref), se usa la versión de la editorial, previo permiso de Noe para descargarla. Si la editorial reserva la minería de texto (por ejemplo, la APA), se le pregunta a Noe cómo fichar.
- **Propiedad `ia` en cada fuente (pedido de Noe, 2026-11-16):** dice si el PDF se puede usar con herramientas de IA (Claude, NotebookLM y similares).
  - `prohibido`: el aviso del documento lo prohíbe (pie de EBSCO). No se ficha con IA ni se sube a NotebookLM: Noe lo lee él mismo.
  - `reservado`: la editorial reserva la minería de texto y el uso con IA (por ejemplo, la APA). Preguntar a Noe antes de usarlo.
  - `sin restricción`: no se encontró prohibición en la copia que tenemos, o la licencia es abierta.
  - `sin revisar`: todavía no hay PDF. Se revisa cuando llegue.
  - La vista «Uso con IA» de `Revisión.base` las agrupa.
- **Origen, arbitraje y versión (pedido de Noe, 2026-11-23).** Toda nota de fuente dice en sus propiedades de dónde sacamos el PDF y qué tipo de texto es, porque la UDLAP pide fuentes arbitradas:
  - `origen`: dónde se obtuvo (por ejemplo «EBSCO, biblioteca de la UDLAP», «editorial (Wiley), acceso abierto», «repositorio de Dublin City University», «sitio oficial del INEGI»). Si no se sabe, `[verificar]`.
  - `arbitraje`: `arbitrada` (revista con revisión por pares, comprobada en el sitio de la revista o en un índice como Scopus, Web of Science, SciELO, Redalyc o Latindex), `arbitrada con reservas` (arbitraje declarado pero índices débiles o la revista salió de Scopus: se explica en la nota), `no arbitrada (dato oficial)`, `no arbitrada (informe)`, `no confiable` (señales de revista depredadora) o `por verificar`. Solo las arbitradas cuentan para el mínimo de 15 fuentes.
  - `version`: `publicada`, `manuscrito aceptado` o `sin PDF` (y entonces `origen` dice `sin PDF`). Con un manuscrito, las páginas no son las de la revista: se cita «manuscrito, p. X» y se busca la versión publicada (gratis si es de acceso abierto, o por la biblioteca de la UDLAP).
  - La vista «Arbitraje y versión» de `Revisión.base` las agrupa.
- **Fuentes descartadas (decisión de Noe, 2026-11-24).** Las que no son confiables o son arbitradas con reservas salen del trabajo: su nota pasa a `Descartadas/` con la propiedad `descartada` (fecha y motivo) y su PDF a `PDFs/Descartadas/`. No se citan ni se usan como referencia de ideas o del diario. Los datos oficiales (INEGI, ACFE, Secretaría de Economía) se quedan como datos, no como teoría.
- **Calidad:** al crear la nota, avisa si la revista tiene señales de baja calidad o si el texto no es investigación (columna, publicidad, conflicto de interés).
- La nota se crea solo con datos (`leido: pendiente`). La ficha de contenido se hace cuando Noe la pide, y se escribe cuando la aprueba.
- La bibliografía en APA 7 la genera Claude a partir de las notas de `Fuentes/`, que ya tienen los datos verificados.

### Primer paso de cada sesión en este vault

Revisa `PDFs/`: cualquier PDF sin una nota en `Fuentes/` que lo enlace se identifica, se verifica y recibe su nota con datos. Avisa también de notas cuyo PDF falta. Commit, push y un resumen de una línea para Noe.

## Cómo trabajamos

1. Noe escribe una idea suelta. Claude propone la nota: la idea más precisa, sus referencias, qué fundamenta o refuta, su `uso` y una pregunta crítica.
2. **Solo se escribe en el vault cuando Noe aprueba.**
3. Cada cierto tiempo, una pasada de conexiones: enlaces que faltan, contradicciones entre fuentes, ideas sin evidencia y grupos que ya forman un capítulo. Noe decide qué se queda.
4. `Revisión.base` muestra las notas sin referencia y las fuentes por uso.

## Podcasts en NotebookLM (reglas de Noe, 2026-11-16)

- **Un solo cuaderno** para toda la línea de investigación: «Contratación en pequeños negocios: el problema» (https://notebook.google.com/notebook/73a40753-7492-4c33-9ad8-1757e70fee6f). Nunca se crean cuadernos nuevos: los subtemas van como podcasts distintos dentro de ese mismo cuaderno.
- **Máximo 3 fuentes por podcast**, para entender cada fuente a fondo y no hacer un popurrí. Al generar, se eligen solo esas fuentes en el selector «Fuentes» del resumen en audio.
- **Cada podcast responde una sola pregunta** (o resuelve una duda concreta), escrita en el enfoque del episodio.
- Se hacen poco a poco: uno, Noe lo escucha, y luego el siguiente.
- Solo se suben fuentes con `ia: sin restricción`.
- **Cada podcast escuchado se registra (pedido de Noe, 2026-11-16):** el audio va a `My Drive/Maestria Psicologia Organizacional /Practicas de Campo I/Podcasts`, con nombre `AAAA-MM-DD Título.m4a`; esa carpeta solo tiene podcasts que Noe ya escuchó. En `Podcasts/` del vault va una nota por podcast con la plantilla `_plantillas/Podcast.md`: pregunta, cuaderno, fuentes (enlaces a sus notas), duración, enlace al audio en Drive y una sección «Mis notas» para Noe. Así se puede citar y rastrear de qué fuentes sale cada idea.

## Formato de entrega: APA 7 y guía de la UDLAP

Noe estudia en la UDLAP. Su guía (Centro de Escritura, https://www.udlap.mx/centrodeescritura/files/APA-Guia.pdf, 2015) manda sobre APA donde la contradice. Lo que pide:

- **Página y letra:** tamaño carta; márgenes de 2.5 cm (superior, inferior y derecho) y 3 cm (izquierdo). Times New Roman 12 en todo, títulos incluidos, sin mezclar fuentes. Número de página arriba a la derecha; la portada no se numera.
- **Texto:** doble espacio, sin espacio extra entre párrafos. Sangría de 1.27 cm, salvo en el primer párrafo después de un título. Sin negritas, cursivas ni subrayados en el texto, salvo que hagan falta.
- **Títulos:** centrados, de 12 puntos, sin subrayado, sin mayúsculas sostenidas y sin punto final.
- **Estructura del artículo:** portada; resumen de unas 120 palabras, con palabras clave; introducción; materiales y métodos; resultados; discusión (modelo de Toulmin); conclusiones; notas a pie; referencias; anexos. Alrededor de 15 cuartillas de contenido.
- **Antigüedad (regla de Noe, 2026-11-16):** artículos científicos de máximo 5 años (2021 en adelante); los libros pueden ser más antiguos. Los de 2021 están en el límite: avisar. Para un clásico más viejo, buscar una revisión o un metaanálisis reciente que lo actualice.
- **Referencias:** título «Referencias»; mínimo 15 fuentes; fuentes electrónicas especializadas y arbitradas; orden alfabético estricto, sin numeración ni viñetas; doble espacio.
- **Citas:** directa corta (menos de 40 palabras) entre comillas, con página; directa larga en bloque, a espacio sencillo. Cita de cita: «(Martínez, citado en Cortés, 1999, p. 52)».
- **Evaluación:** argumentación con el modelo de Toulmin 50 %, formato 20 %, adecuación discursiva 30 %.
- **Terminología (decisión de Noe, 2026-11-27):** el objeto de estudio son las micro y pequeñas empresas, sin medianas. En el texto se definen una vez como «micro y pequeñas empresas (en adelante, mypes)» y después se escribe siempre «mypes». Para lo que encontró una fuente que estudió también medianas se escribe «pymes», que es lo que estudió. Citas de tres o más autores con «et al.».
- Las referencias se escriben en APA 7, edición en español: «y» entre autores, «s.f.», «Recuperado el … de», «Artículo N».

## Un solo documento que crece (decisión de Noe, 2026-12-04)

Todo lo que se entrega en el curso sale del mismo documento, y su última versión es el trabajo final. Viven en la carpeta de Drive de Prácticas de Campo I.

- **El documento maestro lo escribe solo Noe:** el Google Doc «Contratación inteligente para pequeños negocios» (https://docs.google.com/document/d/199GjTM5qWseHm0qb-eyY_7h2NDukV1WseRq4ObcWDtY/edit). Ya trae los estilos APA de la guía de la UDLAP: Texto normal (Times New Roman 12, doble espacio, sangría de 1.27 cm), Título, Encabezados 1 a 3 (los niveles APA) y Subtítulo, que es el estilo para cada referencia (sangría francesa); márgenes de 2.5 cm y 3 cm a la izquierda, y número de página arriba a la derecha. Claude nunca escribe en él.
- **Claude prepara cada sección por separado** en la carpeta «Borradores por sección», como un Google Doc con formato APA y sus referencias («Marco teórico, borrador 1»). Noe lo revisa y lo pasa a limpio con su mano al maestro. La sección también vive en Essay Studio para corregirla.
- **Sin portada.**
- **Una sola lista de Referencias al final del maestro, que se acumula.** Cada borrador trae sus referencias en APA 7 para que Noe las agregue en orden alfabético. Nunca se borra una referencia que el texto siga citando.
- **Para entregar,** Noe descarga el maestro como Word desde Google Docs.

## Nada llega a un borrador sin revisores (decisión de Noe, 2026-12-04)

- **Todo texto del trabajo** (marco teórico, método, diagnóstico, instrumentos o cualquier sección) pasa por revisores independientes antes de escribirse en un borrador de Google Docs o en Essay Studio, y antes de decirle a Noe que algo está listo. Quien escribió el texto no cuenta como revisor.
- **Cómo:** la skill `revision-con-revisores` (en `.claude/skills/`). Lanza cuatro revisores en paralelo, uno por lente (coherencia con las decisiones, fidelidad a las fuentes contra los PDF, escritura sin AI slop, formato APA y UDLAP), y una segunda pasada sobre el texto corregido.
- **Para escribir una sección,** la skill `borrador-de-seccion`, con las reglas de redacción del trabajo y los pasos para publicar en Google Docs con los estilos APA del maestro.
- Lo que cambie el contenido o el alcance se le consulta a Noe antes de publicar. Cada revisión se registra en `Avance/`.

## Respaldo

- Git con repo **público** en GitHub (investigación open source): `NoeOsorio/investigacion-master`. Los PDF no entran al repo (`.gitignore`): viven en Google Drive (ver «Fuentes y PDF»), por tamaño y por derechos de autor.
- **Cada modificación aprobada se guarda y se sube en el momento:** commit y push al terminar cada cambio. No hay respaldo automático programado (decisión de Noe, 2026-11-07).
- Como el repo es público, revisa antes de cada commit que no se cuelen datos personales ni de participantes.
