Mailspring's APIs are exported from `mailspring-exports`.

# `ComponentRegistry`

See https://foundry376.github.io/Mailspring/classes/ComponentRegistry.html.

# `DatabaseStore`

```js
import { DatabaseStore } from 'mailspring-exports';
```

You can listen to changes in Mailspring's database.

```js
unlisten = DatabaseStore.listen(this._onDataChanged, this);
```

`unlisten()` can be called to unsubscribe from the store.

When there is a change, the subscriber is called with an object referred to as the payload with the following properties.

```
{ objectClass: string, objects: object[] }
```

- `objectClass`: the type of object that changed, e.g. 'Thread'
- `objects`: a collection of the objects that changed, with their current (new) properties

See also: https://foundry376.github.io/Mailspring/classes/DatabaseStore.html.
