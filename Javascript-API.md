The public API of the admin metabox is exposed via the `window.P2PAdmin` property.

### Examples

Manually trigger a refresh of the connection candidates for a given metabox:

```js
P2PAdmin.boxes['YOUR_CONNECTION_TYPE'].candidates.sync()
```

Clear all the connections for a particular connection type:

```js
P2PAdmin.boxes['YOUR_CONNECTION_TYPE'].connections.clear()
```