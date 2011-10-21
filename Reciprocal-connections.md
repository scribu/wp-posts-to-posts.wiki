When [[registering a connection type|Basic usage]], you can set the 'reciprocal' flag:

```php
	p2p_register_connection_type( array( 
		'id' => 'posts_pages',
		'from' => 'post',
		'to' => 'page',
		'reciprocal' => true
	) );
```

This will make the connections box also show up when editing a page.

Now you can create a connection from either place and it will show up in both.

Note that the connection is stored only once in the database: *post &rarr; page*.
