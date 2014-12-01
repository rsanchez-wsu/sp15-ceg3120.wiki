This page discusses implementation details as they pertain to using specific features of the Java language in the **sp15-ceg3120** project.  These details are deliberately documented here instead of directly in the [[Project Requirements|Project-Requirements]] in order to allow the implementation details which are driven by the course material to be centralized and also to prevent the requirements document from becoming bloated with non-functional matters.

# By Topic

This section describes specific implementation matters by course topic.

## Swing

The specific Swing elements that must be used at some point in the application include: lists, tables, trees, text components, progress indicators, and component organizers (split panes, tabbed panes, etc.).

## Networking

The specific aspects of network programming that must be included in the application include: client connecting to server, server listening for new connections, server serving multiple simultaneous client connections, and communication protocol.

## XML

The specific aspects of XML that must be included in the application include: parsing XML documents, validating XML documents, and generating XML documents.

## Database Programming

The specific aspects of database programming that must be included in the application include: use of JDBC to connect to a database, execution of SQL statements, working with SQL results sets, and transactions.

In order to simplify the application and to reduce the need to add another networked layer, we will utilize the [Apache Derby](http://db.apache.org/) database.  If you are using the Oracle properietary JVM, an implementation of Derby ships under the `db/` subdirectory of the JVM installation directory.  If you are using OpenJDK, you will need to download and install Derby in a location where your JVM can locate it at runtime.

## JavaBeans

For JavaBeans, specific objects will be selected to become JavaBeans as the design matures.  These objects will be designed and implemented to be JavaBeans so that they may be persisted into the database and utilized in subsequent executions of the application.

## RMI

While the game is intended to utilize a client-server model and standard TCP network connections will be used for communication, certain aspects of the client-server interaction will take place via remote method invocation (RMI).  These items will be detailed as the design matures.

# By Application Component

This section describes specific implementation matters by application component.

## Game Client



## Game Server

