# Actions

## elasticsearch_extensions_config

`do_action( 'elasticsearch_extensions_config', Controller $controller )`

An action hook that fires after this plugin is initialized and is ready for configuration.

**Parameters**

`$controller`

*(Elasticsearch_Extensions\Controller)* The instance of the controller class, which is used to configure the plugin.

**Source**

[`lib/class-controller.php`](/alleyinteractive/elasticsearch-extensions/blob/main/lib/class-controller.php)

# Filters

## elasticsearch_extensions_aggregation_date_format

`apply_filters( 'elasticsearch_extensions_aggregation_date_format', string $format, string $interval, string $aggregation, string $mapped_field )`

Filters the Elasticsearch date format string used in the `date_histogram` aggregation.

**Parameters**

`$format`

*(string)* The format to use.

`$interval`

*(string)* The interval to aggregate (year, month, etc).

`$aggregation`

*(string)* The aggregation slug to use for grouping.

`$mapped_field`

*(string)* The mapped field to use for the date aggregation.

**Source**

[`lib/class-dsl.php`](/alleyinteractive/elasticsearch-extensions/blob/main/lib/class-dsl.php)

## elasticsearch_extensions_aggregation_date_label

`apply_filters( 'elasticsearch_extensions_aggregation_date_label', string $label )`

Allows the label for a date aggregation to be filtered. For example, can be used to convert "2022-04" to "April 2022".

**Parameters**

`$label`

*(string)* The label to use.

**Source**

[`lib/aggregations/class-post-date.php`](/alleyinteractive/elasticsearch-extensions/blob/main/lib/aggregations/class-post-date.php)

## elasticsearch_extensions_aggregation_post_type_label

`apply_filters( 'elasticsearch_extensions_aggregation_post_type_label', string $label )`

Allows the label field for a post type aggregation to be filtered. For example, this filter could be used to use the plural form of the label instead of the singular.

**Parameters**

`$label`

*(string)* The slug of the label to use. See get_post_type_labels() for a full list of options.

**Source**

[`lib/aggregations/class-post-type.php`](/alleyinteractive/elasticsearch-extensions/blob/main/lib/aggregations/class-post-type.php)

## elasticsearch_extensions_aggregation_term_size

`apply_filters( 'elasticsearch_extensions_aggregation_term_size', int $size, string $aggregation )`

Allows the `size` property of a terms aggregation to be filtered. By default, Elasticsearch Extensions will return up to 1000 different terms on a terms aggregation, but this value can be increased for completeness or decreased for performance.

**Parameters**

`$size`

*(int)* The maximum number of terms to return. Defaults to 1000.

`$aggregation`

*(string)* The unique aggregation slug.

**Source**

[`lib/class-dsl.php`](/alleyinteractive/elasticsearch-extensions/blob/main/lib/class-dsl.php)

## elasticsearch_extensions_buckets

`apply_filters( 'elasticsearch_extensions_buckets', Bucket[] $buckets, Aggregation $aggregation )`

Allows the buckets to be filtered before they are displayed, which can allow for removing certain items, or changing labels, or changing the sort order of buckets.

**Parameters**

`$buckets`

*(Elasticsearch_Extensions\Aggregations\Bucket[])* The array of buckets to filter.

`$aggregation`

*(Elasticsearch_Extensions\Aggregations\Aggregation)* The aggregation that the buckets are associated with.

**Source**

[`lib/aggregations/class-aggregation.php`](/alleyinteractive/elasticsearch-extensions/blob/main/lib/aggregations/class-aggregation.php)

## elasticsearch_extensions_searchable_fields

`apply_filters( 'elasticsearch_extensions_searchable_fields', string[] $fields, DSL $dsl )`

Filter the Elasticsearch fields to search. The fields should already be mapped (use `$dsl->map_field()`, `$dsl->map_tax_field()`, or `$dsl->map_meta_field()` to map a field).

**Parameters**

`$fields`

*(string[])* A list of string fields to search against. Defaults to the post title at 3x priority, the post excerpt, the post content, the post author's display name, and the attachment's alt text (for attachments).

`$dsl`

*(Elasticsearch_Extensions\DSL)* The DSL object, which provides `map_field` functionality.

**Source**

[`lib/class-dsl.php`](/alleyinteractive/elasticsearch-extensions/blob/main/lib/class-dsl.php)

## elasticsearch_extensions_aggregation_taxonomy_field

`apply_filters( 'elasticsearch_extensions_aggregation_taxonomy_field', string $field, WP_Taxonomy $taxonomy )`

Filters the unmapped field name used in a taxonomy aggregation. Defaults to `term_slug`, but can be changed to use the term ID, for example.

**Parameters**

`$field`

*(string)* The field to aggregate.

`$taxonomy`

*(WP_Taxonomy)* The taxonomy for this aggregation.

**Source**

[`lib/aggregations/class-taxonomy.php`](/alleyinteractive/elasticsearch-extensions/blob/main/lib/class-taxonomy.php)