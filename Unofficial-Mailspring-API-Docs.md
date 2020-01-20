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

When there is a change, the subscriber is called with an object referred to as
the payload with the following properties.

```js
{ objectClass: string, objects: object[] }
```

- `objectClass`: the type of object that changed, e.g. 'Thread'
- `objects`: a collection of the objects that changed, with their current (new)
  properties

See also: https://foundry376.github.io/Mailspring/classes/DatabaseStore.html.

# `WorkspaceStore`

See https://foundry376.github.io/Mailspring/classes/WorkspaceStore.html.

# `PreferencesUIStore`

This store represents the components that are shown in each tab in the
preferences view.

```js
import { PreferencesUIStore } from 'mailspring-exports';
```

## `PreferencesUIStore.TabItem`

You can use the `PreferencesUIStore.TabItem` constructor to create an object
representing a preferences tab.

```js
preferencesTab = new PreferencesUIStore.TabItem({
  tabId: 'Todoer',
  displayName: 'Todoer',
  componentClassFn: () => settingsService.injectInto(Settings, React)
});
```

The constructor takes an object with the following properties:

```js
{
  tabId: string,
  displayName: string,
  componentClassFn: () => subclass of React.Component
}
```

- `tabId`: an identifier for the tab item, presumably must be unique
- `displayName`: the name of the tab item that is shown in the UI
- `componentClassFn`: a function that returns the React component class that
  will be used for the tab's content; *maybe* the function can return a
  functional component

## `PreferencesUIStore.registerPreferencesTab`

`PreferencesUIStore.registerPreferencesTab` takes a `TabItem` and adds it to the
preferences view so that users can actually see and interact with it.

```js
PreferencesUIStore.registerPreferencesTab(preferencesTab);
```

## `PreferencesUIStore.unregisterPreferencesTab`

`PreferencesUIStore.unregisterPreferencesTab` takes a tab's section ID, which
you can find at the `sectionId` property of `TabItem` objects, and removes the
corresponding tab from the preferences view.

```js
PreferencesUIStore.unregisterPreferencesTab(preferencesTab.sectionId);
```

# `React`

In Mailspring plugins, you import React from `mailspring-exports`.

```js
import { React } from 'mailspring-exports';
```

Suggested reading: [the React docs](https://reactjs.org/docs/getting-started.html)
