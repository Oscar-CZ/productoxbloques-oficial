# Tutorial: denuncias y juicios

El Tribunal resuelve los delitos del Código Penal y los pleitos entre jugadores. Todo queda en un **expediente** con número (por ejemplo **2026-004**) y te llegan avisos en el juego y en #tribunal. Los duelos tienen su propio tutorial: `/tutorial duelos`.

## Lección 1 · Presentar una denuncia

Ejemplo: alguien se llevó diamantes de tu cofre.

**1. Junta pruebas:** capturas (F2), video, nombres de testigos.

**2. Ve al lugar** si puedes: el servidor guarda la hora y las coordenadas.

**3. Denuncia:**

```
/denuncia Toni se llevó 12 diamantes de mi cofre, ayer en la noche
```

Si no sabes quién fue, escribe `desconocido` en lugar del nombre.

**Qué debes ver:** el número de expediente. Anótalo.

**4. Agrega pruebas** (una por comando):

```
/prueba 2026-004 https://imgur.com/abc123
/prueba 2026-004 Testigo: Ana vio a Toni salir de mi casa
```

**5. Espera:** el Juez tiene **48 h** para admitirla o desecharla. Avance: `/expediente 2026-004`

> **Ojo:** Que alguien te caiga mal, una crítica respetuosa, que no quieran jugar o comerciar contigo, la competencia leal y las bromas aceptadas **no son delito** (CP art. 43).

## Lección 2 · Si te denuncian

Cuando el Juez admite una denuncia contra ti, te llega un aviso. Léela: `/expediente 2026-004`

Tienes **3 días**. Si no haces nada, el juicio sigue sin ti.

**A. No fuiste tú:**

```
/contestar 2026-004 Esa noche estaba en la mina con Beto
/prueba 2026-004 Testigo: Beto
```

Para explicarlo en persona: `/audiencia 2026-004`

**B. Sí fuiste:** `/aceptar 2026-004` — se resuelve rápido y, si reparas el daño, la pena puede bajar hasta la mitad.

**C. Arréglenlo hablando** (delitos leves, si el Juez los cita a conciliación):

```
/conciliar 2026-004 Le devuelvo los diamantes y le pido una disculpa
```

Si el otro acepta con `/aceptar 2026-004`, **el caso se cierra sin sanción**.

**D. El Juez no es imparcial:** `/recusar 2026-004 <por qué>`

## Lección 3 · Demanda por un contrato

Beto firmó que te pagaría 20 Pr de renta y no pagó:

```
/demanda Beto no pagó 2 semanas de renta (40 Pr)
/prueba 2026-005 Contrato firmado doc:renta-local
```

Primero hay **conciliación**: `/conciliar 2026-005 <propuesta>`; si el otro acepta, el acuerdo vale como sentencia. Si no, sigue un juicio sin castigos: solo se ordena pagar o cumplir.

## Lección 4 · Audiencia, sentencia y revisión

**Sala de audiencias:** se guardan tus cosas y quedas quieto, sin poder atacar ni usar nada, y nadie te puede dañar. Puedes hablar en el chat y usar `/contestar`, `/prueba`, `/aceptar` y `/expediente`. Al terminar recuperas **exactamente** lo que tenías.

**Sentencia:** léela con `/expediente 2026-004 libro`. Puede ser absolución o condena (amonestación, multa, decomiso, trabajo, disculpa pública, suspensión o destierro) y siempre **reparar el daño**. Las multas se cobran solas de tu saldo; tienes hasta 7 días.

**Revisión:** si fue grave o muy grave, destierro o civil de más de 200 Pr, tienes **3 días**:

```
/revision 2026-004 No se consideró a mi testigo
```

Se sortean 3 ciudadanos como jurado. Si te toca: `/jurado 2026-004 confirmar|modificar|revocar [razón]`

**Consultar:** `/expedientes` · `/sentencias` · `/antecedentes <jugador>`

## Denuncias y demandas colectivas

Si los mismos hechos afectaron a varias personas, quien denuncia primero la hace colectiva: `/denuncia colectiva Toni <qué pasó>` (o elige **Colectiva** con el Secretario del Juzgado). Los demás la ven en el tablón del Secretario o con `/denuncia colectivas` y se suman con `/denuncia sumarse <exp> <qué les pasó>`. El Juez decide a quién admite; solo se suman casos por **los mismos hechos**.

## Errores comunes

- **No sé mi número de expediente** → `/expedientes`
- **Me desecharon la denuncia** → lee la razón en `/expediente <número>`
- **No contesté a tiempo** → el juicio sigue; aún puedes agregar pruebas antes de la sentencia

## Chuleta

`/denuncia <jugador|desconocido> <qué pasó>` · `/demanda <jugador> <qué reclamas>` · `/prueba <exp> <texto|enlace|doc:id>`

`/contestar <exp> <versión>` · `/audiencia <exp>` · `/aceptar <exp>` · `/conciliar <exp> <propuesta>` · `/recusar <exp> <motivo>`

`/revision <exp> <por qué>` · `/jurado <exp> confirmar|modificar|revocar`

`/expediente <exp> [libro]` · `/expedientes` · `/sentencias` · `/antecedentes <jugador>`
