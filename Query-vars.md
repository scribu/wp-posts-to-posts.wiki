Do not use these query vars unless you really know what you're doing. Use [[get_connected()|Basic usage]] instead.

The P2P_Connection_Type class doesn't query the database directly. Instead, it passes custom query vars to WP_Query, which are then handled by the P2P_Query class:

### 'connected_type'

* `'connected_type' => 'posts_to_pages'`
* `'connected_type' => array( 'posts_to_pages', 'pages_to_pages' )`

### 'connected_items'

* `'connected_items' => $post_id`
* `'connected_items' => array( $post_id_1, $post_id_2, ... )`
* `'connected_items' => 'any'`

### 'connected_direction'

Optional, inferred from `'connected_type'` + `'connected_items'`

* `'connected_direction' => 'from'`
* `'connected_direction' => 'to'`
* `'connected_direction' => 'any'`

Shortcuts:

* `'connected' => $posts` maps to `'connected_items' => $posts, 'connected_direction' => 'any'`
* `'connected_to' => $posts` maps to `'connected_items' => $posts, 'connected_direction' => 'to'`
* `'connected_from' => $posts` maps to `'connected_items' => $posts, 'connected_direction' => 'from'`

### 'connected_meta'

```
'connected_meta' => array(
  $meta_key => $meta_value
)
```

or

```
'connected_meta' => array(
  array(
    'key' => $meta_key,
    'value' => $meta_value,
    'compare' => '<'
  )
)
```

The second syntax is the same as for 'meta_query': http://codex.wordpress.org/Class_Reference/WP_Query#Custom_Field_Parameters

### [[Connection ordering]]

```
'connected_orderby' => $meta_key
'connected_order' => 'asc' or 'desc'
'connected_order_num' => true or false
```

When the connection type has `'sortable' => true`, the orderby arguments are automatically set.
