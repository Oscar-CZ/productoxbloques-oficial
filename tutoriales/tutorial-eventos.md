# Tutorial: eventos

Los eventos oficiales los organiza el Estado: competencias, retos de construcción y temporadas largas. La inscripción siempre es **gratis** y algunos dan premios en Productos.

## Lección 1 · Encontrar un evento e inscribirte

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

## Lección 2 · Un evento cerrado de principio a fin

Los eventos **aislados** e **integrados** se juegan todos juntos en una arena:

**1. Sala de espera.** Se guarda tu inventario, tu vida y tu posición, y el servidor te lleva ahí.

**2. Arranque.** El organizador inicia y todos pasan a la arena. Si hay **apoyo**, el Tesoro te deposita esos Pr; lo que no gastes es tuyo.

**3. Durante el evento** solo funcionan los comandos del evento y los mensajes privados.

**4. Puntos.** `/evento info parkour1` muestra los primeros 5 lugares.

**5. Final.** Se muestran los resultados y regresas a donde estabas con tus cosas (en aislado, tu inventario exacto de antes).

**6. Premios.** Llegan directo a tu saldo: `/saldo`.

**¿Te tienes que ir?** `/evento salir` — recuperas todo igual. Si te desconectas o se reinicia el servidor, se te devuelve al entrar.

> **Ojo:** Hacer trampa, usar errores del juego o molestar a otros es delito y te puede costar el premio y una sanción.

## Lección 3 · Eventos abiertos y ver como espectador

**Evento abierto** (por ejemplo, una temporada de construcción):

1. Inscríbete: `/evento unirse temporada`
2. Ve al lugar cuando quieras: `/evento ir temporada`
3. Arriba de la pantalla aparece una **barra con el tiempo que falta**.
4. Entra y sal cuando quieras; no se guarda nada.

*/evento ir solo funciona en eventos abiertos y si estás inscrito.*

**Ver sin participar:** `/evento espectar parkour1` — tus cosas se guardan; para irte, `/evento salir`.

## Errores comunes

- **"No estás inscrito en ese evento"** → primero `/evento unirse <id>`
- **"Solo en eventos abiertos…"** → es un evento cerrado: espera a que el organizador los lleve
- **"Ese comando no se puede usar dentro de un evento"** → estás en la arena; `/evento salir` si necesitas irte
- **No me llegó el premio** → revisa `/movimientos` y avisa al organizador

## Chuleta

`/evento lista` · `/evento info <id>` · `/evento unirse <id>` · `/evento salir` · `/evento ir <id>` · `/evento espectar <id>`
