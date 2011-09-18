Now that you've mastered the [[basic usage]] of the plugin, let's see what else we can do.

With Posts 2 Posts, it's possible to store arbitrary information _per connection_.

### Defining connection fields

You define additional fields in the p2p_register_connection_type() call, like so:

```php
<?php
p2p_register_connection_type( array(
	'from' => 'post',
	'to' => 'page',
 
	'fields' => array(
		'count' => 'Count',
		'type' => 'Type'
	)
) );
```

Each key in the 'fields' array represents a connection field, while it's associated value is the title for that field. They will show up as additional columns in the connection box in the admin.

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

#### 0.8

```php
<?php
$connected = new WP_Query( array(
	'post_type' => 'post',
	'connected_from' => get_queried_object_id()

	// We're only interested in 'strong' connections
	'connected_meta' => array( 'type' => 'strong' )
) );
```

#### 0.9-alpha3

```php
<?php
$connected = $my_connection_type->get_connected( get_queried_object_id(), array(
	// We're only interested in 'strong' connections
	'connected_meta' => array( 'type' => 'strong' )
) );
```
