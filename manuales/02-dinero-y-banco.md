# Dinero y banco

El Tesoro del Estado lleva tu saldo de Productos (Pr). Todo movimiento queda registrado.

## Tu saldo y tus pagos

- **/saldo** muestra cuánto tienes.
- **/pagar <jugador> <monto> [concepto]** le paga a otro jugador. Ejemplo: /pagar Ana 25 renta del local
- **/movimientos [página]** muestra tu historial: lo que pagaste, lo que recibiste y de quién.

Los montos aceptan hasta dos decimales, por ejemplo 12.50.

## Cuentas de grupo

Sirven para empresas, familias o equipos que comparten dinero.

- **/cuenta crear <nombre>** crea la cuenta. Tú quedas como titular.
- **/cuenta agregar <nombre> <jugador> [titular|gasta|ve]** agrega a alguien. Solo los titulares pueden hacerlo.
- **/cuenta quitar <nombre> <jugador>** quita a un miembro. **/cuenta salir <nombre>** te sales tú.
- **/cuenta depositar <nombre> <monto>** pasa dinero de tu saldo a la cuenta.
- **/cuenta pagar <nombre> <jugador> <monto> [concepto]** paga desde la cuenta.
- **/cuenta ver <nombre>**, **/cuenta movimientos <nombre>** y **/cuenta lista** muestran el estado.

Los roles son:

- **titular:** hace todo, incluido agregar y quitar miembros.
- **gasta:** puede pagar desde la cuenta.
- **ve:** solo puede consultar.

## Préstamos del Estado

El Estado presta Productos con interés semanal.

- **/prestamo solicitar <monto> <semanas> [motivo]** pide un préstamo. El Tesoro lo revisa y lo aprueba o lo rechaza.
- **/prestamo estado** muestra cuánto debes y cuándo es tu siguiente cuota.
- **/prestamo abonar <monto>** paga por adelantado.

Las condiciones (tasa, monto máximo y plazo máximo) las publica el Tesoro. Al pedirlo, el servidor te dice cuánto pagarías cada semana.

Cada semana la cuota se cobra sola de tu saldo. Si no te alcanza, queda como adeudo y se cobra en cuanto recibas dinero. Deber dos cuotas permite que el Estado te demande ante el Tribunal, conforme a la Ley de Comercio y Moneda.

## Ahorro

- **/ahorro** muestra tu cuenta de ahorro.
- **/ahorro depositar <monto>** y **/ahorro retirar <monto>** mueven dinero entre tu saldo y tu ahorro.

El ahorro gana interés cada semana, hasta el saldo máximo que fije el Tesoro. Lo que pase de ese máximo se guarda pero no gana interés.
