 *  'from' string The first end of the connection.
 *  'to' string The second end of the connection.
 *  'fields' `array( key => Title )` Metadata fields editable by the user (optional).
 *  'data' array( key => value ) Metadata fields not editable by the user (optional).
 *  'sortable' string A custom field key used to add a special column that allows manual connection ordering. Default: false.
 *  'prevent_duplicates' bool Wether to disallow duplicate connections between the same two posts. Default: true.
 *  'title' string The box's title. Default: 'Connected {$post_type}s'
 *  'reciprocal' bool Wether to show the box on both sides of the connection. Default: false.
 *  'context' string Where should the box show up by default. Possible values: 'advanced' or 'side'
