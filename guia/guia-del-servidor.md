# Guía del servidor

Bienvenido al Estado de Producto por Bloques. Esta guía es todo lo que necesitas para jugar: cómo funciona el dinero, los eventos, la Biblioteca, el Tribunal, las monturas, el Registro Civil y la competencia de La fundación del pueblo, paso a paso y con ejemplos. Usa el índice para ir directo a lo que buscas.

## Lo básico

- **/biblioteca** abre el catálogo con las leyes y esta guía.
- **/saldo** muestra cuántos Productos tienes.
- **/casa** abre la Casa de Comercio del Estado.
- **/evento lista** muestra los eventos oficiales.
- **/pendientes** te dice todo lo que te falta: pagos, plazos del Tribunal, firmas, invitaciones y trámites.
- Casi todos los comandos tienen ayuda: **/doc ayuda**, **/evento ayuda**, **/cuenta ayuda**, **/montura**, **/duelo ayuda**, **/boda**, **/fundacion ayuda**.

**Los aldeanos de atención.** Si no te sabes los comandos, busca a los aldeanos con nombre en el pueblo y dales clic derecho: abren un menú con botones y, si falta un dato, te lo piden en el chat.

- **Banco del Estado** → saldo, pagar, movimientos, ahorro, préstamos y cuentas de empresa
- **Casa de Comercio** → comprar al Estado
- **Juzgado** → denuncias, demandas, demandas colectivas, tus expedientes y duelos
- **Biblioteca** → leyes, esta guía y los tutoriales
- **Heraldo** → eventos y La fundación del pueblo
- **Registro Civil** → bodas y divorcios
- **Ayuntamiento** y **Herrero** → monturas

**La moneda.** La moneda oficial es el **Producto** (abreviatura **Pr**). Solo existe dentro del servidor: no vale dinero real, no se compra ni se vende con dinero real y no sale del juego. Solo el Tesoro del Estado puede crear Productos.

**Las leyes.** Las leyes vigentes están en la Biblioteca con la marca de documento oficial. Si tienes dudas sobre lo que puedes o no puedes hacer, la Constitución y las leyes mandan sobre esta guía.

**Ayuda.** Si algo no funciona, pide ayuda en el Discord del servidor. Di qué comando usaste y qué mensaje te salió. Estos mismos tutoriales están en el canal #tutoriales-de-gameplay.

## 1. Dinero, banco y Casa de Comercio

El dinero del servidor se llama **Productos (Pr)** y lo guarda el **Tesoro del Estado**. No es un objeto que se pueda perder o robar: es un saldo, como una cuenta de banco, y cada movimiento queda registrado.

### Lección 1 · Tu saldo y tu primer pago

**1. Revisa cuánto tienes:** `/saldo`

**2. Págale a alguien.** Ana te vendió 32 bloques de cuarzo por 15 Pr:

```
/pagar Ana 15 cuarzo
```

La palabra del final es el **concepto**: no es obligatoria, pero sirve para recordar por qué fue el pago. Se aceptan decimales, por ejemplo `12.50`.

**Qué debes ver:** que pagaste 15 Pr a Ana. Si está conectada, le llega un aviso.

**3. Revisa tu historial:** `/movimientos` (siguiente página: `/movimientos 2`)

> **Consejo:** Cuando compres algo a otro jugador, paga con `/pagar` y pon un concepto claro. Si después hay un problema, ese registro sirve como prueba ante el Tribunal.

### Lección 2 · Comprar en la Casa de Comercio

La Casa de Comercio es la tienda del Estado.

**1. Abre la tienda:** `/casa`

**2. Elige una categoría:** construcción, decoración, redstone, herramientas, armadura, comida, materiales o varios. Pasa el ratón sobre un objeto para ver el precio por unidad, el del stack y cuántas quedan.

**3. Compra con un clic:**

- **Clic izquierdo** → 1 unidad
- **Clic derecho** → 16 unidades
- **Shift + clic** → un stack completo

**Qué debes ver:** el objeto llega a tu inventario y tu saldo baja. Con el inventario lleno, cae al piso junto a ti.

**Catálogos especiales:** en algunos eventos te dirán que uses uno, por ejemplo `/casa construccion`.

> **Ojo:** La Casa solo vende, no compra. Para vender lo tuyo, comercia con otros jugadores y cobra con `/pagar`.

### Lección 3 · Ahorro y préstamos

**Ahorrar** (gana interés cada semana):

- Ver tu ahorro: `/ahorro`
- Guardar 50 Pr: `/ahorro depositar 50`
- Sacarlos: `/ahorro retirar 50`

*El interés se paga hasta un saldo máximo que fija el Tesoro.*

**Pedir un préstamo**, por ejemplo 200 Pr a 4 semanas:

```
/prestamo solicitar 200 4 abrir una panadería
```

Al pedirlo, el servidor te dice **cuánto pagarías cada semana**. El Tesoro lo aprueba o lo rechaza y te llega un aviso.

- Cuánto debes: `/prestamo estado`
- Pagar por adelantado: `/prestamo abonar 50`

La cuota se cobra sola cada semana. Si no te alcanza, queda como adeudo.

> **Ojo:** Si debes dos cuotas, el Estado puede demandarte ante el Tribunal.

### Lección 4 · Una cuenta para tu empresa

Una **cuenta de grupo** es dinero compartido. Ejemplo: abres "Panadería Luna" con Beto y Carla.

**1. Créala** (quedas como titular): `/cuenta crear panaderia`

**2. Agrega socios con un papel:**

```
/cuenta agregar panaderia Beto gasta
/cuenta agregar panaderia Carla ve
```

- **titular** → todo: pagar, agregar y quitar miembros
- **gasta** → pagar desde la cuenta
- **ve** → solo consultar

**3. Pon dinero:** `/cuenta depositar panaderia 100`

**4. Paga desde la cuenta:** `/cuenta pagar panaderia Dani 30 trigo de la semana`

**5. Revisa:** `/cuenta ver panaderia` · `/cuenta movimientos panaderia` · `/cuenta lista`

Quitar a alguien: `/cuenta quitar panaderia Carla` · Salirte: `/cuenta salir panaderia`

### Errores comunes

- **"Saldo insuficiente"** → revisa `/saldo`; si tienes ahorro, sácalo con `/ahorro retirar`.
- **Le pagué a quien no era** → el Tesoro no deshace pagos. Pide que te lo regrese; si no, es una `/demanda`.
- **Compré y no tengo el objeto** → tenías el inventario lleno: cayó al piso.
- **No puedo pagar desde la cuenta de grupo** → tu papel es "ve"; pide a un titular que te ponga "gasta".
- **Me cobraron sin hacer nada** → puede ser la cuota de un préstamo o una multa. Revisa `/movimientos`.

### Chuleta

`/saldo` · `/pagar <jugador> <monto> [concepto]` · `/movimientos [página]` · `/casa`

`/ahorro` · `/ahorro depositar|retirar <monto>`

`/prestamo solicitar <monto> <semanas> [motivo]` · `/prestamo estado` · `/prestamo abonar <monto>`

`/cuenta crear|agregar|quitar|salir|depositar|pagar|ver|movimientos|lista`

## 2. Eventos

Los eventos oficiales los organiza el Estado: competencias, retos de construcción y temporadas largas. La inscripción siempre es **gratis** y algunos dan premios en Productos.

### Lección 1 · Encontrar un evento e inscribirte

**1. Mira qué eventos hay:** `/evento lista`

Cada línea muestra el **id** (nombre corto, por ejemplo `parkour1`), el nombre, el tipo, el estado y el cupo.

**2. Lee las reglas antes de entrar:** `/evento info parkour1`

Fíjate en el **modo**, porque decide qué pasa con tus cosas:

- **Aislado** → entras sin nada; al salir recuperas tu inventario tal como estaba
- **Integrado** → usas tus cosas y no las pierdes si mueres dentro del evento
- **Abierto** → juego normal: entras y sales cuando quieras; lo que pierdas es tuyo

También dice cupo, duración, si hay **PvP**, si hay **apoyo** (Productos para participar) y los **premios**.

**3. Inscríbete:** `/evento unirse parkour1`

**Qué debes ver:** "Quedaste inscrito en … La inscripción es gratuita."

### Lección 2 · Un evento cerrado de principio a fin

Los eventos **aislados** e **integrados** se juegan todos juntos en una arena:

**1. Sala de espera.** Se guarda tu inventario, tu vida y tu posición, y el servidor te lleva ahí.

**2. Arranque.** El organizador inicia y todos pasan a la arena. Si hay **apoyo**, el Tesoro te deposita esos Pr; lo que no gastes es tuyo.

**3. Durante el evento** solo funcionan los comandos del evento y los mensajes privados.

**4. Puntos.** `/evento info parkour1` muestra los primeros 5 lugares.

**5. Final.** Se muestran los resultados y regresas a donde estabas con tus cosas (en aislado, tu inventario exacto de antes).

**6. Premios.** Llegan directo a tu saldo: `/saldo`.

**¿Te tienes que ir?** `/evento salir` — recuperas todo igual. Si te desconectas o se reinicia el servidor, se te devuelve al entrar.

> **Ojo:** Hacer trampa, usar errores del juego o molestar a otros es delito y te puede costar el premio y una sanción.

### Lección 3 · Eventos abiertos y ver como espectador

**Evento abierto** (por ejemplo, una temporada de construcción):

1. Inscríbete: `/evento unirse temporada`
2. Ve al lugar cuando quieras: `/evento ir temporada`
3. Arriba de la pantalla aparece una **barra con el tiempo que falta**.
4. Entra y sal cuando quieras; no se guarda nada.

*/evento ir solo funciona en eventos abiertos y si estás inscrito.*

**Ver sin participar:** `/evento espectar parkour1` — tus cosas se guardan; para irte, `/evento salir`.

### Errores comunes

- **"No estás inscrito en ese evento"** → primero `/evento unirse <id>`
- **"Solo en eventos abiertos…"** → es un evento cerrado: espera a que el organizador los lleve
- **"Ese comando no se puede usar dentro de un evento"** → estás en la arena; `/evento salir` si necesitas irte
- **No me llegó el premio** → revisa `/movimientos` y avisa al organizador

### Chuleta

`/evento lista` · `/evento info <id>` · `/evento unirse <id>` · `/evento salir` · `/evento ir <id>` · `/evento espectar <id>`

## 3. La Biblioteca

La Biblioteca guarda documentos largos dentro del juego (leyes, manuales, contratos, libros) y los muestra como libros de Minecraft, con portada e índice.

### Lección 1 · Leer las leyes y esta guía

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

### Lección 2 · Subir tu propio documento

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

### Lección 3 · Un contrato firmado entre dos jugadores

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

### Errores comunes

- **"No pude leer ese documento"** → el enlace no es de GitHub o el archivo no es .md, .tex ni .txt
- **"Ya tienes un documento con el id…"** → `/doc actualizar <id>` o elige otro id
- **"Ya tienes 15 documentos"** → borra alguno: `/doc borrar <id>` (no se puede deshacer)
- **"Ese documento es privado"** → el autor tiene que compartírtelo
- **Cambié el gist y sigue igual** → falta `/doc actualizar <id>`
- **Mi firma dice "otra versión"** → el texto cambió: léelo y firma de nuevo
- **Las imágenes salen como "[imagen]"** → usa **Ver la fuente** al final del libro

### Chuleta

`/biblioteca` · `/doc leer <id> [tomo]` · `/doc buscar <texto>` · `/doc info <id>` · `/doc libro <id>`

`/doc importar <enlace> [id]` · `/doc actualizar <id>` · `/doc compartir|quitar <id> <jugador>`

`/doc publicar|ocultar <id>` · `/doc mios` · `/doc firmar <id>` · `/doc firmas <id>` · `/doc borrar <id>`

## 4. Denuncias, juicios y duelos

El Tribunal resuelve los delitos del Código Penal y los pleitos entre jugadores. Todo queda en un **expediente** con número (por ejemplo **2026-004**) y te llegan avisos en el juego y en #tribunal.

### Lección 1 · Presentar una denuncia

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

### Lección 2 · Si te denuncian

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

### Lección 3 · Demanda por un contrato

Beto firmó que te pagaría 20 Pr de renta y no pagó:

```
/demanda Beto no pagó 2 semanas de renta (40 Pr)
/prueba 2026-005 Contrato firmado doc:renta-local
```

Primero hay **conciliación**: `/conciliar 2026-005 <propuesta>`; si el otro acepta, el acuerdo vale como sentencia. Si no, sigue un juicio sin castigos: solo se ordena pagar o cumplir.

### Lección 4 · Audiencia, sentencia y revisión

**Sala de audiencias:** se guardan tus cosas y quedas quieto, sin poder atacar ni usar nada, y nadie te puede dañar. Puedes hablar en el chat y usar `/contestar`, `/prueba`, `/aceptar` y `/expediente`. Al terminar recuperas **exactamente** lo que tenías.

**Sentencia:** léela con `/expediente 2026-004 libro`. Puede ser absolución o condena (amonestación, multa, decomiso, trabajo, disculpa pública, suspensión o destierro) y siempre **reparar el daño**. Las multas se cobran solas de tu saldo; tienes hasta 7 días.

**Revisión:** si fue grave o muy grave, destierro o civil de más de 200 Pr, tienes **3 días**:

```
/revision 2026-004 No se consideró a mi testigo
```

Se sortean 3 ciudadanos como jurado. Si te toca: `/jurado 2026-004 confirmar|modificar|revocar [razón]`

**Consultar:** `/expedientes` · `/sentencias` · `/antecedentes <jugador>`

### Lección 5 · Duelos

Pelear con otro jugador solo está permitido en un **duelo aceptado** (CP arts. 14 y 15).

**Normal** → con tu equipo; no pierdes nada al morir; máximo 10 min.

**Igualado** → se guarda todo lo tuyo y los dos reciben lo mismo: armadura de oro, espada de hierro, arco con 16 flechas, 2 manzanas doradas y 10 zanahorias doradas. Máximo 3 min. Al final regresas a como estabas (vida, hambre, lugar). No se pueden tirar, recoger ni guardar cosas.

**Apuesta** (opcional, máx. 500 Pr cada uno): el Tesoro la cobra a los dos y el ganador se lleva todo.

**Paso a paso** (a menos de 50 bloques y en supervivencia):

1. Reta: `/duelo Toni igualado 20` (o `/duelo Toni`, `/duelo Toni igualado`, `/duelo Toni normal 20`)
2. Toni acepta: `/duelo aceptar` (o `/duelo rechazar`) en 60 s
3. Cuenta regresiva **3, 2, 1** y **¡A pelear!** Nadie de fuera puede meterse.

**Cómo termina:**

- Uno muere o escribe `/duelo rendirse` → gana el otro y se lleva la apuesta
- Uno se desconecta → cuenta como rendición
- `/duelo terminar` o se acaba el tiempo → sin ganador; se devuelve la apuesta

Cada duelo queda registrado: `/duelo registro [jugador]`

### Lección 6 · Denuncias y demandas colectivas

Cuando los mismos hechos afectan a varias personas (por ejemplo, alguien quemó varias casas de la misma calle), no hace falta que cada quien empiece de cero.

**1. Quien denuncia primero la hace colectiva:**

```
/denuncia colectiva Toni prendió fuego a las casas de la calle norte anoche
```

O con el Secretario del Juzgado: al terminar te pregunta si es **Individual** o **Colectiva**.

**2. Los demás afectados la buscan** en el tablón del Secretario del Juzgado (**Denuncias y demandas colectivas**) o con `/denuncia colectivas`. Ahí ven contra quién es y qué pasó.

**3. Si te pasó lo mismo, te sumas** contando lo tuyo:

```
/denuncia sumarse 2026-004 también quemó mi granja de trigo
```

**4. El Juez decide** si te admite. Si sí, eres **coactor**: te llegan los avisos, puedes presentar pruebas y la sentencia fija la reparación para cada quien.

> **Ojo:** Solo te puedes sumar a casos **colectivos** y por **los mismos hechos**. Si lo tuyo es otro asunto contra la misma persona, presenta tu propia denuncia.

### Errores comunes

- **No sé mi número de expediente** → `/expedientes`
- **Me desecharon la denuncia** → lee la razón en `/expediente <número>`
- **No contesté a tiempo** → el juicio sigue; aún puedes agregar pruebas antes de la sentencia
- **"No se pudo cobrar la apuesta"** → alguien no tiene saldo; el duelo no empieza y nadie pierde nada
- **"No puedes dañar a alguien que no es tu rival"** → estás en un duelo o golpeaste a alguien que está en uno

### Chuleta

`/denuncia <jugador|desconocido> <qué pasó>` · `/demanda <jugador> <qué reclamas>` · `/prueba <exp> <texto|enlace|doc:id>`

`/denuncia colectiva <jugador> <qué pasó>` · `/denuncia colectivas` · `/denuncia sumarse <exp> <qué te pasó>` (igual con `/demanda`)

`/contestar <exp> <versión>` · `/audiencia <exp>` · `/aceptar <exp>` · `/conciliar <exp> <propuesta>` · `/recusar <exp> <motivo>`

`/revision <exp> <por qué>` · `/jurado <exp> confirmar|modificar|revocar`

`/expediente <exp> [libro]` · `/expedientes` · `/sentencias` · `/antecedentes <jugador>`

`/duelo <jugador> [normal|igualado] [Pr]` · `aceptar` · `rechazar` · `rendirse` · `terminar` · `registro`

## 5. Monturas, minecarts y botes

Tus monturas pueden quedar registradas a tu nombre, con placa, como un vehículo: tienen candado, suben de nivel y las llamas con un cuerno desde cualquier lugar. Sirve para caballos, burros, mulas, camellos y ghasts felices.

### Lección 1 · Registrar tu caballo

**1. Doma un caballo** y ponle silla. (Al ghast feliz ponle arnés y móntalo.)

**2. Móntate y regístralo** (hasta 20 letras):

```
/montura registrar Relámpago
```

Ahora se llama **Relámpago [PXB-0042] (sin pagar)**. Registrar no cuesta nada.

**3. Paga en el ayuntamiento:** busca al aldeano **Ayuntamiento · Registro de monturas**, dale clic derecho y haz clic en tu montura. Se cobran **50 Pr**, una sola vez (no hay renovaciones).

Mientras no pagues, ya tiene placa y candado, pero **el cuerno no la llama**.

**4. Tus monturas:** `/montura lista`

> **Consejo:** Puedes tener **3** monturas. En el menú del aldeano el cofre de abajo vende **cupos extra** (100 Pr cada uno, hasta 6).

### Lección 2 · El cuerno de llamada

**1. Consigue un cuerno de cabra** (las cabras lo sueltan al chocar contra piedra, troncos o menas).

**2. Lígalo:** montado y con el cuerno en la mano, `/montura ligar` (**25 Pr**). Se llama "Cuerno de Relámpago".

**3. Pruébalo:** aléjate y haz **clic derecho** con el cuerno.

"Llamando a Relámpago…" y luego "Relámpago llegó".

Funciona aunque esté lejos, en zona sin cargar o en **otro mundo** (Nether, End o normal).

**No funciona si:** no está pagado · pasaron menos de **2 min** desde la última llamada · vas cayendo o planeando con élitros · estás en un duelo · estás en la sala de audiencias o en un evento cerrado · alguien va montado en ella.

Si pierdes el cuerno, liga otro: el anterior deja de servir. Un cuerno robado no le sirve a nadie.

### Lección 3 · Niveles y herrero

**Niveles:** cada bloque que recorres montado le da experiencia. Su barra: `/montura info`

- Nivel 2 (1,000 bloques) → +5 % de velocidad, +1 corazón
- Nivel 3 (2,500) → +10 %, +2
- Nivel 4 (5,000) → +17 %, +3
- Nivel 5 (10,000) → +25 %, +4
- Nivel 6 (16,000) → +35 %, +5
- Nivel 7 (23,000) → +47 %, +6
- Nivel 8 (31,000) → +60 %, +7
- Nivel 9 (40,000) → +78 %, +8
- Nivel 10 (50,000) → **+100 %**, +10 corazones

**Herrero:** con una armadura de caballo (o arnés) en la mano, `/montura herrero`. En verde lo que tienes, en rojo lo que falta.

- **Velocidad I–III** → +5 % (caballo y ghast) · 5 XP + 16 azúcar + 20 Pr
- **Protección I–IV** → −10 % de daño (caballo y ghast) · 5 XP + 4 hierro + 15 Pr
- **Salto I–II** → un bloque más (caballo) · 5 XP + 8 bloques de slime + 20 Pr
- **Pluma** → sin daño por caída (caballo) · 8 XP + 16 plumas + 25 Pr
- **Vigor I–III** → +2 corazones (ghast) · 5 XP + 2 lágrimas de ghast + 30 Pr

**Mejoras legendarias:** se ponen una sola vez y piden una montura tuya de cierto nivel (cuenta la que montas o la de mayor nivel que tengas).

- **Respiración** (nivel 4) → no se ahoga bajo el agua (caballo) · 15 XP + 1 corazón del mar + 4 caparazones de nautilo + 80 Pr
- **Ignífugo** (nivel 5) → ni ella ni tú reciben daño de fuego o lava · 20 XP + 2 chatarra de netherita + 16 crema de magma + 100 Pr
- **Blindaje** (nivel 6) → inmune a explosiones: creepers, TNT, ghasts · 25 XP + 1 cabeza de creeper + 8 obsidiana + 150 Pr
- **Lealtad** (nivel 7) → si te bajan, no se aleja: se queda o te sigue · 30 XP + 1 estrella del Nether + 200 Pr
- **Retorno** (nivel 8) → si cae al vacío o la iban a matar, vuelve contigo al último lugar seguro, con poca vida; se recarga en 10 min y no funciona en duelos, juicios ni arenas · 30 XP + 8 fragmentos de eco + 1 brújula de recuperación + 250 Pr

La mejora vive en la armadura: si se la pones a otro animal, se va con ella. Tope de velocidad extra (nivel + mejoras): +120 %.

### Lección 4 · Prestar, vender y dar de baja

**Candado:** solo tú puedes montarla, abrirla, quitarle la armadura o amarrarla. Si te la roban, sigue a tu nombre: la placa es prueba ante el Tribunal.

**Prestar:** `/montura prestar PXB-0042 Ana` · Quitar: `/montura quitar PXB-0042 Ana`

**Vender o regalar:** que te pague con `/pagar`, luego `/montura transferir PXB-0042 Ana`; Ana acepta con `/montura aceptar` en 2 min (necesita cupo). La placa y el nivel pasan a Ana; tu cuerno deja de servir.

**Dar de baja:** `/montura baja PXB-0042` y clic en **[Confirmar]**. Pierde placa, cuerno y nivel. Si muere, se da de baja sola y te llega un aviso.

### Minecarts y botes

- **Minecart con jugador** → el doble de rápido (16 bloques/s). Los de granjas van normal. Frena solo antes de curvas y subidas.
- **Bote con jugador en agua** → un poco más rápido. En hielo, igual que siempre.

### Errores comunes

- **"Primero doma al animal"** → dómalo antes de registrarlo
- **"Ese animal lo domó otra persona"** → solo lo registra quien lo domó
- **"Ya tienes 3 monturas registradas"** → compra un cupo o da de baja una
- **"Falta pagar su registro…"** → paga con el aldeano del ayuntamiento
- **"Tu cuerno necesita descansar"** → espera los 2 minutos
- **"Este cuerno ya no sirve"** → ligaste otro después
- **"No encontré a … donde la dejaste"** → pudo morir; revisa `/montura lista`

### Chuleta

`/montura registrar <nombre>` · `/montura lista` · `/montura info [placa]` · `/montura ligar`

`/montura prestar|quitar <placa> <jugador>` · `/montura transferir <placa> <jugador>` · `/montura aceptar`

`/montura herrero` · `/montura baja <placa>` · Pagar o comprar cupos: clic derecho al aldeano del ayuntamiento

## 6. Registro Civil y bodas

Dos ciudadanos se pueden casar ante el Registro Civil, como pide la Ley de Ciudadanía (vínculo de pareja). El trámite se hace con el **Oficial del Registro Civil** y lo valida el Juez.

### Lección 1 · Casarse

**1. Pide matrimonio:** dale clic derecho al Oficial del Registro Civil, elige **Solicitar matrimonio**, escribe el nombre de tu pareja y elige tu título (**Esposo**, **Esposa** o **Cónyuge**).

**2. Tu pareja acepta** frente al Oficial, con los dos presentes: elige **Acepto** y su título. Tiene 10 minutos.

**3. Se cobran 100 Pr** a quien pidió matrimonio. Quien esté cerca puede pulsar **Firmar como testigo**.

**4. El Juez firma el acta.** Al firmarla se anuncia la boda a todo el servidor y cada uno recibe su **acta de matrimonio** en un libro.

**Qué debes ver:** tu nombre en rosa con **❤ Esposo** o **❤ Esposa** sobre la cabeza, en la lista de jugadores y en el chat.

> **Consejo:** Si el Juez no firma, se devuelven los 100 Pr. Mientras tanto aparece en `/pendientes`.

### Lección 2 · Título, copia del acta y divorcio

Con el Oficial puedes **cambiar tu título**, pedir una **copia de tu acta** o pedir el **divorcio**. El divorcio no necesita causa y surte efecto de inmediato (Ley de Ciudadanía, art. 17).

### Chuleta

`/boda solicitar <jugador> <esposo|esposa|conyuge>` · `/boda aceptar <título>` · `/boda rechazar` · `/boda cancelar`

`/boda ver [jugador]` · `/boda titulo <título>` · `/boda divorcio`

## 7. La fundación del pueblo

Competencia de construcción de casas de la semana de inauguración. El objetivo es que todos vivamos cerca, en la zona residencial del pueblo. Participar es opcional; las casas las evalúa la administración al final.

### Lección 1 · Registrar tu casa y tu equipo

**1. Párate en tu terreno** de la zona residencial y escribe:

```
/fundacion registrar Casa del Roble
```

**2. ¿Vives con alguien?** Invítalo (hasta 4 por casa): `/fundacion invitar Ana`. Ana acepta con `/fundacion aceptar`.

**3. Confirma el equipo** cuando esté completo: `/fundacion confirmar`. Desde ese momento el equipo **ya no cambia**.

**Qué debes ver:** los **Créditos de Construcción** que te tocan: 2,400 por casa, repartidos entre sus integrantes (solo, 2,400; en pareja, 1,200 cada uno; de tres, 800; de cuatro, 600).

### Lección 2 · Comprar materiales

**1. Abre la tienda:** `/fundacion tienda`, o con el Heraldo.

**2. Elige categoría** (madera, piedra, colores, vidrio, decoración, paisajismo) y material, y luego cuánto: 1, 16, 32 o 64.

**3. Revisa tu saldo:** cada botón te dice el total y lo que te quedaría.

> **Ojo:** Los créditos **no son Productos**: no se cambian, no se venden y la tienda no compra de vuelta. Los que no uses **expiran** cuando termina la competencia. Lo que compres es tuyo para siempre. También puedes construir con lo que consigas jugando normal.

Puedes pasar créditos a alguien de tu casa: `/fundacion transferir Ana 200`

### Errores comunes

- **"Primero registra tu casa"** → `/fundacion registrar <nombre>`
- **"Tu equipo aún no está confirmado"** → quien registró la casa usa `/fundacion confirmar`
- **"No te cabe en el inventario"** → haz espacio; no se te cobró nada
- **"Solo puedes pasar créditos a integrantes de tu casa"** → los créditos no salen de la casa

### Chuleta

`/fundacion` · `/fundacion registrar [nombre]` · `/fundacion invitar <jugador>` · `/fundacion aceptar` · `/fundacion confirmar`

`/fundacion tienda` · `/fundacion transferir <integrante> <n>` · `/fundacion mudar` · `/fundacion salir`
