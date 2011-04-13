Welcome to the Posts 2 Posts plugin wiki! Let's get started.

## Registering a connection type

The first thing you'll want to do, is register a connection type between posts. This will add a nice connection box to the post editing screen:

	function my_connection_types() {
		if ( !function_exists( 'p2p_register_connection_type' ) )
			return;

		p2p_register_connection_type( array( 
			'from' => 'post',
			'to' => 'page'
		) );
	}
	add_action( 'init', 'my_connection_types', 100 );

## Querying connected posts

After creating a few connections, you can open page.php and list the posts associated to the current page, using WP_Query:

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