
## Introduction

This command-line application demonstrates how you can develop an application which includes a PostgreSQL database server 
embedded within it. It depends on `PGServerKit.framework` being installed in the `../Frameworks` folder. To start the server,
use the following command:

	PGFoundationServer -hostname * -port 9001

If the server has not yet been initialized, the server will be created first in the `~/Library/Application Support/PostgreSQL`
folder before the server is started. If you start the application with no arguments, it uses the last used `hostname` and `port` 
settings.

To stop the server, send a `TERM` signal to the running process.


