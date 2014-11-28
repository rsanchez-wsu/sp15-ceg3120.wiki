# Overview

## Project Name and Overall Objective

This is the project requirements specification for the **sp15-ceg3120** project.  The name **sp15-ceg3120** will serve as a codename until the class can choose a more suitable name.

The **sp15-ceg3120** project is a multi-player, networked, turn-based strategy game.

The **sp15-ceg3120** project consists of two primary components: a game server and a game client.  Each component will be network capable, will have a graphical user interface (GUI), will be minimally configurable, and will capable of saving relevant state information in a persistent data store.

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

Ordinarily, a specification document like this one would be restricted to the functional characteristics of the software.  However, there are specific aspects of the Java language and framework which must be covered by this project to achieve the stated educational objectives.  As a result, this specification will in many places prescribe specific aspects of the implementation.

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