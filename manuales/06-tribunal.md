# Tribunal: denuncias y juicios

El Juez del Estado resuelve los delitos del Código Penal y los pleitos civiles (contratos, terrenos, daños). Todo queda en un expediente con número, por ejemplo **2026-001**, que cualquiera puede consultar.

## Denunciar un delito

- **/denuncia <jugador> <qué pasó>**. Si no sabes quién fue, escribe **desconocido** en lugar del nombre.
- Describe qué pasó, cuándo y dónde. El servidor guarda la hora y el lugar donde estás al denunciar, así que hazlo cerca de donde ocurrió si puedes.
- **/prueba <expediente> <texto o enlace>** agrega pruebas: capturas, videos, testigos.

El Juez tiene 48 horas para admitir o desechar la denuncia.

## Si te denuncian

Te llega un aviso (en el juego y en #tribunal del Discord). Tienes **3 días** para:

- **/contestar <expediente> <tu versión>**
- **/prueba <expediente> <...>** con tus pruebas.
- **/audiencia <expediente>** si quieres que haya audiencia.
- **/aceptar <expediente>** si reconoces lo que hiciste: se resuelve rápido y, si reparas el daño, la pena puede bajar hasta la mitad.

Si no contestas, el juicio sigue sin ti.

## Demandas civiles

- **/demanda <jugador> <qué reclamas>** para contratos incumplidos, límites de terreno o daños.
- Primero hay **conciliación**: cualquiera propone un acuerdo con **/conciliar <expediente> <propuesta>** y la otra parte lo acepta con **/aceptar <expediente>**. El acuerdo vale como sentencia.
- Si no hay acuerdo, sigue un juicio igual al penal, pero sin penas: solo se ordena cumplir, restituir o pagar.

## Sentencia y penas

El Juez dicta sentencia con los hechos, las pruebas, los artículos y la resolución. Las penas posibles son amonestación, multa, decomiso de parte del inventario, trabajo en obras públicas, suspensión de acceso, destierro y destitución (Código Penal, art. 9). Toda condena incluye reparar el daño.

- Las multas y la reparación se cobran solas de tu saldo en cuanto te alcance; tienes hasta 7 días.
- Si no pagas a tiempo, el Juez puede ordenar decomiso o proceder por desacato.

## Revisión por jurado

Si la sentencia es por delito grave o muy grave, impone destierro, o es civil de más de 200 Pr, puedes pedir revisión en **3 días**:

- **/revision <expediente> <por qué es injusta>**
- Se sortean 3 ciudadanos como jurado. Mientras deciden, la sentencia no se ejecuta.
- Si sales sorteado: lee el expediente y vota **/jurado <expediente> confirmar | modificar | revocar [razón]**.

## Consultar

- **/expediente <número>** muestra el expediente; **[Leer completo]** lo abre como libro.
- **/expedientes** muestra los tuyos.
- **/sentencias** es el Registro de Sentencias público.
- **/antecedentes <jugador>** muestra sus condenas firmes.

## Recusar al Juez

Si el Juez tiene interés en tu asunto o un vínculo con la otra parte: **/recusar <expediente> <motivo>**. Si procede, se sortea un juez suplente.
