# Tribunal: denuncias y juicios

El Juez del Estado resuelve los delitos del Código Penal y los pleitos civiles (contratos, terrenos, daños). Todo queda en un expediente con número, por ejemplo **2026-001**, que cualquiera puede consultar.

## Denunciar un delito

- **/denuncia <jugador> <qué pasó>**. Si no sabes quién fue, escribe **desconocido** en lugar del nombre.
- Describe qué pasó, cuándo y dónde. El servidor guarda la hora y el lugar donde estás al denunciar, así que hazlo cerca de donde ocurrió si puedes.
- **/prueba <expediente> <texto o enlace>** agrega pruebas: capturas, videos, testigos.

El Juez tiene 48 horas para admitir o desechar la denuncia.

**Qué no es delito (Código Penal, art. 43).** Que alguien te caiga mal, una opinión o crítica dicha con respeto, que alguien no quiera jugar, comerciar o convivir contigo, la competencia leal y las bromas que todos aceptaron. Una denuncia que solo se base en eso se desecha.

**Conciliación en delitos leves (CPJ art. 12).** Antes de admitir una denuncia por un delito leve, el Juez puede citarlos a conciliación. Cualquiera propone un acuerdo con **/conciliar <expediente> <propuesta>** y el otro lo acepta con **/aceptar <expediente>**. Si aceptan, el caso se cierra sin sanción.

**Faltas a la convivencia (CP arts. 40 a 42).** La falta de respeto y las molestias (bloquear caminos, seguir a alguien para incomodarlo, arrojarle cosas, bromas que no aceptó) son delitos leves. Cualquier otra molestia menor que la ley no describa solo se castiga con amonestación.

**Condescendencia por razón de género o _mansplaining_ (CP arts. 44 a 48).** Explicarle a alguien, por su género, algo que no preguntó y que ya sabe; interrumpirla para volver a explicar lo que dijo; quedarse con sus ideas; descalificar su capacidad o seguir explicando después de que pidió que pararas. Es leve, y grave si se repite tras una amonestación, si va con burlas en público o si lo hace una autoridad. El Juez puede ordenar una disculpa pública.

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

## Duelos

Pelear con otro jugador solo está permitido en un duelo aceptado (Código Penal, arts. 14 y 15). Fuera de eso, dañar a otro es lesiones u homicidio.

**Dos modos:**

- **Normal:** cada quien pelea con lo que trae. Al morir nadie pierde sus cosas ni su experiencia. Dura máximo 10 minutos.
- **Igualado:** se guarda todo lo tuyo (inventario, armadura, vida, hambre, experiencia, efectos y el lugar donde estabas) y los dos reciben el mismo equipo: armadura de oro, espada de hierro, arco con 16 flechas, 2 manzanas doradas y 10 zanahorias doradas. Dura máximo 3 minutos. Al terminar regresas exactamente como estabas, así que no sirve para curarse ni quitarse el hambre. Durante el duelo no puedes tirar, recoger ni guardar cosas.

**Apuesta (opcional, en los dos modos):** al retar puedes poner una cantidad de Productos. Al empezar, el Tesoro cobra esa cantidad a cada uno y la guarda; el que gana se lleva lo de los dos. Si nadie gana (se da por terminado o se acaba el tiempo), se devuelve a cada uno. Es el "pacto registrado antes del combate" del art. 15. Máximo 500 Pr.

| Comando | Qué hace |
|---|---|
| `/duelo <jugador>` | Duelo normal sin apuesta |
| `/duelo <jugador> igualado` | Duelo igualado sin apuesta |
| `/duelo <jugador> normal 50` | Duelo normal con apuesta de 50 Pr cada uno |
| `/duelo <jugador> igualado 50` | Duelo igualado con apuesta |
| `/duelo aceptar` / `/duelo rechazar` | Responder al reto (60 segundos) |
| `/duelo rendirse` | Rendirte: pierdes el duelo (y la apuesta) |
| `/duelo terminar` | Darlo por terminado, sin ganador (se devuelve la apuesta) |
| `/duelo registro [jugador]` | Ver los últimos duelos |

- Tienen que estar a menos de 50 bloques y en modo supervivencia.
- Hay una cuenta regresiva de 3 segundos.
- **Salirse del servidor es rendirse.**
- Nadie de fuera puede pegarle a los duelistas, y ellos no pueden pegarle a nadie más.
- Termina con la muerte, la rendición, cuando cualquiera lo da por terminado o al acabarse el tiempo. Todo daño después ya no es duelo.
- Cada duelo queda registrado con número, modo, apuesta, hora y lugar: sirve de prueba ante el Tribunal.
