Below are examples of values you can pass when [[registering a connection type|Basic usage]] to control where columns are added when viewing lists of posts in the admin:

### Example

```
p2p_register_connection_type( array(
  ...
  'admin_column' => 'any'
) );
```

### Possible values

Don't show admin columns at all (default):

```
'admin_column' => false
```

Show admin columns everywhere:

```
'admin_column' => 'any'
```


Show the admin column only on the 'from' end:

```
'admin_column' => 'from'
```

Show the admin column only on the 'to' end:

```
'admin_column' => 'to'
```
