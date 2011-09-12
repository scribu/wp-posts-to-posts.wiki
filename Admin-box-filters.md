**0.9-alpha only!**

### Ordering pages alphabetically

When creating connections, say you want to order pages alphabetically instead of chronologically in the All tab.

You can do this with a little bit of PHP:

```php
<?php
function order_pages_by_title( $args, $context ) {
	if ( 'page' == $context['to'] ) {
		$args['orderby'] = 'title';
		$args['order'] = 'asc';
	}

	return $args;
}

add_filter( 'p2p_possible_connections_args', 'order_pages_by_title', 10, 2 );
```

Here are the filters which you can use for altering the admin boxes behaviour:

* `'p2p_possible_connections_args'` - called before querying for posts that the user can connect to the current post.
* `'p2p_current_connections_args'` - called before querying for posts that are already connected to the current post.
* `'p2p_new_post_args'` - called before creating a post via the "New" tab.

All of the above filters pass two parameters:

* array `$args` - the current arguments that are being filtered.
* array `$context` - information about the current connection type.
