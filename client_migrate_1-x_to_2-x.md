<!--ts-->
* [Introduction](client_migrate_1-x_to_2-x.md#introduction)
* [Main changes](client_migrate_1-x_to_2-x.md#main-changes)
   * [Spring dependencies](client_migrate_1-x_to_2-x.md#spring-dependencies)
   * [Compatibility with Spring 3](client_migrate_1-x_to_2-x.md#compatibility-with-spring-3)
      * [Replacement of import javax by import jakarta](client_migrate_1-x_to_2-x.md#replacement-of-import-javax-by-import-jakarta)
      * [Issues with the Gradle plugin](client_migrate_1-x_to_2-x.md#issues-with-the-gradle-plugin)
   * [Impact on plugin parameters: change of some default values](client_migrate_1-x_to_2-x.md#impact-on-plugin-parameters-change-of-some-default-values)
      * [copyRuntimeSources (no defaults to false)](client_migrate_1-x_to_2-x.md#copyruntimesources-no-defaults-to-false)
      * [generateDeprecatedRequestResponse (now defaults to false)](client_migrate_1-x_to_2-x.md#generatedeprecatedrequestresponse-now-defaults-to-false)
      * [separateUtilityClasses (now defaults to true)](client_migrate_1-x_to_2-x.md#separateutilityclasses-now-defaults-to-true)
   * [Change your plugin dependencies from dependencies to runtime](client_migrate_1-x_to_2-x.md#change-your-plugin-dependencies-from-dependencies-to-runtime)
   * [Task/Goal generatePojo](client_migrate_1-x_to_2-x.md#taskgoal-generatepojo)
   * [Gradle plugin](client_migrate_1-x_to_2-x.md#gradle-plugin)
      * [The plugin id changed ... and there are now two Gradle plugins](client_migrate_1-x_to_2-x.md#the-plugin-id-changed--and-there-are-now-two-gradle-plugins)
      * [Configuration to build with Spring Boot 3](client_migrate_1-x_to_2-x.md#configuration-to-build-with-spring-boot-3)
   * [Base configuration (GraphQL schema, server url...)](client_migrate_1-x_to_2-x.md#base-configuration-graphql-schema-server-url)
   * [Spring GraphQlClient](client_migrate_1-x_to_2-x.md#spring-graphqlclient)
   * [Support removed for javax.ws.rs.client.Client](client_migrate_1-x_to_2-x.md#support-removed-for-javaxwsrsclientclient)
* [Other changes](client_migrate_1-x_to_2-x.md#other-changes)
   * [OAuth](client_migrate_1-x_to_2-x.md#oauth)
   * [How to get the query, mutation and subscription executors?](client_migrate_1-x_to_2-x.md#how-to-get-the-query-mutation-and-subscription-executors)
   * [The GraphQLRequest class](client_migrate_1-x_to_2-x.md#the-graphqlrequest-class)
   * [GraphQLRequestExecutionException (getting the errors returned by the GraphQL server)](client_migrate_1-x_to_2-x.md#graphqlrequestexecutionexception-getting-the-errors-returned-by-the-graphql-server)
* [Query and Mutation (choice of the transport protocol)](client_migrate_1-x_to_2-x.md#query-and-mutation-choice-of-the-transport-protocol)
* [Subscription](client_migrate_1-x_to_2-x.md#subscription)

<!-- Created by https://github.com/ekalinin/github-markdown-toc -->
<!-- Added by: runner, at: Sat Jun 22 21:07:29 UTC 2024 -->

<!--te-->


# Introduction

This page describe how to migrate a client implementation from a 1.x version to the last 2.x version.

If you're looking for a migration of the server implementation, please check the [[Server migration from 1.x to 2.x|server_migrate_1-x_to_2-x]]


The 2.x version is based on [spring-graphql](https://spring.io/projects/spring-graphql). Spring and spring-graphql are responsible for the whole transport part. The first versions allows to easily move from 1.x to 2.x versions.


# Main changes

## Spring dependencies

This project is based __in Spring WebFlux__.

## Compatibility with Spring 3

The generated code is compatible with Spring 3.

If you're using the Gradle plugin you may have to check the [configuration to build with Spring Boot 3](#configuration-to-build-with-spring-boot-3)

### Replacement of `import javax` by `import jakarta`

If you use the _generateJPAAnnotation_ plugin parameter with Spring 3, you must set the _useJakartaEE9_ plugin parameter to _true_.

### Issues with the Gradle plugin

Gradle mixes dependencies between plugin executions: where everything is fine with Maven, the execution of the Gradle plugin may end with some `ClassNotFoundException` errors. 

Please go to the [Configuration to build with Spring Boot 3](#configuration-to-build-with-spring-boot-3) section to solve it.


## Impact on plugin parameters: change of some default values

It was planned to force some plugin parameters to specific values. But this would have to much impact in existing code.  So only the default value changed: new users will have a better code generation. "Old" users can keep the behavior they had, to avoid any code modification.

The recommendation is to follow these default value. But you can force these parameters to their previous value, if it has too much impact on your code.

TODO: change the test code accordingly.

### copyRuntimeSources (no defaults to false)

The default value was _true_. It is now _false_.

* If copyRuntimeSources=true, the runtime is copied along with the generated code. The project configuration (pom.xml or build.gradle) must contain the <code>com.graphql-java-generator:graphql-java-dependencies</code> dependency, with the same version as the GraphQL plugin
* If copyRuntimeSources=false, the runtime is NOT copied along with the generated code. The project configuration (pom.xml or build.gradle) must contain the <code>com.graphql-java-generator:graphql-java-runtime</code> dependency, with the same version as the GraphQL plugin

### generateDeprecatedRequestResponse (now defaults to false)

The default value changed from true (in 1.x version) to false (since 2.0).

The first versions of the plugin generate classes that are actually useless, and pollute the generated code. The recommended value for this parameter is _false_.

The main change, then, is that your code will have to use the `Executor`s method, like explained in the [[wiki client page|client_spring]].


### separateUtilityClasses (now defaults to true)


This parameter separates the utility classes generates by the plugin, from the generated classes that match the GraphQL schema (POJO...). This allows a better code structure, and may avoid some class name conflict.
But changing this may have impact on existing code.

So, in 2.x versions:
* Its default value changed from false to true
* It is recommended to accept this default value, and adapt your code, as this separates the generated code that maps the GraphQL schema from the utility code that helps to start the server or execute the requests.
* You can define its value to false, to avoid impact on your code.

## Change your plugin dependencies from `dependencies` to `runtime`

A note about the `copyRuntimeSources` plugin parameter. If its previous value was unset, or set to true, then you must change your project dependency from `dependencies` to `runtime`. That is: change `graphql-java-server-dependencies:pom` (or `graphql-java-client-dependencies:pom`) to `graphql-java-server-runtime:jar` (or `graphql-java-server-runtime:jar`).

For instance, _if you're using the plugin for a server_, you must change:

```xml
		<dependency>
			<groupId>com.graphql-java-generator</groupId>
			<artifactId>graphql-java-server-dependencies</artifactId>
			<version>Plugin's version</version>
			<type>pom</type>
		</dependency>
```

to this:

```xml
		<dependency>
			<groupId>com.graphql-java-generator</groupId>
			<artifactId>graphql-java-server-runtime</artifactId>
			<version>Plugin's version</version>
		</dependency>
```

That is: change `dependencies` to `runtime`, and remove `<type>pom</type>`.


For Gradle, _if you're using the plugin for a server_, you must change:

```
    implementation "com.graphql-java-generator:graphql-java-server-dependencies:${project.pluginRuntimeVersion}" 
```

to this:

```
    implementation "com.graphql-java-generator:graphql-java-server-runtime:${project.pluginRuntimeVersion}" 
```

## Task/Goal generatePojo

The default value for the `copyRuntimeSources` is false since 2.0. This implies to add the `graphql-java-server-runtime:jar` dependency to the project, that in turn implies other dependencies.

Thus, when using the Task/Goal `generatePojo`, it is recommended to set `copyRuntimeSources` to true. This avoid to add this runtime dependency.

## Gradle plugin

### The plugin id changed ... and there are now two Gradle plugins

The id changed from `com.graphql_java_generator.graphql-gradle-plugin` to:
* `com.graphql-java-generator.graphql-gradle-plugin` if you're building your project with Spring Boot 2 and Spring Framework 5
* `com.graphql-java-generator.graphql-gradle-plugin3` if you're building your project with Spring Boot 3 and Spring Framework 6


So the plugins section of the _build.gradle_ is now, for instance:

```

plugins {
	// Starting from 2.0RC1, the top level domain changed from "com.graphql_java_generator" to "com.graphql-java-generator"
	id "com.graphql-java-generator.graphql-gradle-plugin" version "${graphQLPluginVersion}"
...
}
```

### Configuration to build with Spring Boot 3

The GraphQL plugin is compiled with Spring Boot 2.7. When the build declared other plugins, and these plugins use Spring  dependencies, there may be dependencies 'contentions'. 

The errors you could encounter are typically:
* ClassNotFound Error for the  `org.springframework.core.NestedIOException` class
* Issues when searching for the `com.graphql-java-generator:graphql-maven-plugin-logic` dependency

To solve this, you have to use the plugin3, like this:

```
plugins {
	// Starting from 2.0RC1, the top level domain changed from "com.graphql_java_generator" to "com.graphql-java-generator"
	id "com.graphql-java-generator.graphql-gradle-plugin3" version "${graphQLPluginVersion}"
...
}

dependencies {
	// Use the server runtime ... for the server side :) 
	implementation "com.graphql-java-generator:graphql-java-server-runtime:${graphQLRuntimeVersion}"

	// OR
	
	// Use the client runtime ... for the client side :) 
	implementation "com.graphql-java-generator:graphql-java-client-runtime:${graphQLRuntimeVersion}"
	
	...
}
```

See the [Gradle change log](https://github.com/graphql-java-generator/graphql-gradle-plugin-project/blob/master_2.x/CHANGELOG.md) for the version to use.

## Base configuration (GraphQL schema, server url...)

(unchanged) The schema file is searched in `src/main/resources`. This overrides the schema default location of spring-graphql, which is _src/main/resources/graphql_

Here are some impact to consider:
* In 1.x releases of the plugin the GraphQL endpoint's path is configured by the `graphql.url` entry in the Spring configuration file (application.yml or application.properties)
    * [for servers only] In the 2.x releases, this configuration is manager by spring. So the relevant configuration entry is `spring.graphql.path` in the Spring configuration file. Its default value is `/graphql`
    * [for client only] As there seems to be no way to define two GraphQL server urls in Spring GraphQL yet, the configuration entry remains `graphql.endpointXXXXXX.url`, where XXXXXX is the suffix defined in your pom.xml or gradle.plugin (it may be undefined, and is then empty)
    * Note: take care that Spring's properties ends with path, whereas the client is an url.
* Exception management for Subscription
    * It is slightly different, as connection errors are now received by the callback, as the IO are now non blocking.

## `SpringBootApplication` annotation (and removal of `GraphQLConfiguration`)

The `GraphQLConfiguration` class has been removed. It was used to manage GraphQL configuration for non Spring apps based on the Jersey http client. The support for these apps has been removed, as the generated code is based on Spring. Non-spring apps are still supported, provided that they are encapsulated in a Spring app, like documented in the [[non Spring app|client_non_spring]] page.

An impact is the use of the `@SpringBootApplication` annotation, on the main app class. The `GraphqlClientUtils` should be used instead, along with the `QueryExecutor` that must be loaded as Spring Bean, like this:

```java
@SpringBootApplication(scanBasePackageClasses = { SpringMain.class, GraphqlClientUtils.class, QueryExecutor.class })
public class SpringMain {
	... Do something that uses GraphQL
}
```

## Spring `GraphQlClient`

Behind the query, mutation and subscription executors that are generated by the plugin, all requests are actually executed by a Spring `GraphQlClient` bean. The generated autoconfiguration class contains one or two such beans:
* A bean named `httpGraphQlClient` that is used to execute queries and mutations.
    * The beans uses the generated Spring `WebClient` bean to execute the requests over http.
* A bean named `webSocketGraphQlClient` (only if subscriptions are defined in the GraphQL schema), that is used to execute subscriptions

Like all the beans defined in the generated Spring auto configuration class, these beans can be overriden in your own Spring configuration. You'll just have to create a bean of the same name and type, and mark is as `@Primary` (_caution:_ the generated autoconfiguration class MUST NOT be scanned by your Spring configuration, otherwise it becomes a standard Configuration class, and the `@Primary` annotation won't work). This allows to, for instance:
* Define the `CodecCustomizer`
* Provide your own `HttpClient`
* Add an `ExchangeFilterFunction`, like the `ServerOAuth2AuthorizedClientExchangeFilterFunction` to manage OAuth on websocket for subscriptions (see below)

## Support removed for `javax.ws.rs.client.Client`

The `javax.ws.rs.client.Client` is no more accepted. The Spring stack must be used instead.

# Other changes

## OAuth

__OAuth__ is now supported by the standard Spring Boot configuration classes.


You'll still have to declare the oauth provider. For instance, for an `application.properties` that contains:

```
...

# Configuration for OAuth2, for our local OAuth authorization server
spring.security.oauth2.client.registration.provider_test.authorization-grant-type=client_credentials
spring.security.oauth2.client.registration.provider_test.client-id=clientId
spring.security.oauth2.client.registration.provider_test.client-secret=secret

...
```

then you'll have to define these beans in your configuration class:

```java
	@Bean
	@Primary
	ServerOAuth2AuthorizedClientExchangeFilterFunction serverOAuth2AuthorizedClientExchangeFilterFunction(
			ReactiveClientRegistrationRepository clientRegistrations) {
		ServerOAuth2AuthorizedClientExchangeFilterFunction oauth = new ServerOAuth2AuthorizedClientExchangeFilterFunction(
				clientRegistrations, new UnAuthenticatedServerOAuth2AuthorizedClientRepository());
		oauth.setDefaultClientRegistrationId("provider_test");
		return oauth;
	}

	@Bean
	@Primary
	public WebClient webClient(String graphqlEndpoint,
			CodecCustomizer defaultCodecCustomizer,
			@Autowired(required = false) @Qualifier("httpClient") HttpClient httpClient,
			@Autowired(required = false) @Qualifier("serverOAuth2AuthorizedClientExchangeFilterFunction") 				ServerOAuth2AuthorizedClientExchangeFilterFunction serverOAuth2AuthorizedClientExchangeFilterFunction) {
		return WebClient.builder()
				.baseUrl(graphqlEndpoint)
				.defaultHeader(HttpHeaders.CONTENT_TYPE, MediaType.APPLICATION_JSON_VALUE)
				.defaultUriVariables(Collections.singletonMap("url", graphqlEndpoint))
				.filter(serverOAuth2AuthorizedClientExchangeFilterFunction)
				.build();
	}
```



## How to get the query, mutation and subscription executors?

The generated `Executors` are Spring beans, and should now be retrieved only as Spring bean, like this:

```Java
@Component
public class MyComponent {

	@Autowired
	QueryExecutor queryExecutor;

	public void doSomething(){
		List<Character> withoutParameters() = queryExecutor.withoutParameters("{appearsIn name }");
		...
	}
}
```

## The `GraphQLRequest` class

It is used to execute full requests. It is now suffixed by the schema suffix defined in the `springBeanSuffix` defined in the plugin configuration, which is an empty string by default.

Prepared full requests can be prepared like this:

```Java
@Component
class MySpringComponent {

	@Autowired
	AnotherMutationTypeExecutor mutationExecutor;
	
	private GraphQLRequest GraphQLRequest;
	
	public MySpringComponent() {
		GraphQLRequest = new GraphQLRequest("mutation{createHuman (human: &humanInput) {id name appearsIn friends {id name}}}");
	}

	void doSomething(Human humanParam) {
		Human human = mutationExecutor.exec(GraphQLRequest, "humanInput", humanParam).getCreateHuman();
		
		... Do something useful with human
	}
```

## GraphQLRequestExecutionException (getting the errors returned by the GraphQL server)

The `GraphQLRequestExecutionException` allows to retrieve the errors returned by the GraphQL server through its `getErrors()` method.

As spring-graphql encapsulates these errors into the `org.springframework.graphql.ResponseError` class, the `getErrors()` return type is now `List<ResponseError>`.


# Query and Mutation (choice of the transport protocol)

The new `queryMutationExecutionProtocol` plugin parameter allows to choose between http (default) and webSocket.


# Subscription

The `SubscriptionClient` now contains only the `unsubscribe()` method. The `getSession()` (that allows to retrieve the `WebSocketSession` has been removed, as all the web socket management is now done by spring-graphql)

The `SubscriptionCallback` interface is unchanged. But its `onError(Throwable)` method is now called with a `GraphQLRequestExecutionException`: its `getErrors()` method allows to retrieve the list of errors returned by the GraphQL server.