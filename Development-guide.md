This guide is meant for developers wanting to hack on the plugin code.

### Setup

Make a fork and clone it:

```
git clone --recurse-submodules git@github.com:{YOUR GITHUB USERNAME}/wp-posts-to-posts.git posts-to-posts
```

You can now work on the PHP and CSS files.

### JavaScript

Don't modify `admin/box.js` directly. Instead:

- [Install node.js](https://gist.github.com/579814) and [npm](http://npmjs.org/).

- Install [Coco](https://github.com/satyr/coco):

```
npm install coco -g
```

To generate the `admin/box.js` file, run:

```
./bin/coco-watch
```

It will continue to run and recompile if you make changes to the `admin/box.co` file.

To stop it, press Ctrl + C.

### Testing

The plugin comes with a few unit tests.

1. Install [PHPUnit](https://github.com/sebastianbergmann/phpunit/).
2. Install the WP testing suite: https://github.com/nb/wordpress-tests
3. Run `./bin/test /path-to-nb-wordpress-tests-dir/`

PS: For testing to work, scbFramework needs to be loaded as an mu-plugin, using [scb-load.php](http://plugins.trac.wordpress.org/browser/scb-framework/trunk/scb-load.php).