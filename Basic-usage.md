In the following tutorial we will be creating connections between posts and pages and then displaying them in various ways.

# 0.8

### Registering a connection type

The first thing you'll want to do is register a connection type. This will add a nice connection box to the post editing screen.

In your theme's `functions.php` file, add:

```php
<?php
function my_connection_types() {
	if ( !function_exists( 'p2p_register_connection_type' ) )
		return;

	p2p_register_connection_type( array( 
		'from' => 'post',
		'to' => 'page'
	) );
}
add_action( 'init', 'my_connection_types', 100 );
?>
```

Go to the admin area and create a few connections.

### Displaying connected pages

Now, you will probably want to display these connections somewhere.

The next block of code will display a list of pages that are connected *from* the current post. Add it to your theme's `single.php` file:

```php
<?php

// Find connected pages
$connected = new WP_Query( array(
	'post_type' => 'page',
	'connected_from' => get_queried_object_id()
) );

// Display connected pages
?>
<p>Related pages:</p>
<ul>
<?php while ( $connected->have_posts() ) : $connected->the_post(); ?>
	<li><a href="<?php the_permalink(); ?>"><?php the_title(); ?></a></li>
<?php endwhile; ?>
</ul>

<?php 
// Prevent weirdness
wp_reset_postdata();
?>
```

### Displaying connected posts

We can also do the opposite: display posts that connect *to* the current page. The following code goes in your theme's `page.php` file:

```php
<?php

// Find connected posts
$connected = new WP_Query( array(
	'post_type' => 'post',
	'connected_to' => get_queried_object_id()
) );

// Display connected posts
echo '<p>Related posts:</p>';

p2p_list_posts( $connected );

// Prevent weirdness
wp_reset_postdata();
?>
```

In this case, we just use `p2p_list_posts()`, which does the same thing as the `while` loop.

# 0.9-alpha3

### Registering a connection type

The first thing you'll want to do is register a connection type. This will add a nice connection box to the post editing screen.

In your theme's `functions.php` file, add:

```php
<?php
function my_connection_types() {
	if ( !function_exists( 'p2p_register_connection_type' ) )
		return;

	global $my_connection_type;

	$my_connection_type = p2p_register_connection_type( array( 
		'from' => 'post',
		'to' => 'page'
	) );
}
add_action( 'init', 'my_connection_types', 100 );
?>
```

Go to the admin area and create a few connections.

### Displaying connected pages

Now, you will probably want to display these connections somewhere.

The next block of code will display a list of pages that are connected *from* the current post. Add it to your theme's `single.php` file:

```php
<?php
global $my_connection_type;

// Find connected pages
$connected = $my_connection_type->get_connected( get_queried_object_id() );

// Display connected pages
if ( $connected->have_posts() ) :
?>
<p>Related pages:</p>
<ul>
<?php while ( $connected->have_posts() ) : $connected->the_post(); ?>
	<li><a href="<?php the_permalink(); ?>"><?php the_title(); ?></a></li>
<?php endwhile; ?>
</ul>

<?php 
// Prevent weirdness
wp_reset_postdata();

endif;
?>
```

### Displaying connected posts

We can also do the opposite: display posts that connect *to* the current page. The following code goes in your theme's `page.php` file:

```php
<?php
global $my_connection_type;

// Find connected posts
$connected = $my_connection_type->get_connected( get_queried_object_id() );

// Display connected posts
if ( $connected->have_posts() ) :
?>
<p>Related posts:</p>
<ul>
<?php while ( $connected->have_posts() ) : $connected->the_post(); ?>
	<li><a href="<?php the_permalink(); ?>"><?php the_title(); ?></a></li>
<?php endwhile; ?>
</ul>

<?php 
// Prevent weirdness
wp_reset_postdata();

endif;
?>
```

You can see the code is almost identical.

As a shortcut, we can use p2p_list_posts(). So, instead of:

```php
<ul>
<?php while ( $connected->have_posts() ) : $connected->the_post(); ?>
	<li><a href="<?php the_permalink(); ?>"><?php the_title(); ?></a></li>
<?php endwhile; ?>
</ul>
```

you can write:

```php
<?php p2p_list_posts( $connected ); ?>
```
