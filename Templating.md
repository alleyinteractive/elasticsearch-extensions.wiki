To integrate aggregations into your search template, there are some helper functions that can be used to output an aggregation as a list of checkboxes or as a select control inside of your search form. Additionally, if you need to control the aggregation's output more strictly than what is possible with the default output, you can work directly with the aggregation object, which has a list of aggregation buckets with properties (count, key, label, selected) which can be used to create a custom form control or to populate an API response.

# Getting an Aggregation

In order to get an aggregation, you need to query it based on its label or its query var. For example, the post type aggregation has a query var of `post_type`, and taxonomy aggregations have a query var of `taxonomy_{$taxonomy_name}`, such as `taxonomy_category`.

## get_aggregation_by_label

**Usage**

`elasticsearch_extensions()->get_aggregation_by_label( string $label )`

**Parameters**

`$label`

*(string)* The human-readable label for the aggregation.

**Example**

```php
$post_type_aggregation = elasticsearch_extensions->get_aggregation_by_label( 'Content Type' );
```

## get_aggregation_by_query_var

**Usage**

`elasticsearch_extensions()->get_aggregation_by_query_var( string $query_var )`

**Parameters**

`$query_var`

*(string)* The machine-readable query var for the aggregation.

**Example**

```php
$post_type_aggregation = elasticsearch_extensions->get_aggregation_by_query_var( 'post_type' );
```

# Outputting Aggregation Form Fields

Once you have the aggregation, you can output the form fields using the `checkboxes` or `select` methods. When using these methods, you can't control the markup that is generated, although you can use [filters](Filters) to modify things like labels and buckets.

## checkboxes

**Usage**

`$aggregation->checkboxes()`

**Example**

```php
elasticsearch_extensions->get_aggregation_by_query_var( 'post_type' )->checkboxes();
```

## select

**Usage**

`$aggregation->select()`

**Example**

```php
elasticsearch_extensions->get_aggregation_by_query_var( 'post_type' )->select();
```

# Iterating Over Buckets

If you want to be in full control of the output of an aggregation, including iterating over its buckets, you can use the `get_buckets()` method in the aggregation object to fetch a list of `Bucket` objects and loop over them yourself, either to print HTML or populate an API response.

## get_buckets

**Usage**

`$aggregation->get_buckets()`

**Example**

```php
$buckets = elasticsearch_extensions->get_aggregation_by_query_var( 'post_type' )->get_buckets();
```