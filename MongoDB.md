## Colecciones en MongoDB

Se crearán dos colecciones principales en MongoDB que almacenarán los datos esenciales del juego:
<br>

### Jugadores

Almacena información de los jugadores:

| Campo      | Tipo    | Descripción                              |
|------------|---------|------------------------------------------|
| `idUsuario`| Integer | Id del usuario                           |
| `username` | String  | Nombre del jugador                       |
| `email`    | String  | Correo del jugador                       |
| `telefono` | String  | Telefono del jugador                     |
| `pais`     | String  | País del jugador                         |
| `fecha`    | Dare    | Fecha de creacion                        |
| `nPartidas`| Integer | Numero de partidas jugadas               |
| `victorias`| Integer | Numero de partidas ganadas               |

<br><br>
---
<br>

### Historial de Partidas

Contendrá el historial de partidas jugadas:

| Campo               | Tipo     | Descripción                                         |
|---------------------|----------|-----------------------------------------------------|
| `idPartida`         | Integer  | Id de la partida jugada                             |
| `fecha`             | Date     | Fecha y hora de la partida                          |
| `puntuacion`        | Integer  | Puntos totales obtenidos                            |
| `jugadores`         | Integer  | Número total de jugadores en la partida             |
| `equipoGanador`     | String   | Nombre del equipo ganador de la partida             |

<br><br>
---

## Algoritmo y criterios de puntuación

Se establecerá un sistema dinámico de puntuación basado en acciones clave durante la partida:

| Acción                                      | Puntos otorgados        |
|---------------------------------------------|-------------------------|
| Abrir puerta con llave                      | +10 puntos              |
| Tiempo controlando la bandera               | +1 punto por segundo    |
| Captura de bandera                          | +50 puntos              |
| Devolver bandera a base                     | x2 puntos               |

<br><br><br>

> Nada de esto es final y pueden haber cambios.