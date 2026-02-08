<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**

- [Breaking change in v3.0](#breaking-change-in-v30)
- [Adding the Relay Connection capability into a GraphQL Schema (for 1.x and 2.x versions)](#adding-the-relay-connection-capability-into-a-graphql-schema-for-1x-and-2x-versions)
  - [What does the plugin, to manage the Relay Connection capability](#what-does-the-plugin-to-manage-the-relay-connection-capability)
  - [Important note about the GraphQL schema for the server mode](#important-note-about-the-graphql-schema-for-the-server-mode)
  - [Which tasks are executed by the plugin?](#which-tasks-are-executed-by-the-plugin)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Breaking change in v3.0

This page describes the behaviour in the 1.x (starting from the 1.11) and 2.X versions of the plugin.

The behaviour __changed in 3.0__:
* With 1.x and 2.x versions, the `@RelayConnection` directive applies to fields. You'll find the documentation for these versions in the page below
* Starting with the 3.0 version, , the `@RelayConnection` directive applies to type and interfaces, __but no more on fields__. You'll find the documentation in the [[Adding the Relay Connection capability into a GraphQL Schema|add_relay_connection]].


# Adding the Relay Connection capability into a GraphQL Schema (for 1.x and 2.x versions)

The _addRelayConnections_ parameter configures the plugin, so that it uses the `@RelayConnection` directive as a marker, to apply the relay connection capabilities, as defined in the Relay specification. For more information, you can check the [Relay GraphQL server specification](https://relay.dev/docs/guides/graphql-server-specification/) or the [Relay connection specification](https://relay.dev/graphql/connections.htm).

__When the addRelayConnections parameter is set to true__, the plugin reads the GraphQL schema file(s), and enriches them it with the interfaces and types needed to respect the Relay Connection specification. The entry point for that is the `@RelayConnection` directive. It is specific to this plugin. It can be added to any field, that is, typically: queries, mutations, interface's fields and any object's field.

The _addRelayConnections_ parameter may be used in these goals/tasks of the plugin:
* _generateClientCode_: this allows to generate a schema, with its XxxConnection and XxxEdge classes, the Node interface, the PageInfo type... The you can use the generated GraphQL schema in any tool you want.
* _generateClientCode_: this allows to have a GraphQL client that is able to call a server with these XxxConnection and XxxEdge classes, Node interface, PageInfo type...
* _generateServerCode_: this allows to create a GraphQL server that manages these XxxConnection and XxxEdge classes, Node interface, PageInfo type...
* _graphql_ This deprecated goal/task should be avoided. But if you use it, it can use the _addRelayConnections_ parameter as the _generateClientCode_ and _generateServerCode_ tasks/goals.


## What does the plugin, to manage the Relay Connection capability

It must be declared in the given GraphQL schema file(s) like this:

```
directive @RelayConnection on FIELD_DEFINITION
```

Then the `@RelayConnection` directive may be added to every field that should be used through a Relay connection. That is: __the field's type, whether it's a list or not, is replaced by the relevant XxxConnection type__. 


For instance the query: 

```
query {
  ...  
  allHumans(criteria: String): [Human] @RelayConnection,
  ...
}
```

is replaced by:

```
query {
  ...  
  allHumans(criteria: String): HumanConnection! @RelayConnection,
  ...
}
type HumanConnection {
	edges: [HumanEdge] 
	pageInfo: PageInfo! 
}

type HumanEdge {
	node: Human 
	cursor: String! 
}

type PageInfo {
	hasNextPage: Boolean! 
	hasPreviousPage: Boolean! 
	startCursor: String! 
	endCursor: String! 
}

interface Node {
	id: ID! 
}

# The Character interface is marked as implementing the Node interface
type Human implements Node { 
  ...
} 

```
  
And the field:
  
```
Human {
   ...
   friends: Character @RelayConnection,
   ...
}
```

is replaced by:
  
```
Human {
   ...
   friends: CharacterConnection! @RelayConnection,
   ...
}

interface CharacterConnection {
	edges: [CharacterEdge] 
	pageInfo: PageInfo! 
}

interface CharacterEdge {
	node: Character 
	cursor: String! 
}


type PageInfo {
	hasNextPage: Boolean! 
	hasPreviousPage: Boolean! 
	startCursor: String! 
	endCursor: String! 
}

interface Node {
	id: ID! 
}

# The Character interface is marked as implementing the Node interface
interface Character implements Node { 
  ...
} 
```

Please note that:
* The field's type marked with the `@RelayConnection` may be either a type or an interface. As it's a field's type, it may not be an input type.
* The field's type marked with the `@RelayConnection` __MUST__ contain an _id_ field, of type ID. Otherwise, an error is thrown at code generation time.
* If the `@RelayConnection` directive is set on a field of an interface, it will be applied to this interface's field, and to this field for all type that implements this interface. 
    * In this later case, the directive should also be set to this field, for all the implementing type. If not, a warning is generated.
* If the `@RelayConnection` is __not set__ on a field of an interface, but is set in the same field, for one type that implements this interface, then an error is generated. 
* For each type marked at least once, with the `@RelayConnection` directive (the _Human_ type, and the _Character_ interface, here above), the relevant XxxConnection and XxxEdge type ares added to the in-memory schema.
* The _Node_ interface is added as being implemented by each type marked at least once, with the `@RelayConnection` directive. For instance, in the two samples above, the _Human_ type and the _Character_ interface are marked as implementing the _Node_ interface.
* In server mode, the relevant DataFetcherDelegate are added. Please have look at the [[server page|server.html]] for more information on this. So your code has to implement:
    * The _DataFetchersDelegateNode_ data fetcher delegate
    * The _DataFetchersDelegateXxxxConnection_ data fetcher delegates, for each field's type or field's interface marked with the `@RelayConnection` directive
    * The _DataFetchersDelegateXxxxEdge_ data fetcher delegates, for each field's type or field's interface marked with the `@RelayConnection` directive    


## Important note about the GraphQL schema for the server mode

The generated code is based on the graphql-java engine. This engine, when it starts the GraphQL server, needs to have access to the GraphQL schema. As the plugin updates the given GraphQL schema, based on the applied `@RelayConnection` directives, it also generates a GraphQL schema file.

This generated GraphQL schema file is named _generated_schema.graphqls_.

As a consequence, the provided must either have another name, or be stored in another place than the _src/main/resources_ folder. To do this, you'll have to use the _schemaFileFolder_ plugin parameter.
  

## Which tasks are executed by the plugin?

To sum-up, if _addRelayConnections_ plugin parameter is set to true, the plugin will:
* Check that the `@RelayConnection` directive definition exists in the GraphQL schema, and is compliant with the above definition
* Add the _Node_ interface in the GraphQL schema (if not already defined).
    * If this interface is already defined in the given schema, but is not compliant with the relay specification, then an error is thrown.
* Add the _PageInfo_ type in the GraphQL schema (if not already defined).
    * If this type is already defined in the given schema, but is not compliant with the relay specification, then an error is thrown.
* All the Edge and Connection type in the GraphQL schema, for each attribute's type that is marked by the `@RelayConnection` directive.
  