# Manual de administración: PxB Biblioteca

PxB Biblioteca pone documentos largos dentro del juego. Los oficiales salen de este repositorio; los de los jugadores, de sus propios archivos en GitHub.

## Quién administra

- Quien esté en `bibliotecarios` de `plugins/PxBBiblioteca/config.yml`.
- Quien tenga el permiso `pxbbiblioteca.bibliotecario` dado a propósito.
- La consola.

Ser op no basta.

## Documentos oficiales desde este repositorio

Al encender el servidor (y con `/doc oficial sincronizar`), el plugin baja las carpetas configuradas:

| Carpeta | Cómo aparece |
|---|---|
| `leyes/` | Oficial (libro dorado, "Documento oficial") |
| `manuales/` | Oficial |
| `biblioteca/` | Pública (obras de dominio público o propias) |

Reglas de la sincronización:

- Solo toma `.tex`, `.md` y `.txt`. Ignora los `README`.
- Un `.tex` sin `\begin{document}` es una pieza de otro (como `tabla-filas.tex`) y no se publica solo; se incluye en el documento que lo llama con `\input`.
- El id sale del nombre del archivo sin el número inicial: `03-ley-comercio-moneda.tex` → `ley-comercio-moneda`.
- El título sale de `\Ley{...}{Título corto}`, de `\title{}`, de `\TituloCorto` o del primer `# ` en Markdown.
- Si un archivo se borra del repositorio, su documento se retira del juego.

**Para publicar o reformar una ley:** edita el archivo en GitHub, haz commit y en el juego `/doc oficial sincronizar`. Las firmas o enlaces no se pierden; los jugadores ven la versión nueva al abrirla.

## Comandos del bibliotecario

| Comando | Qué hace |
|---|---|
| `/doc oficial sincronizar` | Baja los cambios del repositorio |
| `/doc oficial marcar <id>` / `desmarcar <id>` | Marca como oficial un documento importado (o se lo quita) |
| `/doc retirar <id>` | Vuelve privado un documento público de otro jugador |
| `/doc borrar <id>` | Borra cualquier documento |
| `/doc recargar` | Vuelve a leer `config.yml` |

El bibliotecario también puede leer, actualizar y compartir cualquier documento.

## Qué entiende el lector

- **Markdown:** títulos `#`, `##`, `###`; negritas, cursivas, código; listas; tablas; citas. `<!-- pagina -->` fuerza salto de página.
- **LaTeX:** secciones, listas (itemize, enumerate, fracciones, incisos), negritas y cursivas, tablas, fórmulas con símbolos Unicode, `\newcommand` y los macros del estilo oficial (`\Ley`, `\Titulo`, `\Capitulo`, `\Art`, `\Transitorio`, `\Firmas`, `\Obj`...). Incluye solos los `\input` y los `.sty` propios que estén junto al archivo.
- **No muestra:** imágenes, diagramas TikZ ni colores de fondo. Lo que no entiende lo salta sin fallar.

Un libro de Minecraft tiene 100 páginas como máximo, así que los documentos largos se parten en tomos de 94 páginas con portada, índice y página final.

## Configuración

| Ajuste | De fábrica | Qué controla |
|---|---|---|
| `bibliotecarios` | UUID de OscarCZ | Quién administra |
| `oficial.repositorio` / `rama` | Oscar-CZ/productoxbloques-oficial / main | De dónde salen los oficiales (debe ser público) |
| `oficial.carpetas` | leyes, manuales: oficial; biblioteca: publico | Qué carpetas se sincronizan y cómo |
| `oficial.sincronizar-al-iniciar` | true | Sincronizar al encender |
| `importar.hosts-permitidos` | raw.githubusercontent.com, gist.githubusercontent.com | De dónde se permite importar |
| `importar.tamano-maximo-kb` | 1024 | Tamaño máximo por archivo |
| `importar.documentos-por-jugador` | 15 | Límite por jugador (no aplica al bibliotecario) |
| `lectura.espacio-entre-parrafos` | true | Línea en blanco entre párrafos |

| Archivo | Contenido |
|---|---|
| `biblioteca.db` | Documentos, a quién se compartieron y firmas. Respáldalo con los Backups de Pyro |

## Derechos de autor

En la biblioteca pública y en la carpeta `biblioteca/` solo van obras propias o de dominio público. Al publicar, el plugin pide al jugador confirmarlo. Si alguien publica un libro con derechos vigentes, retíralo con `/doc retirar <id>`.
