If [[each_connected()|Looping The Loop]] seems confusing, you can do it yourself:

```php
$connected = new WP_Query( array(
  'connected_type' => 'YOUR-CONNECTION-TYPE',
  'connected_items' => $wp_query->posts,
  'nopaging' => true
) );

p2p_distribute_connected( $wp_query->posts, $connected->posts, 'connected' );
```