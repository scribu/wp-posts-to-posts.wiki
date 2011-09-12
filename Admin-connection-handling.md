**0.9-alpha only**

Say you want to only allow connections to posts that have a certain tag or order posts alphabetically instead of chronologically.

P2P boxes internally use a class called [P2P_Connections_Handler](https://github.com/scribu/wp-posts-to-posts/blob/master/admin/data.php), which is responsible for enforcing connection policies, such as 'prevent_duplicates'.

You can subclass the P2P_Connections_Handler class and pass it to p2p_register_connection_type(), like so:

```php
<?php
function my_connection_types() {
	if ( !function_exists( 'p2p_register_connection_type' ) )
		return;

	class My_Connections_Handler extends P2P_Connections_Handler {

		protected function get_query_vars( $current_post_id, $page, $search ) {
			$query_vars = parent::get_query_vars( $current_post_id, $page, $search );

			// We want to only be able to connect posts that have the 'foo' tag.
			$query_vars['tag'] = 'foo';

			return $query_vars;
		}
	}

	p2p_register_connection_type( array(
		'from' => 'post',
		'to' => 'page',
		'connections_handler' => 'My_Connections_Handler'
	) );
}
add_action( 'init', 'my_connection_types', 100 );
```
