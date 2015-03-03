
This framework is use for communication with a PostgreSQL server from your 
Cocoa or iOS application. It uses the PostgreSQL library `libpq` to do most of
the work, but also provides a bridge between PostgreSQL data types and NSObject
plus other native types (see below for what is supported).

In addition, there are two main areas which the framework covers:

  * The `PGResult` class provides methods to read data and status returned from
    the server once commands have been executed.
  * The `PGQuery` class provides the ability to construct commands and queries
    to send to the server in a programmatic way. There are a variety of 
	subclasses which allow you to create different types of queries; for example,
	`PGSelect` is used to create `SELECT` statements.
	
## Table of contents

  * Obtaining and/or building the framework for iOS and Macintosh
  * Connecting and disconnecting to remote servers
  * Passwords and connection challenges
  * Ping and reset methods
  * Notifications
  * Executing & cancelling statements
  * Data returned from the server
  * Implementing custom data types
  * Unit tests
  * Implementing connection pools

## Obtaining and/or building the frameworks

To obtain the latest version of the frameworks, you can navigate to the
[releases](https://github.com/djthorpe/postgresql-kit/releases) section of the
project, where you'll find compiled versions of the frameworks for both iOS
and Macintosh in a single archive file.

### Building the frameworks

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
    PGConnection* db = [[PGConnection alloc] init];
	...
  }
}

```

## Connecting and disconnecting to remote servers

To connect to a PostgreSQL server, you'll need to construct an NSURL object
which describes the endpoint. Connection URL's can use any form 
described at http://www.postgresql.org/docs/9.2/static/libpq-connect.html#LIBPQ-CONNSTRING

The method can be set as:

  * `postgresql://` and `pgsql://` sets `sslmode` as `prefer`
  * `postgresqls://` and `pgsqls://` sets `sslmode` as `require`

For example, here are some connection URI's:

```objc
postgresql://user@:56/database
pgsqls://other@localhost/otherdb?connect_timeout=10
```

The helper category `NSURL+PGAdditions` provides you with some convenience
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
	PGConnection* db = [[PGConnection alloc] init];
	NSURL* dsn = [NSURL URLWithLocalDatabase:@"postgresql" username:@"postgresql" params:nil];
	NSError* error = nil;
	if([db connectWithURL:dsn error:&error]==NO) {
		...
	}
```

Alternatively, connect to a remote server and force encrypted connections:

```objc
	PGConnection* db = [[PGConnection alloc] init];
	NSURL* dsn = [NSURL URLWithHost:@"remote.database" ssl:YES database:@"postgresql" username:@"postgresql" params:@{ @"connect_timeout": @"20" }];
	NSError* error = nil;
	if([db connectWithURL:dsn error:&error]==NO) {
		...
	}
```

Instead of constructing and then connecting, you can use the following
convenience method:

```objc
@interface PGConnection (Constructors)
+(PGConnection* )connectionWithURL:(NSURL* )theURL error:(NSError** )error;
@end
```

This method constructs a connection object and attempts to connect to the
endpoint in the foreground. On error, nil is returned and an error message
is provided for display.



It is suggested to disallow storing or passing the password as part of the URI 
connection information. If you need to pass a password into the connection
flow, then implement the delegate `connectionPasswordForParameters:` 
instead (see below on implementing a delegate).

## Connecting in the foreground and background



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

