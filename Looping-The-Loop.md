Continuing from the [[Basic usage]] tutorial, let's say that you want to display the connected pages, not just for a single post, but for all posts in an archive.

### The slow way

You could just copy the code you used for a single post:

```php
<?php while ( have_posts() ) : the_post(); ?>

	<?php the_title(); ?>

	<?php
		// Find connected pages
		$connected = p2p_type( 'posts_to_pages' )->get_connected( $post->ID );

		// Display connected pages
		echo '<p>Related pages:</p>';
		p2p_list_posts( $connected );
	?>

<?php endwhile; ?>
```

The only change I made was replacing `get_queried_object_id()` with `$post->ID`.

This will work as expected, but you're making at least one additional SQL query for each post. If you have 10 or 20 posts per page, that's a lot of extra queries!

### Using each_connected()

On each request, WordPress automatically runs a query which finds the appropriate posts to display. These posts are stored in the `$wp_query` global variable. That's where The Loop pulls it's data from.

Since we already have all the posts tucked away in $wp_query, couldn't we find all the connected pages for all the posts in one go?

Here's how that would look like:

```php
<?php
// Find connected pages (for all posts)
p2p_type( 'posts_to_pages' )->each_connected( $wp_query );
?>

<?php while ( have_posts() ) : the_post(); ?>

	<?php the_title(); ?>

	<?php
		// Display connected pages
		echo '<p>Related pages:</p>';
		p2p_list_posts( $post->connected );		
	?>

<?php endwhile; ?>
```

`p2p_type( 'posts_to_pages' )->each_connected()` runs a single query, which is much more efficient.

The only other difference is that instead of looping over `$connected`, we loop over `$post->connected`.

### Using each_connected() multiple times

You can use each_connected() on custom queries and multiple times on the same query:

```php
<?php
$my_query = new WP_Query( array(
  'post_type' => 'movie'
) );

p2p_type( 'movies_to_actors' )->each_connected( $my_query, array(), 'actors' );

p2p_type( 'movies_to_locations' )->each_connected( $my_query, array(), 'locations' );

<?php while ( $my_query->have_posts() ) : $my_query->the_post(); ?>

	<?php the_title(); ?>

	<?php
		// Display connected actors
		echo '<p>Actors:</p>';
		p2p_list_posts( $post->actors );

		// Display connected locations
		echo '<p>Filming locations:</p>';
		p2p_list_posts( $post->locations );
	?>

<?php endwhile; ?>
```

### Further nesting

Since P2P _1.3-alpha3_, you can use `each_connected()` with an array of post objects as well:

```
<?php
$my_query = new WP_Query( array(
  'post_type' => 'movie'
) );

p2p_type( 'movies_to_actors' )->each_connected( $my_query, array(), 'actors' );

while ( $my_query->have_posts() ) : $my_query->the_post();

	// Another level of nesting
	p2p_type( 'actors_to_producers' )->each_connected( $post->actors, array(), 'producers' );

	foreach ( $post->actors as $actor ) {
		echo '<h3>Connected Producers</h3>';
		p2p_list_posts( $actor->producers );
	}

endwhile;
```