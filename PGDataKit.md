#summary A framework for implementing persistent objects
#sidebar TableOfContents

(These are currently notes on how this framework is going to be implemented)

This is a framework for implementation of persistent objects in Objective-C. The idea is that you rapidly prototype your data model in Objective-C, and then use this framework for loading and saving the data within the objects.

Storm (https://storm.canonical.com/) is probably the best example of how such a framework might work.

{{{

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

}}}