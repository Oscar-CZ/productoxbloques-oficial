# Tutorial: la Biblioteca

La Biblioteca guarda documentos largos dentro del juego (leyes, manuales, contratos, libros) y los muestra como libros de Minecraft, con portada e índice.

## Lección 1 · Leer las leyes y las guías

**1. Abre el catálogo:** `/biblioteca` — clic en un documento para leerlo.

**2. Dentro del libro:**

- **Página 1:** portada.
- **Página 2:** **índice**. Clic en una sección para ir directo.
- **Al final:** botones **Firmar** (solo contratos) y **Ver la fuente** (abre el original en GitHub).

Si es muy largo, se parte en **tomos**; en la portada hay botones para pasar de uno a otro.

**3. Llévate un libro físico:** **Shift + clic** en el catálogo, o `/doc libro codigo-penal`. Siempre abre la **versión más reciente**, aunque la ley se reforme.

**4. Sin el menú:**

```
/doc buscar penal
/doc leer codigo-penal
/doc info codigo-penal
```

## Lección 2 · Subir tu propio documento

Minecraft no deja pegar textos largos, así que tu documento vive en GitHub y la Biblioteca lo descarga. Ejemplo: el reglamento de tu panadería.

**1. Escríbelo en GitHub:**

1. Entra a **gist.github.com**.
2. Nómbralo terminando en `.md`, por ejemplo `reglamento-panaderia.md`.
3. Escribe. Con Markdown puedes poner títulos (`# Título`), **negritas** y listas.
4. Guárdalo con **Create secret gist** y copia el enlace.

*También sirven .tex (LaTeX), .txt y repositorios públicos.*

**2. Impórtalo** con un id corto al final:

```
/doc importar https://gist.github.com/tu-usuario/abc123 reglamento
```

**Qué debes ver:** "Descargando..." y luego el aviso de que se importó.

**3. Léelo:** `/doc leer reglamento`

**4. ¿Lo cambiaste en GitHub?** `/doc actualizar reglamento`

**5. Quién lo ve** (al importarlo queda **privado**):

- Compartir: `/doc compartir reglamento Beto` · Quitar: `/doc quitar reglamento Beto`
- Hacerlo público: `/doc publicar reglamento` · Volverlo privado: `/doc ocultar reglamento`
- Tus documentos: `/doc mios`

> **Ojo:** En la biblioteca pública solo van obras tuyas o de dominio público.

## Lección 3 · Un contrato firmado entre dos jugadores

Ejemplo: le rentas tu local a Beto por 20 Pr a la semana.

**1. Escribe el contrato** en un gist: partes, qué se acuerda, cuánto se paga y hasta cuándo.

**2. Impórtalo y compártelo:**

```
/doc importar <enlace del gist> renta-local
/doc compartir renta-local Beto
```

**3. Cada uno firma:** `/doc firmar renta-local`

Te muestra **la versión exacta** que vas a firmar, con **[Leer antes]** y **[Firmar]**.

**Qué debes ver:** "Firmaste … (versión …)". Al autor le llega un aviso.

**4. Quién firmó:** `/doc firmas renta-local`

**¿Y si cambian el texto después?** Cada firma vale solo para la versión firmada. Si el autor lo modifica, las firmas viejas aparecen como de **otra versión** y hay que firmar de nuevo.

> **Consejo:** El contrato firmado es prueba ante el Tribunal: `/demanda Beto no pagó la renta` y `/prueba <expediente> Contrato doc:renta-local`.

## Errores comunes

- **"No pude leer ese documento"** → el enlace no es de GitHub o el archivo no es .md, .tex ni .txt
- **"Ya tienes un documento con el id…"** → `/doc actualizar <id>` o elige otro id
- **"Ya tienes 15 documentos"** → borra alguno: `/doc borrar <id>` (no se puede deshacer)
- **"Ese documento es privado"** → el autor tiene que compartírtelo
- **Cambié el gist y sigue igual** → falta `/doc actualizar <id>`
- **Mi firma dice "otra versión"** → el texto cambió: léelo y firma de nuevo
- **Las imágenes salen como "[imagen]"** → usa **Ver la fuente** al final del libro

## Chuleta

`/biblioteca` · `/doc leer <id> [tomo]` · `/doc buscar <texto>` · `/doc info <id>` · `/doc libro <id>`

`/doc importar <enlace> [id]` · `/doc actualizar <id>` · `/doc compartir|quitar <id> <jugador>`

`/doc publicar|ocultar <id>` · `/doc mios` · `/doc firmar <id>` · `/doc firmas <id>` · `/doc borrar <id>`
