# PxB Transporte: administración

Solo quien está en `administradores` del `config.yml` (o con `pxbtransporte.admin` puesto a propósito) puede usar `/transporte`. Ser op no basta.

## Instalar

1. Compila con `plugin-transporte\compilar.bat` y sube `PxBTransporte-0.1.0.jar` a Pyro (`plugins/`).
2. Reinicia. Necesita **PxB Tesoro** para cobrar; sin él, nada que cueste Productos funciona.
3. Pon el aldeano del ayuntamiento (abajo).

## El aldeano del ayuntamiento

Es quien cobra los registros y vende cupos extra.

1. Pon un aldeano en el ayuntamiento (huevo o uno que ya exista) y míralo de cerca.
2. Escribe **/transporte aldeano**.

Queda quieto, sin daño, sin comerciar, sin cambiar de oficio y sin convertirse en zombi, con el letrero "Ayuntamiento · Registro de monturas". Puedes poner varios. Para deshacerlo: mirarlo y **/transporte aldeano quitar**.

## Comandos

| Comando | Qué hace |
|---|---|
| `/transporte aldeano [quitar]` | Hacer (o deshacer) el aldeano del ayuntamiento |
| `/transporte lista` | Todas las monturas registradas |
| `/transporte registro <jugador>` | Monturas de alguien, también las de baja o muertas, y si están pagadas |
| `/transporte exonerar <placa>` | Dar el registro por pagado sin cobrar (premios, errores) |
| `/transporte baja <placa>` | Dar de baja una montura (por ejemplo, por orden del Juez) |
| `/transporte cupos <jugador> <extra>` | Fijar los cupos extra de alguien |
| `/transporte recargar` | Recargar `config.yml` |

Como administrador puedes montar y abrir cualquier montura registrada (para revisar robos) y tu cuerno no tiene tiempo de espera.

## config.yml

| Clave | Qué controla |
|---|---|
| `precios.registro`, `precios.cuerno`, `precios.cupo-extra` | Precios en Pr (50, 25, 100) |
| `registro.cupo-inicial`, `registro.cupo-maximo` | 3 y 6 |
| `registro.tipos` | Animales que se pueden registrar |
| `registro.placa-siempre-visible` | `true` = nombre y placa siempre a la vista |
| `cuerno.espera-segundos` | 120 (no se puede llamar cayendo ni en duelo) |
| `cuerno.mundos-bloqueados` | Mundos donde el cuerno no funciona (por ejemplo una arena) |
| `niveles.distancias` | Bloques para cada nivel (10 niveles) |
| `niveles.velocidad` / `niveles.corazones` | Lo que da cada nivel, del 1 al 10 |
| `tope-velocidad-extra` | Tope de nivel + mejoras (120 %) |
| `mejoras.<mejora>` | Máximo, efecto, XP, materiales, precio y, en las legendarias, `nivel-minimo` (más `protege-jinete`, `radio-seguir`, `recarga-segundos`, `vida-al-volver` según la mejora) |
| `minecarts.bloques-por-segundo` | 16 (normal 8); `solo-ciudadanos: true` para lista blanca |
| `botes.activo`, `botes.bloques-por-segundo` | Velocidad en agua; apágalo si se ve a tirones |

## Datos

- `plugins/PxBTransporte/transporte.db` (SQLite): monturas, préstamos, cupos y el contador de placas.
- La placa también va guardada en el animal, así que si la base se pierde los animales no se rompen: al cargarlos, el plugin les quita la placa que ya no existe.

## Con otros plugins

- **Tribunal**: el cuerno no funciona en la sala de audiencias. Para un decomiso de montura, usa `/transporte baja <placa>` o transfiérela con el dueño presente.
- **Eventos**: el cuerno no funciona dentro de la arena de un evento cerrado.
- **BetterBoatMovement**: si su impulso ya basta, pon `botes.activo: false` para que no se peleen.
