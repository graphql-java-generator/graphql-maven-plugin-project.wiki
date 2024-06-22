<!-- Client app personalization-->

<!--ts-->
* [Client app personalization](client_personalization.md#client-app-personalization)
* [Use the plugin parameters](client_personalization.md#use-the-plugin-parameters)
* [[Spring app] provide Spring beans](client_personalization.md#spring-app-provide-spring-beans)
* [[Deprecated, only for 1.x versions] Use a preconfigured Jersey client](client_personalization.md#deprecated-only-for-1x-versions-use-a-preconfigured-jersey-client)
* [Use your own code templates](client_personalization.md#use-your-own-code-templates)

<!-- Created by https://github.com/ekalinin/github-markdown-toc -->
<!-- Added by: runner, at: Sat Jun 22 21:07:30 UTC 2024 -->

<!--te-->



# Client app personalization

This page explains how to change the default plugin behavior, and adapt it to your needs.

# Use the plugin parameters

You can configure several things, from the _pom.xml_ or _build.gradle_ files.

You'll find all the available parameters on the [plugin web site](https://graphql-maven-plugin-project.graphql-java-generator.com/graphql-maven-plugin/plugin-info.html).

# [Spring app] provide Spring beans

As explained on the [[Client Spring page|client_spring]], the GraphQL plugin defines an auto-configuration class, that provides default Spring beans. And the whole system is built as a Spring Boot app.

So, you can personalize the plugin behavior by:
* Define the proper properties in the _application.properties_ or _application.yml_ spring configuration file
* Define Spring bean, that can override:
    * the beans defined in the GraphQL plugin's auto-configuration class. Take a look at the [[Client Spring page|client_spring]] for more information.
    * the beans defined by Sprint Boot. You'll find lots of documentation about this on the net.

__Important note__: if you're using the `springBeanSuffix` plugin parameter, then all the bean you define must be suffixed by the suffix defined in `springBeanSuffix`.

# [Deprecated, only for 1.x versions] Use a preconfigured Jersey client

If you don't use the Spring app, you can use a preconfigured Jersey client instance to support customization of the rest request:

```java
    public QueryExecutor(String graphqlEndpoint, Client client, ObjectMapper objectMapper)
```


# Use your own code templates

The plugin generates the code, from a Velocity templates. You can override the provided templates.
  
Please take a look at the [[custom templates doc|usage_customtemplates]] for all the details. 
