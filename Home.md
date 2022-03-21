# Proyecto ARSW 2022-1 

## Titulo:

### Aventura del Mapa (adventure map)

### Integrantes: 

- Cristian Castellanos
- Diego Gonzalez
- Eduardo Ospina

###  Resumen:

La idea del proyecto es crear mapas definidos que funcionen como tablero para los jugadores. La dinámica del juego es conquistar la mayor parte del mapa ya sea haciendo alianzas con distintos jugadores o haciéndose paso a través de combates.

### Objetivos

 1. Generar jugadores que tengan inteligencia propia para tomar las decisiones dentro del campo de juego
 2. Crear un juego concurrente donde este soporte las peticiones de una gran cantidad de jugadores sin que este tenga fallos
 3. Actualizar el juego en tiempo real para que este no afecte las decisiones de los jugadores de acuerdo con las estadísticas de los contrincantes dadas 
    en la base de datos

### Descripción:

El proyecto nace en vista que el ejemplo más puro sobre concurrencia y desarrollo en tiempo real son los videojuegos multijugador. Se busca que los jugadores sean capaces de tomar sus propias decisiones en vista a las capacidades de sus adversarios. Estos también se tendrán que enfrentar a distintos monstruos los cuales estarán patrullando el mapa en busca de jugadores a los cuales derrotar. La concurrencia se aplica en este juego en el momento en que los jugadores empiezan a jugar, pues estarán en constante interacción con el mapa y sus funciones, por ejemplo con la función de movimiento o con las funciones de decisión. Para el caso de tiempo real, tanto los jugadores como los monstruos van a estar en constante movimiento, así como la actualización de las estadísticas durante la lucha. También se va recopilando la información del jugador para que este pueda ir revisando sus estadísticas. Por último se cuenta con un administrador(bot), que, de acuerdo con las estadísticas de los jugadores, puede estar generando monstruos cerca de estos en tiempo real y en caso que las estadísticas de bajas sea alta, este pueda cambiar la dificultad de los monstruos haciéndolos un reto más interesante para los jugadores o crear un monstruo jefe que obligue a hacer alianzas entre distintos grupos o personas.


### Historias de usuario:
