<!--ts-->
<!--te-->


# Plugin usage

[[Project README|README]]

[Change Log](https://github.com/graphql-java-generator/graphql-maven-plugin-project/blob/master/CHANGELOG.md)

[[Custom Scalars|usage_customscalars]]

[[Custom Code Templates|usage_customtemplates]]

[[FAQ (for both client and server mode)|usage_faq]]

# Client mode

[[Creating a first app (spring)|client_spring]]

[[Creating a first app (non spring)|client_non_spring]]

[[Execute GraphQL requests|client_exec_graphql_requests]]

[[Client Tutorial|client_tutorial]]

[[Subscription|client_subscription]]

[[Introspection|client_introspection]]

[[Relay Connections|client_add_relay_connection]]

[[Runtime Classes|client_runtimeclasses]]

[[Access to an OAuth2 GraphQL server|client_oauth2]]

[[How to personalize the client app|client_personalization]]

[[FAQ (client mode)|client_faq]]

# Client mode

[[Server usage|server]]

[[Server Tutorial|server_tutorial]]

[[Subscription|server_subscription]]

[[Relay Connections|server_add_relay_connection]]

[[Implement an OAuth2 GraphQL server|server_oauth2]]

[[Howto personalize the generated code|server_schema_personalization]]

# Projet internal

[[How to build?|internal_howto_build]]

[[How to contribute?|internal_howto_contribute]]

[[How to create a PGP key?|internal_howto_pgp_key]]

[[How to release?|internal_howto_release]]



```Java
package com.graphql_java_generator.samples.forum.server.specific_code;

import java.util.List;
import java.util.UUID;
import java.util.concurrent.CompletableFuture;

import javax.annotation.Resource;

import org.dataloader.DataLoader;
import org.springframework.stereotype.Component;

import com.graphql_java_generator.samples.forum.server.GraphQLUtil;
import com.graphql_java_generator.samples.forum.server.Member;
import com.graphql_java_generator.samples.forum.server.Post;
import com.graphql_java_generator.samples.forum.server.Topic;
import com.graphql_java_generator.samples.forum.server.TopicDataFetchersDelegate;
import com.graphql_java_generator.samples.forum.server.jpa.MemberRepository;
import com.graphql_java_generator.samples.forum.server.jpa.PostRepository;
import com.graphql_java_generator.samples.forum.server.jpa.TopicRepository;

import graphql.schema.DataFetchingEnvironment;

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

