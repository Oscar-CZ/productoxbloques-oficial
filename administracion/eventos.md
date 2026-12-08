# Manual de administración: PxB Eventos

PxB Eventos organiza los eventos oficiales del Estado. El organizador dirige y los jugadores solo se inscriben; cada comando de organizador actúa sobre todos los inscritos a la vez.

## Quién organiza

- Quien esté en `organizadores` de `plugins/PxBEventos/config.yml`, por UUID o nombre.
- Quien tenga el permiso `pxbeventos.admin` dado a propósito.
- La consola.

Ser op no basta desde la versión 0.3, porque la dotación y los premios emiten Productos del Tesoro. Los organizadores también pueden usar cualquier comando dentro de un evento; para dárselo a alguien más sin hacerlo organizador, existe `pxbeventos.bypass`.

## Organizar un evento cerrado

`<id>` es un nombre corto que tú eliges, por ejemplo `carrera1`.

**Antes**

1. `/evento crear carrera1 carrera Gran carrera de diciembre`
2. Párate en la sala de espera: `/evento setlobby carrera1`
3. Párate donde arranca el juego: `/evento setspawn carrera1`
4. Opcional, reglas: `/evento config carrera1 maximo 30`
5. Premios en el anuncio: `/evento premio carrera1 1.er lugar: 200 Productos`
6. `/evento abrir carrera1`: anuncio a todo el servidor.

**Los jugadores** se inscriben con `/evento unirse carrera1`. Ves cuántos van con `/evento info carrera1`.

**El día del evento**

1. `/evento lobby carrera1`: a todos los inscritos conectados se les guardan sus cosas y quedan en la sala.
2. `/evento iniciar carrera1`: cuenta regresiva y todos van al punto de salida.
3. Durante el juego: `/evento puntos <jugador> +10`, `/evento pausar carrera1` y `/evento reanudar carrera1`.
4. `/evento terminar carrera1`: se anuncian los 3 primeros y, segundos después, todos regresan con sus cosas.
5. Premios: `/evento premiar carrera1 <jugador> <monto>`.

`/evento cancelar carrera1 <motivo>` suspende el evento en cualquier momento; todos recuperan sus cosas.

## Organizar un evento abierto (temporada)

Por ejemplo, construcción de 2 días:

1. `/evento crear construccion1 construccion Construye tu casa`
2. `/evento config construccion1 modo abierto`
3. `/evento config construccion1 duracion 2d` (acepta `90m`, `12h`, `1d12h`)
4. `/evento config construccion1 dotacion 500` (Productos por participante)
5. Párate en el lugar de reunión: `/evento setspawn construccion1`
6. `/evento abrir construccion1` y, cuando quieras arrancar, `/evento iniciar construccion1`

Al iniciar, el Tesoro paga el apoyo y aparece una barra con el tiempo. Se puede seguir uniendo gente con el evento en curso; cada quien recibe su apoyo una sola vez. Hay avisos a las 24 h, 1 h, 10 min y 1 min, y el evento termina solo; un reinicio del servidor no lo detiene.

Para la construcción, arma antes un catálogo de materiales en la Casa (ver el manual del Tesoro) y ábrelo el día del evento.

## Comandos del organizador

| Comando | Qué hace |
|---|---|
| `/evento crear <id> <tipo> <nombre>` | Crea en borrador. Tipos: carrera, parkour, pvp, busqueda, construccion, escondidas, libre |
| `/evento setlobby <id>` / `setspawn <id>` | Fija sala de espera y punto de salida donde estás parado |
| `/evento config <id> <campo> <valor>` | Cambia una regla (abajo) |
| `/evento premio <id> <texto>` / `premio <id> borrar` | Anota o borra premios del anuncio |
| `/evento abrir <id>` | Abre inscripciones |
| `/evento lobby <id>` | Mete a los inscritos a la sala |
| `/evento iniciar <id>` | Cuenta regresiva, salida, apoyo y reloj |
| `/evento pausar <id>` / `reanudar <id>` | Congela o libera; el reloj se detiene |
| `/evento puntos <jugador> <n\|+n\|-n>` | Fija, suma o resta puntos |
| `/evento premiar <id> <jugador> <monto>` | Paga un premio por medio del Tesoro (vía premios) |
| `/evento terminar <id>` / `cancelar <id> [motivo]` | Cierra el evento |
| `/evento borrar <id>` | Borra un evento en borrador, cerrado o cancelado |

## Configuración de un evento

| Campo | Valores | De fábrica | Para qué |
|---|---|---|---|
| `nombre` | texto | el del `crear` | Nombre visible |
| `tipo` | ver arriba | el del `crear` | Etiqueta; solo `pvp` cambia la mecánica |
| `maximo` / `minimo` | número | 20 / 1 | Cupo y mínimo para iniciar |
| `modo` | aislado, integrado, abierto | aislado | Cómo participan (abajo) |
| `pvp` | si, no | no | Daño entre participantes |
| `modojuego` | aventura, supervivencia | aventura | En aventura no se rompen ni ponen bloques |
| `duracion` | `90m`, `12h`, `2d`; `0` sin límite | sin límite | Reloj y fin automático |
| `dotacion` | Productos | 0 | Apoyo igual por participante |

| | Aislado | Integrado | Abierto |
|---|---|---|---|
| Al entrar | Inventario, armadura y nivel vacíos | Conserva sus cosas | Nada cambia |
| Al morir | No tira nada | No tira nada | Como en survival normal |
| Al salir | Recupera todo como estaba | Se queda con lo que tenga | Se queda con lo que tenga |
| Comandos | Bloqueados | Bloqueados | Todo permitido |
| Útil para | Carreras, parkour, PvP con kit | Eventos con herramientas propias | Temporadas largas |

## Equipos

PxB Eventos todavía no maneja equipos: los puntos y premios son por jugador. Mientras tanto, los equipos de Minecraft (`/team`) sirven para agrupar jugadores y actuar sobre todo el grupo. Son comandos de op.

**Armar los equipos**

```
/team add rojo "Equipo Rojo"
/team modify rojo color red
/team modify rojo friendlyFire false
/team join rojo Ana Luis Pedro
/team list rojo
```

`friendlyFire false` evita que se peguen entre compañeros. Un jugador solo puede estar en un equipo; `/team leave <jugador>` lo saca y `/team remove rojo` borra el equipo.

**Actuar sobre un equipo** con el selector `@a[team=rojo]`:

| Para | Comando |
|---|---|
| Moverlos | `/tp @a[team=rojo] 100 64 -200` |
| Darles un kit | `/give @a[team=rojo] minecraft:iron_sword 1` |
| Efectos | `/effect give @a[team=rojo] minecraft:speed 30 1` |
| Avisarles | `/title @a[team=rojo] title {"text":"¡A la base!","color":"red"}` |
| Puntos por equipo | `/scoreboard objectives add puntos dummy` y `/scoreboard players add Rojo puntos 10` |

En eventos aislados, lo que des con `/give` se pierde al terminar, porque cada jugador recupera su inventario guardado. Para pagar premios a un equipo, usa `/evento premiar` con cada integrante.

## Protecciones automáticas (aislado e integrado)

- Nadie pierde nada al morir; reaparece en el punto de salida o en la sala.
- Sin daño en sala, cuenta regresiva y pausa.
- PvP solo entre participantes del mismo evento y con `pvp si`.
- Congelados en cuenta regresiva y pausa.
- Solo los comandos de `comandos-permitidos` funcionan dentro.
- Inscripción gratuita; los premios los paga el Tesoro (Ley de Comercio, arts. 15 y 17).

Si el servidor se cae con un evento en marcha, al volver cada jugador recupera todo y el evento regresa a inscripciones; un evento abierto sigue en curso.

## Archivos

Todo vive en `plugins/PxBEventos/`.

| Archivo | Contenido |
|---|---|
| `config.yml` | `organizadores`, cuenta regresiva, segundos de resultados y comandos permitidos |
| `eventos.yml` | Eventos, configuración, inscritos y puntos |
| `instantaneas/` | Lo que se le devolverá a cada jugador. No lo borres a mano |
| `resultados/` | Clasificación y premios de cada evento terminado |

## Pendiente

- Equipos dentro del plugin (puntos y premios por equipo).
- Puntos automáticos (meta, checkpoints, cronómetro).
- Premios que se paguen solos al terminar.
- Parcelas en eventos abiertos (GriefPrevention).
