# Transporte: monturas, cuerno, herrero, minecarts y botes

Tus monturas pueden quedar registradas a tu nombre, con placa, como un vehículo. Una montura registrada sube de nivel, tiene candado y la puedes llamar con un cuerno desde cualquier lugar.

Sirve para caballos, burros, mulas, camellos y ghasts felices.

## Registrar una montura

1. **Móntate en el animal** (los caballos, burros, mulas y camellos tienen que estar domados por ti).
2. Escribe **/montura registrar <nombre>**, por ejemplo `/montura registrar Relámpago`.
3. El animal queda con su nombre y su placa: **Relámpago [PXB-0042] (sin pagar)**.
4. **Ve al ayuntamiento** y dale clic derecho al **aldeano del ayuntamiento**. En su menú eliges tu montura y pagas el registro (**50 Pr**, una sola vez; va al Tesoro).

Registrar no cobra nada. Mientras no pagues, la montura ya tiene placa y candado, pero **el cuerno no la puede llamar**. No hay renovaciones: con pagar una vez queda para siempre.

## Cupos

Empiezas con **3** monturas registradas. Con el aldeano del ayuntamiento puedes comprar **cupos extra** (100 Pr cada uno, hasta 6 en total). El cupo es permanente; cada montura nueva paga además su registro.

## Candado

Solo tú (y a quien se la prestes) puede montarla, abrirle el inventario, quitarle la armadura, amarrarla o trasquilarle el arnés. Si alguien se la roba, sigue a tu nombre: la placa sirve como prueba ante el Tribunal.

- **/montura prestar <placa> <jugador>**: esa persona puede montarla y llamarla con su propio cuerno ligado.
- **/montura quitar <placa> <jugador>**: quita el préstamo.

## Cuerno de llamada

1. Consigue un **cuerno de cabra**.
2. Móntate en tu montura registrada, ten el cuerno en la mano y escribe **/montura ligar** (**25 Pr**).
3. El cuerno se llama "Cuerno de Relámpago". **Tócalo** (clic derecho) y tu montura aparece a tu lado.

Funciona aunque la montura esté lejos, en una zona sin cargar o en otro mundo (mundo normal, Nether o End). No funciona si:

- el registro no está pagado;
- pasaron menos de **2 minutos** desde tu última llamada;
- recibiste daño en los últimos **10 segundos** (no sirve para huir de una pelea);
- estás en la sala de audiencias del Tribunal o dentro de un evento cerrado;
- alguien va montado en ella.

Si pierdes el cuerno, liga uno nuevo: el anterior deja de funcionar. Un cuerno robado no le sirve a nadie más.

## Niveles

Tu montura registrada gana experiencia con cada bloque que recorre contigo encima. Sube hasta el **nivel 10** (50,000 bloques). Cada nivel da **+2 % de velocidad** y **+1 corazón**. En el nivel 10: +18 % de velocidad y +9 corazones. El nivel se queda en el animal aunque cambie de dueño.

Solo cuenta la distancia real montado; los teletransportes y el cuerno no cuentan.

## Herrero: mejoras

Ten en la mano una **armadura de caballo** o un **arnés de ghast feliz** y escribe **/montura herrero**. Cada mejora cuesta niveles de XP, materiales y Productos:

| Mejora | Niveles | Efecto | Para | Costo por nivel |
|---|---|---|---|---|
| Velocidad | I a III | +5 % de velocidad por nivel | Caballo y ghast | 5 XP + 16 azúcar + 20 Pr |
| Protección | I a IV | −10 % de daño por nivel | Caballo y ghast | 5 XP + 4 lingotes de hierro + 15 Pr |
| Salto | I a II | Salta como un bloque más alto por nivel | Caballo | 5 XP + 8 bloques de slime + 20 Pr |
| Pluma | I | Sin daño por caída (animal y jinete) | Caballo | 8 XP + 16 plumas + 25 Pr |
| Vigor | I a III | +2 corazones por nivel | Ghast | 5 XP + 2 lágrimas de ghast + 30 Pr |

La mejora vive en la armadura: si se la pones a otro animal, la mejora se va con ella. La velocidad extra total (nivel + mejoras) tiene un tope de +35 %.

## Vender o regalar

**/montura transferir <placa> <jugador>**. La otra persona tiene 2 minutos para aceptar con **/montura aceptar** y necesita cupo libre. La placa, el nivel y el pago se conservan; el cuerno anterior deja de servir y el nuevo dueño liga el suyo.

## Dar de baja

**/montura baja <placa>** cancela el registro: pierde la placa, el candado, el cuerno y el nivel. El pago no se devuelve. Si la montura muere, el registro se da de baja solo y te llega un aviso.

## Minecarts y botes

- Un **minecart con un jugador adentro** va al doble de rápido (16 bloques por segundo). Los minecarts sin jugador (granjas, cofres, tolvas) no cambian. A esa velocidad se salen en curvas cerradas: construye las vías rápidas con curvas amplias.
- Los **botes con jugador en agua** van un poco más rápido. En hielo no cambian.

## Todos los comandos

| Comando | Qué hace |
|---|---|
| `/montura registrar <nombre>` | Registra la montura en la que vas |
| `/montura lista` | Tus monturas, con placa, nivel y si están pagadas |
| `/montura info [placa]` | Nivel, barra de experiencia, mejoras y dueño |
| `/montura ligar` | Liga el cuerno de tu mano a la montura en la que vas |
| `/montura prestar <placa> <jugador>` / `quitar` | Prestar o quitar el préstamo |
| `/montura transferir <placa> <jugador>` | Vender o regalar |
| `/montura aceptar` | Aceptar una transferencia |
| `/montura baja <placa>` | Cancelar el registro |
| `/montura herrero` | Mejoras para la armadura o arnés de tu mano |
