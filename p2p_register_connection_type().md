A list of all the parameters that `p2p_register_connection_type()` accepts:

**'from'**

The first end of the connection. Needs to be a valid post type.

Example: `'from' => 'post'`

It can also be an array of post types:

Example: `'from' => array( 'post', 'page' )`

**'to'**

The second end of the connection. Needs to be a valid post type.

Example: `'to' => 'page'`

**'fields'**

Custom connection fields editable by the user (optional).

Example:

```
'fields' => array(
  'role' => 'Role',
  'role_type' => array(
    'title' => 'Role Type',
    'values' => array(
      'lead' => 'Lead',
      'supporting' => 'Supporting',
    )
)
```

**'data'**

Hidden connection fields, used to differentiate between connection types.

Example: `'data' => array( 'type' => 'friendship' )`

**'sortable'**

A custom field key used to add a special column that allows manual connection ordering. Default: false.

Example: `'sortable' => '_order'`

**'prevent_duplicates'**

Whether to disallow duplicate connections between the same two posts. Default: true.

Example: `'prevent_duplicates' => true`

**'title'**

The box's title. Default: 'Connected {$post_type}s'

Example: `'title' => 'Friends With'`

Example: `'title' => array( 'from' => 'Cast', 'to' => 'Played in' )`

**'show_ui'**

Whether to show the admin connection box at all. You will need this if you want to roll your own metabox.

Example: `'show_ui' => false`

**'reciprocal'**

Whether to show the box on both sides of the connection. 

Example: `'reciprocal' => true`

**'context'**

Where should the box show up by default. Possible values: 'advanced' or 'side'.

Example: `'context' => 'advanced'`

For a full example, see [[Basic usage]].