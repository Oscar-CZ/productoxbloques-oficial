# Manuales de administración

Manuales para quien administra el servidor. Los manuales para ciudadanos están en `manuales/` y aparecen dentro del juego en `/biblioteca`.

| Manual | Para quién |
|---|---|
| [tesoro.md](tesoro.md) | Titular del Tesoro: emisión, cobros, préstamos, informe mensual y Casa de Comercio |
| [eventos.md](eventos.md) | Organizadores de eventos: crear, dirigir, premiar y armar equipos |
| [tribunal.md](tribunal.md) | Juez y Administración: procesos, sentencias, ejecución y cautelares |
| [biblioteca.md](biblioteca.md) | Bibliotecario: repositorio oficial, sincronización y documentos oficiales |
| [transporte.md](transporte.md) | Administración: aldeano del ayuntamiento, placas, cupos y precios de monturas |

## Quién administra qué

Ningún control importante depende de ser op. Cada plugin tiene su propia lista en su `config.yml`:

| Plugin | Lista en config.yml | Permiso alternativo (LuckPerms) |
|---|---|---|
| PxB Tesoro | `titulares` | `pxbtesoro.titular` |
| PxB Eventos | `organizadores` | `pxbeventos.admin` |
| PxB Tribunal | `jueces` / `administradores` | `pxbtribunal.juez` / `pxbtribunal.admin` |
| PxB Biblioteca | `bibliotecarios` | `pxbbiblioteca.bibliotecario` |
| PxB Transporte | `administradores` | `pxbtransporte.admin` |

El permiso alternativo solo cuenta si se da a propósito a un jugador o grupo; no lo heredan los op. La consola del servidor siempre puede todo.

Aun así, un op puede usar comandos de Minecraft como `/give` o `/gamemode`. Lo recomendable es que solo el administrador principal sea op y que los cargos se den con permisos.
