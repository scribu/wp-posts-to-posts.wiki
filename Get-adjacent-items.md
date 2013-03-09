The    ````get_adjacent_items()````      function takes the ID of the current post and returns the WP_Post objects for the previous and next sibling items and for the parent items.

```php
<?php
$items = p2p_type( $connection_type)->get_adjacent_items( $episode_id );

echo '<br> parent: '. get_permalink( $items['parent'] ); 

if ( $items['previous'] )
echo '<br> previous: ' . get_permalink( $items['previous'] );

if ( $items['next'] )
echo '<br> next: ' . get_permalink( $items['next'] );
?>
```