There are 3 query vars that can be used to order posts by a particular [[connection field|https://github.com/scribu/wp-posts-to-posts/wiki/Connection-information]]:

### `'connected_orderby'` => `'meta_key'`

First you choose which custom field you would like to order on.

### `'connected_order'` => `'asc'` or `'desc'` (default: `'asc'`)

Next, you define the actual order: ascending or descending.

### `'connected_order_num'` => `true` or `false` (default: `false`)

Finally, you can specify wether the meta values should be treated as numbers or not.

All together:

<pre lang="php">
$ordered_posts = get_posts( array(
	'connected_from' => get_queried_object_id(),
	'post_type' => 'product',
	'nopaging' => true,
	'connected_orderby' => 'order',
	'connected_order' => 'asc',
	'connected_order_num' => true,
	'suppress_filters' => false,
) );

p2p_list_posts( $ordered_posts );
</pre>