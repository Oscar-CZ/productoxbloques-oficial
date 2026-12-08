# Tribunal: denuncias y juicios

El Juez del Estado resuelve los delitos del Código Penal y los pleitos civiles (contratos, terrenos, daños). Todo queda en un expediente con número, por ejemplo **2026-001**, que cualquiera puede consultar.

## Denunciar un delito

- **/denuncia <jugador> <qué pasó>**. Si no sabes quién fue, escribe **desconocido** en lugar del nombre.
- Describe qué pasó, cuándo y dónde. El servidor guarda la hora y el lugar donde estás al denunciar, así que hazlo cerca de donde ocurrió si puedes.
- **/prueba <expediente> <texto o enlace>** agrega pruebas: capturas, videos, testigos.

El Juez tiene 48 horas para admitir o desechar la denuncia.

## Escrito formal con imágenes

El chat del juego no muestra imágenes, así que una demanda o denuncia formal se arma así:

1. **Sube tus pruebas** (capturas o videos) a un lugar con enlace: el canal #tribunal del Discord, Imgur, YouTube o tu GitHub.
2. **Escribe el escrito** en Markdown o LaTeX con hechos numerados, pruebas, fundamento y lo que pides. En el repositorio oficial hay una plantilla: `ejemplos/demanda-formal.md`. Súbelo a GitHub o a un gist secreto.
3. **Presenta** la denuncia o demanda corta en el juego con **/denuncia** o **/demanda**; te da un número de expediente.
4. **Importa el escrito** con **/doc importar <enlace>** y compártelo con el Juez y con la otra parte: **/doc compartir <id> <jugador>**.
5. **Agrégalo al expediente**: **/prueba <expediente> Escrito formal doc:<id>**, y cada imagen o video con **/prueba <expediente> <enlace>**.

En **/expediente** los enlaces y los `doc:` se pueden abrir con un clic, y en #tribunal del Discord las imágenes se ven directamente. Dentro del libro, las imágenes aparecen como "[imagen]"; el botón **Ver la fuente** al final abre el escrito completo con imágenes en GitHub.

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

## La audiencia

Si alguien la pide, el Juez cita a audiencia en el servidor o en un canal de voz. Dentro del servidor, al entrar a la **sala de audiencias**:

- Se guarda todo tu inventario, armadura, cofre en mano, experiencia y efectos, y quedas **sin nada**.
- Quedas **quieto** en tu lugar (puedes mirar alrededor), **invulnerable** y **sin poder atacar**, romper, poner o usar nada.
- Solo puedes hablar en el chat y usar /contestar, /prueba, /aceptar, /expediente y los mensajes privados.
- Al terminar recuperas **exactamente** lo que tenías y regresas a donde estabas. Si te desconectas o se reinicia el servidor, no pierdes nada: se te devuelve al entrar.

El orden es: habla el denunciante, luego el denunciado, se revisan pruebas y testigos, alegatos finales y el Juez cierra.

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
