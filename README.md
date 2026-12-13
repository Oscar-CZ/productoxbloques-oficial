# Producto por Bloques — documentos oficiales

Repositorio oficial del Estado de Producto por Bloques (servidor de Minecraft).

| Carpeta | Contenido |
| --- | --- |
| `leyes/` | Leyes vigentes en LaTeX (Decretos 001 a 006), especificación técnica DT-001 y compendio en PDF (firmado) |
| `leyes/firmadas/` | Las 6 leyes en PDF con las firmas del Presidente y del Juez del Estado (12 de diciembre de 2026) |
| `administracion/` | Manuales para quien administra el servidor (no aparecen en el juego) |
| `tutoriales/` | Tutoriales cortos por tema (`/tutorial comercio`, `/tutorial duelos`…); aparecen en `/biblioteca` › Guía y tutoriales |
| `guia/` | **Guía del servidor**: un solo libro con todos los tutoriales; aparece como oficial en `/biblioteca` |
| `manuales/` | Manuales de consulta por tema (referencia en GitHub; ya no aparecen en el juego) |
| `biblioteca/` | Obras públicas que el plugin PxB Biblioteca carga dentro del servidor |
| `ejemplos/` | Archivos de prueba para `/doc importar` |
| `resourcepack/` | Paquete de recursos del servidor (sello y tipografía de los documentos) |

## Compilar las leyes

Con XeLaTeX y `latexmk`, dentro de `leyes/`:

```
latexmk -xelatex 01-ley-ciudadania.tex
```

Cada ley usa `estilo-oficial.sty` y `logo-cruz.png`. La Tabla Oficial (006) toma sus renglones de `tabla-filas.tex` y `tabla-sinprecio.tex`.

---

NO ES UN PRODUCTO OFICIAL DE MINECRAFT. NO ESTÁ APROBADO POR MOJANG NI POR MICROSOFT, NI ASOCIADO CON ELLOS.
