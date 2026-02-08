<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**

- [How to use it?](#how-to-use-it)
  - [The full project documentation](#the-full-project-documentation)
  - [The tutorials](#the-tutorials)
  - [Samples](#samples)
  - [Client mode](#client-mode)
  - [Server mode](#server-mode)
  - [Custom code templates](#custom-code-templates)
- [Description of the samples](#description-of-the-samples)
  - [Server modes](#server-modes)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# How to use it?

## The full project documentation

The Full documentation is available here, on the github wiki. The main starter points are below.

See the [README](https://github.com/graphql-java-generator/graphql-maven-plugin-project) for the general view of the:
* Plugin versions
* Maven and Gradle availibility
* Main versions

General pages (both client and server mode):

* [[Adding Relay Connection capability|add_relay_connection]] to a GraphQL schema

For the client mode, you'll find there a description on how to:

* Start with a [[Spring app|client_spring]]

* Start with a [[non Spring app|client_non_spring]]

* [[Execute GraphQL requests|client_exec_graphql_requests]] with the help of this plugin

* [[Personalize the generated code|usage_schema_personalization]] to add fields, or interface and annotation to classes (GraphQL types, input types, interfaces, unions and enums) and/or fields.

* [[Customize the templates|usage_customtemplates]] to change the templates that generate the code, according to your needs.

* [[Access to an OAuth2|client_oauth2]] GraphQL server

* [[Client migration from 1.x to 2.x|client_migrate_1-x_to_2-x]]


For the server mode, you'll find explanations on how to:

* [[Build a GraphQL server|server]] with the help of this plugin

* [[Implement subscriptions|server_subscription]]

* [[Personalize the generated code|usage_schema_personalization]] to add fields, or interface and annotation to classes (GraphQL types, input types, interfaces, unions and enums) and/or fields.

* [[Customize the templates|usage_customtemplates]] to change the generated code, according to your needs.

* Implement an [[OAuth2 GraphQL server|server_oauth2]]

* [[Server migration from 1.x to 2.x|server_migrate_1-x_to_2-x]]


## The tutorials

Two tutorials are available for the Maven plugin:
* The Client tutorial describes how to use this plugin, when building a GraphQL client. It's in the [GraphQL-Forum-Maven-Tutorial-client project](https://github.com/graphql-java-generator/GraphQL-Forum-Maven-Tutorial-client).
* The Server tutorial describes how to build a GraphQL server in the [GraphQL-Forum-Maven-Tutorial-server project](https://github.com/graphql-java-generator/GraphQL-Forum-Maven-Tutorial-server).

The same two tutorials exist for the Gradle plugin:
* The Client tutorial describes how to use this plugin, when building a GraphQL client. It's in the [GraphQL-Forum-Gradle-Tutorial-client git repository](https://github.com/graphql-java-generator/GraphQL-Forum-Gradle-Tutorial-client).
* The Server tutorial describes how to build a GraphQL server in the [GraphQL-Forum-Gradle-Tutorial-server](https://github.com/graphql-java-generator/GraphQL-Forum-Gradle-Tutorial-server).


## Samples

You'll find the following samples in the project. For all of these samples, there are two projects: the client and the server.

* allGraphQLCases
    * This project is a compilation of GraphQL capabilities ... that are managed by this plugin. Its main objective is to have lots of specific cases, for integration testing.
    * The server is packaged as a Spring Boot application
    * The GraphQL server exposes http
*  Forum
    * The server is packaged as a Spring Boot application
    * The GraphQL server exposes http
    * The server uses the schema personalization, to override the default code generation
    * The GraphQL model maps to the database model
    * The Forum client project shows implementation of the same queries in the XxxQueries classes.
    * This sample contains a subscription, on both the client and the server side 
* StarWars (only in the [Maven plugin](https://github.com/graphql-java-generator/graphql-maven-plugin-project) project)
    * The server is packaged as a war
    * The GraphQL server exposes https
    * The GraphQL interfaces in this model (character, and friends relation) makes it difficult to map to native RDBMS data model. This project uses JPA native queries to overcome this.
    * The StarWars client project shows implementation of the same queries in the XxxQueries classes.
    * This sample contains a subscription, on both the client and the server side 
 * CustomTemplates (only in the [Maven plugin](https://github.com/graphql-java-generator/graphql-maven-plugin-project) project)
    * An example related on how to customize code templates
		* graphql-maven-plugin-samples-CustomTemplates-resttemplate project offers a customize template for Query/Mutation/Subscriptino client class and offer a Spring-base RestTemplate implementation for QueryExecutor template
		* graphql-maven-plugin-samples-CustomTemplates-resttemplate proyect defines a client project that generates code with customized template defined in previous project

Note: The client projects for these samples contain integration tests. They are part of the global build. These integration tests check the graphql-maven-plugin behaviour for both the client and the server for these samples.

## Client mode

When in _client_ mode, you can query the server with just one line of code.

For instance :

```Java
String id = [an id];

Human human = queryType.human("{id name appearsIn homePlanet friends{name}}", id);
```

You can use input types:

```Java
HumanInput input = new HumanInput();
... [some initialization of input content]

Human human = mutationType.createHuman("{id name appearsIn friends {id name}}", input);
```


In this mode, the plugin generates:

* One java class for the Query object
* One java class for the Mutation object (if any)
* One POJO for each standard object of the GraphQL object
* All the necessary runtime is actually attached as source code into your project: the generated code is stand-alone. So, your project, when it runs, doesn't depend on any external dependency from graphql-java-generator.

You'll find more information on the [client](https://graphql-maven-plugin-project.graphql-java-generator.com/client.html) page.

## Server mode

When in server mode, the plugin generates:

* The main class:
    * When in a jar maven project, the main class to start a Spring Boot application
    * When in a war maven project, the servlet configuration to be embedded in a war package. It can then be deployed in any standard application server
* The declaration of all the [graphql-java](https://www.graphql-java.com/) stuff
* The DataFetchersDelegate interface declarations for all the [Data Fetchers](https://www.graphql-java.com/documentation/master/data-fetching/), which is the graphql-java word for GraphQL resolvers.
    * The DataFetchersDelegate groups the Data Fetchers into one class per GraphQL object (including the Query and the Mutation)
    * It contains the proper declarations to use the [DataLoader](https://github.com/graphql-java/java-dataloader) out of the box
* The POJOs to manipulate the GraphQL objects defined in the GraphQL schema.
    * These POJOs are annotated with JPA annotations. This allows you to link them to almost any database
    * You can customize these annotations, with the Schema Personalization file (see below for details)
* All the necessary runtime is actually attached as source code into your project: the generated code is stand-alone. So, your project, when it runs, doesn't depend on any external dependency from graphql-java-generator.

Once all this is generated, your only work is to implement the DataFetchersDelegate interfaces. They are the link between the GraphQL schema and your data storage. As such, they are specific to your use case. A DataFetchersDelegate implementation looks like this:

```Java
package com.graphql_java_generator.samples.forum.server.specific_code;

[imports]

@Component
public class DataFetchersDelegateTopicImpl implements DataFetchersDelegateTopic {

	@Resource
	MemberRepository memberRepository;
	@Resource
	PostRepository postRepository;
	@Resource
	TopicRepository topicRepository;

	@Resource
	GraphQLUtil graphQLUtil;

	@Override
	public CompletableFuture<Member> author(DataFetchingEnvironment dataFetchingEnvironment,
			DataLoader<UUID, Member> dataLoader, Topic source) {
		return dataLoader.load(source.getAuthorId());
	}

	@Override
	public List<Post> posts(DataFetchingEnvironment dataFetchingEnvironment, Topic source, String since) {
		if (since == null)
			return graphQLUtil.iterableToList(postRepository.findByTopicId(source.getId()));
		else
			return graphQLUtil.iterableToList(postRepository.findByTopicIdAndSince(source.getId(), since));
	}

	@Override
	public List<Topic> batchLoader(List<UUID> keys) {
		return topicRepository.findByIds(keys);
	}
}
```

You'll find all the info on the [server](https://graphql-maven-plugin-project.graphql-java-generator.com/server.html) page.



## Custom code templates

Customizing the templates allows you to modify the generated code, in the way you want. 

So, if for any reason you may need to customize the generated code, you can replace the default templates by your own, by using the plugin parameter **templates**: the **templates** plugin parameter is a map where the key is the ID of the template to customize and the value is a classpath entry to the resources containing the customized template.

Customize templates shall be provided in a dependency configured in the plugin.

Both client and server templates can be customized. 	

All the documentation, and the list of available templates is available in the [Customizing code templates](https://graphql-maven-plugin-pr oject.graphql-java-generator.com/customtemplates.html) page.


# Description of the samples

## Server modes

The three samples, within the `graphql-maven-plugin-samples` module are used as samples, and as integration test, to show and test various combination of the plugin configuration parameters. The following table state what's tested in these server samples:

| Conf param | allGraphQLCases | Forum | StarWars |
| ---------- | --------------- | ----- | -------- |
| goal / task | generateServerCode | generateServerCode | 
| addRelayConnections | true | 
| batchMappingDataFetcherReturnType | [Default] | FLUX | 
| 
| ignoredSpringMappings | Bar140, IBar140 Character.name MyQueryType.checkOverriddenController | 
| packageName | org.allGraphQLCases.server | 
| separateUtilityClasses | true | 
| schemaFileFolder | ../graphql-maven-plugin-samples-allGraphQLCases-client/src/graphqls/allGraphQLCases | 
schemaPersonalizationFile>/src/main/graphql/schema_personalization.json</schemaPersonalizationFile>
							<targetSchemaSubFolder>graphql_schema
| customScalars | [all possible custom scalar types ] |
| inputPrefix | SINP_ |
| inputSuffix | _SINS | 
| typePrefix | STP_ |
| typeSuffix | _STS | 
| interfacePrefix | SIP_ | 
| interfaceSuffix | _SIS | 
| unionPrefix | SUP_ | 
| unionSuffix | _SUS | 
| enumPrefix | SEP_ | 
| enumSuffix | _SES |





| Paramètre / élément | allGraphQLCases-server | Forum-server | StarWars-server |
|---------------------|------------------------|--------------|-----------------|
| POM (chemin) | .../graphql-maven-plugin-samples-allGraphQLCases-server/pom.xml | .../graphql-maven-plugin-samples-Forum-server/pom.xml | .../graphql-maven-plugin-samples-StarWars-server/pom.xml | 
| Plugin déclaré dans ce pom.xml ? | Oui (groupId=com.graphql-java-generator, artifactId=graphql-maven-plugin) | Oui (groupId=com.graphql-java-generator, artifactId=graphql-maven-plugin) | Oui (groupId=com.graphql-java-generator, artifactId=graphql-maven-plugin) | 
| Goal (execution/goals) | generateServerCode | generateServerCode | graphql | 
| addRelayConnections | true | - | - | 
| batchMappingDataFetcherReturnType | - | FLUX | - | 
| copyRuntimeSources | - | - | true | 
| customScalars | all possible custom scalar types (Base64String, CustomId, MyCustomScalarForADate, MyCustomScalarForADateTime, else, JSON, MyBoolean, Long, NonNegativeInt, Object) | Oui — 1 customScalar : Date → java.util.Date (static field com.graphql_java_generator.customscalars.GraphQLScalarTypeDate.Date) | - | 
| enumPrefix | SEP_ | - | - | 
| enumSuffix | _SES | - | - | 
| generateBatchLoaderEnvironment | - | - | false | 
| generateBatchMappingDataFetchers | - | true | - | 
| generateDataFetcherForEveryFieldsWithArguments | - | false | false | 
| generateDataLoaderForLists | - | true | - | 
| generateJPAAnnotation | - | true | true | 
| ignoredSpringMappings | "Bar140 , IBar140 Character.name MyQueryType.checkOverriddenController" | - | - | 
| inputPrefix | SINP_ | - | - | 
| inputSuffix | _SINS | - | - | 
| interfacePrefix | SIP_ | - | - | 
| interfaceSuffix | _SIS | - | - | 
| javaTypeForIDType | - | java.lang.Long | - | 
| mode | - | - | server | 
| packageName | org.allGraphQLCases.server | org.forum.server.graphql | org.starwars.server | 
| scanBasePackages | - | org.forum.server.jpa , org.forum.server.specific_code, org.forum.server.oauth2 | - | 
| schemaFileFolder | ../graphql-maven-plugin-samples-allGraphQLCases-client/src/graphqls/allGraphQLCases | - | - | 
| schemaPersonalizationFile | /src/main/graphql/schema_personalization.json | src/main/graphql/forum_personalization.json | - | 
| separateUtilityClasses | false | - | - | 
| targetSchemaSubFolder (StarWars & allGraphQLCases) | graphql_schema | - | graphql_schema |
| targetSchemaSubFolder | graphql_schema | - | graphql_schema | 
| typePrefix | STP_ | - | - | 
| typeSuffix | _STS | - | - | 
| unionPrefix | SUP_ | - | - | 
| unionSuffix | _SUS | - | - | 
| useJakartaEE9 | - | true (comment: mandatory for Spring Boot 3) | - | 