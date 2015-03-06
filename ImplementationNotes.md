## PGClientKit

*Notify*

*Non-blocking query processing*

global data structure contains type conversions

```objc

typedef struct {
  Oid pgtype;
  id fromdata(),
  NSData* todata(id),
  const char* typename
} PGResultTypeConversionType;

struct conversions[] = {
  { PG_TYPE, binary_to_nsobject, nsobject_to_binary, @"typename" },
  ...
  { nil, nil, nil, nil }
};

```

To add a conversion (or override) use the following:

void PGResultTypeRegisterCustom(.....);

### Supported Data types

*This section to be rewritten* It supports conversion of data types from postgres types to NSObject types. The following types are currently supported (I think):

```objc
bool        NSNumber     Boolean value
bytea       NSData       Data up to 4GB in size
char        NSString     Fixed length character data in UTF8
int8        NSNumber     Long integers
int2        NSNumber     Short integers
int4        NSNumber     Integers
text        NSString     Text up to 4GB in size
float4      NSNumber     Floats
float8      NSNumber     Double Floats
varchar     NSString     Fixed length character data in UTF8
date        NSDate       Dates
timestamp   NSDate       Date and time in UTC 
timestamptz NSDate       Date and time with timezone
```

Any cell which is NULL will be converted to the `[NSNull null]` value. Any cell which has an unsupported data type is returned as an NSData object.

### Connection Pooling

Connection pooling will be supported, so that it's possible to execute a command from a connection in a pool, rather than from the main connection. All the connections will have the same attributes (port, hostname, database) as the main connection. When you perform a connection, disconnect or reset, the pool will be destroyed.

To execute a command using a connection in the pool, you need to grab a pooled connection. This will return an integer (0 being the main connection, 1 upwards being the pooled connections):

```objc
NSInteger thePooledConnection = [theConnection pooledConnection];
FLXPostgresResult* theResult = [theConnection execute:statement withConnection:thePooledConnection];
...etc...
```

This can then be mapped onto particular threads, so that [NSThread mainThread] is linked to connection 0, and then further threads can be registered / deregistered against connection numbers. What happens if a particular thread does not use it's connection in a while? I assume the connection gets dropped at the server end.

```objc

   NSInteger thePooledConnection = [theResult registerThread];
   ...etc...
    [theResult unregisterThread];

```


## PostgresDataKit

The data kit will be an easy way to create persistent objects. There will be an FLXPostgresDataObject class which implements the storable object. You would inherit this class in your own class definition and define a few methods:

```objc

@interface Person : FLXPostgresDataObject {

}

+(NSString* )tableName {
  return @"people";
}

@end

```

In this example, all the columns of the table are mapped onto the"people" table. Then there is a central store (which is probably a shared object) which is used for creating new objects, etc:

```objc
  FLXPostgresDataCache* theCache = [FLXPostgresDataCache sharedCache];
  [theCache setDatabase:@"my_database"];
  [theCache connect];

  Person* newPerson = [theCache newInstanceOfClass:[Person class]];
  
  [newPerson setValue:@"David" forKey:@"firstname"];
  [newPerson setValue:@"Thorpe" forKey:@"surname"];

  [newPerson commit];

  NSNumber* theID = [newPerson primaryValue];

  NSLog(@"Saved new person with ID=%@",theID);

  [theCache disconnect];
```

You can fetch all the objects into an array, or a single object:

```objc
   NSNumber* theID = [NSNumber numberWithInteger:100];
   Person* thePerson = [theCache fetchObjectWithPrimaryValue:theID];

   FLXPostgresDataArray* people = [theCache fetchArrayForClass:[Person class]];

   for(Person* thePerson in people) {
     // do stuff
   }
```

You can commit and rollback objects to the database, or delete them:

```objc
   [thePerson commit]; // will save a Person object if modified or if new
   [thePerson rollback]; // will revert a Person object to previous state
   [thePerson delete]; // will delete a Person object (convert instance back to 'new' object)

   // for arrays:
   [people commit]; // will save all people objects which have been modified
   [people rollback]; // will return all people objects to previous state
   [people delete]; // will delete all objects in array (convert all instances back to 'new')

```

You can specify which table columns should be retrieved and the primary key used for a person object:

```objc

@interface Person : FLXPostgresDataObject {

}

+(NSString* )tableName {
  return @"people";
}

+(NSString* )primaryKey {
  return @"id";
}

+(NSArray* )tableColumns {
  return [NSArray array withObjects:@"firstname",@"surname",nil];
}


@end

```

* Object-to-object relationships are supported through foreign-keys....let's work out how this works.
* One-to-many?
* Table joins - updatable?
* Views - updatable?

### Other

Will have some sort of data model system for creating & upgrading data models.

```objc

FLXPostgresDataModel* model = [FLXPostgresDataModel modelFromFile:(NSString* )theFile]

if([[self connection] schema:schemaName containsModelWithKey:[model key]]==NO) {
  [[self connection] schema:schemaName createModel:model toVersion:version];
} else {
  [[self connection] schema:schemaName updateModel:model toVersion:version];
}

```

The model files might be some sort of XML, which includes tables, indexes, views and triggers.

Each model will have a distinguishing 'key' and incremental version number.

When updating, we can simply replace views & triggers but might need to do some sort of altering for tables and indexes.


You can then map each model table or view onto an Objective-C class, somehow. There are methods to fetch objects and arrays from the database, or to save them back again.

Each object and array has an incrementing 'serial' which determines when an object has changed. In this way it's possible to determine when objects have changed in the database, which allows objects and arrays to be reloaded.



(These are currently notes on how this framework is going to be implemented)

This is a framework for implementation of persistent objects in Objective-C. The idea is that you rapidly prototype your data model in Objective-C, and then use this framework for loading and saving the data within the objects.

Storm (https://storm.canonical.com/) is probably the best example of how such a framework might work.

```objc

#import <PGDataKit/PGDataKit.h>

PGStore -> Inherits from PGConnection

PGStore* db = [PGStore connectWithURL:....];
// register objects we're going to use with PGStore
[db register:[Person class],nil];

@interface Person <PGObject>
@property NSString* name;
@property int telephoneNumber;
@end

@implementation Person
@synthesize name;
@synthesize telephoneNumber;

+(PGStorePK* )_key {
  return [PGStoreKey keyWithTable:@"person" column:@"id" schema:@"addressbook"];
}

@end

Person* me = [[Person alloc] init];
me.name = @"David Thorpe";
me.telephoneNumber = 5551234;

[db add:me];
[db flush];

PGArray* objs = [db fetch:[Person class] where:[PGPredicate predicate:@"name='David Thorpe'"]];
for(Person* p in objs) {
  NSLog(@"Person = %@",p);
}

```

PGConnectionPool* pool = [PGConnectionPool sharedSimplePool]; // one connection per tag
PGConnectionPool* pool = [PGConnectionPool sharedRoundRobinPool]; // multiple replicated databases per tag
PGConnectionPool* pool = [PGConnectionPool sharedShardedPool]; // sharded data across several databases....

[pool setDelegate:self];
[pool setUseKeychain:YES];
[pool addConnectionWithURL:url weight:weight tag:tag];
[pool removeConnectionsForTag:tag];

[pool query:query tag:tag callback:^(PGResult* result,NSError* error) {
	....
}];

PGConnectionPool
  tag => [ { connection, url, weight }, ... ]
  tag => [ { connection, url, weight }, ... ]

A tag refers to a set of connections. You add a connection into a tag using:

NSUInteger index = [pool addConnectionWithURL:url weight:weight tag:tag];

You can remove a connection using [pool removeConnectionWithTag:tag index:index];

The index returned will be used to modify each connection, it should start at 1. Once you've added
in all your connections, you can [pool connectWithTag:tag] and [pool disconnectWithTag:tag] to set
the state to "up" or "down" for each tag. Individual connections within each tag pool will also
become enabled and disabled as things happen over time.

the execution methods are [pool query:query tag:tag] and [pool cancelForTag:tag] - these
will send in a round-robin mechanism by picking the next best connection to use.


PGSelect
PGUnion
PGUpdate
PGDelete
PGPredicate

PGTableSource (schema,tablename)
PGJoinSource PGTableSource/Alias,PGTableSource/Alias,PGPredicate,options
PGUnion PGSelect,,....
PGUpdate PGTableSource,NSDictionary,PGPredicate
PGDelete PGTableSource,PGPredicate


PGSelect* select = [PGSelect new];

[select setTableSource:@"table" schema:@"public" alias:@"T"];
[select setSourceCrossJoin:@"table" with:@"table"];
[select setSourceJoin:[PGTableSource table:@"table1"] with:[PGTableSource table:@"table2"] on:(PGPredicate* ) options:(int)options];

[select setColumnsAndAliases:@{
  @"A": @"column1",
  @"B": @"column2",
  @"C": [PGPredicate numberWithInteger:1],
  @"D": [PGSelect xxxx]
} order:@[ @"A",@"C",@"B" ]];
  
// methods to set output columns
-(void)setColumns:(NSArray* )columns;
-(void)setColumnsAndAliases:(NSDictionary* )columns order:(NSArray* )aliases;

+(PGPredicate* )predicateWithInteger:
+(PGPredicate* )predicateWithBool:
+(PGPredicate* )predicateWithString:
+(PGPredicate* )predicateWithIdentifier: table:
+(PGPredicate* )predicateWithFunction:(NSString* )function,...;


// DELETE FROM table WHERE ((TRUE AND TRUE) OR FALSE);
PGDelete* delete = [PGDelete deleteFromTable:@"table"];
[delete where:[PGPredicate predicateWithBool:YES]];
[delete andWhere:[PGPredicate predicateWithBool:YES]];
[delete orWhere:[PGPredicate predicateWithBool:NO]];















