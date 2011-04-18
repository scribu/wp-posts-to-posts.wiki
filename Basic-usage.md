In the following tutorial we will be creating connections between posts and pages.

### Registering a connection type

The first thing you'll want to do is register a connection type. This will add a nice connection box to the post editing screen.

In your theme's `functions.php` file, add:

	function my_connection_types() {
		if ( !function_exists( 'p2p_register_connection_type' ) )
			return;

		p2p_register_connection_type( array( 
			'from' => 'post',
			'to' => 'page'
		) );
	}
	add_action( 'init', 'my_connection_types', 100 );

### Displaying connected posts

After creating a few connections, you will probably want to display them somewhere.

The following code lists the posts associated to the current page. Add it to your theme's `page.php` file:

	$connected = new WP_Query( array(
		'post_type' => 'post',
		'connected_from' => get_queried_object_id()
	) );

	echo '<p>Related posts:</p>';
	echo '<ul>';
	while( $connected->have_posts() ) : $connected->the_post();
		echo '<li>';
		the_title();
		echo '</li>';
	endwhile;
	echo '</ul>';

	wp_reset_postdata();