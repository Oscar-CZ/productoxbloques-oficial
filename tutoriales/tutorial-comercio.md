# Tutorial: dinero, banco y Casa de Comercio

El dinero del servidor se llama **Productos (Pr)** y lo guarda el **Tesoro del Estado**. No es un objeto que se pueda perder o robar: es un saldo, como una cuenta de banco, y cada movimiento queda registrado.

## Lección 1 · Tu saldo y tu primer pago

**1. Revisa cuánto tienes:** `/saldo`

**2. Págale a alguien.** Ana te vendió 32 bloques de cuarzo por 15 Pr:

```
/pagar Ana 15 cuarzo
```

La palabra del final es el **concepto**: no es obligatoria, pero sirve para recordar por qué fue el pago. Se aceptan decimales, por ejemplo `12.50`.

**Qué debes ver:** que pagaste 15 Pr a Ana. Si está conectada, le llega un aviso.

**3. Revisa tu historial:** `/movimientos` (siguiente página: `/movimientos 2`)

> **Consejo:** Cuando compres algo a otro jugador, paga con `/pagar` y pon un concepto claro. Si después hay un problema, ese registro sirve como prueba ante el Tribunal.

## Lección 2 · Comprar en la Casa de Comercio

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

## Lección 3 · Ahorro y préstamos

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

## Lección 4 · Una cuenta para tu empresa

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

## Errores comunes

- **"Saldo insuficiente"** → revisa `/saldo`; si tienes ahorro, sácalo con `/ahorro retirar`.
- **Le pagué a quien no era** → el Tesoro no deshace pagos. Pide que te lo regrese; si no, es una `/demanda`.
- **Compré y no tengo el objeto** → tenías el inventario lleno: cayó al piso.
- **No puedo pagar desde la cuenta de grupo** → tu papel es "ve"; pide a un titular que te ponga "gasta".
- **Me cobraron sin hacer nada** → puede ser la cuota de un préstamo o una multa. Revisa `/movimientos`.

## Chuleta

`/saldo` · `/pagar <jugador> <monto> [concepto]` · `/movimientos [página]` · `/casa`

`/ahorro` · `/ahorro depositar|retirar <monto>`

`/prestamo solicitar <monto> <semanas> [motivo]` · `/prestamo estado` · `/prestamo abonar <monto>`

`/cuenta crear|agregar|quitar|salir|depositar|pagar|ver|movimientos|lista`
