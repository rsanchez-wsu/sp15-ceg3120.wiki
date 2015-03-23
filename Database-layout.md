# Available Data Points
Information which we can save from the server's instance of a game to a database. The scope of that information is in parenthesis.
*  gameID (game)
*  startTime, stopTime(game)
*  PlayerID (game)
*  PlayerName (github-or email, used to link players across game instances) (game?/all games?)
*  Player position x,y (turn)
*  player health (turn)
*  player status (turn)
*  player IP, port (game)
*  player connect/disconnect time (game)
*  move count/ unused move points  (game)
*  shot count/damage count/miss count/ hit count(per game)
*  kill count(game)
*  map info/data (game) 
*  commands/sequence (per turn)
*  turn count (game)
*  game winner (game)
*  time interval (turn?)
 
# statistics
Information we are interested in, and can generate from our datapoints
*  most wins(all games)
*  most kills (all games/per game)
*  most most deaths (all games)
*  most accurate(all games/per game)
*  most damage(all games/per game)
*  average game duration(per game)
*  shortest and longest game(all games)

# Database Structure 
### game table
*   uuid(pk) [char]
*   start time[date]
*   stop time [date]
*   server listen addr [char]
*   server listen [int]

### client table
*   playerName [char] >composite pk
*   game uuid [char]  >composite fk
*   played ID [int]
*   client IP [chr]
*   client connect time [date]
*   client disconnect [ date]
  
### command table
*  command uuid [char]   >composite pk
*  command seq# [int]    >composite
*  command [char]
*  Active player ID [int]

 
### status table
*  game UUID  [char] fk
*  command seq# [int]
*  player ID [int]
*  player position x[int]
*  position y[int]
*  player health [int]
*  player status [char]