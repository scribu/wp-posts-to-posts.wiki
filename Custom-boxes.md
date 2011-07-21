Sometimes, the args that `p2p_register_connection_type()` accepts just aren't enough. In these cases, you can get your hands dirty by passing a custom class that is used to render the connection box.

The usual way of doing this is by [[extending|http://php.net/manual/en/language.oop5.inheritance.php]] the P2P_Box_Multiple class, like so:

```php
<?php
function my_connection_types() {
	if ( !function_exists( 'p2p_register_connection_type' ) )
		return;

	class My_P2P_Box extends P2P_Box_Multiple {

		protected function get_query_vars( $post_id, $page, $search ) {
			$query_vars = parent::get_query_vars( $post_id, $page, $search );

			// We want to only be able to connect posts that have the 'foo' tag.
			$query_vars['tag'] = 'foo';

			return $query_vars;
		}
	}

	p2p_register_connection_type( array(
		'from' => 'post',
		'to' => 'page',
		'box' => 'My_P2P_Box'
	) );
}
add_action( 'init', 'my_connection_types', 100 );
```

The P2P_Box_Multiple class is defined in [[ui/box.php|https://github.com/scribu/wp-posts-to-posts/blob/master/ui/box.php]].

**Warning**: At this time, there is no guarantee that the methods will remain unchanged between plugin releases.
