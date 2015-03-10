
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

The HTTP method can be set as:

  * `postgresql://` and `pgsql://` sets `sslmode` as `prefer`
  * `postgresqls://` and `pgsqls://` sets `sslmode` as `require`

For example, here are some connection URI's:

```objc
postgresql://user@:56/database
pgsqls://other@localhost/otherdb?connect_timeout=10
```

The framework helper category `NSURL+PGAdditions` provides you with some convenience
methods in order to construct URLs:

```objc
@interface NSURL (PGAdditions)
+(id)URLWithLocalDatabase:(NSString* )database username:(NSString* )username params:(NSDictionary* )params;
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


## Notifications






## Performing simple queries

To perform a simple query, it's possible to use an `execute` method. For example,

```objc
#import <PGClientKit/PGClientKit.h>

int main(int argc, char** argv) {
  @autoreleasepool {
    PGConnection* db = [[PGConnection alloc] init];
    NSURL dbi = [NSURL URLWithString:@"pgsql://user@localhost/database/"];
    if([db connectWithURL:dbi error:&error]==NO) {
      NSLog(@"Error: %@",error);
      return -1;
    }
    // assume connected here, perform actions
    PGResult* result = [db execute:@"SELECT * FROM users" error:nil];
    if([result dataReturned]) {
        NSLog(@"result = %@",result);
    }
  }
  return 0;
}
```

Where errors occur, several methods return descriptive errors as `NSError` objects and return `nil` or `NO` as a return value. If you prefer to use exceptions, you can implement the `connectionError:` method in a delegate and throw an exception there. See below on implementing a connection delegate.

A `PGResult` object is always returned when an SQL command has been successfully executed, but it may not always contain returned data. Where there is data, the property `dataReturned` will be YES. You can retrieve rows of data with the `fetchRowAsArray` method:

```objc
  PGResult* result = ...;
  NSArray* row;
  while(row=[result fetchRowAsArray]) {
    NSLog(@"ROW %d=%@",[row rowNumber],[row componentsSeparatedByString:@",");
  }
```

You can bind parameters when executing SQL statements. For example,

```objc
    PGConnection* db = ...;
    NSString* username = ...;
    PGResult* result = [db execute:@"SELECT * FROM users WHERE username=$1" values:username,nil error:nil];
```

TBD

##The PGConnection Class

###Connecting and disconnecting

To connect to a remote PostgreSQL database, you'll need to use a URL (ideally). The scheme for the URL is 'pqsql' although you can obtain the scheme as well using the method `[FLXPostgresConnection scheme]`. To connect to a database on the local computer using socket-based communication, use 'localhost'. In this instance, the 'port' is still important as it determines the name of the socket. Ie,

```objc
   pgsql://localhost:9000/postgres
```

Specifies a connection using socket-based communication, using port 9000 to database 'postgres' and:

```objc
   pgsql://postgres@server.local/test
```

Specifies a connection to a remote server 'server.local' with username 'postgres' to a database called 'test'. To create a connection object and then connect to the remote database:

```objc
  NSURL* theURL = [NSURL URLWithString:@"pgsql://postgres@server.local/test"];
  FLXPostgresConnection* theClient = [FLXPostgresConnection connectionWithURL:theURL];

  [theClient connectWithPassword:@"..."];
```

Passwords are not used when provided through the URL. They are only used as an argument to the `connectWithPassword:` method. The `connect` and `connectWithPassword` methods can throw exceptions if the connection to the remote database failed.

In Cocoa applications, it might be a good idea to connect to remote databases using a background thread, because of the time it can take to initiate the connection across the network. You can also set the timeout value (in seconds) using the following method:

```objc
   // five second timeout
   [theClient setTimeout:5];
```

It's possible to retrieve information about the current connection using the following properties:

```objc

  NSUInteger thePort = [theClient port];
  NSString* theHost = [theClient host];
  NSString* theUser = [theClient user];
  NSString* theDatabase = [theClient database];  
  NSUInteger theTimeout= [theClient timeout];

  BOOL isConnected = [theClient connected];

```

###Executing SQL commands

You can execute simple SQL commands using the `execute` method and transform NSObject objects into quoted strings using the `quote` method:

```objc
-(FLXPostgresResult* )execute:(NSString* )theQuery;
-(FLXPostgresResult* )executeWithFormat:(NSString* )theFormat,...;
```

You can use the `quote` method for each passed object:

```objc
   NSString* theName = ...;
   @try {
     [server execute:@"CREATE TABLE t (name VACHAR(80)"];
     [server executeWithFormat:@"INSERT INTO t VALUES (%@)",[server quote:@"Lisa"]];
   } @catch(NSException* theException) {
     // handle error
   }
```

You can also use pre-prepared statements, where you will be repeatedly calling the same statement:

```objc
   FLXPostgresStatement* theStatement = [server prepare:@"..."];

   [server executePrepared:theStatement];
   [server executePrepared:theStatement];
   [server executePrepared:theStatement];

```

Of course, the most effective way to use prepared statements is to use bindings. This allows you to prepare a statement once for execution and then bind values to the statement:

```objc
   FLXPostgresStatement* theStatement = [server prepare:@"INSERT INTO t VALUES ($1)"];

   [server executePrepared:theStatement value:@"Bob"];
   [server executePrepared:theStatement value:@"Jill"];
   [server executePrepared:theStatement value:@"Fred"];

```

### Implementing a PGConnection delegate

## The PGResult class

When executing statements, an object of class FLXPostgresResult is returned, which will usually contain rows of data. When performing updates or deletes however, no data will be returned. A result object is still returned, but `isDataReturned` method will return false:

```objc
  FLXPostgresResult* theResult = [server execute:@"UPDATE t SET name='Harry'"];
  if([theResult isDataReturned]==NO) {
    // no data returned
  }
```

The method `affectedRows` indicates number of rows returned from the server. In the case where no data is returned, this method will return the number of rows inserted, updated or deleted.

```objc
  FLXPostgresResult* theResult = [server execute:@"DELETE FROM t WHERE name='Harry'"];
  NSUInteger affectedRows = [server affectedRows];
  if([theResult isDataReturned]==NO) {
    // no data returned, but affectedRows were changed
  } else {
    // affectedRows number of rows were returned
  }
```

When data is returned, the number of columns and further information regarding the columns is provided:

```objc
  FLXPostgresResult* theResult = [server execute:@"SELECT * FROM t"];  
  NSUInteger numberOfColumns = [theResult numberOfColumns];
  NSArray* theColumns = [theResult columns];
  for(NSUInteger i = 0; i < numberOfColumns; i++) {
    NSString* theName = [theColumns objectAtIndex:i];
    FLXPostgresType theType = [theResult typeForColumn:i];
    // do something here....
  }
```

The 'type' is the native postgresql type, which can be used to interpret the data returned in each row if necessary. To iterate through the rows of data, use the `fetchRowAsArray` method:

```objc
  FLXPostgresResult* theResult = [server execute:@"SELECT * FROM t"];  
  NSArray* theRow = nil;
  while(theRow = [theResult fetchRowArray]) {
    // do something with the row here    
  }
```

It's also possible to wind the cursor to any particular row using the method `dataSeek`:

```objc
  FLXPostgresResult* theResult = [server execute:@"SELECT * FROM t"];  
  NSArray* theRow = nil;
  // skip first row
  [theResult dataSeek:1];
  // read data
  while(theRow = [theResult fetchRowArray]) {
    // do something with the row here    
  }
```

## Data types

Conversion is performed between postgresql native types and NSObject-based types when a row is fetched from the server. The supported types are:

| *postgresql type* | *NSObject class*      | *Notes* |
|-------------------|-----------------------|---------|
| bytea | NSData ||
| char | NSString ||
| name | NSString ||
| boolean | NSNumber | bool |
| int8 | NSNumber | long long |
| int2 | NSNumber | short |
| int4 | NSNumber | integer |
| text | NSString |
| oid | NSNumber | unsigned integer |
| float4 | NSNumber | float |
| float8 | NSNumber | double float |
| unknown | NSString ||
| varchar | NSString ||

Unsupported types are converted into NSData objects. Any value which is NULL is converted into an `[NSNull null]` object. Arrays must be currently be one-dimensional, otherwise an exception is raised.

###Binding values

When binding values for sending to postgresql, the following types are sent:

| *NSObject class*  | *postgresql type*     |
|-------------------|-----------------------|
| NSNumber (bool) | bool |
| NSNumber (int, unsigned int, long or unsigned long) | int4 |
| NSNumber (short or unsigned short) | int2 |
| NSNumber (long long or unsigned long long) | int8 |
| NSNumber (float) | float4 |
| NSNumber (double) | float8 |
| NSString | varchar |
| NSData | bytea |

An object with value `[NSNull null]` is converted into NULL. Arrays must be one dimensional, and contain only elements of one class, or `[NSNull null]` values.

###Extending PGResult

##Helper classes for UI

##Limitations

  * Support for multi-threading through connection pooling
  * Support for SSL connections and MD5 authentication
  * Support for listen and notify?
  * Asyncronous operation
  * Large object interface?
  * Unit tests
  * Examples

