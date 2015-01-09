
## Introduction

You can use `PGClientKit` and `PGServerKit` in Foundation tools, if you follow some
basic principles. Firstly, when packaging, you'll need to place the frameworks in a folder
called 'Frameworks' which is stored relative to the compiled binary. Secondly, your
binary will need to start a run loop in the foreground, whilst performing any tasks
in a separate background thread.

The source code under the `src/Apps/Foundation` demonstrate how to design command-line
tools which use the frameworks. `PGFoundationClient` implements an interactive console
for querying remote databases, and `PGFoundationServer` implements a server-side database.

### PGFoundationApp

TODO

### PGFoundationClient

TODO

### PGFoundationServer

This command-line application demonstrates how you can develop an application which includes a PostgreSQL database server 
embedded within it. It depends on `PGServerKit.framework` being installed in the `../Frameworks` folder. To start the server,
use the following command:

	PGFoundationServer -hostname "*" -port 9001

If the server has not yet been initialized, the server will be created first in the `~/Library/Application Support/PostgreSQL`
folder before the server is started. If you start the application with no arguments, it uses the last used `hostname` and `port` 
settings. Here is what the sample output appears like when the application is started:

```
host% PGFoundationServer -hostname "*" -port 9001

Server version: postgres (PostgreSQL) 9.1.5
Server state: PGServerStateStarting
Server state: PGServerStateInitialize
Server state: PGServerStateInitialize
The files belonging to this database system will be owned by user "djthorpe".
This user must also own the server process.
The database cluster will be initialized with locale C.
The default text search configuration will be set to "english".
fixing permissions on existing directory /Users/djthorpe/Library/Application Support/PostgreSQL ... ok
creating subdirectories ...
ok
...
Server state: PGServerStateStarting
LOG:  database system is ready to accept connections
Server state: PGServerStateRunning
LOG:  autovacuum launcher started
Server started with pid 25842
Server is ready to accept connections
  PID = 25842
  Port = 9001
  Hostname = *
  Socket path = /tmp
  Uptime = 1.215902 seconds
```

To stop the server, send a `TERM` signal to the running process, or click CTRL+C
which sends this signal to the server.

```
host% kill 25842

LOG:  received smart shutdown request
LOG:  autovacuum launcher shutting down
LOG:  shutting down
LOG:  database system is shut down
Server has been stopped
Server state: PGServerStateStopping
Server stopped, ending application

```

### Building and Packaging

TODO



