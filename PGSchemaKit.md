
## Introduction

This framework can be used for managing database schemas. To use this framework,
include it in your application's `Frameworks` folder, and include your schema
product files (with extension `.schema.xml`) in your application's `Resources`
folder.

### Schema Product Files

A "schema product" is a set of instructions for creating and dropping
a single schema product version. Each is an XML file including the following
elements:

  * The root node `<product>` includes the name and version of the schema
    product.
  * The `<comment>` node describes the product.
  * The `<requires>` nodes describe the products (and necessary versions)
    which need to exist as dependents of this product version.
  * The `<create>` node includes instructions for creating the schema for
    this product and version.
  * The `<drop>` node includes instructions for removing the schema for this
    product and version.
	
For example, the following schema product file, `pgschema.base.schema.xml`
includes instructions for managing the basic information for managing schemas:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<product name="com.mutablelogic.pgschema.base" version="1">
	<comment>
		Provides product and serial number services for all postgresql-kit
		functionality, see https://github.com/djthorpe/postgresql-kit/wiki
		for more information.
	</comment>
	<create>
		<create-table name="t_product">
			product_version CHAR(80) NOT NULL,
			comment VARCHAR(200),
			date_installed TIMESTAMP NOT NULL,
			PRIMARY KEY (product_version)
		</create-table>
		<create-table name="t_serial">
			class        CHAR(32) NOT NULL,
			serial       INTEGER NOT NULL DEFAULT 0,
			PRIMARY KEY (class),
			CONSTRAINT CHECK (CHAR_LENGTH(class) > 0),
			CONSTRAINT CHECK (serial > 0)
		</create-table>
	</create>
	<drop>
		<drop-table name="t_product"/>
		<drop-table name="t_serial"/>
	</drop>
</product>
```




## Creating a schema management object

The `PGSchema` object can be used to manage database schemas. Within your 
application startup, you will then need to create a `PGSchema` object
and include your resources folder in the search path for schemas:

```objc

#import <PGClientKit/PGClientKit.h>
#import <PGSchemaKit/PGSchemaKit.h>

@synthesize schema = _schema;

-(id)init {
	self = [super init];
	if(self) {
		_name = @"my_schema";
		_connection = [[PGConnection alloc] init];
		_schema = [[PGSchema alloc] initWithConnection:_connection name:_name];
	}
	return self;
}

-(void)addSearchPath {
	NSError* error = nil;
	[[self schema] addSearchPath:[[NSBundle mainBundle] error:&error];
}

```

