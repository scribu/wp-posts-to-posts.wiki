Now that you've mastered the [[basic usage]] of the plugin, let's see what else we can do.

With Posts 2 Posts, it's possible to store arbitrary information _per connection_.

### Constant connection fields

If you want to have more than one connection types between the same types of posts, you add a 'data' arg to p2p_register_connection_type():

```php
<?php
p2p_register_connection_type( array(
	'name' => 'strong_posts_to_pages',
	'from' => 'post',
	'to' => 'page',
 	'title' => 'Strong Connections',
	'data' => array( 'type' => 'strong' )
) );
```

```php
<?php
p2p_register_connection_type( array(
	'name' => 'weak_posts_to_pages',
	'from' => 'post',
	'to' => 'page',
 	'title' => 'Weak Connections',
	'data' => array( 'type' => 'weak' )
) );
```

### User-editable connection fields

To allow a user to change the value of a field, you add a 'fields' arg to the p2p_register_connection_type() call, like so:

```php
<?php
p2p_register_connection_type( array(
	'name' => 'posts_to_pages',
	'from' => 'post',
	'to' => 'page',
 
	'fields' => array(
		'count' => 'Count',
		'type' => array( 
			'title' => 'Type',
			'values' => array( 'strong', 'weak' )
		),
		'special' => array(
			'title' => 'Special',
			'type' => 'checkbox'
		),
		'color' => array(
			'title' => 'Color',
			'type' => 'checkbox',
			'values' => array( 'green', 'yellow', 'blue', 'white' )
		),
	)
) );
```

Each connection in the box will now have two additional columns:

* a Count column, with a simple text input.
* a Type column, with a dropdown with two possible values: strong and weak.
* a Special column, with a single checkbox.
* a Color column, with several checkboxes.

Ok, now you can input additional connection information, but how do you access it afterwards?

### Accessing connection information

To display connection information, you use the connection id, which can be found in the `$post` variable as the `p2p_id` property:

```php
<?php
while( $connected->have_posts() ) : $connected->the_post();
	echo '<li>';

	the_title();

	// Display count and type
	echo '<br>';
	echo 'Count: ' . p2p_get_meta( $post->p2p_id, 'count', true );
	echo '<br>';
	echo 'Type: ' . p2p_get_meta( $post->p2p_id, 'type', true );

	echo '</li>';
endwhile;
```

You might notice that p2p_get_meta() looks very similar to the [[get_post_meta()|http://codex.wordpress.org/Function_Reference/get_post_meta]] function. The only difference is that, instead of a post id, you're using a connection id.

### Querying connections by their fields

Finally, it's also possible to filter connections depending on what metadata they have.

```php
<?php
$connected = p2p_type( 'posts_to_pages' )->get_connected( get_queried_object_id(), array(
	// We're only interested in 'strong' connections
	'connected_meta' => array( 'type' => 'strong' )
) );
```

Or you could use the more advanced [meta_query](http://codex.wordpress.org/Class_Reference/WP_Query#Custom_Field_Parameters) syntax:

```php
<?php
$connected = p2p_type( 'posts_to_pages' )->get_connected( get_queried_object_id(), array(
	// We're only interested in connections with a count bigger than 5
	'connected_meta' => array(
		array(
			'key' => 'count',
			'value' => 5,
			'compare' => '>',
			'type' => 'numeric',
		)
	)
) );
```
