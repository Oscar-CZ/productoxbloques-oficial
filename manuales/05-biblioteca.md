# Biblioteca

La Biblioteca guarda documentos largos dentro del juego: leyes, manuales, contratos, reportes y libros. Se leen como libros de Minecraft, con portada e índice.

## Leer

- **/biblioteca** abre el catálogo. Clic en un libro para leerlo; Shift + clic para recibir un libro físico.
- **/doc leer <id> [tomo]** abre un documento. Los documentos largos se parten en tomos; en la portada están los botones para pasar de uno a otro.
- **/doc buscar <texto>** busca por título.
- **/doc info <id>** muestra el autor, la fecha y la fuente.
- **/doc libro <id>** te da un libro físico que siempre abre la versión más reciente.

En la segunda página está el **índice**: haz clic en una sección para ir directo a ella.

## Subir tus documentos

Minecraft no deja pegar textos largos, así que el documento vive en GitHub y la Biblioteca lo descarga de ahí.

1. Sube tu archivo a GitHub. Puede ser .md (Markdown), .tex (LaTeX) o .txt. Sirve un repositorio público o un gist secreto (gist.github.com).
2. Abre el archivo en GitHub y copia el enlace de la barra del navegador.
3. En el juego escribe **/doc importar <enlace> [id]**. El id es un nombre corto para encontrarlo después.

Tu documento queda **privado**. Si cambias el archivo en GitHub, usa **/doc actualizar <id>** para traer la versión nueva.

## Compartir y publicar

- **/doc compartir <id> <jugador>** deja leerlo a esa persona. **/doc quitar <id> <jugador>** se lo quita.
- **/doc publicar <id>** lo pone en la biblioteca pública. **/doc ocultar <id>** lo vuelve privado.
- **/doc mios** muestra tus documentos y los que te compartieron.

En la biblioteca pública solo pueden ir obras tuyas o de dominio público. Un libro comercial, aunque lo tengas, no se publica: compártelo solo con quien quieras.

## Firmar contratos

- **/doc firmar <id>** registra tu firma. Antes te muestra la versión exacta que vas a firmar.
- **/doc firmas <id>** muestra quién firmó.

Cada firma vale solo para la versión que firmaste. Si el autor cambia el texto, las firmas anteriores aparecen como de otra versión y hay que firmar de nuevo. Así nadie puede cambiar un contrato después de que lo firmaste.

## Borrar

**/doc borrar <id>** elimina tu documento y sus firmas. Pide confirmación y no se puede deshacer.
