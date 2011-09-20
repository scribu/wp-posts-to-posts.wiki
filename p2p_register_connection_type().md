**'from'**

The first end of the connection. Needs to be a valid post type.

* Type: `string`

**'to'**

The second end of the connection. Needs to be a valid post type.

* Type: `string`

**'fields'**

Custom connection fields editable by the user (optional).

* Type: `array( key => Title )`

**'data'**

Custom connection fields not editable by the user (optional).

* Type: `array( key => value )`

**'sortable'**

A custom field key used to add a special column that allows manual connection ordering. Default: false.

* Type: `string`

**'prevent_duplicates'**

Wether to disallow duplicate connections between the same two posts. Default: true.

* Type: `bool`

**'title'**

The box's title. Default: 'Connected {$post_type}s'

* Type: `string|array`

**'reciprocal'**

Wether to show the box on both sides of the connection. 

* Type: `bool`
* Default: false

**'context'**

Where should the box show up by default. Possible values: 'advanced' or 'side'.

* Type: `string`
