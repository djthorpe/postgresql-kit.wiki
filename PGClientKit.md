#summary Framework for connecting to and querying PostgreSQL servers
#sidebar TableOfContents

This framework is use for communication with a PostgreSQL server from your Cocoa or iOS-based application. It uses the PostgreSQL library `libpq` to do most of the work, but also provides a bridge between PostgreSQL data types and NSObject data types (see below for what is supported).

*This framework is currently in development*

<wiki:toc max_depth="3" />

==Compiling and using the Framework==

The `PGClientKit.framework` is compiled from the XCode project, to produce frameworks for Mac and iOS targets, It embeds the PostgreSQL libraries within the framework. You should place this framework within your 'Frameworks' directory within your application bundle (a 'Copy Files' phase in your target). If you're creating a shell tool, it needs to reference the framework within a directory ../Frameworks instead.

To use the framework within your source code, include the header file and create a PGConnection object:

{{{
#import <PGClientKit/PGClientKit.h>

int main(int argc, char** argv) {
  @autoreleasepool {
    PGConnection* db = [[PGConnection alloc] init];
    NSError* error;
    NSURL* dbi = [NSURL URLWithString:@"pgsql://user@localhost/database/"];
    if([db connectWithURL:dbi error:&error]==NO) {
      NSLog(@"Error: %@",error);
    }
    // assume connected here, perform actions
    ...   
  }
}

}}}

Connection URL's can use any form described [http://www.postgresql.org/docs/9.2/static/libpq-connect.html#LIBPQ-CONNSTRING here]. The method can be set as:

  * `postgresql://` and `pgsql://` sets `sslmode` as `prefer`
  * `postgresqls://` and `pgsqls://` sets `sslmode` as `require`

For example, here are some connection URI's:

{{{
postgresql://user@:56/database
pgsqls://other@localhost/otherdb?connect_timeout=10
}}}

It is suggested to disallow storing or passing the password as part of the URI connection information. If you need to pass a password into the connection flow, then implement the delegate `connectionPasswordForParameters:` instead (see below).

To perform a simple query, it's possible to use an `execute` method. For example,

{{{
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
}}}

Where errors occur, several methods return descriptive errors as `NSError` objects and return `nil` or `NO` as a return value. If you prefer to use exceptions, you can implement the `connectionError:` method in a delegate and throw an exception there. See below on implementing a connection delegate.

A `PGResult` object is always returned when an SQL command has been successfully executed, but it may not always contain returned data. Where there is data, the property `dataReturned` will be YES. You can retrieve rows of data with the `fetchRowAsArray` method:

{{{
  PGResult* result = ...;
  NSArray* row;
  while(row=[result fetchRowAsArray]) {
    NSLog(@"ROW %d=%@",[row rowNumber],[row componentsSeparatedByString:@",");
  }
}}}

You can bind parameters when executing SQL statements. For example,

{{{
    PGConnection* db = ...;
    NSString* username = ...;
    PGResult* result = [db execute:@"SELECT * FROM users WHERE username=$1" values:username,nil error:nil];
}}}

TBD

==The PGConnection Class==

===Connecting and disconnecting===

To connect to a remote PostgreSQL database, you'll need to use a URL (ideally). The scheme for the URL is 'pqsql' although you can obtain the scheme as well using the method `[FLXPostgresConnection scheme]`. To connect to a database on the local computer using socket-based communication, use 'localhost'. In this instance, the 'port' is still important as it determines the name of the socket. Ie,

{{{
   pgsql://localhost:9000/postgres
}}}

Specifies a connection using socket-based communication, using port 9000 to database 'postgres' and:

{{{
   pgsql://postgres@server.local/test
}}}

Specifies a connection to a remote server 'server.local' with username 'postgres' to a database called 'test'. To create a connection object and then connect to the remote database:

{{{
  NSURL* theURL = [NSURL URLWithString:@"pgsql://postgres@server.local/test"];
  FLXPostgresConnection* theClient = [FLXPostgresConnection connectionWithURL:theURL];

  [theClient connectWithPassword:@"..."];
}}}

Passwords are not used when provided through the URL. They are only used as an argument to the `connectWithPassword:` method. The `connect` and `connectWithPassword` methods can throw exceptions if the connection to the remote database failed.

In Cocoa applications, it might be a good idea to connect to remote databases using a background thread, because of the time it can take to initiate the connection across the network. You can also set the timeout value (in seconds) using the following method:

{{{
   // five second timeout
   [theClient setTimeout:5];
}}}

It's possible to retrieve information about the current connection using the following properties:

{{{

  NSUInteger thePort = [theClient port];
  NSString* theHost = [theClient host];
  NSString* theUser = [theClient user];
  NSString* theDatabase = [theClient database];  
  NSUInteger theTimeout= [theClient timeout];

  BOOL isConnected = [theClient connected];

}}}

===Executing SQL commands===

You can execute simple SQL commands using the `execute` method and transform NSObject objects into quoted strings using the `quote` method:

{{{
-(FLXPostgresResult* )execute:(NSString* )theQuery;
-(FLXPostgresResult* )executeWithFormat:(NSString* )theFormat,...;
}}}

You can use the `quote` method for each passed object:

{{{
   NSString* theName = ...;
   @try {
     [server execute:@"CREATE TABLE t (name VACHAR(80)"];
     [server executeWithFormat:@"INSERT INTO t VALUES (%@)",[server quote:@"Lisa"]];
   } @catch(NSException* theException) {
     // handle error
   }
}}}

You can also use pre-prepared statements, where you will be repeatedly calling the same statement:

{{{
   FLXPostgresStatement* theStatement = [server prepare:@"..."];

   [server executePrepared:theStatement];
   [server executePrepared:theStatement];
   [server executePrepared:theStatement];

}}}

Of course, the most effective way to use prepared statements is to use bindings. This allows you to prepare a statement once for execution and then bind values to the statement:

{{{
   FLXPostgresStatement* theStatement = [server prepare:@"INSERT INTO t VALUES ($1)"];

   [server executePrepared:theStatement value:@"Bob"];
   [server executePrepared:theStatement value:@"Jill"];
   [server executePrepared:theStatement value:@"Fred"];

}}}

=== Implementing a PGConnection delegate===

==The PGResult class==

When executing statements, an object of class FLXPostgresResult is returned, which will usually contain rows of data. When performing updates or deletes however, no data will be returned. A result object is still returned, but `isDataReturned` method will return false:

{{{
  FLXPostgresResult* theResult = [server execute:@"UPDATE t SET name='Harry'"];
  if([theResult isDataReturned]==NO) {
    // no data returned
  }
}}}

The method `affectedRows` indicates number of rows returned from the server. In the case where no data is returned, this method will return the number of rows inserted, updated or deleted.

{{{
  FLXPostgresResult* theResult = [server execute:@"DELETE FROM t WHERE name='Harry'"];
  NSUInteger affectedRows = [server affectedRows];
  if([theResult isDataReturned]==NO) {
    // no data returned, but affectedRows were changed
  } else {
    // affectedRows number of rows were returned
  }
}}}

When data is returned, the number of columns and further information regarding the columns is provided:

{{{
  FLXPostgresResult* theResult = [server execute:@"SELECT * FROM t"];  
  NSUInteger numberOfColumns = [theResult numberOfColumns];
  NSArray* theColumns = [theResult columns];
  for(NSUInteger i = 0; i < numberOfColumns; i++) {
    NSString* theName = [theColumns objectAtIndex:i];
    FLXPostgresType theType = [theResult typeForColumn:i];
    // do something here....
  }
}}}

The 'type' is the native postgresql type, which can be used to interpret the data returned in each row if necessary. To iterate through the rows of data, use the `fetchRowAsArray` method:

{{{
  FLXPostgresResult* theResult = [server execute:@"SELECT * FROM t"];  
  NSArray* theRow = nil;
  while(theRow = [theResult fetchRowArray]) {
    // do something with the row here    
  }
}}}

It's also possible to wind the cursor to any particular row using the method `dataSeek`:

{{{
  FLXPostgresResult* theResult = [server execute:@"SELECT * FROM t"];  
  NSArray* theRow = nil;
  // skip first row
  [theResult dataSeek:1];
  // read data
  while(theRow = [theResult fetchRowArray]) {
    // do something with the row here    
  }
}}}

==Data types==

===PGResult Supported types===

Conversion is performed between postgresql native types and NSObject-based types when a row is fetched from the server. The supported types are:

|| *postgresql type* || *NSObject class*      || *Notes* ||
|| boolean                  || NSNumber                 ||
|| bytea                       || NSData                       ||
|| char                        || NSString                     ||
|| name                      || NSString                     ||
|| int8                         || NSNumber                 || long long ||
|| int2                         || NSNumber                 || short ||
|| int4                         || NSNumber                 || integer ||
|| text                         || NSString                     ||
|| oid                           || NSNumber                 || unsigned integer ||
|| point                        || FLXGeometryPoint   ||
|| line                           || FLXGeometryLine   ||
|| path                          || FLXGeometryPath   ||
|| box                           || FLXGeometryBox           ||
|| circle                        || FLXGeometryCircle ||
|| polygon                   || FLXGeometryPolygon    ||
|| float4                       || NSNumber                || float ||
|| float8                       || NSNumber                || double float ||
|| abstime                   || NSDate                      ||
|| unknown                 || NSString                    ||
|| macaddr                  || FLXMacAddr             ||
|| ipaddr                      || FLXIPAddr                 ||
|| netaddr                    || FLXNetAddr              ||
|| array of bool           || NSArray of NSNumber objects ||
|| array of data           || NSArray of NSData objects       ||
|| array of char           || NSArray of NSStringobjects    ||
|| array of name         || NSArray of NSStringobjects    ||
|| array of int2            || NSArray of NSNumber objects ||
|| array of int4            || NSArray of NSNumber objects ||
|| array of text            || NSArray of NSString objects     ||
|| array of varchar      || NSArray of NSString objects     ||
|| array of int8            || NSArray of NSNumber objects ||
|| array of macaddr    || NSArray of FLXMacAddr objects ||
|| array of ipaddr        || NSArray of FLXIPAddr objects    ||
|| array of netaddr      || NSArray of FLXNetAddr objects ||
|| varchar                     || NSString                   ||
|| date                          || NSDate                      ||
|| time                          || ??                                ||
|| timestamp               || NSDate                      ||
|| interval                     || FLXTimeInterval       ||
|| timestamptz           || NSCalendarDate       ||

Unsupported types are coverted into NSData objects. Any value which is NULL is converted into an `[NSNull null]` object. Arrays must be currently be one-dimensional, otherwise an exception is raised.

===Binding values===

When binding values for sending to postgresql, the following types are sent:

|| *NSObject* || *postgresql type* ||
|| NSNumber (bool) || bool ||
|| NSNumber (int, unsigned int, long or unsigned long) || int4 ||
|| NSNumber (short or unsigned short) || int2 ||
|| NSNumber (long long or unsigned long long) || int8 ||
|| NSNumber (float) || float4 ||
|| NSNumber (double) || float8 ||
|| NSString || varchar ||
|| NSData || bytea ||
|| FLXGeometryPoint || point ||
|| FLXGeometryLine || line ||
|| FLXGeometryPath ||  path ||
|| FLXGeometryBox || box ||
|| FLXGeometryPolygon || polygon ||
|| NSDate || timestamp ||
|| FLXTimeInterval || interval ||
|| NSCalendarDate || timestamptz ||
|| NSArray || array ||

An object with value `[NSNull null]` is converted into NULL. Arrays must be one dimensional, and contain only elements of one class, or `[NSNull null]` values.

===Extending PGResult===


==Helper classes for UI ==

===Cocoa Helper Classes===

===iOS Helper Classes===

==Limitations==

  * Support for multi-threading through connection pooling
  * Support for SSL connections and MD5 authentication
  * Support for listen and notify?
  * Asyncronous operation
  * Large object interface?
  * CoreData-like interface - PGDataKit
  * Unit tests
  * Examples