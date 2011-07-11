### The `'reciprocal'` flag

When [[registering a connection type|Basic usage]], you can set the 'reciprocal' flag:

```php
	p2p_register_connection_type( array( 
		'from' => 'post',
		'to' => 'page',
		'reciprocal' => true
	) );
```

Now you will see the connection box whenever you edit a post or a page and you can create a connection from either place and it will show up in both.

_Important_: Connections are created in a single direction, from _post_ &rarr; _page_.

### The `'connected'` query var

Say you want to connect posts to other posts:

```php
	p2p_register_connection_type( array( 
		'from' => 'post',
		'to' => 'post',
		'reciprocal' => true
	) );
```

And then you want to display all the connections related to a certain post. Instead of using 'connected_to' or 'connected_from', you can use the 'connected' query var:

```php
$connected = new WP_Query( array(
	'post_type' => 'post',
	'connected' => get_queried_object_id()
) );
```

This will return _current_post_ &rarr; _other_post_ connections, as well as _other_post_ &rarr; _current_post_.