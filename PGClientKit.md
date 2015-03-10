
This framework is use for communication with a PostgreSQL server from your 
Cocoa or iOS application. It uses the PostgreSQL library `libpq` to do most of
the work, but also provides a bridge between PostgreSQL data types and NSObject
plus other native types (see below for what is supported).

In addition, there are two main areas which the framework covers:

  * The `PGResult` set of classes provides methods to read data and status 
    returned from the server once commands have been executed.
  * The `PGQuery` set of classes provides the ability to construct commands and 
    queries to send to the server in a programmatic way. There are a variety of 
	subclasses which allow you to create different types of queries; for example,
	`PGQuerySelect` is used to create `SELECT` statements, and `PGQueryUpdate`
	can be used to programmatically create `UPDATE` statements, and so forth.
	
## Table of contents

  * Obtaining and/or building the framework for iOS and Macintosh
    * Building the frameworks from source
	* Using the frameworks within your application
  * Connecting and disconnecting to remote servers
    * Connection URL's
    * Passwords and connection challenges
    * Ping and reset methods
  * Implementing a delegate
    * Retrieving passwords
    * Notifications
  * Building query statements
    * The PGQuery set of classes
	* Extending PGQuery
  * Executing statements
    * Text and binary modes
	* Binding parameters
	* Cancelling execution
	* Preparing statements
	* Transations and rollback
  * Data returned from the server
    * Using PGResult
	* Implementing custom data types for PGResult
	* Outputting data in text, XML, HTML and CSV formats
  * Unit tests
  * Implementing connection pools

## Obtaining and/or building the frameworks

To obtain the latest version of the frameworks, you can navigate to the
[releases](https://github.com/djthorpe/postgresql-kit/releases) section of the
project, where you'll find compiled versions of the frameworks for both iOS
and Macintosh in a single archive file.

### Building the frameworks from source

Alternatively, you can build the frameworks from source. There are two targets
for the framework, one for the Mac OS platform and one for the iOS platform. The
simplest way is to use the `build-frameworks.sh` shell script:

```shell
cd postgresql-kit
etc/build-frameworks.sh
```

This builds all the frameworks. In order to build only the single framework for
both iOS and Macintosh, use the following:

```shell
cd postgresql-kit
CONFIGURATION=Release
xcodebuild -target "PGClientKit_ios" -configuration ${CONFIGURATION} || exit -1
xcodebuild -target "PGClientKit_mac" -configuration ${CONFIGURATION} || exit -1
```

### Using the frameworks within your application

The two target frameworks are `PGClientKit_ios.framework` and 
`PGClientKit.framework`. In general these will be placed in the `build/Release`
folder within the project folder. Add these to your linked frameworks. For 
Macintosh, you'll need to copy the framework into your Application as part of the
build phases: Simply add a "Copy Files" build phase and use "Frameworks" as the
destination.

To use the framework within your source code, include the header file and
create a PGConnection object. For example:

```objc
#if TARGET_OS_IPHONE
#import <PGClientKit_ios/PGClientKit.h>
#else
#import <PGClientKit/PGClientKit.h>
#endif

int main(int argc, char** argv) {
  @autoreleasepool {
    PGConnection* db = [PGConnection new];
	...
  }
}

```

Due to the asyncronous nature of the framework, you'll need to ensure there is 
a runloop operating when using the framework, since data is processed by callback
mechanisms triggered by the runloop. If you're using the framework as a Foundation
tool, this isn't a problem however. For more information, see the sample code 
[[PGFoundationClient & PGFoundationServer|FoundationTools]] which explains
patterns you can use.

## Connecting and disconnecting to remote servers

There are several methods to connect and disconnect to remote PostgreSQL servers,
and do a variety of tasks related to these connections. There are in general
*syncronous* and *asyncronous* versions of these methods. The latter would be used
when you don't wish to block foreground activities.

  * The `connectForURL:whenDone:` method connects to the remote server asyncronously,
    and returns the result of that connection attempt.
  * The `connectForURL:usedPassword:error:` method connections to the remote server syncronously.
  * The `disconnect` method will disconnect from the remote server syncronously.
  * The `pingForURL:whenDone:` method attempts to determine if the remote server
    is available for connecting asyncronously.
  * The `pingForURL:error:` method performs the same function, but syncronously.
  * The `resetWhenDone` method attempts to reconnect to the remote server with the same
    URL asyncronously.
  * The `resetReturningError:` method attempts the same syncronously.

Examples of these methods are provided in the following section.

### Connection URL's

To connect to a PostgreSQL server, you'll need to construct an NSURL object
which describes the endpoint. Connection URL's can use any form 
described within the [libpq documentation](http://www.postgresql.org/docs/9.4/static/libpq-connect.html#LIBPQ-CONNSTRING)

In general, the parameters which determine how the connection is made are as
follows:

  * The connection can either be by _file socket_ (where the PostgreSQL server is
    on the same computer or _network socket_ (where communication takes place
	through TCP/IP).
  * Where the communication takes place on a network socket, the connection can 
    be encrypted using SSL or unencrypred.
  * On a file socket the folder in which the socket is located is required as
    the hostname argument.
  * On a network socket, the remote server is addressed via a name, IPv4 address
    or IPv6 address.
  * A username and database name are always required, but a password is optional.
  * Additional parameters can be specified to modify the communication in some way.
    For example, the encoding used to communicate, the network timeout parameter,
	etc.

The URL is constructed in the normal manner. The method or scheme of the URL can be set as:

  * `postgresql://` and `pgsql://` sets `sslmode` as `prefer`
  * `postgresqls://` and `pgsqls://` sets `sslmode` as `require`

Where the `sslmode` is `require`, communication can't continue unless the communication
is encrypted. Here are some example connection URL's:

```objc
postgresql://user@:56/database
pgsqls://other@localhost/otherdb?connect_timeout=10
```

The framework helper category `NSURL+PGAdditions` provides you with some convenience
methods in order to construct URLs:

```objc
@interface NSURL (PGAdditions)
+(id)URLWithLocalDatabase:(NSString* )database username:(NSString* )username params:(NSDictionary* )params;
+(id)URLWithSocketPath:(NSString* )path port:(NSUInteger)port database:(NSString* )database username:(NSString* )username params:(NSDictionary* )params;
+(id)URLWithHost:(NSString* )host ssl:(BOOL)ssl username:(NSString* )username database:(NSString* )database  params:(NSDictionary* )params;
+(id)URLWithHost:(NSString* )host port:(NSUInteger)port ssl:(BOOL)ssl username:(NSString* )username database:(NSString* )database params:(NSDictionary* )params;
@end
```

For example, you may want to construct and connect to a local database:

```objc
	PGConnection* db = [PGConnection new];
	NSURL* dsn = [NSURL URLWithLocalDatabase:@"postgresql" username:@"postgresql" params:nil];
	NSError* error = nil;
	BOOL usedPassword = NO;
	if([db connectForURL:dsn usedPassword:&password error:&error]==NO) {
		...
	}
```

Alternatively, connect to a remote server and force encrypted connections:

```objc
	PGConnection* db = [PGConnection new];
	NSURL* dsn = [NSURL URLWithHost:@"remote.database" ssl:YES database:@"postgresql" username:@"postgresql" params:@{ @"connect_timeout": @"20" }];
	NSError* error = nil;
	BOOL usedPassword = NO;
	if([db connectForURL:dsn usedPassword:&password error:&error]==NO) {
		...
	}
```

### Connecting syncronously and asyncronously


### Passwords and connection challenges


### Ping and reset methods


## Implementing a delegate

### Retrieving passwords

### Notifications

## Building query statements

### The PGQuery set of classes

### Extending PGQuery


## Executing statements

### Text and binary modes

### Binding parameters

### Cancelling execution

### Preparing statements

### Transations and rollback


