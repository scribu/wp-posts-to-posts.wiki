### Widgets and shortcode hooks

You can control the output of widgets and shortcodes with a pair of similar hooks. Here's an example of how you can make widgets and shortcodes use template files from your theme:

```php
<?php
add_filter( 'p2p_widget_html', 'my_p2p_template_handling', 10, 4 );
add_filter( 'p2p_shortcode_html', 'my_p2p_template_handling', 10, 4 );

function my_p2p_template_handling( $html, $connected, $ctype, $mode ) {
	$template = locate_template( "p2p-{$mode}-{$ctype->name}.php" );

	if ( !$template )
		return $html;

	ob_start();

	$_post = $GLOBALS['post'];

	foreach ( $connected->items as $item ) {
		$GLOBALS['post'] = $item;

		load_template( $template, false );
	}

	$GLOBALS['post'] = $_post;

	return ob_get_clean();
}
```

That code could go in your theme's `functions.php` or in a custom plugin.

Now, say you have a `posts_to_pages` connection type and you've set up a widget for it. If you create a `p2p-ul-posts_to_pages.php` file in your theme, the widget will load that file to render the list of connected items.

Here's what that file might look like:

```html
<div>
  <?php the_post_thumbnail(); ?>
  <a href="<?php the_permalink(); ?>"><?php the_title(); ?></a>
</div>
```

The same will happen if you use a shortcode, such as `[p2p_connected type=posts_to_pages mode=ul]`.

### 'p2p_created_connection' hook

Right after a connection is created, the 'p2p_created_connection' action fires, passing the $p2p_id of the new connection.

Here's an example of how you could add an item to the BuddyPress activity stream each time a connection of a certain type is created:

```php

function handle_new_connection( $p2p_id ) {
  $connection = p2p_get_connection( $p2p_id );

  if ( 'YOUR_CONNECTION_TYPE' == $connection->p2p_type ) {
    bp_activity_add( ... );
  }
}
add_action( 'p2p_created_connection', 'handle_new_connection' );
```

### 'p2p_delete_connections' hook

Right before one or more connections are deleted, the 'p2p_delete_connection' action fires, passing the list of $p2p_id of the connections to be deleted.