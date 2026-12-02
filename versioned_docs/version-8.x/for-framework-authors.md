---
id: for-framework-authors
title: React Navigation for framework authors
sidebar_label: For framework authors
---

React Navigation officially supports React Native and the web. But the core of the library is platform-agnostic, and any framework author using React can use it to build a navigation library.

In this guide, we'll cover guidelines on how to best integrate React Navigation with any React-based framework.

## Overview

The `@react-navigation/core` package contains the platform-agnostic core of React Navigation. The core handles the navigation state, routers, events etc. and provides the API to build navigators.

A framework integration package should use `@react-navigation/core` as a direct dependency and build on top of it. At a minimum, it should:

- Re-export the core package so users don't reference `@react-navigation/core` directly
- Export a `NavigationContainer` component that wraps `BaseNavigationContainer` and adds the platform-specific integrations
- Export a `createStaticNavigation` function that can be used for the static configuration API

The `NavigationContainer` typically provides features that depend on platform-specific APIs, such as:

- URL handling such as deep linking, browser history etc. with a `linking` prop
- Theming for navigators via a `theme` prop
- State persistence via a `persistor` prop

For reference, you can check the [source code of the React Native integration: `@react-navigation/native`](https://github.com/react-navigation/react-navigation/tree/main/packages/native/src).

## Navigation container

The `BaseNavigationContainer` component from core manages the [navigation state](navigation-state.md) for the whole app. Your `NavigationContainer` should wrap it and add the platform integrations around it:

```js
import { BaseNavigationContainer } from '@react-navigation/core';
import * as React from 'react';

import { DefaultTheme } from './theming';

export function NavigationContainer({ theme = DefaultTheme, ref, ...rest }) {
  const navigationRef = React.useRef(null);

  React.useImperativeHandle(ref, () => navigationRef.current);

  // Platform integrations go here

  return (
    <BaseNavigationContainer {...rest} theme={theme} ref={navigationRef} />
  );
}
```

The `navigationRef` contains the [navigation container ref](navigation-container.md#ref), which you can use in your integrations to read the state, dispatch actions and listen to changes.

### State persistence

To support the [`persistor`](navigation-container.md#persistor) prop, restore the state with `persistor.restore()` before rendering `BaseNavigationContainer`, and save it with `persistor.persist()` when it changes:

```js
const [initialState] = React.useState(() => {
  const serializedState = persistor.restore();

  if (serializedState == null) {
    return undefined;
  }

  const parse = persistor.parse ?? JSON.parse;

  return parse(serializedState);
});

return (
  <BaseNavigationContainer
    {...rest}
    initialState={initialState}
    onStateChange={(state) => {
      rest.onStateChange?.(state);

      const stringify = persistor.stringify ?? JSON.stringify;

      persistor.persist(stringify(state));
    }}
    theme={theme}
    ref={navigationRef}
  />
);
```

Here, the state is restored only once with a lazy initializer, since the `initialState` prop is only used on the first render.

Restoring, parsing or persisting the state can fail, e.g. when the storage is unavailable. The `@react-navigation/native` package logs these errors instead of throwing them. If the state can't be restored, the app starts with the default state.

Skip restoring the state if your users pass the `initialState` prop. If the app was opened with a URL, we recommend using the state from the URL instead of the persisted state, the same way as `@react-navigation/native`.

### Themes

The `Theme` interface in core is empty, so you can define a theme that fits your platform with declaration merging:

```ts
declare module '@react-navigation/core' {
  interface Theme {
    colors: {
      primary: string;
      background: string;
      text: string;
    };
  }
}
```

Then export default themes for your platform, and pass the theme to `BaseNavigationContainer`. Use a default theme when your users don't pass the `theme` prop, since the [`useTheme`](use-theme.md) hook throws an error without a theme.

## Handling URLs

If your platform supports deep links, or has URLs like a browser, you can use these helpers from core to convert between paths and navigation states:

- `getStateFromPath` - Parses a path to a navigation state based on the [linking config](navigation-container.md#linkingconfig)
- `getActionFromState` - Converts a navigation state to an action that navigates to it
- `getPathFromState` - Builds a path from a navigation state

Your `linking` prop should accept the linking config in the [same format as `@react-navigation/native`](configuring-links.md). You can validate it with `validatePathConfig`. It should also accept custom [`getStateFromPath`](navigation-container.md#linkinggetstatefrompath), [`getPathFromState`](navigation-container.md#linkinggetpathfromstate) and [`getActionFromState`](navigation-container.md#linkinggetactionfromstate) functions, so your users can customize the parsing the same way as with `@react-navigation/native`.

For the URL that opened the app, pass the state from `getStateFromPath` to the `initialState` prop. Parse it once with a lazy initializer, the same way as [restoring the persisted state](#state-persistence).

For URLs received while the app is open, convert the state to an action and dispatch it:

```js
function handleURL(url) {
  const navigation = navigationRef.current;

  if (navigation == null) {
    return;
  }

  const rootState = navigation.getRootState();
  const state = getStateFromPath(getPathFromURL(url), config, rootState);

  if (state == null) {
    return;
  }

  const action = getActionFromState(state, config);

  if (action !== undefined) {
    navigation.dispatch({ target: rootState.key, ...action });
  } else {
    navigation.resetRoot(state);
  }
}
```

Here, `getPathFromURL` is a placeholder for a function that removes the scheme and the host from the URL.

Dispatching an action instead of resetting the state keeps the existing screens in the history, and lets the navigator animate to the new screen.

The current root state is passed to `getStateFromPath` to pick the right screen for [shared paths](configuring-links.md#shared-paths).

Both `getStateFromPath` and `dispatch` can throw an error, e.g. when a custom `parse` function in the linking config throws. The `@react-navigation/native` package catches these errors and ignores the link, so that a malformed link doesn't crash the app.

### Keeping the URL in sync

If your platform shows the current URL or keeps a history like a browser, you need to update it when the state changes. You can listen to the [`state`](navigation-container.md#state) event on the container ref for this:

```js
React.useEffect(() => {
  const navigation = navigationRef.current;

  return navigation.addListener('state', () => {
    const state = navigation.getRootState();

    history.replace(getPathFromState(state, config));
  });
}, [config]);
```

Here, `history` is a placeholder for your platform's history API.

If your platform has back and forward buttons, replacing the entry isn't enough. You need to push a new entry when the user navigates to a new screen, and go back in the history when screens are removed. See [`useLinking.tsx`](https://github.com/react-navigation/react-navigation/blob/main/packages/native/src/useLinking.tsx) for the implementation on Web.

## Links

The `@react-navigation/native` package provides the following APIs for links:

- [`Link`](link.md) and [`useLinkProps`](use-link-props.md) - Link to a screen by its name and params
- [`useLinkBuilder`](use-link-builder.md) - Build an `href` for a screen, or an action for an `href`
- [`useLinkTo`](use-link-to.md) - Navigate to a path

You can provide the same APIs in your integration using your platform's pressable or anchor components.

### Linking to a screen by name

For `Link` and `useLinkProps`, the target screen is in the root navigator by default. To build the `href`, pass a state containing the target screen to `getPathFromState`:

```js
const href = getPathFromState(
  { routes: [{ name: screen, params }] },
  linking.config
);
```

With the [`in`](use-link-props.md#in) prop, the target screen is in the navigator of the specified screen instead. In this case, get the focused screens from `NavigationFocusedRouteStateContext`, and add the target screen as a child of the specified screen.

When the link is pressed, dispatch `CommonActions.navigate(screen, params)` on the root navigator, or on the navigator of the screen in the `in` prop. See [`useLinkProps.tsx`](https://github.com/react-navigation/react-navigation/blob/main/packages/native/src/useLinkProps.tsx) for the full implementation.

### Building an `href` for a route

Navigators need an `href` for their routes, e.g. to render the items in a tab bar as links. To build it:

1. Get the state for the current screen with `useStateForPath`
2. Add the target screen to the state
3. Pass the state to `getPathFromState`

Where to add the target screen depends on where the `href` is built. You can check this with `IsScreenContext`:

- Inside a screen - The target is a sibling of the current screen, so replace the innermost route with it
- Inside a navigator's UI, e.g. a tab bar - The target is a route in that navigator, so add it as a child of the innermost route

See [`useLinkBuilder.tsx`](https://github.com/react-navigation/react-navigation/blob/main/packages/native/src/useLinkBuilder.tsx) for the full implementation.

### Navigating to a path

For `useLinkTo` and the `buildAction` function from `useLinkBuilder`, convert the path to an action and dispatch it on the container ref, the same way as [handling URLs](#handling-urls).

## Static configuration

With the [static API](static-configuration.md), your users create the root component with [`createStaticNavigation`](static-configuration.md#createstaticnavigation). Your integration should provide its own version that renders your container:

```js
import { createPathConfigForStaticNavigation } from '@react-navigation/core';
import * as React from 'react';

import { NavigationContainer } from './NavigationContainer';

export function createStaticNavigation(tree) {
  const Component = tree.getComponent();

  function Navigation({ linking, ...rest }) {
    const auto = linking?.enabled == null || linking.enabled === 'auto';

    const config = React.useMemo(
      () => ({
        ...linking?.config,
        screens: createPathConfigForStaticNavigation(
          tree,
          { initialRouteName: linking?.config?.initialRouteName },
          auto
        ),
      }),
      [auto, linking?.config]
    );

    return (
      <NavigationContainer
        {...rest}
        linking={{ ...linking, enabled: auto || linking.enabled, config }}
      >
        <Component />
      </NavigationContainer>
    );
  }

  return Navigation;
}
```

The `createPathConfigForStaticNavigation` function builds the linking config from the `linking` property of each screen. When the last argument is `true`, it also generates paths for the screens without a `linking` property, which matches the default `enabled: 'auto'` behavior of [`linking`](configuring-links.md) in `@react-navigation/native`.

## Developer tools

The [devtools](devtools.md) work with any container built on `BaseNavigationContainer`, since they get the navigation state, actions and events from the container ref.

To show the URLs handled by the container in the devtools, register the container in the `REACT_NAVIGATION_DEVTOOLS` global. It's a `WeakMap` with the container ref as the key, and an object with a `listeners` set as the value:

```js
globalThis.REACT_NAVIGATION_DEVTOOLS ??= new WeakMap();

// ...

React.useEffect(() => {
  const navigation = navigationRef.current;

  if (REACT_NAVIGATION_DEVTOOLS.has(navigation)) {
    return;
  }

  REACT_NAVIGATION_DEVTOOLS.set(navigation, { listeners: new Set() });
}, []);
```

Then, call the listeners in [`handleURL`](#handling-urls) before handling the URL:

```js
const rootState = navigation.getRootState();
const state = getStateFromPath(getPathFromURL(url), config, rootState);

REACT_NAVIGATION_DEVTOOLS.get(navigation)?.listeners.forEach((listener) => {
  listener({ type: 'link', url, state });
});
```

## Navigators

Navigators render the screens with your framework's components. You can build them with `useNavigationBuilder`, `createNavigatorFactory` and a router from core, such as `StackRouter` or `TabRouter`. See [Custom navigators](custom-navigators.md) for more details.

Render each screen with `descriptors[route.key].render()`, and wrap the navigator's content with the `render` function returned by `useNavigationBuilder`.

### Keeping the UI in sync with the state

The navigation state is the source of truth. When the state changes, the navigator needs to update the UI to match it, e.g. show a new screen when a route is added to a stack.

But the UI can also change without an action, e.g. when the user swipes back, or the system closes a modal. In this case, dispatch an action right away to update the state:

```js
function onDismissed(route) {
  navigation.dispatch({
    ...StackActions.dismiss(),
    source: route.key,
    target: state.key,
  });
}
```

Here, `source` is the key of the dismissed screen. Use [`dismiss`](stack-actions.md#dismiss) instead of `pop`, since `pop` removes history entries from `pushParams` before it removes the screen.

### Preventing going back

Your users can block leaving a screen with [`usePreventRemove`](use-prevent-remove.md) or a [`beforeRemove`](navigation-events.md#beforeremove) listener. If the screen is removed with an action, you don't need to do anything. Core emits the `beforeRemove` event, and ignores the action if it's prevented.

However, gestures and system UI may remove a screen before any action is dispatched, and core can't prevent them. So use `usePreventRemoveContext` to check whether removing the screen is prevented, and disable the gesture or system UI for that screen:

```js
const { preventedRoutes } = usePreventRemoveContext();

const isRemovePrevented = preventedRoutes[route.key]?.preventRemove;
```

When the user tries to remove the screen, dispatch an action instead. Core then emits the `beforeRemove` event, and the screen can handle it, e.g. to show a confirmation dialog.

### Events

Core emits the `focus`, `blur`, `beforeRemove` and `state` [events](navigation-events.md) to the screens. For events specific to your navigator, such as the start of a transition or a tab press, use `navigation.emit`.

If an event means the same thing as an event in the built-in navigators, e.g. `transitionStart`, `transitionEnd` or `tabPress`, use the same name and data. This way, code written for the built-in navigators will work with your navigators.

### Standard navigators

Library authors can write navigators with [`standard-navigation`](standard-navigator.md), so the same navigator works with multiple navigation libraries. To support these navigators, your integration needs to provide factories like `createStandardNavigationFactories` in `@react-navigation/native`.

The factories use `useNavigationBuilder` to manage the state, and pass the following props to the navigator:

- `state` - The index and the routes, with an `href` for each route
- `descriptors` - The options and the `render` function for each route
- `actions` - The `navigate` and `back` functions
- `emitter` - An object with the `emit` function to emit events to the screens

See [`createStandardNavigationFactories.tsx`](https://github.com/react-navigation/react-navigation/blob/main/packages/native/src/createStandardNavigationFactories.tsx) for the full implementation.

Keep in mind that standard navigators still render components for a specific platform, so only the ones built for your framework will work with your integration.
