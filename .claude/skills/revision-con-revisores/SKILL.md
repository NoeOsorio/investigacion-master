---
name: revision-con-revisores
description: Compuerta obligatoria de revisión independiente para todo texto del trabajo de Noe (marco teórico, método, diagnóstico, instrumentos, cualquier sección) ANTES de que llegue a un borrador en Google Docs o en Essay Studio. Lanza revisores independientes en paralelo, cada uno con una sola lente (coherencia con las decisiones, fidelidad a las fuentes contra los PDF, escritura sin AI slop, formato APA 7 y UDLAP), junta los hallazgos, corrige y hace una segunda pasada. Úsala siempre que se vaya a escribir, actualizar o entregar texto en un borrador, cuando Noe pida «revísalo», «pásalo por revisores», «revisión con multiagentes», «revísame el marco» o «¿ya está para entregar?», y también cuando otra skill (como borrador-de-seccion) llegue al punto de publicar. Si el texto no pasó por aquí, no se publica.
---

# Revisión con revisores

Ningún texto llega a un borrador de Noe sin pasar por revisores independientes. Quien escribe no se califica a sí mismo: el 2026-12-04 la primera versión del marco teórico parecía lista y tres revisores encontraron una sección que posponía la teoría que la tarea pedía, datos que la fuente no decía y paráfrasis casi literales. Esta skill existe para que eso se detecte antes de que Noe lo vea.

## Cuándo se aplica

- Antes de escribir o reemplazar texto en un Google Doc de «Borradores por sección» o en Essay Studio.
- Antes de decirle a Noe que algo está listo para entregar.
- Cuando Noe lo pide sobre un texto suyo. En ese caso los revisores entregan hallazgos, y nada se reescribe sin que él lo apruebe.

No se aplica a notas de fuente, registros de `Avance/` ni mensajes del chat.

## Antes de lanzar a los revisores

- **Guarda el texto en un archivo** del scratchpad (`texto.txt`), tal como se va a publicar, con sus Referencias. Los revisores leen ese archivo, no tu resumen.
- **Junta el contexto que cada revisor necesita:** la tarea o consigna de la entrega, si la hay, y las rutas de `CLAUDE.md`, `Avance/` (registros recientes y `Pendientes.md`) y `Diario/`. No les des tus conclusiones ni las correcciones anteriores: los sesga.
- **Separa lo decidido de lo propuesto.** Antes de escribir los encargos, lee en `Avance/` qué aprobó Noe y qué sigue abierto, y pásaselo tal cual al revisor de coherencia. En la primera revisión del marco, un encargo dio por «sin aprobar» algo que Noe ya había aprobado en otra sesión; el revisor lo detectó leyendo `Avance/`.

## Las cuatro lentes

Lanza los cuatro revisores en un mismo mensaje, en segundo plano, con `subagent_type: general-purpose`. Cada uno tiene una sola lente y es de solo lectura: ninguno escribe en el repo, en Google Docs ni en Essay Studio. Los encargos completos, listos para copiar, están en `references/encargos.md`.

| Lente | Qué busca |
|---|---|
| Coherencia | Si cada sección sirve al problema principal y a la propuesta de intervención, si respeta lo decidido por Noe, y si falta algo que la tarea pide |
| Fidelidad | Si cada afirmación con cita la dice la fuente, con la página impresa correcta, sin exagerar alcance, muestra, país ni causalidad; paráfrasis pegadas al original; citas de cita |
| Escritura | Patrones de IA según `no-ai-slop` en modo detección y las reglas de redacción de Noe |
| Formato | APA 7 en español y guía de la UDLAP: citas en el texto, lista de referencias, cita de cita, cita textual con página |

Si el texto no tiene citas (por ejemplo, un instrumento), la lente de fidelidad revisa que cada reactivo salga de la teoría citada en el marco.

## Juntar y corregir

- **Quita los repetidos** entre revisores y **verifica tú los hallazgos de fidelidad** que cambien un dato, una cifra o una página, abriendo el PDF en esa página. Un revisor también se equivoca.
- **Separa lo que corriges tú de lo que decide Noe.** Corriges sin preguntar lo que es error claro: página equivocada, dato distorsionado, paráfrasis literal, término incorrecto, formato. Le preguntas a Noe lo que cambia el contenido o el alcance: quitar o agregar una sección, cambiar el constructo, usar una fuente nueva.
- **Corrige en el archivo**, no en el borrador publicado.

## Segunda pasada

Después de corregir, lanza un revisor más con dos lentes, fidelidad y escritura, sobre el texto corregido. Pídele que se concentre en lo que cambió y en las secciones nuevas. En la primera aplicación, esta segunda pasada encontró ocho problemas que la corrección había introducido o no había visto.

Si la segunda pasada encuentra problemas, corrígelos. Solo hace falta una tercera pasada si las correcciones cambiaron contenido, no solo redacción.

## Publicar y avisar

- Solo después de la segunda pasada se escribe en el borrador. Para publicar en Google Docs, sigue la skill `borrador-de-seccion`.
- Al avisar a Noe, di qué encontraron los revisores en términos de su contenido (no «el revisor 2 dijo»), qué corregiste, qué queda para que él decida, y si la última corrección se revisó o no. Si no volviste a pasar revisores después de los últimos cambios, dilo.
- Registra la revisión en el archivo del día en `Avance/`: qué lentes, qué cambió y qué quedó abierto.

## Reglas que no se negocian

- El que escribe nunca es el que revisa. Si escribiste el texto, no cuentas como revisor.
- Los revisores no reciben las correcciones anteriores ni tu opinión del texto.
- Nunca se publica un texto con un hallazgo de fidelidad abierto.
- Sin el carácter punto medio, ni en el texto ni en lo que digas a Noe; revisa también lo que escriban los revisores.
