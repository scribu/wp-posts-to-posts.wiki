Below are examples of values you can pass when [[Basic usage|registering a connection type]] to control where the connections metabox shows up in the admin:

Don't show the admin box at all:

```
'admin_box' => false
```

Show the admin box only on the 'from' end:

'admin_box' => 'from'

Show the admin box only on the 'to' end:

'admin_box' => 'to'

Show the admin box on the left column:

```
'admin_box' => array(
  'show' => 'from',
  'context' => 'advanced'
)
```
