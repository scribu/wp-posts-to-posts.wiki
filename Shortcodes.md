The plugin comes with two [shortcodes](http://codex.wordpress.org/Shortcode), which you can insert inside the post content.

### p2p_connected

The `[p2p_connected]` shortcode will show a list of items connected to the current post:

```
[p2p_connected type=posts_to_pages mode=ul]

[p2p_connected type=posts_to_pages mode=ol]

[p2p_connected type=posts_to_pages mode=inline]
```

The `type` parameter represents the name of the connection type you'd like it to use.

### p2p_related

The `[p2p_connected]` shortcode will show a list of items related to the current post:

```
[p2p_related type=posts_to_pages mode=ul]

[p2p_related type=posts_to_pages mode=ol]

[p2p_related type=posts_to_pages mode=inline]
```

The `inline` mode was introduced in version 1.4.3-alpha.