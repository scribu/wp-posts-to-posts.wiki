Say you want to connect two items using code, such as when you're [[developing your own admin box|Custom admin boxes]]. There are two ways to go about it:

### Connection type API

```php
// Create connection
p2p_type( 'YOUR_CONNECTION_TYPE' )->connect( $from_id, $to_id, array(
	'date' => current_time('mysql')
) );

// Delete connection
p2p_type( 'YOUR_CONNECTION_TYPE' )->disconnect( $from_id, $to_id );
```

The advantage of using this API is that it _enforces_ all the rules you set when defining the connection type, such as 'prevent_duplicates' and 'cardinality'.

### Low-level API

```php
p2p_create_connection( 'YOUR_CONNECTION_TYPE', array(
	'from' => $from_id,
	'to' => $to_id,
	'meta' => array(
		'date' => current_time('mysql')
	)
) );
```

"low-level" means that it _does not enforce_ any logic checks; it doesn't even check if the connection type is registered. Use with caution.