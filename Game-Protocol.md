## Client Messages

`CONNECT $[<player-name>] - sent to the server to join the game`

`ACTION MOVE|ATTACK|PASS $<map-coordinates> - sent to the server to perform an action`

`CHAT $<message> - a message to broadcast to every player`

`QUIT $[<reason>] - sent to the server to quit the game`

## Server Messages

Game initiation:

`WELCOME $<player-number> <player-name> <starting-location> - sent to the indivdual player that has just joined`

`PLAYERS PRESENT $<player1-name> <player1-number> ... <playerN-name> <playerN-number> - sent to every player each time a client connects/disconnects or a player dies (play proceeds in the order of the PLAYERS PRESENT message)`

`SORRY - GAME IN PROGRESS $`

`GAME STARTED $- sent to all clients simultaneously`

`GAME ENDED $<player-name> <player-number> WINS - sent to all clients simultaneously`

Game play:

`MAP INFO $<map-coordinates> <terrain-type> EMPTY|<player-number> EMPTY|<player-status> ... <map-coordinates> <terrain-type> EMPTY|<player-number> EMPTY|<player-status> - sent to all clients simultaneously, but each client only receives information about the part of the map it can see`

`player status format - HEALTH:<health>/STATE:<state>`

`GO $<player-number> TIME <seconds-remaining> - sent to all clients simultaneously; sent repeatedly every five seconds until the player takes action or time runs out`

`CHAT FROM $<sending-player-number> <message> - sent to all clients simultaneously`

`ILLEGAL ACTION $- sent to the individual player trying to perform an illegal action`

`PLAYER MOVED $<player-number> <map-coordinates> - sent to all clients that can see this player in their field of view`

`MOVE POINTS REMAINING $<points> - sent to active player`

`PLAYER ATTACKING $<player-number> - sent to all clients simultaneously`

`ATTACK HIT|MISS $<player-number> <damage-amount> - sent to all clients that can see this player in their field of view`

`INVALID MESSAGE $- sent to the specific client that sent an incorrect or ill-formed message`