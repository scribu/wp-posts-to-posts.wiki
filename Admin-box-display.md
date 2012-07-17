Below are examples of values you can pass when [[registering a connection type|Basic usage]] to control where the connections metabox shows up in the admin:

Don't show the admin box at all:

```
'admin_box' => false
```

Show the admin box only on the 'from' end:

```
'admin_box' => 'from'
```

Show the admin box only on the 'to' end:

```
'admin_box' => 'to'
```

Show the admin box on the main column, instead of in the sidebar:

```
'admin_box' => array(
  'show' => 'any',
  'context' => 'advanced'
)
```

### Customising the labels

By default, P2P will use the labels that the custom post type has. If you want to overwrite them, you can use the 'from_labels' and 'to_labels' parameters, like so:

```php
p2p_register_connection_type( array(
  'name' => 'users_to_stuff',
  'from' => 'user',
  'to' => array( 'car', 'house' ),
  'title' => array( 'from' => __( 'People', 'my-textdomain' ), 'to' => __( 'Items', 'my-textdomain' ) ),
  'from_labels' => array(
      'singular_name' => __( 'Person', 'my-textdomain' ),
      'search_items' => __( 'Search people', 'my-textdomain' ),
      'not_found' => __( 'No people found.', 'my-textdomain' ),
      'create' => __( 'Create Connections', 'my-textdomain' ),
  ),
  'to_labels' => array(
      'singular_name' => __( 'Item', 'my-textdomain' ),
      'search_items' => __( 'Search items', 'my-textdomain' ),
      'not_found' => __( 'No items found.', 'my-textdomain' ),
      'create' => __( 'Create Connections', 'my-textdomain' ),
  ),
) );
```

Note that the 'create' label was added in P2P 1.4.
