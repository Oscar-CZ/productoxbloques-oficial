# Tutorial: duelos

Pelear con otro jugador solo está permitido en un **duelo aceptado** (Código Penal, arts. 14 y 15). Fuera de un duelo, dañar a otro es lesiones u homicidio.

## Lección 1 · Elige el tipo de duelo

**Normal** → con tu equipo; no pierdes nada al morir; máximo 10 min.

**Igualado** → se guarda todo lo tuyo y los dos reciben lo mismo: armadura de oro, espada de hierro, arco con 16 flechas, 2 manzanas doradas y 10 zanahorias doradas. Máximo 3 min. Al final regresas a como estabas (vida, hambre, lugar). No se pueden tirar, recoger ni guardar cosas.

**Apuesta** (opcional, máx. 500 Pr cada uno): el Tesoro la cobra a los dos y el ganador se lleva todo.

## Lección 2 · Retar y aceptar

Tienen que estar a menos de 50 bloques y en supervivencia.

1. Reta: `/duelo Toni igualado 20` (o `/duelo Toni`, `/duelo Toni igualado`, `/duelo Toni normal 20`)
2. Toni acepta: `/duelo aceptar` (o `/duelo rechazar`) en 60 s
3. Cuenta regresiva **3, 2, 1** y **¡A pelear!** Nadie de fuera puede meterse.

## Lección 3 · Cómo termina

- Uno muere o escribe `/duelo rendirse` → gana el otro y se lleva la apuesta
- Uno se desconecta → cuenta como rendición
- `/duelo terminar` o se acaba el tiempo → sin ganador; se devuelve la apuesta

Cada duelo queda registrado con número, modo, apuesta, hora y lugar: `/duelo registro [jugador]`. Sirve de prueba ante el Tribunal.

## Errores comunes

- **"Tienen que estar a menos de 50 bloques"** → acérquense y reta de nuevo
- **"No se pudo cobrar la apuesta"** → alguien no tiene saldo; el duelo no empieza y nadie pierde nada
- **"No puedes dañar a alguien que no es tu rival"** → estás en un duelo o golpeaste a alguien que está en uno

## Chuleta

`/duelo <jugador> [normal|igualado] [Pr]` · `/duelo aceptar` · `/duelo rechazar` · `/duelo rendirse` · `/duelo terminar` · `/duelo registro [jugador]`
