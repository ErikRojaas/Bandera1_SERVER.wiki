## Colecciones en MongoDB

Se crearán dos colecciones principales en MongoDB que almacenarán los datos esenciales del juego:
<br>

### Jugadores

Almacena información de los jugadores:

| Campo           | Tipo    | Descripción                                                 |
|-----------------|---------|-------------------------------------------------------------|
| `idUsuario`     | Integer | Id del usuario                                              |
| `username`      | String  | Nombre del jugador                                          |
| `email`         | String  | Correo del jugador                                          |
| `telefono`      | String  | Teléfono del jugador                                        |
| `pais`          | String  | País del jugador                                            |
| `fechaRegistro` | Date    | Fecha de creación del usuario                               |
| `nPartidas`     | Integer | Número de partidas jugadas                                  |
| `victorias`     | Integer | Número de partidas ganadas                                  |
| `derrotas`      | Integer | Número de partidas perdidas                                 |
| `muertes`       | Integer | Número de veces que el usuario ha muerto                    |
| `bajas`         | Integer | Número de jugadores que ha matado el usuario                |
| `banderasABase` | Integer | Número de veces que el usuario ha llevado la bandera a base |
| `validated`     | Boolean | Booleano que muestra si el usuario está validado o no       |

<br><br>
---
<br>

### Historial de Partidas

Contendrá el historial de partidas jugadas:

| Campo               | Tipo     | Descripción                                               |
|---------------------|----------|-----------------------------------------------------------|
| `idPartida`         | Integer  | Id de la partida jugada                                   |
| `fecha`             | Date     | Fecha y hora de la partida                                |
| `totalPuntos`       | Integer  | Puntos totales obtenidos                                  |
| `puntosGanador`     | Integer  | Puntos obtenidos por el equipo ganador                    |
| `jugadores`         | Integer  | Número total de jugadores en la partida                   |
| `idEquipoGanador`   | Integer  | Id del equipo ganador de la partida                       |
| `muertesTotales`    | Integer  | Número de muertes totales de jugadores                    |
| `banderasABaseTotal`| Integer  | Número total de veces que se ha llevado la bandera a base |
| `espectadores`      | Integer  | Número de espectadores totales                            |



<br><br>
---
<br>

### Equipos

Contendrá datos sobre los equipos:

| Campo               | Tipo     | Descripción                                               |
|---------------------|----------|-----------------------------------------------------------|
| `idEquipo`          | Integer  | Id de la partida jugada                                   |
| `victorias`         | Integer  | Número total de victorias del equipo                      |
| `derrotas`          | Integer  | Número total de derrotas del equipo                       |
| `totalPuntos`       | Integer  | Puntos totales obtenidos en todas las partidas            |
| `promedioPuntos`    | Integer  | Promedio de puntos por partida                            |
| `totalJugadores`    | Integer  | Número total de jugadores que han jugado en el equipo     |



<br><br>
---
<br>

### Jugadores y Equipos

Contendrá la relación sobre los equipos y jugadores:

| Campo               | Tipo     | Descripción                                               |
|---------------------|----------|-----------------------------------------------------------|
| `idJugadorEquipo`   | Integer  | Id del registro                                           |
| `idJugador`         | Integer  | Id del jugador                                            |
| `idEquipo`          | Integer  | Id del equipo en el que juega el jugador                  |
| `idPartida`         | Integer  | Id de la partida en la que ha jugado en ese equipo        |
| `ganada`            | boolean  | Guarda si el jugador ha ganado la partida                 |
| `puntos`            | Integer  | Guarda los puntos del equipo en esa partida               |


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
| Eliminar a un rival                         | +15 puntos              |
| Muerte del jugador                          | -15 puntos              |

<br><br><br>

> Nada de esto es final y pueden haber cambios.