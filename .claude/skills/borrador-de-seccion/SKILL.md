---
name: borrador-de-seccion
description: Escribe o corrige una sección del trabajo de Noe (marco teórico, método, diagnóstico, evaluación, instrumentos, antecedentes o cualquier parte del documento que se entrega) con las reglas del vault, la pasa por la skill revision-con-revisores y solo entonces la publica como borrador en Google Docs, con los estilos APA del documento maestro, y en Essay Studio. Úsala siempre que Noe pida redactar, armar, corregir, actualizar o «pasar a borrador» una sección, «haz el método», «escribe el marco», «aplica las correcciones», «súbelo al borrador», o cuando una entrega del curso necesite texto nuevo. No escribe nunca en el documento maestro, que es solo de Noe.
---

# Borrador de sección

Noe arma su trabajo final en un documento maestro que solo él escribe. Claude prepara cada sección aparte, como borrador, para que él la revise y la pase a limpio con su mano. Esta skill dice cómo escribir ese borrador para que sea fiel a las fuentes, suene a persona y llegue con el formato correcto.

## Antes de escribir

- **Lee el estado del proyecto:** `CLAUDE.md` (sobre todo «Un solo documento que crece», «Formato de entrega» y las reglas de plagio), los registros recientes de `Avance/`, `Avance/Pendientes.md` y el diario reciente. Ahí está qué decidió Noe (problema principal, constructo, alcance) y qué sigue abierto. Si algo que la sección necesita no está decidido, pregúntalo antes de escribir.
- **Lee la consigna de la entrega**, si la hay. La sección responde a lo que pide la tarea, no a lo que sería interesante.
- **Lee las fuentes en el PDF, no en el resumen.** Cada dato, cifra, definición y página sale de una página que leíste. Si una fuente tiene `ia: prohibido` o `ia: reservado`, no la uses con IA: díselo a Noe.

## Cómo escribir

Las reglas completas están en `references/reglas-de-redaccion.md`. Lo esencial:

- Registro impersonal y académico, en español de México, con palabras simples.
- «Micro y pequeñas empresas (en adelante, mypes)» se define una vez; después, siempre «mypes». «Pyme» solo cuando la fuente estudió también medianas.
- Paráfrasis de verdad, con otra estructura. Si la frase del autor es la idea (una definición), va como cita textual entre comillas, con página y «(traducción propia)» si la traduces.
- Cita de cita cuando no leíste el original: «Kotey y Slade (citados en Van Lancker et al., 2022, p. 24)».
- Nada de remates con frase profunda, síntesis que repiten, «no es X, sino Y», ni el carácter punto medio.
- Cada sección empieza por lo que aporta y termina en su último dato o implicación concreta.

Escribe el texto completo, con sus Referencias en APA 7, en un archivo del scratchpad. Todavía no en Google Docs.

## La compuerta

Antes de publicar, el texto pasa por la skill `revision-con-revisores`. Sin excepción, aunque el cambio parezca pequeño: el 2026-12-04, una corrección «menor» de un párrafo dejó a un autor diciendo algo que su estudio no midió.

Lo que cambie el contenido o el alcance (quitar una sección, sumar una fuente, cambiar el constructo) se le consulta a Noe antes de publicar.

## Publicar

Los pasos detallados, con las peticiones a la API, están en `references/publicar-en-google-docs.md`. En resumen:

- **Un borrador nuevo** se crea copiando el documento maestro vacío a la carpeta «Borradores por sección» (Drive `copy_file`). Así hereda los estilos APA. Antes de copiar, comprueba que el maestro siga vacío: si Noe ya escribió en él, crea el borrador desde la plantilla de `references/publicar-en-google-docs.md`.
- **Un borrador existente** se actualiza en el mismo archivo, para que el enlace no cambie: lee el documento, borra el cuerpo e inserta el texto corregido, todo en una sola petición protegida con `requiredRevisionId`.
- **Estilos:** «Encabezado 1» para el título de la sección y para «Referencias», «Encabezado 2» para los apartados, «Texto normal» para los párrafos y «Subtítulo» para cada referencia. Pon la cursiva de revista y volumen. Quita la sangría del primer párrafo después de cada título. Pon un salto de página antes de «Referencias».
- **Comprueba el resultado:** exporta a PDF, mira al menos una página del cuerpo y la de Referencias, y busca el carácter punto medio en el texto exportado.
- **Essay Studio:** guarda una versión (`create_version`) y reemplaza el contenido del ensayo de esa sección con el mismo texto.

## Registrar y avisar

- Agrega lo hecho al archivo del día en `Avance/` (qué se escribió, qué encontraron los revisores, qué decidió Noe y qué queda abierto) y actualiza `Avance/Pendientes.md`. Haz commit y push.
- A Noe dale: el enlace al borrador, qué cambió, qué encontraron los revisores, qué tiene que decidir él y si la última corrección se volvió a revisar.

## Lo que nunca se hace

- Escribir en el documento maestro «Contratación inteligente para pequeños negocios». Es de Noe.
- Publicar un borrador que no pasó por `revision-con-revisores`.
- Borrar un borrador anterior: se le cambia el nombre y Noe decide si lo borra.
- Poner portada.
