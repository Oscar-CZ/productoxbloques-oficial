# Manual de administración: PxB Tesoro

PxB Tesoro guarda los saldos de Productos (Pr), el banco del Estado y la Casa de Comercio. Todo movimiento queda en un registro que no se puede borrar, con fecha, monto, origen, destino y autor (Ley de Comercio y Moneda, arts. 17 y 31).

## Quién controla el Tesoro

- Quien esté en `titulares` de `plugins/PxBTesoro/config.yml`, por UUID o nombre.
- Quien tenga el permiso `pxbtesoro.titular` dado a propósito.
- La consola. PxB Eventos la usa para pagar apoyos y premios.

Ser op no basta.

## Cuentas

- **Personal:** una por jugador; se abre sola la primera vez que entra.
- **De grupo:** se escribe `g:nombre`, por ejemplo `g:familiacruz`.
- **Ahorro:** una por jugador, aparte de su cuenta personal.
- **Fondos del Tesoro:** se escribe `tesoro`. Ahí cae lo que el Estado cobra o vende.

## Controles del titular

En todos los comandos, `<cuenta>` puede ser un jugador, `g:nombre` o `tesoro`. `/tesoro` sin nada muestra la ayuda.

| Comando | Qué hace |
|---|---|
| `/tesoro estado` | Circulación total, fondos del Tesoro, préstamos activos y por aprobar, adeudo total |
| `/tesoro saldo <cuenta>` | Saldo de cualquier cuenta |
| `/tesoro movimientos <cuenta> [pág]` | Historial de cualquier cuenta |
| `/tesoro emitir <cuenta> <monto> <vía> [motivo]` | Crea Productos nuevos; aumenta la circulación |
| `/tesoro cobrar <cuenta> <monto> <concepto>` | Multas, rentas y cobros; pasa a los fondos del Tesoro |
| `/tesoro pagar <cuenta> <monto> <concepto>` | Paga con los fondos del Tesoro, sin emitir |
| `/tesoro retirar <monto> [motivo]` | Saca de circulación parte de los fondos del Tesoro |
| `/tesoro congelar <cuenta>` / `descongelar` | Una cuenta congelada recibe pero no paga (art. 32) |
| `/tesoro corregir <núm. de mov.> <motivo>` | Hace el movimiento contrario; el original se queda en el registro |
| `/tesoro prestamos` | Solicitudes de préstamo pendientes |
| `/tesoro prestamo aprobar <núm>` / `rechazar <núm> <motivo>` | Resuelve una solicitud; aprobar emite el monto |
| `/tesoro informe [AAAA-MM]` | Informe del mes; se guarda en `informes/` |
| `/tesoro recargar` | Vuelve a leer `config.yml` y `tienda.yml` |

### Vías de emisión (art. 15)

`/tesoro emitir` siempre pide la vía, y el informe mensual suma por vía.

| Vía | Para qué |
|---|---|
| `compras` | Pagar ventas al Estado que el Tesoro acepte |
| `obras` | Pago por trabajo en obras públicas |
| `pedidos` | Compras por pedido público |
| `recompensas` | Reportar fallas, capturar responsables, logros |
| `premios` | Premios de concursos y eventos (`/evento premiar` usa esta) |
| `sueldos` | Sueldos de las autoridades |
| `apoyos` | Dotación igual para cada participante de un evento |

Las vías `prestamos` e `intereses` las usa el plugin solo.

### Informe mensual

`/tesoro informe 2026-12` muestra lo emitido por vía, lo recaudado, lo gastado, lo retirado, las correcciones, los préstamos y la circulación. Se guarda en `plugins/PxBTesoro/informes/2026-12.txt` para publicarlo en el Diario Oficial a fin de mes (arts. 17 y 37).

## Préstamos

El jugador pide con `/prestamo solicitar <monto> <semanas> [motivo]` y al titular le llega un aviso. Se resuelve con `/tesoro prestamos` y `/tesoro prestamo aprobar|rechazar`.

- Total a pagar: monto más interés simple por semana, dividido en cuotas semanales iguales.
- La cuota se cobra sola cada 7 días. Si el servidor estuvo apagado, se pone al corriente al arrancar.
- Si no alcanza el saldo, el resto queda como adeudo y se descuenta del siguiente ingreso del jugador.
- Con dos cuotas atrasadas llega un aviso: ya se puede demandar ante el Juez (art. 35).
- Mientras alguien tenga préstamo o adeudo, no puede pedir otro.

## Casa de Comercio

La Casa solo vende (art. 9). Lo que se paga va a los fondos del Tesoro.

El catálogo vive en `plugins/PxBTesoro/tienda.yml`. Trae todos los objetos del juego, uno por línea y todos apagados:

```
  stone: {nombre: "Piedra", precio: 0.016, habilitado: false, existencias: ilimitado, categoria: construccion, catalogos: [general]}
```

| Campo | Qué significa |
|---|---|
| `precio` | Por unidad. Viene de la Tabla Oficial; cambiarlo es modificar la Tabla y requiere aviso de 7 días (art. 10) |
| `habilitado` | `true` se vende; `false` no aparece |
| `existencias` | `ilimitado` (producción del Estado, art. 12) o un número |
| `categoria` | construccion, decoracion, redstone, herramientas, armadura, comida, materiales o varios |
| `catalogos` | En qué catálogos aparece |

Después de editar el archivo, `/casa recargar`. También se puede desde el juego:

| Comando | Qué hace |
|---|---|
| `/casa habilitar <id \| categoria:nombre \| todo>` | Enciende objetos |
| `/casa deshabilitar <...>` | Los apaga |
| `/casa precio <id> <precio>` | Fija el precio por unidad |
| `/casa existencias <id> <número \| ilimitado>` | Fija existencias |
| `/casa buscar <texto>` | Busca el id de un objeto |
| `/casa catalogo` | Lista los catálogos |
| `/casa catalogo <id> crear <nombre>` | Crea un catálogo (cerrado) |
| `/casa catalogo <id> agregar <filtro>` / `quitar <filtro>` | Mete o saca objetos |
| `/casa catalogo <id> abrir` / `cerrar` | Lo abre o cierra a los jugadores |

Los objetos nuevos de 26.3 que no están en la Tabla, y los que valúa el Tesoro (pociones, libros encantados), traen precio 0 y no aparecen hasta que se les pone precio.

## Configuración

Todo está en `plugins/PxBTesoro/`. Después de editar `config.yml`, `/tesoro recargar`. Las tasas, montos y plazos se publican en el Diario Oficial con 7 días de anticipación (art. 37).

| Ajuste | De fábrica | Qué controla |
|---|---|---|
| `titulares` | UUID de OscarCZ | Quién administra el Tesoro |
| `prestamos.tasa-semanal` | 2.0 % | Interés simple por semana |
| `prestamos.monto-maximo` | 1,000 Pr | Máximo por préstamo |
| `prestamos.semanas-maximo` | 8 | Plazo máximo |
| `prestamos.aprobacion-automatica-hasta` | 0 | Préstamos de ese monto o menos se aprueban solos; 0 = todos a mano |
| `ahorro.tasa-semanal` | 0.5 % | Interés semanal del ahorro |
| `ahorro.saldo-maximo-con-interes` | 5,000 Pr | Hasta dónde genera interés |
| `casa.catalogo-predeterminado` | general | Qué abre `/casa` sin argumentos |

| Archivo | Contenido |
|---|---|
| `tesoro.db` | Saldos, movimientos, préstamos, ahorros y existencias. No lo edites ni lo borres; respáldalo con los Backups de Pyro |
| `tienda.yml` | Catálogo de la Casa |
| `informes/` | Un archivo por informe mensual |

## Pendiente

- Solicitudes de venta y pedidos públicos: por ahora el Estado compra a mano con `/tesoro pagar` o `/tesoro emitir ... compras`.
- Sin Vault: otras tiendas (ChestShop) aún no pueden usar los Productos.
- El informe no se publica solo.
