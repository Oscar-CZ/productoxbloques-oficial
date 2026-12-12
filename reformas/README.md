# Reformas a las leyes

Cómo cambiar una ley ya publicada sin volver a firmar todo y sin desordenar
los números de los artículos.

## La idea

- Las leyes originales se firman **una sola vez**.
- Cada reforma es un **decreto corto** que dice qué artículos se reforman,
  adicionan o derogan. Ese decreto es lo único que firman el Presidente y el
  Juez.
- Después se actualiza el **texto vigente** de la ley (el `.tex` en
  `leyes/`) con notas al pie que dicen qué reforma tocó cada artículo. El
  texto vigente no se vuelve a firmar: lo que vale es el decreto.

## El proceso, paso a paso

1. **Anotar la idea.** En `registro.md`, en "Por hacer", una línea por cambio:
   qué ley, qué se quiere y por qué. Se pueden juntar varias ideas en una
   sola reforma.
2. **Borrador.** Copiar `plantilla-decreto.tex` a
   `borradores/reforma-NN-tema.tex` y escribir el decreto (o pedírselo a
   Claude con la lista de cambios). Compilar y revisar el PDF.
3. **Revisión.** Pasarle el PDF a Ishan. Corregir hasta que los dos estén de
   acuerdo.
4. **Firma.** Compilar el decreto final, firmarlo como las leyes (Presidente y
   Juez) y guardar el PDF firmado en `decretos/` con el nombre
   `decreto-NNN-reforma-NN.pdf`.
5. **Aplicar al texto vigente.** En la ley que corresponda (ver reglas abajo),
   compilar de nuevo y regenerar el Compendio.
6. **Publicar.**
   - GitHub: subir el decreto firmado, la ley actualizada y el Compendio.
   - Juego: `/doc oficial sincronizar`.
   - Discord: el decreto firmado en `#diario-oficial`.
7. **Plugins.** Si la reforma pide un cambio en un plugin, anotarlo en el
   decreto con un transitorio ("La Administración actualizará el plugin…
   dentro de los siete días") y hacerlo.
8. **Cerrar.** En `registro.md`, pasar la reforma a "Publicadas" con su fecha.

## Reglas para editar el texto vigente

Los números de los artículos **no se mueven nunca**: otros artículos, las
sentencias y los plugins citan "CPJ 13" o "CP 42".

| Qué se quiere | Cómo se escribe en el `.tex` |
|---|---|
| Cambiar el texto de un artículo | Se reescribe el artículo y debajo se pone `\Nota{Reformado por la Reforma núm.~N, publicada el …}` |
| Agregar un artículo **en medio** | `\ArtBis{7 Bis}` justo después del artículo 7 (luego `7 Ter`, `7 Quáter`…), con su `\Nota{Adicionado por…}` |
| Agregar artículos **al final** de la ley | `\Art` normal: el número sigue solo |
| Quitar un artículo | Se deja el número: `\Art \Derogado{N}{fecha}` |
| Agregar una fracción | Se agrega al final de la lista, o como `\item[IV Bis.]` |

Al final de la ley, **antes de** `\Firmas`, se agrega la sección
"Transitorios de la Reforma núm. N" copiada del decreto (como la Reforma
núm. 1 en el Código Penal).

## Qué se le pasa a Claude para hacer una reforma

> "Reforma núm. N: en el Código Penal, agregar un delito de X; en la Ley de
> Comercio, cambiar el plazo de Y a 5 días. Fecha de publicación: …"

Con eso arma el decreto, lo compila, aplica los cambios al texto vigente con
las reglas de arriba, regenera el Compendio, actualiza los plugins y los
manuales si hace falta, y deja todo listo en `entrega/` para firmar.
