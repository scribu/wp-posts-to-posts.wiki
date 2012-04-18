This guide is meant for developers wanting to hack on the plugin code.

### Setup

Make a fork and clone it:

```
git clone --recurse-submodules git@github.com:{YOUR GITHUB USERNAME}/wp-posts-to-posts.git posts-to-posts
```

You can now work on the PHP and CSS files.

### JavaScript

Don't modify `admin/box.js` directly. Instead:

- [Install node.js](https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager) and [npm](http://npmjs.org/).

- Install [CoffeeScript](http://coffeescript.org):

```
npm install -g coffee-script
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
3. [Install the scbFramework](https://github.com/scribu/wp-scb-framework/wiki) in the mu-plugins dir.
4. Run `./bin/test /path-to-nb-wordpress-tests-dir/`