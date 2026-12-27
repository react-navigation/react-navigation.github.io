---
id: framework-integrations
title: Framework integrations
sidebar_label: Framework integrations
---

React Navigation officially supports React Native and the web. But the core of the library is platform-agnostic, and any framework author using React can use it to build a navigation library.

In this guide, we'll cover guidelines and examples on how to best integrate React Navigation with any React-based framework.

## Overview

The `@react-navigation/core` package contains the platform-agnostic core of React Navigation. The core handles the navigation state, routers, events etc. and provides the API to build navigators.

If you are building a framework integration, your package should use `@react-navigation/core` as a direct dependency and build on top of it. At a minimum, it should:

- Re-export the core package so users don't reference `@react-navigation/core` directly
- Export a `NavigationContainer` component that adds platform-specific integrations
- Export a `createStaticNavigation` function that can be used for the static configuration API

Re-exporting the core package ensures that your framework integration, libraries for your framework that use React Navigation, and user code all reference the same instance of the package, which is necessary for the navigators to work correctly and to avoid incompatibility due to changes in the core package.

For a full reference implementation, you can check the source code of the React Native integration: [`@react-navigation/native`](https://github.com/react-navigation/react-navigation/tree/main/packages/native/src) and adapt it for your platform.

## Navigation container

The `NavigationContainer` should wrap `BaseNavigationContainer` from the core and provide features that depend on platform-specific APIs, such as:

- URL handling such as deep linking, browser history etc. with a `linking` prop
- Theming for navigators via a `theme` prop

It should also accept a `ref` to expose the [navigation container ref](navigation-container.md#ref).

A typical implementation looks like this:

```js
import { BaseNavigationContainer } from '@react-navigation/core';
import * as React from 'react';

import { DefaultTheme } from './theming';

export function NavigationContainer({ theme = DefaultTheme, ref, ...rest }) {
  const navigationRef = React.useRef(null);

  React.useImperativeHandle(ref, () => navigationRef.current);

  // ...

  return (
    <BaseNavigationContainer {...rest} theme={theme} ref={navigationRef} />
  );
}
```

Here, the `navigationRef` can be used to access the navigation container ref and read the current navigation state, dispatch actions, and listen to changes in order to implement platform-specific logic.

## Theming

The core package exports a `Theme` interface and accepts a `theme` prop in `BaseNavigationContainer`.

But the `Theme` interface itself doesn't define any properties, since it depends on what your platform supports. So you need to extend it with a theme type that works for your platform:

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

Also ensure that you specify a default for the `theme` prop in your `NavigationContainer` implementation that's passed to `BaseNavigationContainer`:

```js
export function NavigationContainer({ theme = DefaultTheme, ref, ...rest }) {
  // ...
}
```

Now, your navigators and other components can access the theme via the [`useTheme`](use-theme.md) hook.

## Handling URLs

If your platform supports deep links, or has URLs like a browser, you should implement URL handling with the `linking` prop.

The core package exports various helpers for URL handling:

- `getStateFromPath` - Parses a path to a navigation state based on the [linking config](navigation-container.md#linkingconfig)
- `getPathFromState` - Builds a path from a navigation state
- `getActionFromState` - Converts a navigation state to a navigation action

Your `linking` prop should accept the linking config in the [same format as `@react-navigation/native`](configuring-links.md). The static configuration relies on linking configuration for type inference. So this is important to make the runtime behavior consistent with the types.

Typically, deep links are handled as follows:

- On initial render, the URL is parsed to `initialState` of the `BaseNavigationContainer`.
- On subsequent URL changes while the app is running, the URL is converted to a navigation action and dispatched via the navigation container ref.

For example:

```js
export function NavigationContainer({
  theme = DefaultTheme,
  linking,
  ref,
  ...rest
}) {
  const navigationRef = React.useRef(null);

  const [initialState] = React.useState(() => {
    if (linking == null || linking.enabled === false) {
      return undefined;
    }

    // Get the initial URL using your framework-specific method
    const url = getInitialURL();

    if (url == null) {
      return undefined;
    }

    try {
      // Get the initial state from the path
      return getStateFromPath(extractPathFromURL(url), linking.config);
    } catch (e) {
      // Ignore malformed initial URL
      console.error('Failed to get initial state from URL', e);

      return undefined;
    }
  });

  React.useEffect(() => {
    if (linking == null || linking.enabled === false) {
      return;
    }

    const handleURLChange = (url) => {
      const navigation = navigationRef.current;

      if (navigation == null) {
        return;
      }

      const rootState = navigation.getRootState();

      try {
        // Get the new state from the URL
        const state = getStateFromPath(
          extractPathFromURL(url),
          linking.config,
          rootState
        );

        if (state == null) {
          return;
        }

        // Get the navigation action from the new state
        const action = getActionFromState(state, linking.config);

        if (action !== undefined) {
          navigation.dispatch({ target: rootState.key, ...action });
        } else {
          navigation.resetRoot(state);
        }
      } catch (e) {
        // Ignore malformed URLs
        console.error('Failed to handle URL change', e);
      }
    };

    // Subscribe to URL changes using your framework-specific method
    const unsubscribe = subscribeToURLChanges(handleURLChange);

    return unsubscribe;
  }, [linking]);

  React.useImperativeHandle(ref, () => navigationRef.current);

  return (
    <BaseNavigationContainer
      {...rest}
      initialState={initialState}
      theme={theme}
      ref={navigationRef}
    />
  );
}
```

Here, `getInitialURL`, `extractPathFromURL` and `subscribeToURLChanges` are placeholders for your framework-specific methods:

- `getInitialURL` - Gets the URL the app was opened with
- `extractPathFromURL` - Gets the path from a URL by stripping the prefix (e.g. `myapp://` or `https://example.com`)
- `subscribeToURLChanges` - Subscribes to URL changes while the app is running and returns a function to unsubscribe

The specific implementation depends on your platform. For example, on React Native, the `Linking.getInitialURL` method is async, which requires handling a promise and supporting a placeholder component. But if your platform provides a synchronous way to get the initial URL, it will result in a simpler API and implementation.

### Keeping the URL in sync

If your platform keeps track of the current URL, you need to update it when the navigation state changes. You can listen to the [`state`](navigation-container.md#state) event on the container ref for this:

```js
React.useEffect(() => {
  const navigation = navigationRef.current;

  return navigation.addListener('state', () => {
    const state = navigation.getRootState();

    const path = getPathFromState(state, linking?.config);

    // Update the URL using your platform-specific method
    updateURL(path);
  });
}, [linking]);
```

Typically this would be more involved when running in browsers. You will need to identify what changed in the state using its history length to determine whether to push, replace, or go back in the history. See `@react-navigation/native`'s implementation for Web for a detailed reference.

### Working with URLs

If your framework supports URLs, it's also useful to provide APIs to build and navigate by them. It's especially necessary on web where the hyperlinks are a core part of navigation.

The `@react-navigation/native` package provides the following APIs for links:

- [`Link`](link.md) and [`useLinkProps`](use-link-props.md) - Link to a screen by its name and params
- [`useLinkBuilder`](use-link-builder.md) - Build an `href` for a screen, or an action for an `href`
- [`useLinkTo`](use-link-to.md) - Navigate to a path

See `@react-navigation/native`'s implementation for detailed references so you can adapt them to your framework.

## Static configuration

React Navigation also provides a [static configuration API](static-configuration.md) which is the recommended way to define the navigation structure. So it is important for your framework integration to support it.

To support it, you need to provide an implementation for [`createStaticNavigation`](static-configuration.md#createstaticnavigation) similar to [`NavigationContainer`](#navigation-container). It needs to wrap your container and handle the linking configuration for static navigation:

```js
import { createPathConfigForStaticNavigation } from '@react-navigation/core';
import * as React from 'react';

import { NavigationContainer } from './NavigationContainer';

export function createStaticNavigation(tree) {
  const Component = tree.getComponent();
  const element = <Component />;

  function Navigation({ linking, ref, ...rest }) {
    const linkingConfig = React.useMemo(() => {
      const screens = createPathConfigForStaticNavigation(
        tree,
        { initialRouteName: linking?.config?.initialRouteName },
        linking?.enabled == null || linking.enabled === 'auto'
      );

      if (!screens) return;

      return {
        path: linking?.config?.path,
        initialRouteName: linking?.config?.initialRouteName,
        screens,
      };
    }, [
      linking?.enabled,
      linking?.config?.path,
      linking?.config?.initialRouteName,
    ]);

    const memoizedLinking = React.useMemo(() => {
      const enabled =
        linking?.enabled == null || linking.enabled === 'auto'
          ? true
          : linking.enabled;

      return {
        ...linking,
        enabled,
        config: linkingConfig,
      };
    }, [linking, linkingConfig]);

    if (linking?.enabled === true && linkingConfig?.screens == null) {
      throw new Error(
        'Linking is enabled but no linking configuration was found for the screens.'
      );
    }

    return (
      <NavigationContainer {...rest} ref={ref} linking={memoizedLinking}>
        {element}
      </NavigationContainer>
    );
  }

  return Navigation;
}
```

## Developer tools

The React Navigation [devtools](devtools.md) are not platform-specific and work with the `BaseNavigationContainer` from the core package.

If your integration supports linking, you will also need to expose it to the devtools so it shows when URLs are handled by the container.

To do this, register the container in the `REACT_NAVIGATION_DEVTOOLS` global. It's a `WeakMap` with the container ref as the key, and an object with a `listeners` set as the value:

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

Then, call the listeners in your URL handling logic before handling the URL:

```js
const rootState = navigation.getRootState();
const state = getStateFromPath(
  extractPathFromURL(url),
  linking.config,
  rootState
);

REACT_NAVIGATION_DEVTOOLS.get(navigation)?.listeners.forEach((listener) => {
  listener({ type: 'link', url, state });
});
```

## Summary

- Framework integrations should build on top of `@react-navigation/core` and re-export it
- The `NavigationContainer` should wrap `BaseNavigationContainer` and handle platform-specific features such as theming and linking
- The `createStaticNavigation` function should be provided to support the [static configuration API](static-configuration.md)
