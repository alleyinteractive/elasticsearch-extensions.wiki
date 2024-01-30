# disable_empty_search

Disables the ability to search without specifying a search term.

**Usage**

`disable_empty_search()`

**Example**

```php
add_action(
	'elasticsearch_extensions_config',
	 function( $es_config ) {
		$es_config->disable_empty_search();
	 }
);
```

# disable_phrase_matching

Disables the phrase matching feature (phrase matching is disabled by default).

**Usage**

`disable_phrase_matching()`

**Example**

```php
add_action(
	'elasticsearch_extensions_config',
	 function( $es_config ) {
		$es_config->disable_phrase_matching();
	 }
);
```


# enable_cap_author_aggregation

Enables an aggregation on Co-Authors Plus authors. Goes above and beyond what is included in a normal taxonomy aggregation to map the labels to the Co-Authors Plus author names. Additionally, adds custom sort options for sorting by author last name, first name, or display name in addition to the normal sort options.

**Usage**

`enable_cap_author_aggregation( array $args = [] )`

**Available Arguments**

| Key | Default | Possible Values | Description |
|-----|---------|-----------------|-------------|
| `label` | `'Author'` | (any string) | The human-readable name for this aggregation. |
| `order` | `'DESC'` | `'ASC'`, `'DESC'` | How to sort by the `orderby` field. |
| `orderby` | `'count'` | `'count'`, `'display_name'`, `'first_name'`, `'key'`, `'label'`, `'last_name'` | The field to order results by. |
| `query_var` | `'taxonomy_author'` | (any URL-safe string) | The query var to use in the URL. |
| `relation` | `'AND'` | `'AND'`, `'OR'` | The logical relationship between each selected author when there is more than one. |

**Example**

```php
add_action(
	'elasticsearch_extensions_config',
	 function( $es_config ) {
		$es_config->enable_cap_author_aggregation(
			[
				'label'     => __( 'Author Name', 'my-cool-theme' ),
				'order'     => 'ASC',
				'orderby'   => 'last_name',
				'query_var' => 'my_cool_query_var',
				'relation'  => 'OR',
			]
		);
	 }
);
```

# enable_custom_date_range_aggregation

Enables an aggregation based on a custom date range. This doesn't function like a normal aggregation in that it doesn't add the aggregation to the request and store the results in buckets, but it does use the `fs` query var and filter the results like a selection on an aggregation value would. Users are currently responsible for building their own interface for populating the from and to dates in the form and sending the data as an ISO-8601 string. The expected data structure is an array containing the from date and the to date as separate ISO-8601 strings. For example, in a URL: `?fs[custom_date_range][]=2020-02-01T00:00:00Z&fs[custom_date_range][]=2020-02-28T23:59:59Z`.

**Usage**

`enable_custom_date_range_aggregation( array $args = [] )`

**Available Arguments**

| Key | Default | Possible Values | Description |
|-----|---------|-----------------|-------------|
| `label` | `'Custom Date Range'` | (any string) | The human-readable name for this aggregation. |
| `query_var` | `'custom_date_range'` | (any URL-safe string) | The query var to use in the URL. |

**Example**

```php
add_action(
	'elasticsearch_extensions_config',
	 function( $es_config ) {
		$es_config->enable_custom_date_range_aggregation(
			[
				'label'     => __( 'Date Range', 'my-cool-theme' ),
				'query_var' => 'my_cool_query_var',
			]
		);
	 }
);
```

# enable_empty_search

Enables the ability to search without specifying a search term.

**Usage**

`enable_empty_search()`

**Example**

```php
add_action(
	'elasticsearch_extensions_config',
	 function( $es_config ) {
		$es_config->enable_empty_search();
	 }
);
```

# enable_phrase_matching

Enables phrase matching for search queries. Allows users to wrap parts of the query in `"` double quotes to signify to Elasticsearch that the wrapped part of the query should be matched exactly in any corresponding documents. This feature uses a `multi_match` query with `type` set to `phrase`. The phrase matched query is only activated if the delineator is set. When the phrase match query is active, any parts of the query that are not wrapped within double quotes will be scored relatively. For example given a query for `the "quick brown" fox`, the word `fox` will still be scored as part of the main query, but will not factor in what posts are returned. In other words, only posts with `quick brown` will be shown, but any other content in the query will be sed in determining the relative scores of each of the hits.

For more information on phrase matching, please see:
* https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-multi-match-query.html 
* https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-match-query-phrase.html

**Usage**

`enable_phrase_matching()`

**Example**

```php
add_action(
	'elasticsearch_extensions_config',
	 function ( $es_config ) {
		$es_config->enable_phrase_matching();
	 }
);
```


# enable_post_date_aggregation

Enables an aggregation based on the post date according to a specified interval which defaults to years. The default behavior is to allow aggregating by publication date within a specific year, e.g., "show me all articles that were published in 2020." The interval can be changed to aggregate data by quarter, month, week, day, etc.

**Usage**

`enable_post_date_aggregation( array $args = [] )`

**Available Arguments**

| Key | Default | Possible Values | Description |
|-----|---------|-----------------|-------------|
| `interval` | `'year'` | `'year'`, `'quarter'`, `'month'`, `'week'`, `'day'`, `'hour'`, `'minute'` | The unit of time to aggregate results by. |
| `label` | `'Date'` | (any string) | The human-readable name for this aggregation. |
| `order` | `'DESC'` | `'ASC'`, `'DESC'` | How to sort by the `orderby` field. |
| `orderby` | `'count'` | `'count'`, `'key'`, `'label'` | The field to order results by. |
| `query_var` | `'post_date'` | (any URL-safe string) | The query var to use in the URL. |

**Example**

```php
add_action(
	'elasticsearch_extensions_config',
	 function( $es_config ) {
		$es_config->enable_post_date_aggregation(
			[
				'label'     => __( 'Publication Month', 'my-cool-theme' ),
				'order'     => 'ASC',
				'orderby'   => 'key',
				'query_var' => 'my_cool_query_var',
			]
		);
	 }
);
```

# enable_post_type_aggregation

Enables an aggregation based on post type (e.g., posts, pages, etc).

**Usage**

`enable_post_type_aggregation( array $args = [] )`

**Available Arguments**

| Key | Default | Possible Values | Description |
|-----|---------|-----------------|-------------|
| `label` | `Content Type` | (any string) | The human-readable name for this aggregation. |
| `order` | `'DESC'` | `'ASC'`, `'DESC'` | How to sort by the `orderby` field. |
| `orderby` | `'count'` | `'count'`, `'key'`, `'label'` | The field to order results by. |
| `query_var` | `'post_type'` | (any URL-safe string) | The query var to use in the URL. |

**Example**

```php
add_action(
	'elasticsearch_extensions_config',
	 function( $es_config ) {
		$es_config->enable_post_type_aggregation(
			[
				'label'     => __( 'Post Type', 'my-cool-theme' ),
				'order'     => 'ASC',
				'orderby'   => 'label',
				'query_var' => 'my_cool_query_var',
			]
		);
	 }
);
```

# enable_relative_date_aggregation

Enables an aggregation based on whether a post was published within a certain number of days from the current date. Defaults to providing aggregation buckets for the last 7 days, last 30 days, and last 90 days, but can be customized with any number of day intervals.

**Usage**

`enable_relative_date_aggregation( array $args = [] )`

**Available Arguments**

| Key | Default | Possible Values | Description |
|-----|---------|-----------------|-------------|
| `intervals` | `[7, 30, 90]` | (any array of positive integers) | The number of days prior to the current date to include in each bucket. |
| `label` | `'Relative Date'` | (any string) | The human-readable name for this aggregation. |
| `order` | `'DESC'` | `'ASC'`, `'DESC'` | How to sort by the `orderby` field. |
| `orderby` | `'count'` | `'count'`, `'key'`, `'label'` | The field to order results by. |
| `query_var` | `'relative_date'` | (any URL-safe string) | The query var to use in the URL. |

**Example**

```php
add_action(
	'elasticsearch_extensions_config',
	 function( $es_config ) {
		$es_config->enable_relative_date_aggregation(
			[
				'intervals' => [ 7, 30, 365 ],
				'label'     => __( 'Published Within', 'my-cool-theme' ),
				'order'     => 'ASC',
				'orderby'   => 'key',
				'query_var' => 'my_cool_query_var',
			]
		);
	 }
);
```

# enable_search_suggestions

Adds a `search_as_you_type` field to the post mapping. By default, the field is populated with the post title on posts in all indexed post types and can be filtered with the [`elasticsearch_extensions_post_search_suggestions_text` filter](https://github.com/alleyinteractive/elasticsearch-extensions/wiki/Filters#elasticsearch_extensions_post_search_suggestions_text). Also by default, a REST API search handler will be registered that suggests posts for the given search term.

**Usage**

`enable_search_suggestions( array $args = [] )`

**Available Arguments**

| Key | Default | Possible Values | Description |
|-----|---------|-----------------|-------------|
| `post_types` | `[]` | (any post type name) | Limit suggestions to this subset of indexed post types. |
| `show_in_rest` | `true` | `true`, `false` | Whether to register REST API search handlers for querying suggestions. |

**Example**

```php
add_action(
	'elasticsearch_extensions_config',
	 function ( $es_config ) {
		$es_config->enable_search_suggestions(
			[
				'post_types' => [ 'post', 'page' ],
			],
		);
	 }
);
```

```bash
curl -G -d 'type=post-suggestion' -d 'search=hello' https://www.example.com/wp-json/wp/v2/search
curl -G -d 'type=post-suggestion' -d 'search=hello' -d 'subtype[]=page' https://www.example.com/wp-json/wp/v2/search
curl -G -d 'type=post-suggestion' -d 'search=hello' -d 'include=1,2,3' https://www.example.com/wp-json/wp/v2/search
curl -G -d 'type=post-suggestion' -d 'search=hello' -d 'exclude=1,2,3' https://www.example.com/wp-json/wp/v2/search
```

# enable_taxonomy_aggregation

Enables an aggregation based on terms in the specified taxonomy. Will automatically read the taxonomy label and term names from the WordPress database, so the only required field is the taxonomy slug.

**Usage**

`enable_taxonomy_aggregation( string $taxonomy, array $args = [] )`

**Available Arguments**

| Key | Default | Possible Values | Description |
|-----|---------|-----------------|-------------|
| `label` | `$taxonomy->labels->singular_name` | (any string) | The human-readable name for this aggregation. |
| `order` | `'DESC'` | `'ASC'`, `'DESC'` | How to sort by the `orderby` field. |
| `orderby` | `'count'` | `'count'`, `'key'`, `'label'` | The field to order results by. |
| `query_var` | `'taxonomy_{$taxonomy->name}'` | (any URL-safe string) | The query var to use in the URL. |
| `relation` | `'AND'` | `'AND'`, `'OR'` | The logical relationship between each selected term when there is more than one. |

**Example**

```php
add_action(
	'elasticsearch_extensions_config',
	 function( $es_config ) {
		$es_config->enable_taxonomy_aggregation(
			'my-cool-taxonomy',
			[
				'label'     => __( 'My Cool Taxonomy', 'my-cool-theme' ),
				'order'     => 'ASC',
				'orderby'   => 'label',
				'query_var' => 'my_cool_query_var',
				'relation'  => 'OR',
			]
		);
	 }
);
```

# restrict_post_meta

Restricts the indexable post meta to the list of post meta field names provided.

**Usage**

`restrict_post_meta( string[] $post_meta )`

**Example**

```php
add_action(
	'elasticsearch_extensions_config',
	 function( $es_config ) {
		$es_config->restrict_post_meta( [ 'search_keywords' ] );
	 }
);
```

# restrict_post_types

Restricts the indexable post types to the list of post type slugs provided.

**Usage**

`restrict_post_types( string[] $post_types )`

**Example**

```php
add_action(
	'elasticsearch_extensions_config',
	 function( $es_config ) {
		$es_config->restrict_post_types( [ 'post', 'page', 'my-cool-custom-post-type' ] );
	 }
);
```

# restrict_post_statuses

Restricts the indexable post statuses.

Some adapters, like VIP Search and ElasticPress, index only the `publish` post status.

**Usage**

`restrict_post_statuses( string[] $post_statuses )`

**Example**

```php
add_action(
	'elasticsearch_extensions_config',
	 function( $es_config ) {
		$es_config->restrict_post_statuses( [ 'publish', 'my-cool-custom-post-status' ] );
	 }
);
```

# restrict_taxonomies

Restricts the indexable taxonomies to the list of taxonomy slugs provided.

**Usage**

`restrict_taxonomies( string[] $taxonomies )`

**Example**

```php
add_action(
	'elasticsearch_extensions_config',
	 function( $es_config ) {
		$es_config->restrict_taxonomies( [ 'category', 'post_tag', 'my-cool-custom-taxonomy' ] );
	 }
);
```
