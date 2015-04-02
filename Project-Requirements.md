# Overview

## Project Name and Overall Objective

This is the project requirements specification for the **Turn Tanks: Ultimate Destruction** project.

**Turn Tanks: Ultimate Destruction** is a multi-player, networked, turn-based strategy game in which each player moves a tank around a map and attacks other players while trying to be the last remaining tank on the map.

**Turn Tanks: Ultimate Destruction** consists of two primary components: a game server and a game client.  Each component will be network capable, will have a graphical user interface (GUI), will be minimally configurable, and will capable of saving relevant state information in a persistent data store.

## Educational Objectives

The primary purpose for this project is to achieve specific educational objectives for the students at Wright State University in CEG 3120/5120 during the Spring 2015 semester.

Objectives not specific to Java:
- Learning to work on code written by someone else
- Learning to implement specifications written by someone else
- Collaborating as an individual member of a team
- Collaborating as teams of teams
- Learning to work with the tools and processes used by professional software developers

Objectives specific to Java:
- Advanced Swing
- eXtensible Markup Language (XML)
- Network Programming
- Database Programming with Java Database Connectivity (JDBC)
- JavaBeans
- Remote Objects with Remote Method Invocation (RMI)

Ordinarily, a specification document like this one would be restricted to the functional characteristics of the software.  However, there are specific aspects of the Java language and framework which must be covered by this project to achieve the stated educational objectives.  As a result, this specification will in many places prescribe specific aspects of the implementation.  However, to keep this particular document from becoming too bloated, the prescribed implementation details are discussed in more depth in the [[Implementation Guidelines|Implementation-Guidelines]] document.

# Scenarios

This section lays out some notional scenarios for how the game will function.

## Scenario 1: Running the Game Server

The game administrator is someone who wants to host a game for one or more players by providing the necessary resources by hosting an instance of the game server.  (The game administrator may also be a player in the game.)

James is a Java hacker and he likes to play around with bleeding edge projects.  He has a very powerful 486 PC which he is pretty sure he can use to host a game server.  James uses an XML configuration file to specify the configuration parameters for the game server application.  The configuration parameters include the IP address and the TCP port on which the game server application should listen for client connections, the required/maximum number of clients (i.e., how many clients are required for the game to start), and the minimum number of clients (i.e., the number of clients at which the game is considered over and a winner declared).

James starts an instance of the game server application, which launches the game server administration console.  The console displays the status of the current game, including whether the game is waiting to start, in progress, or complete; the list of completed games; the database connection status; the avatar, identity, and connection details of each connected player (if any); and the status of each connected player (whether or not it is that player's turn, a countdown timer showing the time remaining for the current player to complete his or her turn, the player's position on the game map, and the player's remaining health).

The console allows James to monitor the progress of the current game, terminate a game in progress, and view the final status of completed games.  The console does not display or render the current game map so as to not give him an unfair advantage if he decides to join as a player while simultaneously being the game administrator.

James thinks it is pretty cool to be able to run such an excellent game server.

## Scenario 2: Connecting to the Game as a Player

Annika is very excited about playing a new game that her friend Junechi sent her.  She gets the IP address and TCP port information from him (10.229.154.17:9703) and configures her game client appropriately.  She fires up the application and it is able to successfully connect to the game server.  She is the 6th player to join the game.  After a waiting one more minute, two other players have joined the game and the server declares that the game has started and that she has been randomly assigned position number 4 in the turn sequence.

The game client application displays the game map with Annika's tank shown at its starting position.  The area immediately around her tank is revealed, and the remainder of the map is darkened.  The user interface also shows the names and avatars of the other players connected to the game, as well as each player's place in the turn sequence.

On each turn, Annika moves her tank around the map (with more of the map being revealed with each movement) until she sees an enemy tank.  When she sees the enemy tank, Annika decides to attack.  After several turns of Annika and her opponent firing at each other, Annika is successful in destroying the opponent.  Annika continues navigating the map destroying the other tanks that she finds.  In then end, though badly damaged, Annika's tank is the last one remaining and the game server declares her the winner.

Annika is thrilled to have vanquished so many foes.

## Scenario 3: Connecting to a Non-existent Game Server

Francisco decides he wants to connect to a game server that Brenda told him was running on IP address 10.229.154.17 on TCP port 9703.  Francisco configures his game client application using the XML configuration file.  Unfortunately, he incorrectly enters the IP address as 10.229.154.71.  When he launches the game client, the connection attempt times out and the application shows him a dialog stating that it was unable to connect to the game server.

Francisco is heartbroken because he considers himself a brilliant military tactician and he was certain he would soundly trash all other opponents.

# Goals and Non-Goals

This section discusses the goals and non-goals of the project from a function perspective.  The purpose for discussing these goals and non-goals here is to give students some guidance for where development effort should be focused.

## Goals

The goals of this project are to produce a simple to play game with simple graphics that helps students achieve the aforementioned educational objectives over the course of the semester and, above all, to have fun while doing it.

## Non-goals

The non-goals of this project (i.e., the things that are to be avoided) include anything which might divert excessive time and effort from the core educational objectives of the project.  These things might include, but are not limited to, focusing too much effort on elaborate graphics, advanced game play, advanced artificial intelligence, etc.  While all of these areas are indeed very interesting, the instructor feels that focusing on them during the course of the academic term will potentially distract from achieving the stated educational objectives.  That said, if students feel that the specific required topics have been adequately covered and their relevant parts implemented in the application, they may feel free to coordinate approval from the instructor to work on an area that would be considered a non-goal.

# Architecture

This section describes the high-level network architecture, the architecture of the game server, and the architecture of the game client.

## Network Architecture

The **sp15-ceg3120** project will support a single game server, to which multiple game clients (1 to n) may connect via TCP/IP, as in the network architecture diagram:

![Network Architecture Diagram](https://github.com/rsanchez-wsu/sp15-ceg3120/raw/master/docs/spec/images/network_architecture.png)

## Game Server Architecture

The **sp15-ceg3120** game server will consist of a server application (daemon) with a graphical user interface (GUI) component, a database component, a game engine component, and an XML configuration parser component, as in the game server architecture diagram:

![Game Server Architecture Diagram](https://github.com/rsanchez-wsu/sp15-ceg3120/raw/master/docs/spec/images/game_server_architecture.png)

## Game Client Architecture

The **sp15-ceg3120** game client will consist of a client application with a GUI component, an XML configuration parser component, and a simple artificial intelligence (AI) component, as in the game client architecture diagram:

![Game Client Architecture Diagram](https://github.com/rsanchez-wsu/sp15-ceg3120/raw/master/docs/spec/images/game_client_architecture.png)

# User Interface Specification

This section describes the user interfaces of the game server and the game client, as well as the various interactions that the user is expected to be able to have with the applications.

## Game Server Interface Specification

The discussion in this section will refer to this screen mockup:

![Game Server Interface Mockup](https://github.com/rsanchez-wsu/sp15-ceg3120/raw/master/docs/spec/images/game_server_admin_console_mockup.png)

The game server administrative console consists of two primary content areas:
 - A pane on the left which displays in tree form the history of games played on that particular server
 - A pane on the right which displays the state of whichever game (current or historical) is selected in the left pane

The user will be able to manipulate the divider between the two panes to make one side or the other larger or smaller with a corresponding offset on the opposite side.

At the bottom of the window is a status bar which displays the status of the database connection and the status of the selected game.

The database status part of the status bar will display the name of the database to which a connection has been established or to which a connection has been attempted, along with an area filled in green, yellow, or red, depending upon the health of the connection.  Green signifies that the connection was established and everything is functioning as expected.  Yellow signifies that there is some sort of degradation with the database connection.  It is not anticipated that the yellow status will be used in the initial implementation.  Red signifies that the connection attempt failed, or that an established connection has been abnormally terminated and is no longer active.

The game part of the status bar will display the status of the currently selected game.  If no game is currently selected, this part of the status bar will be blank.  The _Waiting_ status indicates that the currently selected game has not yet started because it is waiting for a sufficient number of players to join the game.  The _In Progress_ status indicates that the currently selected game is under way.  The _Complete_ status indicates that the currently selected game is complete and has been archived.

The left pane of the interface is called _Game History_ and lists the games on this server in a tree structure.  The top-level of the tree structure contains two items: _Current_ and _Previous_.  Under the _Current_ item, is a list of games which are either waiting on enough participants or currently under way.  The initial implementation of the game server will support only one game at a time.  The _Previous_ item will contain an item for each day on which games have previously been played in reverse chronological order (i.e., most recent date at the top, oldest date at the bottom), possibly including the current day if games have previously been played on the current day.  The item corresponding to each day will contain a listing of the games played on that day, with the listing being in reverse chronological order (i.e., most recent game at the top, oldest game at the bottom).  The pane will cause horizontal and/or vertical scrollbars to appear if necessary to allow the user to see all the content in the pane.  Only the game items will be selectable.  The user will not be allowed to select either the _Current_, _Previous_, or date items in the tree.

The right pane of the interface is called _Game Details_ and displays the details of the currently selected game.  If no game is selected this pane will remain blank.  Once a game is selected, the participants in that game are displayed in the _Game Details_ pane.  If the game is a previous game, then the view is static and will not change; it will simply display the status of each player at the conclusion of that game.  If the game selected is a _Waiting_ game, i.e., it is waiting for enough participants in order to start, the display will show the currently joined players and will update to show each new player as he or she joins the game.  If the game selected is an _In Progress_ game then the current players are displayed in the right pane, and the status is updated after each player's turn to reflect the current status of the game.

## Game Client Interface Specification

The discussion in this section will refer to this screen mockup:

![Game Client Interface Mockup](https://github.com/rsanchez-wsu/sp15-ceg3120/raw/master/docs/spec/images/game_client_console_mockup.png)

The game client console consists of two primary areas:

 - A pane at the top which displays the current rendering of the game map
 - A pane at the bottom which displays the current game status, current player status, and the status of other participants in the game

The game map pane displays the entire game map (64x64 squares).  Areas of the map not yet visited or seen by the player are blacked out.  Areas previously visited or seen by the player but no longer in the current field of view are shown greyed out.  The greyed out tiles will display what the player has most recently seen at that tile.  The area immediately around the player's tank, within the field of view, is shown in color.  Both greyed out areas and color areas display grid lines.  If the user's window is sized such that the entire map cannot be displayed, veritcal and/or horizontal scroll bars will be added to allow the user to selectively view parts of the map.

The bottom pane is subdivided into two areas.  The upper area displays the status of the current game and the current player.  The lower area displays the status and select information about the other players in the game.

The game status information displayed in the upper status area includes the current status of the game (_Waiting_, _In Progress_, or _Complete_), information about the connection to the server (IP address and connection status), and the number of players remaining in the game.  The player status information displayed in the upper area includes the player's number in the turn sequence, the player's remaining health, the player's numeric position coordinates on the game map, and the player's current state (_Wait_, _Active_, or _Dead_).  If the player's current state is _Active_ then a timer is displayed showing how much time the player has remaining to make his or her move.

The lower status area displays select information about all the players in the game.  Specifically, an avatar for each player, the player's status (_Alive_ or _Dead_), with _Dead_ being indicated by a red _X_ over the player's avatar, and the player's position the last time that the current player was able to see the other player are all displayed inside a status square for that player.  If the other player is in the current player's field of view, then the other player's position is updated on each turn until the other player leaves the current player's field of view.  The currently active player is indicated by a green border highlight in the square corresponding to the active player.  When the game is completed and the server reports the winner, a gold trophy icon is superimposed over the winning player's status square at the bottom of the window.

# Gameplay Specification

This section describes how the game is intended to function.  The gameplay of the **sp15-ceg3210** project is intended to be simplistic.  The description in this section will guide development of a game engine, the development of underlying representations of the various game elements (objects that represent the game map, the players, overall game, etc.), and the development of network communication protocols to support the gameplay.  The simplicity will allow the students to develop a relatively complete game experience without focusing too much time and effort on deep aspects of very complex gameplay mechanics and interactions.

## Starting the Game

The server will start up and immediately begin listening for clients on TCP port 9703.  By default, the server will listen on all available interfaces.  The specific address or addresses to which the server will bind can be customized in the XML configuration file.  The TCP port on which to listen can also be customized in the XML configuration file.

The server will listen for up to five minutes for enough clients to connect.  The timeout value can be customized in the XML configuration file.

The game requires eight clients to be connected.  Each time a client connects, the server reports to all connected clients the identity of the newly connected player (so that their client applications can render an appropriate status block).  If more clients are still needed, the server sends a message with the time remaining for new clients before the game is aborted.  When the eighth client joins, the server sends a message to all the clients indicating that the game has started.

## The Game Map

The game will consist of a square map 64 cells high by 64 cells wide.  Each cell will be 32 pixels high by 32 pixels wide.  Each cell may contain one of 5 terrain types: _plain_, _hills_, _forest_, _mountain_, or _lake_.

## Field of View

Each player can see a 9 cell by 9 cell area centered on the player's tank.  At the conclusion of each player's turn, the server will send each player an update for its field view.  Additionally, the currently active player receives an update after each movement.  When the active player receives a field of view update, any previously visible areas that are no longer in the new 9 cell by 9 cell field of view are greyed out and the all the visible cells in the 9 cell by 9 cell field of view are updated.  The greyed out tiles show what the player has most recently seen in that tile.

The 9 by 9 field of view may be impacted in the following ways:
 - Forests and hills reduce by half the remaining field of view in that direction
 - Mountains block the field of view in that direction

For example, a player is on a square, with the following terrain types in succeeding cells to the east: _plain_, _lake_, _lake_, _plain_, _hills_.  In this scenario, the player will see the _plain_, _lake_, _lake_, and _plain_ cells.  The _hills_ cell is past the field of view, so the player cannot see it.  In a different scenario, the player is on a square with the following terrain types in succeeding cells to the east: _hills_, _plain_, _forest_, _lake_, _lake_.  The player will see the _hills_, _plain_, and _forest_ cells.  After the _hills_ cell, the player would ordinarily see 3 more cells.  However, the presence of the _hills_ cell in that direction reduces the remaining visible range to `ceiling(3/2)`, or 2.  As a result, beyond the _hills_, the player can see the _plain_ and the _forest_, but no further.  In yet a different scenario, the player is on a square with the following terrain types in succeeding cells to the east: _hills_, _mountain_, _lake_, _plain_, _plain_.  The player can see the _hills_ and _mountain_ cells, but no further because the _mountain_ terrain type blocks further view.

It is the responsibility of the server to calculate the cells that are visible to each player prior to each update so that only that part of the game map is sent that player on each update.

## Player Timeout Clock

When a player's turn arrives, 30 seconds are allocated for the player to perform the actions of his or her turn.  The 30 second timeout clock is configurable in the server's XML configuration file.  If the player does not complete all of his or her desired actions in the available 30 seconds, the remainder of the turn is forfeit.  If the player takes no action at all during the 30 second timeout period, the server disqualifies the player from the game.  The player can no longer control his or her tank and no movements are allowed for that tank.  Other players may attack the immobile tank.

## Player Actions

The player can _attack_, _move_, _pass_, and/or let the clock expire.

### Attack

The player is allowed one attack per turn.  The attack must be made before any movement is made.  The player can attack any other player in the field of view.  The probability of hitting an opponent is dependent on how many cells away the opponent is located.  The probabilities are:

 - 1 cell: 80%
 - 2 cells: 40%
 - 3 cells: 20%
 - 4 cells: 10%

Damage is variable, with the damage range being 4 to 10 points per hit.  Distance does not affect the damage amount.

After the attacker fires, whether or not the defending tank has been destroyed it is guaranteed a counterattack.  The probability of hitting the attacker is dependent on distance, exactly as it is for the attacker.  However, the damage range is reduced by 50%, so that the possible damage on counterattack is 2 to 5 points.  Immobilized tanks belonging to players which have timed out from the game are able to counterattack.

### Movement

Each tank will have 4 movement points per turn.  Each of the terrain types has has the following movement costs:
 - _plain_: 1 point
 - _hills_: 2 points
 - _forest_: 2 points

The _mountain_ and _lake_ terrain types are not passable and players are not permitted to move into game map squares with those terrain types.  Players are not permitted to move into a square already occupied by another player.  Once any movement is made, no attacks are permitted for the rest of that player's turn.

### Pass

The player is permitted to _pass_ for all or part of his or her turn.  If the player performs any other action in the turn (i.e., _attack_ or _move_) then the _pass_ has the same effect as allowing the timeout clock to expire.  However, if no other action is taken in the turn, the player must _pass_ in order to not be removed from the game by the server.

### Timeout Clock Expiration

If the player's 30 second (or as specified by the server) clock runs out, then the rest of the player's turn is forfeit.  If the player took no action during the turn (i.e., no _move_ or _attack_ actions), then the server removes the player from the game and immobilizes the player's tank.  Play proceeds without the removed player.

## Player Health

Each player begins the game with 50 health points.  Health points are lost when opponents successfully attack the player.  There is no way to regain health points.

## Nice-To-Have's

1. The ability to sort the player list/table on the server by individual attributes such as health, time-in-game, score, hit/miss ratio, etc.