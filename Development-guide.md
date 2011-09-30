If you want to work on the Posts 2 Posts code, read on.

### Setup

- Make a fork and clone it:

```
git clone git@github.com:{YOUR GITHUB USERNAME}/wp-posts-to-posts.git posts-to-posts
cd posts-to-posts
git submodule update --init
git submodule foreach --recursive git submodule update --init
```

- [Install node.js](https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager) and [npm](http://npmjs.org/).

- Install [Coco](https://github.com/satyr/coco):

```
npm install coco -g
```

To generate the `admin/box.js` file, run:

```
./bin/coco-watch
```

It will continue to run and recompile the .co file if you make changes to it.

To stop it, press Ctrl + C.

### Testing

The plugin comes with a few unit tests.

1. Install PHPUnit.
2. Install the WP testing suite: https://github.com/nb/wordpress-tests
3. Run `phpunit /path-to-p2p-dir/test/unit.php`