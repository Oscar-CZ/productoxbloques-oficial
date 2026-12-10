# Manual de administración: PxB Tribunal

PxB Tribunal lleva los procesos del Código de Procedimientos Judiciales: expedientes, plazos, notificaciones, medidas cautelares, sentencias, ejecución, revisión por jurado y Registro de Sentencias.

## Quién hace qué

| Papel | Cómo se obtiene | Qué puede |
|---|---|---|
| Juez | `jueces` en `plugins/PxBTribunal/config.yml` o permiso `pxbtribunal.juez` | `/tribunal` y `/sentencia` |
| Juez suplente | Sorteo o acuerdo de las partes (CPJ 3) | Lo mismo, solo en su expediente |
| Administración | `administradores` o permiso `pxbtribunal.admin` | Suspensión en flagrancia (CPJ 15) |
| Jurado | Sorteo de 3 ciudadanos (CPJ 25) | `/jurado` en su expediente |

Ser op no basta. La consola puede todo.

## Ciclo de un expediente

| Estado | Qué pasa | Plazo | Siguiente paso |
|---|---|---|---|
| Presentado | Llegó la denuncia o demanda | 48 h (Juez) | `/tribunal admitir`, `desechar` o, en delitos leves, `conciliar` |
| Conciliación | Las partes proponen acuerdo | 5 días | `/aceptar` de una parte, o `/tribunal conciliacion <exp>` si no hubo acuerdo (civil: sigue a contestar; penal: vuelve a presentado para que admitas o deseches) |
| Plazo para contestar | El denunciado contesta y ofrece pruebas | 3 días | Pasa solo a audiencia (si alguien la pidió) o a sentencia |
| Audiencia | El Juez la cita y la celebra | 5 días | `/tribunal audiencia <exp> <cuándo y dónde>` y luego `/tribunal cerrar <exp>` |
| En espera de sentencia | El Juez redacta | 3 días (48 h abreviado) | `/sentencia <exp>` |
| Plazo de revisión | Las partes pueden pedir jurado | 3 días | Si nadie la pide, queda firme y se ejecuta |
| En revisión | El jurado vota | 5 días | Confirmar, modificar o revocar |
| Firme | Se ejecutan las penas | hasta 7 días para pagar | Registro de Sentencias |

**Desechar rápido por el art. 43:** `/tribunal desechar <exp> art43` escribe la razón completa ("Los hechos se fundan únicamente en supuestos que no constituyen delito…").

**Conciliación penal (CPJ 12):** `/tribunal conciliar <exp>` cita a las partes antes de admitir una denuncia por delito leve. Si una acepta la propuesta de la otra, el expediente se cierra con un acuerdo y sin sanción.

`/tribunal resolver <exp>` pasa a sentencia antes de que venza un plazo (por ejemplo, si ya contestaron todos). El plugin avisa al Juez 24 h antes de que venza cada plazo suyo y cuando vence.

## Sala de audiencias

Quien comparece queda quieto, sin inventario ni armadura, invulnerable y sin poder atacar, romper, poner ni abrir nada; solo chat y los comandos de `sala.comandos-permitidos`. Al salir recupera todo y vuelve a donde estaba. Todo se guarda en `plugins/PxBTribunal/sala/`, así que una desconexión o un reinicio no hacen perder nada.

| Comando | Qué hace |
|---|---|
| `/tribunal sala fijar denunciante\|denunciado\|testigos` | Fija cada puesto donde estás parado (una vez) |
| `/tribunal sala abrir <exp>` | Mete a las dos partes que estén conectadas |
| `/tribunal sala llamar <exp> <jugador>` | Mete a un testigo, o a una parte que se conectó tarde |
| `/tribunal sala liberar <jugador>` | Saca a uno y le devuelve sus cosas |
| `/tribunal sala ver <exp>` | Quién está dentro |
| `/tribunal sala cerrar <exp>` | Saca a todos; `/tribunal cerrar <exp>` también la cierra |

El Juez no entra a la sala: conserva sus cosas y puede moverse.

## Escritos formales

Las partes pueden presentar escritos largos con imágenes usando la Biblioteca: escriben en GitHub o en un gist, lo importan con `/doc importar`, lo comparten con el Juez y lo agregan con `/prueba <exp> Escrito formal doc:<id>`. En `/expediente`, los enlaces `https://` y `doc:<id>` se abren con clic. Plantilla: `ejemplos/demanda-formal.md`.

## Redactar sentencia

`/sentencia <exp>` muestra el borrador con botones. Campos:

| Comando | Para qué |
|---|---|
| `/sentencia <exp> hechos <texto>` | Relación breve de los hechos |
| `/sentencia <exp> pruebas <texto>` | Valoración de las pruebas |
| `/sentencia <exp> fundamento <artículos>` | Artículos aplicables |
| `/sentencia <exp> condenar <falta\|leve\|grave\|muy_grave>` o `absolver` | Resolución (penal). `falta` = falta general del CP 42: solo amonestación, sin reincidencia y sin revisión |
| `/sentencia <exp> pena <tipo> [valor]` | `amonestacion`, `multa <Pr>`, `decomiso <%>`, `trabajo <horas>`, `suspension <días>`, `destierro`, `destitucion`, `disculpa` (disculpa pública, CP 48; la marcas con `/tribunal cumplida <n>`) |
| `/sentencia <exp> quitar <n>` | Quita la pena número n |
| `/sentencia <exp> orden <texto>` | Lo que se ordena (civil) |
| `/sentencia <exp> reparacion <Pr\|0> [cómo]` | Reparación del daño a favor del denunciante o demandante |
| `/sentencia <exp> plazo <1-7>` | Días para cumplir |
| `/sentencia <exp> dictar` | Publica la sentencia |

Al dictar, el plugin revisa que cada pena quepa en la clase del delito (CP 11, márgenes en `config.yml`). Si el condenado es reincidente (condena firme en los últimos 60 días) permite las penas de la clase superior (CP 13); en procedimiento abreviado acepta hasta la mitad del mínimo (CPJ 19).

## Ejecución

| Pena | Cómo se ejecuta |
|---|---|
| Amonestación | Anuncio público y registro |
| Multa | `tesoro cobrar` al condenado; se reintenta cada 10 min hasta el plazo. Si vence, avisa al Juez |
| Reparación | Se cobra al condenado y el Tesoro la paga al afectado |
| Decomiso | Quita el % de cada pila del inventario y del cofre de Ender (si está desconectado, al entrar). Lo decomisado queda en `/tribunal deposito <exp>` para repartirlo |
| Trabajo | Queda pendiente; `/tribunal cumplida <núm>` cuando lo cumpla |
| Suspensión | Baneo temporal con fecha de fin |
| Destierro | Baneo permanente y fuera de la lista blanca |
| Destitución | Aviso a la Administración para quitar cargos; luego `/tribunal cumplida` |

`/tribunal penas` lista lo pendiente o vencido.

## Medidas cautelares (CPJ 14 y 15)

- `/tribunal cautelar <exp> suspension <días≤7>`: baneo provisional.
- `/tribunal cautelar <exp> retencion`: congela la cuenta en el Tesoro (puede recibir, no pagar).
- `/tribunal cautelar <exp> congelamiento <qué>`: queda registrado (no hay plugin de terrenos todavía).
- `/tribunal prorrogar <núm>` (una sola vez, 7 días más) y `/tribunal levantar <núm>`.
- `/tribunal flagrancia <jugador> <motivo>` (Administración): suspende 7 días, abre expediente y avisa al Juez, que debe confirmarlo en 24 h.

## Otros comandos del Juez

`denunciado <exp> <jugador>` (identificar al responsable de una denuncia contra desconocido), `notificar <exp> <texto>`, `excusarse <exp>`, `recusacion <exp> procede|improcede`, `suplente <exp> <jugador>`, `cautelares <exp>`, `recargar`.

## Duelos (CP 14 y 15)

Los ciudadanos usan `/duelo <jugador> [normal|igualado] [Pr]`, `aceptar`, `rechazar`, `rendirse`, `terminar` y `registro`. El plugin:

- en **normal**, quita la pérdida de cosas y experiencia al morir;
- en **igualado**, guarda todo en `plugins/PxBTribunal/duelos/<uuid>.yml`, da el equipo del config y al terminar devuelve todo (también si alguien se desconecta o el servidor se reinicia: se le devuelve al entrar);
- con **apuesta**, cobra con `tesoro cobrar` a los dos al empezar y paga con `tesoro pagar` al ganador (o devuelve si no hay ganador). Si algún pago falla, lo dice en el chat y en la consola para pagarlo a mano;
- cuenta la desconexión como rendición e impide que terceros se metan;
- guarda cada duelo (número, jugadores, modo, apuesta, hora, lugar y resultado): `/duelo registro <jugador>`.

En `config.yml`, sección `duelos`:

| Clave | Qué es | Valor |
|---|---|---|
| `distancia-maxima` | Bloques entre los dos para retar | 50 |
| `segundos-para-aceptar` | Tiempo para aceptar | 60 |
| `normal.minutos`, `igualado.minutos` | Duración máxima | 10 y 3 |
| `igualado.equipo` | Lista "MATERIAL cantidad"; las piezas de armadura se ponen solas | oro, espada de hierro, arco, 16 flechas, 2 manzanas y 10 zanahorias doradas |
| `apuesta-maxima` | Tope de apuesta por persona (Pr) | 500 |
| `mundos-bloqueados` | Mundos sin duelos (por ejemplo, el de eventos) | ninguno |
| `pvp-solo-en-duelo` | `true` impide cualquier daño entre jugadores fuera de un duelo; déjalo en `false` si algún evento usa PvP | false |

Los duelos necesitan `pvp=true` en `server.properties`.

## Discord

En `config.yml`, `discord.webhook-tribunal`: crea un webhook en #tribunal (Editar canal › Integraciones › Webhooks › Nuevo webhook › Copiar URL), pégalo y `/tribunal recargar`. Para que las menciones lleguen a la persona, agrega su ID en `discord.menciones` (`NombreMinecraft: "123456789012345678"`).

## Archivos

| Archivo | Contenido |
|---|---|
| `tribunal.db` | Expedientes, actuaciones, sentencias, penas, cautelares, jurado y avisos. Respáldalo |
| `depositos/` | Objetos decomisados por expediente |
