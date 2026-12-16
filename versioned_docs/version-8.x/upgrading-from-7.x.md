---
id: upgrading-from-7.x
title: Upgrading from 7.x
sidebar_label: Upgrading from 7.x
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

:::warning

React Navigation 8 is still in pre-release stage. The API may still change before the stable release. Please provide any feedback or suggestions on [GitHub Discussions](https://github.com/react-navigation/react-navigation/discussions).

:::

This guide lists all the breaking changes and new features in React Navigation 8 that you need to be aware of when upgrading from React Navigation 7.

:::tip

If you use an AI coding assistant, see [react-navigation/skills](https://github.com/react-navigation/skills) for Agent skills to help with the upgrade.

:::

## Dependency changes

The minimum required version of React Native, Expo, and TypeScript have been bumped:

- `react-native` >= 0.86
- `expo` >= 56 ([development build](https://docs.expo.dev/development/introduction/) is required)
- `typescript` >= 6.0.0 (if you use TypeScript)

The minimum required version of various peer dependencies have also been bumped:

- `react-native-screens` >= 4.30.0
- `react-native-safe-area-context` >= 5.5.0
- `react-native-gesture-handler` >= 3.0.0
- `react-native-reanimated` >= 4.0.0
- `react-native-pager-view` >= 8.0.0
- `react-native-web` >= 0.21.0 (if you support Web)

Previously, many navigators worked without `react-native-screens`, but now it's required for all navigators.

If you're using Expo, you can install compatible versions of these dependencies with `expo install`.

:::warning

[Expo Go](https://expo.dev/go) doesn't support React Navigation 8. So you need to create a [development build](https://docs.expo.dev/development/introduction/) of your app to use React Navigation 8 with Expo.

:::

## Breaking changes

### Dropping support for old architecture

React Navigation 8 no longer supports the old architecture of React Native. The old architecture has been frozen since React Native 0.80 and removed in React Native 0.82.

So if you're still on the old architecture, you'll need to upgrade to the new architecture in order to use React Navigation 8.

### Changes to TypeScript setup

We introduced a static API in React Navigation 7. However, some of the TypeScript types were not inferred and required manual annotations. In React Navigation 8, we reworked the TypeScript types to solve many of these issues.

#### The root type now uses navigator type instead of param list

Previously the types for the root navigator were specified using `declare global` and `RootParamList`. Now, they can be specified with module augmentation of `@react-navigation/native` and use the navigator's type instead of a param list:

```diff lang=ts
- type RootStackParamList = StaticParamList<typeof RootStack>;
-
- declare global {
-   namespace ReactNavigation {
-     interface RootParamList extends RootStackParamList {}
-   }
- }
+ type RootStackType = typeof RootStack;
+
+ declare module '@react-navigation/native' {
+   interface RootNavigator extends RootStackType {}
+ }
```

Using module augmentation is shorter, and avoids namespace usage - which ESLint may complain about in some configurations.

Using the navigator's type instead of a param list allows us to infer the type of navigators - primarily in case of static configuration.

#### Common hooks no longer accept generics

Previously hooks such as `useNavigation`, `useRoute` and `useNavigationState` accepted a generic to override the default types. This is not type-safe as we cannot verify that the provided type matches the actual navigators, and we recommended minimizing such usage.

In React Navigation 8, we reworked the types to automatically determine the correct type [based on the name of the screen](#common-hooks-now-accept-name-of-the-screen) when using static config:

```diff lang=ts
- const navigation = useNavigation<StackNavigationProp<RootStackParamList, 'Profile'>>();
+ const navigation = useNavigation('Profile');
```

The `useRoute` type has been updated in the same way:

```diff lang=ts
- const route = useRoute<RouteProp<RootStackParamList, 'Profile'>>();
+ const route = useRoute('Profile');
```

Similarly, the `useNavigationState` type has been updated to accept the name of the screen in addition to the selector:

```diff lang=ts
- const focusedRouteName = useNavigationState<RootStackParamList>((state) => state.routes[state.index].name);
+ const focusedRouteName = useNavigationState('Settings', (state) => state.routes[state.index].name);
```

If you use the dynamic API, you'll need to pass the type of the nested navigator to `NavigatorScreenParams` for typed hooks to infer correct types based on screen:

```diff lang=ts
  type MyTabParamList = {
-   Feed: NavigatorScreenParams<FeedStackParamList>;
+   Feed: NavigatorScreenParams<typeof FeedStack>;
    Profile: { userId: string };
    Settings: undefined;
  };
```

Here `FeedStack` is the value returned by `createXNavigator` (e.g. `const FeedStack = createNativeStackNavigator<FeedStackParamList>()`).

Typed hooks handle navigator nesting automatically. If you setup and use typed hooks, you don't need to combine navigation objects manually with `CompositeScreenProps` or `CompositeNavigationProp`. The hooks compose the nested navigator types based on the screen name automatically, so manual types for dynamic navigation structures get much simpler:

```diff lang=ts
- type ProfileScreenNavigationProp = CompositeNavigationProp<
-   BottomTabNavigationProp<TabParamList, 'Profile'>,
-   CompositeNavigationProp<
-     StackNavigationProp<StackParamList, 'Account'>,
-     DrawerNavigationProp<DrawerParamList, 'Home'>
-   >
- >;
-
- type Props = {
-   navigation: ProfileScreenNavigationProp;
- };
-
- function ProfileScreen({ navigation }: Props) {
+ function ProfileScreen() {
+   const navigation = useNavigation('Profile');
    // ...
  }
```

The old form for `NavigatorScreenParams` still works. But navigator-specific types such as `push`, `setOptions`, `addListener` etc. cannot be inferred based on screen name without specifying the navigator type. Actions such as `navigation.setParams`, `navigation.navigate` etc. can still be inferred.

The previously type-unsafe generic approach is no longer supported. To keep the previous behavior, you need to use `as` instead of generics to make it clearer that this is unsafe:

```diff lang=ts
- const navigation = useNavigation<StackNavigationProp<RootStackParamList, 'Profile'>>();
+ const navigation = useNavigation() as StackNavigationProp<RootStackParamList, 'Profile'>;
```

Similarly for `useRoute`:

```diff lang=ts
- const route = useRoute<RouteProp<RootStackParamList, 'Profile'>>();
+ const route = useRoute() as RouteProp<RootStackParamList, 'Profile'>;
```

And for `useNavigationState`:

```diff lang=ts
- const focusedRouteName = useNavigationState<RootStackParamList>((state) => state.routes[state.index].name);
+ const focusedRouteName = useNavigationState((state) => state.routes[state.index].name as keyof RootStackParamList);
```

See [TypeScript](typescript.md) for more details.

#### Custom navigators have a simpler type API

To work with the reworked TypeScript types, the type API for custom navigators has been updated. The new API uses an interface that extends `NavigatorTypeBagBase` and a pair of factory helpers - `createNavigatorFactory` and `createScreenFactory`:

```diff lang=ts
- export function createMyNavigator<
-   const ParamList extends ParamListBase,
-   const NavigatorID extends string | undefined = string | undefined,
-   const TypeBag extends NavigatorTypeBagBase = {
-     ParamList: ParamList;
-     NavigatorID: NavigatorID;
-     State: TabNavigationState<ParamList>;
-     ScreenOptions: MyNavigationOptions;
-     EventMap: MyNavigationEventMap;
-     NavigationList: {
-       [RouteName in keyof ParamList]: MyNavigationProp<
-         ParamList,
-         RouteName,
-         NavigatorID
-       >;
-     };
-     Navigator: typeof MyNavigator;
-   },
-   const Config extends StaticConfig<TypeBag> = StaticConfig<TypeBag>,
- >(config?: Config): TypedNavigator<TypeBag, Config> {
-   return createNavigatorFactory(MyNavigator)(config);
- }
+ export interface MyTypeBag extends NavigatorTypeBagBase {
+   State: TabNavigationState<this['ParamList']>;
+   ActionHelpers: TabActionHelpers<this['ParamList']>;
+   ScreenOptions: MyNavigationOptions;
+   EventMap: MyNavigationEventMap;
+   Navigator: typeof MyNavigator;
+ }
+
+ export const createMyNavigator =
+   createNavigatorFactory<MyTypeBag>(MyNavigator);
+
+ export const createMyScreen = createScreenFactory<MyTypeBag>();
```

The `NavigationHelpers` type now accepts `ParamList`, `State`, and `EventMap` type arguments so methods such as `getState` return the navigator's state type. If you specify an event map, move it to the third type argument:

```diff lang=ts
- NavigationHelpers<ParamList, MyNavigationEventMap>
+ NavigationHelpers<ParamList, TabNavigationState<ParamList>, MyNavigationEventMap>
```

See [Custom navigators](custom-navigators.md) for more details.

### Changes to navigators

#### Custom navigators need to use the `render` callback

Previously, `useNavigationBuilder` returned a `NavigationContent` component for wrapping the navigator's content. The API was problematic, as `NavigationContent` needed to be stable despite using dynamic data. The approach we used to achieve this was not compatible with concurrent rendering.

To solve this properly, we replaced it with a `render` callback that takes the navigator's content as an argument and returns a React element:

```diff lang=js
- const { state, descriptors, NavigationContent } = useNavigationBuilder(
+ const { state, descriptors, render } = useNavigationBuilder(
    Router,
    props
  );

- return (
-   <NavigationContent>
-     <NavigatorView />
-   </NavigationContent>
- );
+ return render(<NavigatorView />);
```

See [Custom navigators](custom-navigators.md) for more details.

#### Native Bottom Tabs are now default

Previously, the Bottom Tab Navigator used a JavaScript-based implementation and a native implementation was available under `@react-navigation/bottom-tabs/unstable`. The `@react-navigation/bottom-tabs/unstable` entry point has been removed and it has been merged into the main package.

Native bottom tabs are now used by default on iOS and Android. This allows us to match the new native design such as liquid glass effect on iOS 26.

To keep the previous behavior with JavaScript-based tabs, you can pass `implementation: 'custom'` to the navigator:

<ConfigTabs>
<TabItem value="static">

```diff lang=js
createBottomTabNavigator({
+   implementation: 'custom',
  // ...
});
```

</TabItem>
<TabItem value="dynamic">

```diff lang=js
<Tab.Navigator
+   implementation="custom"
  // ...
>
```

</TabItem>
</ConfigTabs>

As part of this change, some of the options have changed to work with native tabs:

- `tabBarShowLabel` is replaced with `tabBarLabelVisibilityMode` which accepts:
  - `"auto"` (default)
  - `"selected"`
  - `"labeled"` - same as `tabBarShowLabel: true`
  - `"unlabeled"` - same as `tabBarShowLabel: false`
- `tabBarLabel` now only accepts a `string`
- `tabBarIcon` now [support more types](#material-symbols--sf-symbols-are-now-supported-for-icons); returning a react element still works with `custom` implementation - so you don't need to change anything if you're using `custom` implementation

The following props have been removed:

- `safeAreaInsets` from the navigator props
- `insets` from the bottom tab bar props
- `layout` from the bottom tab bar props

If you use `insets` and `layout` in your custom tab bar, you can use [`useSafeAreaInsets`](https://appandflow.github.io/react-native-safe-area-context/api/use-safe-area-insets/) and [`useSafeAreaFrame`](https://appandflow.github.io/react-native-safe-area-context/api/use-safe-area-frame/) from [`react-native-safe-area-context`](https://github.com/th3rdwave/react-native-safe-area-context) instead to get the same values.

See the [Bottom Tab Navigator docs](bottom-tab-navigator.md) for all the available options.

#### Bottom Tabs no longer shows header by default

Since Bottom Tabs now renders native tabs by default, the header is no longer shown by default to match native look and feel. You can nest a [Native Stack Navigator](native-stack-navigator.md) inside each tab to show a header that integrates well with native tabs, e.g. [search tab on iOS](bottom-tab-navigator.md#search-tab-on-ios).

Alternatively, you can enable the built-in header by passing `headerShown: true` in `screenOptions` of the navigator:

<ConfigTabs>
<TabItem value="static">

```diff lang=js
createBottomTabNavigator({
  screenOptions: {
+     headerShown: true,
    // ...
  },
  // ...
});
```

</TabItem>
<TabItem value="dynamic">

```diff lang=js
<Tab.Navigator
  screenOptions={{
+     headerShown: true,
    // ...
  }}
>
```

</TabItem>
</ConfigTabs>

#### Tab bar layout and animation APIs in Bottom Tabs have been renamed

Since the tab bar can be positioned on any side (`bottom`, `top`, `left`, or `right`), the APIs exported from `@react-navigation/bottom-tabs` have been renamed:

- `useBottomTabBarHeight` -> `useTabBarHeight`
- `BottomTabBarHeightContext` -> `TabBarLayoutContext`
- `BottomTabBarHeightCallbackContext` -> `TabBarLayoutCallbackContext`
- `useBottomTabAnimation` -> `useTabAnimation`

`TabBarLayoutContext` now contains `{ width: number, height: number }` instead of a number for height, and `TabBarLayoutCallbackContext` provides a callback taking `{ width: number, height: number }`.

```diff lang=js
import {
-   useBottomTabBarHeight,
-   BottomTabBarHeightContext,
-   BottomTabBarHeightCallbackContext,
-   useBottomTabAnimation,
+   useTabBarHeight,
+   TabBarLayoutContext,
+   TabBarLayoutCallbackContext,
+   useTabAnimation,
} from '@react-navigation/bottom-tabs';

- const height = useBottomTabBarHeight();
+ const height = useTabBarHeight();

- const height = React.use(BottomTabBarHeightContext);
+ const layout = React.use(TabBarLayoutContext);
```

See [`useTabBarHeight`](bottom-tab-navigator.md#usetabbarheight) for more details.

#### Preloaded routes in Stack have been reworked

Preloaded routes in Stack and Native Stack Navigators have been reworked to remove various restrictions.

The rework has 2 main consequences:

##### Stack navigation state shape has changed

Previously, the navigation state for Stack and Native Stack Navigators was as follows:

- `state.routes` - array of route objects for active screens in the stack, limited by `state.index`.
- `state.preloadedRoutes` - array of route objects for preloaded screens in the stack.

After, the rework:

- `state.routes` - array of route objects for all screens, including preloaded screens, which can extend beyond `state.index` and the routes after `state.index` are considered preloaded.
- `state.preloadedRoutes` - no longer exists.

So if your code had assumptions about `state.routes` being limited by `state.index` (e.g. determining focused route by checking if it's the last route in `state.routes` instead of using `state.index`), you may need to update it to check for `state.index` instead.

```diff lang=js
- const focusedRoute = state.routes[state.routes.length - 1];
+ const focusedRoute = state.routes[state.index];
```

Similarly, if you were using `state.preloadedRoutes` to get the preloaded routes, you can now get them by slicing `state.routes`:

```diff lang=js
- const preloadedRoutes = state.preloadedRoutes;
+ const preloadedRoutes = state.routes.slice(state.index + 1);
```

These changes also enable the new [retain](#stack-and-native-stack-navigators-now-support-retaining-screens) feature for Stack and Native Stack Navigators.

If you use a custom navigator with `StackRouter` and do not want to change the state shape, you can copy the [previous implementation of `StackRouter` from React Navigation 7](https://github.com/react-navigation/react-navigation/blob/7.x/packages/routers/src/StackRouter.tsx) and use it instead. However, preloading and retaining routes will not be supported.

See [Navigation state](navigation-state.md) for more details.

##### Preloaded screens behave closer to regular screens

Previously, when a screen was preloaded in Stack and Native Stack Navigators, there were a few restrictions:

- Options could not be updated with [`setOptions`](navigation-object.md#setoptions) until the screen became active.
- Adding listeners with [`addListener`](navigation-object.md#navigation-events) did nothing until the screen became active.
- Preloaded screens could not contain nested navigators.

In addition, the `navigation` object received by preloaded screens was different from that of active screens. So it resulted in re-rendering the screen when it became active.

We have reworked the implementation of preloaded screens to make it more consistent with active screens:

- Options can now be updated with `setOptions` even when the screen is preloaded.
- Listeners added with `addListener` will now be called even when the screen is preloaded.
- Preloaded screens can now contain nested navigators.
- The `navigation` object now does not change when the screen becomes active.

While this is a breaking change, your existing code will likely continue to work as before if you were not relying on any of the special behaviors of preloaded screens for your logic.

If your existing code checked `navigation.isFocused()` before calling `setOptions`, it will continue to work as before. However, you can now simplify such code by removing the check:

```diff lang=js
- if (navigation.isFocused()) {
    navigation.setOptions({ title: 'New Title' });
- }
```

See [`navigation.preload`](navigation-object.md#preload) for usage details.

##### `useNavigationBuilder` no longer returns `describe`

Previously `useNavigationBuilder` returned a `describe` function that created a generic `descriptor` object, similar to the values in `descriptors`. Since preloaded routes were not real routes (in `state.routes`), `describe` was used to create a descriptor for preloaded routes.

Since preloaded routes have been reworked to be normal routes in `state.routes`, the `describe` function has been removed.

If you have a custom navigator that uses `describe` for preloaded routes, update your code to use the [new shape of navigation state](#stack-navigation-state-shape-has-changed), then use `descriptors[route.key]` instead of `describe(route)` to get the descriptor for a route:

```diff lang=js
- const descriptor = describe(route);
+ const descriptor = descriptors[route.key];
```

#### Navigators no longer accept an `id` prop

Previously, navigators accepted an `id` prop to identify them - which was used with `navigation.getParent(id)` to get a parent navigator by id. However, there were a couple of issues with this approach:

- It wasn't well integrated with TypeScript types, and required manual annotations.
- The navigation object is specific to a screen, so using the navigator's id was inconsistent.
- It was used for a very specific use case, so it added unnecessary complexity.

In React Navigation 8, we removed the `id` prop from navigators. Instead, you can use the screen's name to get a parent navigator:

```diff lang=js
- const parent = navigation.getParent('some-id');
+ const parent = navigation.getParent('SomeScreenName');
```

In this case, 'SomeScreenName' refers to the name of a parent screen that's used in the navigator.

See [navigation object docs](navigation-object.md#getparent) for more details.

#### `setParams` no longer pushes to history in tab and drawer navigators when `backBehavior` is set to `fullHistory`

Previously, when using `setParams` in tab and drawer navigators with `backBehavior` set to `fullHistory`, it would push a new entry to the history stack.

In React Navigation 8, we [added a new `pushParams` action](#new-entry-can-be-added-to-history-stack-with-pushparams-action) that achieves this behavior. So `setParams` now only updates the params without affecting the history stack.

```diff lang=js
- navigation.setParams({ filter: 'new' });
+ navigation.pushParams({ filter: 'new' });
```

This way you have more control over how params are updated in tab and drawer navigators.

See [`setParams` action docs](navigation-actions.md#setparams) for more details.

#### `navigate` no longer accepts an object

Previously, [`navigation.navigate`](navigation-object.md#navigate) and [`CommonActions.navigate`](navigation-actions.md#navigate) accepted an object with `name`, `params`, `merge`, `pop`, and `path` properties.

This was largely redundant and was only useful for a niche use case - to specify the `path` property to add to the `route` object. This is used internally by React Navigation, but not really useful for consumers.

Because of this functionality, `navigate` needed overloads to support both the object form and the positional arguments form with TypeScript. This resulted in harder to read error messages when passing incorrect arguments to `navigate`.

For example, a common case of missing params would result in an error message as follows:

```text
Argument of type 'string' is not assignable to parameter of type '{ name: "Home"; params: NavigatorScreenParams<{ Groups: undefined; Chat: { id: number; }; }> | undefined; path?: string | undefined; merge?: boolean | undefined; pop?: boolean | undefined; } | ... 31 more ... | { ...; }'
```

This above message doesn't even include the screen that we tried to navigate to, and it's not obvious that the issue is a missing params object.

After the removal of the overload, the error message is much clearer and makes it obvious that an argument is missing:

```text
Expected 2-3 arguments, but got 1.
```

It also shows the method signature based on the screen name:

```ts
(method) navigate<"Feed">(screen: "Feed", params: {
    sort: "hot" | "recent";
}, options?: NavigateOptions | undefined): void
```

This makes it much easier to understand what arguments are expected and how to fix the error.

We felt that the worse DX of the overload was not an acceptable tradeoff for a niche use case, so we removed the object form of `navigate`.

If you were using the object form of `navigate`, you can update your code to use the positional arguments form:

```diff lang=js
- navigation.navigate({
-   name: 'Profile',
-   params: { userId: 123 },
-   merge: true,
- });
+ navigation.navigate('Profile', { userId: 123 }, { merge: true });
```

If you were passing the `route` object directly, pass `route.name` and `route.params` instead:

```diff lang=js
- navigation.navigate(route);
+ navigation.navigate(route.name, route.params);
```

If you need to specify a `path`, you can create the action object manually which still supports the `path` property:

```diff lang=js
- navigation.navigate({
-   name: 'Profile',
-   params: { userId: 123 },
-   path: '/users/123',
- });
+ navigation.dispatch({
+   type: 'NAVIGATE',
+   payload: {
+     name: 'Profile',
+     params: { userId: 123 },
+     path: '/users/123',
+   },
+ });
```

#### `getId` no longer re-arranges screens in the stack to make the screen unique

Previously, the ID returned by `getId` was treated as a unique identifier. When using `navigate` or `push` to go to a route with an ID that already existed in the stack, the stack would rearrange to bring the existing route to the front. However, this resulted in broken behavior with Native Stack Navigator.

Since this was unusable, and resulted in hard to debug issues, we have changed the behavior of `getId` to treat it more like the route name - that is, it will match routes by ID without rearranging the stack. If you navigate to a route with an existing ID and `pop: true`, it will pop back to the matching route instead of moving it to the top.

If you were relying on the previous behavior and are not using Native Stack Navigator, you can use the [`router` prop](#navigators-now-accept-a-router-prop) on the navigator to customize how each action updates the state, and implement the previous behavior.

#### Navigation actions now work from the screen that dispatches them

Previously, actions dispatched from a screen often worked from the focused screen. For example, `navigation.goBack()` in a unfocused screen would go back from the focused screen.

Many actions have been reworked to consistently operate from the screen that dispatches them:

- `navigate` removes active screens after the screen that dispatches the action before navigating. If there is a matching screen after it, it can be reused.
- `goBack` and `pop` go back from the screen that dispatches the action and remove active screens after it.
- `popTo` only looks for the matching screen starting from the screen that dispatches the action.
- `replace` replaces the screen that dispatches the action instead of the focused screen.

Similarly, the `canGoBack` method now checks whether you can go back from the screen that dispatches the action, rather than the focused screen.

When dispatching an action from the screen's [`navigation` object](navigation-object.md), it adds the `source` field to the action, indicating the key of the screen that dispatched it, similar to before. But it's no longer constant. When an action bubbles to parent navigator, the `source` field is now updated to reflect the screen that contains the navigator that it bubbled from.

The new behavior is important for a few reasons:

- It prevents unexpected behavior, e.g., when accidentally double-tapping a back button, it won't incorrectly pop 2 screens.
- It makes navigation interruptible, e.g., if navigation to a screen suspends and the old screen stays visible, navigating to another screen can now cancel the previous navigation.

This should not affect the majority of use cases. If your code relies on actions being applied to the focused screen rather than the screen that dispatches them, you can explicitly set the `source` field to `undefined`:

```diff lang=js
- navigation.goBack();
+ navigation.dispatch({ ...CommonActions.goBack(), source: undefined });
```

If you want to dismiss a screen without removing the screens after it, you can use the new `dismiss` action:

```diff lang=js
- navigation.pop();
+ navigation.dismiss();
```

See [`dismiss`](stack-actions.md#dismiss) for more details.

#### Navigators no longer use `InteractionManager`

Previously, various navigators used `InteractionManager` to mark when animations and gestures were in progress. This was primarily used to defer code that should run after transitions, such as loading data or rendering heavy components.

However, `InteractionManager` has been deprecated in latest React Native versions, so we are removing support for this API in React Navigation 8. As an alternative, consumers can listen to events such as `transitionStart`, `transitionEnd` etc. when applicable:

```diff lang=js
- InteractionManager.runAfterInteractions(() => {
-   // code to run after transition
- });
+ navigation.addListener('transitionEnd', () => {
+   // code to run after transition
+ });
```

Keep in mind that unlike `InteractionManager` which is global, the transition events are specific to a navigator.

If you have a use case that cannot be solved with transition events, please open a [discussion on GitHub](https://github.com/react-navigation/react-navigation/discussions).

#### The color arguments in various navigators now accept `ColorValue`

Previously, color options in various navigators only accepted string values. In React Navigation 8, these options now accept `ColorValue` to match the [changes to theming](#themes-now-support-colorvalue-and-css-custom-properties).

Unless you are using a custom theme with `PlatformColor` or `DynamicColorIOS` etc, this change only breaks TypeScript types:

```diff lang=js
- const tabBarIcon = ({ color, size }: { color: string, size: number }) => {
+ const tabBarIcon = ({ color, size }: { color: ColorValue, size: number }) => {
  // ...
};
```

See [Themes](themes.md#using-platform-colors) for more information about dynamic colors.

#### Various components no longer receive layout related props

Previously, various components such as `Header`, `BottomTabBar`, and `DrawerContent` received layout related props such as `layout` - that contained the dimensions of the screen.

This meant that if the `layout` changed frequently, such as resizing the window on supported platforms (Web, Windows, macOS, iPadOS), it would need to re-render these components frequently - often not being able to keep up with the changes, leading to jank and poor performance.

To avoid this, we have removed layout related props from these components:

- `layout` prop from `Header` component from `@react-navigation/elements`
- `titleLayout`, `screenLayout`, and `onLabelLayout` props from `HeaderBackButton` component from `@react-navigation/elements`
- `layout` prop from the bottom tab bar props
- `layout` prop from `Header` in `@react-navigation/stack`
- `layouts.title` and `layouts.leftLabel` parameters from `headerStyleInterpolator` in `@react-navigation/stack`
- `layout` and `initialLayout` props from `react-native-tab-view`
- `layout` prop from `react-native-drawer-layout`

Since React Native doesn't provide APIs to handle layout changes in styles, it may still be necessary to handle layout changes manually in some cases. So we have added a [`useFrameSize`](elements.md#useframesize) hook that takes a selector function to minimize re-renders:

```js
import { useFrameSize } from '@react-navigation/elements';

// ...

const isLandscape = useFrameSize((size) => size.width > size.height);
```

#### `detachInactiveScreens` and `freezeOnBlur` have been replaced with `inactiveBehavior`

Previously, Stack, Native Stack, Bottom Tab, and Drawer Navigators accepted a `detachInactiveScreens` prop - used to detach inactive screens from the native view hierarchy to save memory via [`react-native-screens`](https://github.com/software-mansion/react-native-screens). Additionally, Stack Navigator accepted a `detachPreviousScreen` option to detach the previous screen when navigating to a new screen.

They also had an experimental `freezeOnBlur` option to freeze the screen when it's not focused - which would prevent it from re-rendering and running effects.

These were a source of significant maintenance burden. So we're working on alternative and more integrated approaches.

Now they have been replaced with a new `inactiveBehavior` screen option available in all navigators. It supports the following values:

- `pause`: Effects are cleaned up - e.g. timers are cleared, subscriptions are removed, etc. This avoids unnecessary renders when the screen is inactive.
- `unmount`: The screen is unmounted when inactive and remounted when it becomes active again. Only available in [Stack](stack-navigator.md) and [Native Stack](native-stack-navigator.md).
- `none`: Screen renders normally.

It defaults to `pause`.

This is not a direct replacement as the behavior differs. For example, `freezeOnBlur` prevents screens from re-rendering entirely but keeps the effects running, while `inactiveBehavior: 'pause'` cleans up effects avoiding re-renders due to timers, subscriptions, etc., but the screen can still re-render at a lower priority due to changes in props, context etc.

To update your code, remove `detachInactiveScreens`, `detachPreviousScreen`, and `freezeOnBlur` usage:

<ConfigTabs>
<TabItem value="static">

```diff lang=js
createStackNavigator({
-   detachInactiveScreens: true,
  screenOptions: {
-     detachPreviousScreen: true,
-     freezeOnBlur: true,
  },
  // ...
});
```

</TabItem>
<TabItem value="dynamic">

```diff lang=js
<Stack.Navigator
-   detachInactiveScreens={true}
  screenOptions={{
-     detachPreviousScreen: true,
-     freezeOnBlur: true,
  }}
>
```

</TabItem>
</ConfigTabs>

See [Inactive screens](navigation-lifecycle.md#inactive-screens) for more details.

#### The `onChangeText` callback has been renamed to `onChange` for `headerSearchBarOptions`

The `onChangeText` option in `headerSearchBarOptions` was confusingly named after text input's
`onChangeText`, but TextInput's `onChangeText` receives the new text as the first argument, whereas `headerSearchBarOptions.onChangeText` received an event object - similar to TextInput's `onChange`.

To avoid confusion due to this inconsistency, the option has been renamed to `onChange`. To upgrade, simply rename the option:

<ConfigTabs>
<TabItem value="static">

```diff lang=js
createNativeStackNavigator({
  screens: {
    Search: {
      screen: SearchScreen,
      options: {
        headerSearchBarOptions: {
-           onChangeText: (event) => {
+           onChange: (event) => {
            const text = event.nativeEvent.text;
            // ...
          },
        },
      },
    },
  },
});
```

</TabItem>
<TabItem value="dynamic">

```diff lang=js
<Stack.Navigator>
  <Stack.Screen
    name="Search"
    component={SearchScreen}
    options={{
      headerSearchBarOptions: {
-         onChangeText: (event) => {
+         onChange: (event) => {
          const text = event.nativeEvent.text;
          // ...
        },
      },
    }}
  />
</Stack.Navigator>
```

</TabItem>
</ConfigTabs>

This applies to all navigators that support `headerSearchBarOptions`, such as Native Stack Navigator with native header, and other navigators using `Header` from `@react-navigation/elements`.

If you're using `Header` from `@react-navigation/elements` directly, the same change applies.

#### APIs for customizing Navigation bar and status bar colors are removed from Native Stack Navigator

Previously, Native Stack Navigator provided options to customize the appearance of the navigation bar and status bar on Android:

- `navigationBarColor`
- `navigationBarTranslucent`
- `statusBarBackgroundColor`
- `statusBarTranslucent`

In Android 15 and onwards, edge-to-edge is now the default behavior, and will likely be enforced in future versions. Therefore, these options have been removed in React Navigation 8.

You can use [`react-native-edge-to-edge`](https://github.com/zoontek/react-native-edge-to-edge) instead to configure status bar and navigation bar related settings.

See [Native Stack Navigator](native-stack-navigator.md) for all available options.

#### Stack & Native Stack Navigators now accept `headerBackIcon` option

The `headerBackImage` and `headerBackImageSource` options in Stack and Native Stack Navigators has been replaced with `headerBackIcon` to support using [Material Symbols](https://fonts.google.com/icons) on Android and [SF Symbols](https://developer.apple.com/sf-symbols/) on iOS.

If you're using a custom back image with `headerBackImageSource`, you can update your code as follows:

```diff lang=js
- headerBackImageSource: require('./path/to/my-back-icon.png'),
+ headerBackIcon: {
+   type: 'image',
+   source: require('./path/to/my-back-icon.png'),
+ },
```

If you're using a custom component with `headerBackImage` in Stack Navigator, you can rename the prop to `headerBackIcon`:

```diff lang=js
- headerBackImage: (props) => <MyCustomBackIcon {...props} />,
+ headerBackIcon: (props) => <MyCustomBackIcon {...props} />,
```

See [Stack Navigator](stack-navigator.md#headerbackicon) and [Native Stack Navigator](native-stack-navigator.md#headerbackicon) for more details.

#### Stack Navigator now accepts a number for `gestureResponseDistance`

Previously, the `gestureResponseDistance` option in Stack Navigator accepted an object with `horizontal` and `vertical` properties to specify the distance for gestures. Since it's not possible to have both horizontal and vertical gestures at the same time, it now accepts a number to specify the distance for the current gesture direction:

```diff lang=js
- gestureResponseDistance: { horizontal: 50 }
+ gestureResponseDistance: 50
```

#### Stack and Drawer now use Gesture Handler 3

Stack and Drawer navigators now require `react-native-gesture-handler` 3. In addition to the [dependency change](#dependency-changes), APIs for customizing and accessing gestures have changed to match the new Gesture Handler API.

The [`configureGestureHandler`](drawer-navigator.md#configuregesturehandler) option in Drawer Navigator now receives and returns a gesture configuration object instead of a gesture builder:

```diff lang=js
- configureGestureHandler: (gesture) =>
-   gesture.enableTrackpadTwoFingerGesture(false),
+ configureGestureHandler: (config) => ({
+   ...config,
+   enableTrackpadTwoFingerGesture: false,
+ }),
```

The utilities exported by Stack Navigator have also changed:

```diff lang=js
- import {
-   GestureHandlerRefContext,
-   useGestureHandlerRef,
- } from '@react-navigation/stack';
+ import {
+   GestureHandlerContext,
+   useGestureHandler,
+ } from '@react-navigation/stack';
```

The [`useGestureHandler`](stack-navigator.md#usegesturehandler) hook returns the pan gesture for the current Stack screen instead of a ref to the gesture handler.

#### Stack modal presentation has changed on iOS 26

The modal presentation in Stack Navigator has been updated to match the latest iOS design on iOS 26 and later. Modal screens now use rounded corners, and the screens underneath are scaled and dimmed.

This applies to screens using [`presentation: 'modal'`](stack-navigator.md#presentation) and the [`forModalPresentationIOS`](stack-navigator.md#cardstyleinterpolators) card style interpolator. If you use a custom card style interpolator for a similar presentation, it can now return a `dimStyle` to render a dimming view on top of the card content.

#### Stack transition APIs and defaults have changed

The built-in Stack transitions have been reworked to more closely match current iOS and Android animations. To achieve this, we have tweaked the APIs for more flexibility.

The `closing` value passed to a custom `cardStyleInterpolator` has moved from the top level to `current.closing`:

```diff lang=js
- const forCustom = ({ current, next, closing }) => {
+ const forCustom = ({ current, next }) => {
    // ...
-   const isClosing = closing;
+   const isClosing = current.closing;
  };
```

Similarly, the `next` object now also contains `next.closing` to indicate whether the next screen is closing.

Custom header style interpolators now receive an `inverted` direction multiplier instead of the locale `direction`:

```diff lang=js
- const forCustomHeader = ({ current, direction }) => {
-   const multiplier = direction === 'rtl' ? -1 : 1;
-   const value = Animated.multiply(current.progress, multiplier);
+ const forCustomHeader = ({ current, inverted }) => {
+   const value = Animated.multiply(current.progress, inverted);
  };
```

Previously, `direction` represented the locale direction. But it didn't account for the gesture direction. So we have replaced it with `inverted` which considers both the locale direction and the gesture direction and is consistent with the `inverted` value passed to `cardStyleInterpolator`.

The following transition exports have changed:

- `CardStyleInterpolators.forHorizontalIOSInverted` has been removed. Use `CardStyleInterpolators.forHorizontalIOS` with `gestureDirection: 'horizontal-inverted'`.
- `TransitionSpecs.FadeOutToLeftAndroidSpec` has been renamed to `TransitionSpecs.FadeOutToRightAndroidSpec` to match the animation direction.

The defaults for few options have also changed:

- `gestureEnabled` now defaults to `true` on iOS for navigation-style transitions. Previously, it always defaulted to `true` on iOS.
- `cardOverlayEnabled` now defaults to `true` only when required by the animation. Previously, it always defaulted to `true` on Android except for modal presentations.
- `cardShadowEnabled` now defaults to `true` only when required by the animation. Previously, it always defaulted to `true`.

See [Stack animations](stack-navigator.md#animations) for more details.

#### Material Top Tabs and `react-native-tab-view` have been updated to Material Design 3

##### The tab bar now uses the `primary` variant by default

The default tab bar styles in Material Top Tabs Navigator and `react-native-tab-view`'s `TabBar` have been updated to align with the latest [Material Design 3 guidelines](https://m3.material.io/components/tabs/overview).

The tab bar now matches the `primary` variant in Material Design 3, which features a smaller indicator with rounded corners that tracks the label instead of being full width. The text color also uses the active tint color instead of the inactive tint color. Per material design guidelines, tab bars should use this variant when they are placed at top of the screen.

If you want to keep the previous design, you can use the `secondary` variant which is closer to the previous design with `tabBarVariant` option:

<ConfigTabs>
<TabItem value="static">

```diff lang=js
createMaterialTopTabNavigator({
  screenOptions: {
+     tabBarVariant: 'secondary',
  },
  // ...
});
```

</TabItem>
<TabItem value="dynamic">

```diff lang=js
<Tab.Navigator
  screenOptions={{
+     tabBarVariant: 'secondary',
  }}
>
```

</TabItem>
</ConfigTabs>

If you're using `react-native-tab-view`, pass `variant` prop to `TabBar`:

```diff lang=js
<TabBar
+   variant="secondary"
  {...props}
/>
```

See [`tabBarVariant`](material-top-tab-navigator.md#tabbarvariant) and [`TabBar`'s `variant`](tab-view.md#variant) for more details.

##### Props passed to the indicator have changed

To support the new design of the tab bar, we have completely reworked the indicator. As a result, the props passed to the [`renderIndicator`](tab-view.md#renderindicator), [`tabBarIndicator`](material-top-tab-navigator.md#tabbarindicator) callbacks, and [`TabBarIndicator`](tab-view.md#tabbarindicator) component) have changed.

The following props have been removed:

- `width`
- `getTabWidth`
- `gap`
- `children`

The following new props have been added:

- `variant` - the variant of the tab bar
- `widths` - an array of indicator widths for each tab
- `offsets` - an array of absolute x offsets for the indicator for each tab

This rework abstracts moves indicator width and offset calculations to the tab bar to keep the indicator implementation simpler.

Internally, the indicator is now rendered as multiple pieces to be able to support `borderRadius`, `borderTopLeftRadius`, or `borderTopRightRadius` etc. while still using `scale` transforms for animation. Because of the structural change, it doesn't support custom `children` anymore.

If you have a custom `renderIndicator`, update it to use the new props:

```diff lang=js
renderIndicator={({
  position,
- width,
- getTabWidth,
- gap,
+ widths,
+ offsets,
  style,
}) => {
  // ...
  const translateX = position.interpolate({
    inputRange,
    outputRange: inputRange.map((x) => {
      const i = Math.round(x);
-     return i * getTabWidth(i) + i * (gap ?? 0);
+     return offsets[i];
    }),
  });

  return (
    <Animated.View
-     style={[style, { width, transform: [{ translateX }] }]}
+     style={[style, { width: widths[0], transform: [{ translateX }] }]}
    />
  );
}}
```

##### Props passed to the tab bar item have changed

Because of the new design, we now need to measure the layout of each tab. To account for this, The props passed to the [`renderTabBarItem`](tab-view.md#rendertabbaritem) callback and [`TabBarItem`](tab-view.md#tabbaritem) component have changed.

The following props have been removed:

- `onLayout`
- `defaultTabWidth`

The following new props have been added:

- `variant` - the variant of the tab bar
- `onMeasureLayout` - callback to receive the layout (`{ width, height }`) of the tab
- `onMeasureLabelLayout` - callback to receive the layout (`{ width, height }`) of the label container for the tab

Instead of a `defaultTabWidth`, the `width` or `minWidth` is now passed through the `style` prop.

If you were rendering your own tab bar item with `renderTabBarItem`, you now need to handle the `onMeasureLayout` and `onMeasureLabelLayout` props for the indicator to work:

```tsx
const containerRef = useRef<View>(null);
const labelRef = useRef<View>(null);

useLayoutEffect(() => {
  containerRef.current?.measure((x, y, width, height) => {
    onMeasureLayout({ width, height });
  });

  labelRef.current?.measure((x, y, width, height) => {
    onMeasureLabelLayout({ width, height });
  });
}, [onMeasureLayout, onMeasureLabelLayout]);

return (
  <View
    onLayout={(event) => {
      const { width, height } = event.nativeEvent.layout;

      onMeasureLayout({ width, height });
    }}
  >
    <View
      onLayout={(event) => {
        const { width, height } = event.nativeEvent.layout;

        onMeasureLabelLayout({ width, height });
      }}
    >
      {/* ... */}
    </View>
  </View>
);
```

The measurement in `useLayoutEffect` is not required, but it provides the layout before paint, so the indicator can be rendered as early as possible.

#### Drawer Navigator now accepts `overlayStyle` instead of `overlayColor`

Previously, the Drawer Navigator accepted an `overlayColor` prop to customize the color of the overlay that appears when the drawer is open. It now accepts `overlayStyle` prop instead to provide more flexibility for styling the overlay:

```diff lang=js
- overlayColor="rgba(0, 0, 0, 0.5)"
+ overlayStyle={{ backgroundColor: 'rgba(0, 0, 0, 0.5)' }}
```

See [Drawer Navigator](drawer-navigator.md) for more details.

### Miscellaneous

#### Unfocused screens on Web now use `inert` attribute

Previously, unfocused screens on the Web were hidden from assistive technologies using `aria-hidden`, but they could still receive focus and keyboard interaction unless hidden with `display: none`. While most navigators used `display: none` on the Web to hide unfocused screens, it wasn't possible for some navigators such as [Material Top Tabs](material-top-tab-navigator.md) because it won't play well with animations and swipe gesture, or when using `presentation: 'transparentModal'` in [Stack Navigator](stack-navigator.md#presentation) as the screen needs to be visible to show the content underneath.

Now all navigators use the [`inert`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/inert) attribute on the Web to make unfocused screens non-interactive and hidden from assistive technologies without affecting their visibility.

#### `Link` accepts a fixed set of props

The `Link` component no longer forwards arbitrary props supported by React Native's `Text` component. It no longer requires React Native Web for web support, and as a result, only supports a fixed set of common props.

Some of the existing props have been changed to better match web:

- `target` is now passed without modification. So you need to add underscore suffix explicitly:

  ```diff lang=js
  - <Link screen="Profile" target="blank" />
  + <Link screen="Profile" target="_blank" />
  ```

- `style` accepts a plain object. You can use `StyleSheet.flatten` to convert an array of styles to a plain object:

  ```diff lang=js
  - <Link screen="Profile" style={[styles.link, styles.active]} />
  + <Link screen="Profile" style={StyleSheet.flatten([styles.link, styles.active])} />
  ```

- `numberOfLines` is supported only on native platforms. You can use regular CSS to limit the number of lines on web:

  ```diff lang=js
  - <Link screen="Profile" numberOfLines={1} />
  + <Link screen="Profile" style={{ overflow: 'hidden', textOverflow: 'ellipsis', whiteSpace: 'nowrap' }} />
  ```

- `accessibility*` are no longer supported. You can use the equivalent `aria-*` props instead.

The web implementation also accepts a `className` prop for CSS styling.

See [`Link`](link.md) for the full prop list.

#### Navigation container refs no longer expose screen-specific methods

The navigation container ref no longer contains the `isFocused`, `getParent`, or `setOptions` methods.

These methods describe a screen and did not have meaningful behavior on the root container.

#### Various deprecated APIs have been removed

The following API that were marked as deprecated in React Navigation 7 have been removed:

- `navigateDeprecated` from the navigation object has been removed. Use `navigate` instead. To preserve the previous behavior, you can pass `pop: true` as the third argument to `navigate`:

  ```diff lang=js
  - navigation.navigateDeprecated('Profile', { userId: 123 });
  + navigation.navigate('Profile', { userId: 123 }, { pop: true });
  ```

- `getId` from the navigation object has been removed since the [`id` prop has been removed](#navigators-no-longer-accept-an-id-prop).
- `navigationInChildEnabled` prop from `NavigationContainer` has been removed. This behavior is no longer supported.
- `headerLargeTitle` option from Native Stack Navigator has been removed. Use `headerLargeTitleEnabled` instead:

  ```diff lang=js
  - headerLargeTitle: true
  + headerLargeTitleEnabled: true
  ```

#### The linking config no longer requires a `prefixes` option

Previously, the linking configuration required a `prefixes` option to specify the URL prefixes that the app should handle. This historical reason for this is to support Expo Go which uses a custom URL scheme.

Since then, the recommended way to develop with Expo has been to use [Development Builds](https://docs.expo.dev/develop/development-builds/introduction/), which use the app's own URL scheme. So the `prefixes` option is not needed for most use cases.

You can now omit the `prefixes` option in the linking configuration:

<ConfigTabs>
<TabItem value="static">

```diff lang=js
<Navigation
  linking={{
-     prefixes: ['myapp://', 'https://myapp.com'],
    enabled: 'auto',
  }}
>
```

</TabItem>
<TabItem value="dynamic">

```diff lang=js
<NavigationContainer
  linking={{
-     prefixes: ['myapp://', 'https://myapp.com'],
    config: { /* ... */ }
  }}
>
```

</TabItem>
</ConfigTabs>

The `prefixes` default to `['*']`, which will match any host starting with `http`, `https`, and custom schemes such as `myapp://`.

See [Configuring links](configuring-links.md) for more details.

#### Deep links are now enabled by default in Static Configuration

Previously, deep linking needs to be explicitly enabled by setting `linking.enabled` to `auto` or by passing a `linking` prop. The additional step was necessary since we also needed `prefixes` to be specified in the linking config.

In React Navigation 8, it now defaults to `auto`, so deep linking is enabled by default with automatic path generation based on screen names when using static configuration:

If you don't want to enable deep linking, you can set `linking.enabled` to `false`:

```diff lang=js
<Navigation
+   linking={{
+     enabled: false,
+   }}
>
```

#### `HeaderBackButton` and `DrawerToggleButton` components now accept an `icon` prop

Previously, the `HeaderBackButton` and `DrawerToggleButton` components accepted `backImage` and `imageSource` props respectively. In order to support the new icons such as [Material Symbols](https://fonts.google.com/icons) and [SF Symbols](https://developer.apple.com/sf-symbols/), these props have been replaced with a new `icon` prop.

If you're using a custom back image with `backImage`, you can update your code as follows:

```diff lang=js
- <HeaderBackButton backImage={require('./path/to/my-back-icon.png')} />
+ <HeaderBackButton icon={{ type: 'image', source: require('./path/to/my-back-icon.png') }} />
```

And for `DrawerToggleButton`:

```diff lang=js
- <DrawerToggleButton imageSource={require('./path/to/my-drawer-icon.png')} />
+ <DrawerToggleButton icon={{ type: 'image', source: require('./path/to/my-drawer-icon.png') }} />
```

See [HeaderBackButton](elements.md#headerbackbutton) and [DrawerToggleButton](drawer-navigator.md#headerleft) for more details.

#### Some exports are removed from `@react-navigation/core`

The following exports from `@react-navigation/core` have been removed:

- `CurrentRenderContext`
- `createComponentForStaticNavigation` - use the static navigator's `getComponent()` method instead
- `StaticConfigGroup` and `StaticConfigScreens` types
- `NavigationMetaContext` - intended for use inside navigators

#### Some exports are removed from `@react-navigation/elements`

The `@react-navigation/elements` package has exported some components that were primarily intended for internal usage. These components have been removed from the public API:

- `Background`

  Background color can instead be applied by using it from `useTheme`.

  ```diff lang=js
  - import { Background } from '@react-navigation/elements';
  + import { useTheme } from '@react-navigation/native';
  // ...
  - <Background>{children}</Background>
  + const { colors } = useTheme();
  +
  + <View style={{ backgroundColor: colors.background }}>{children}</View>
  ```

- `Screen`

  You can render the `Header` component directly instead.

- `SafeAreaProviderCompat`

  You can use `SafeAreaProvider` from [`react-native-safe-area-context`](https://github.com/AppAndFlow/react-native-safe-area-context) directly instead.

- `Lazy`
- `ResourceSavingView`

  These components were internal utilities. You can copy the implementations for [`Lazy`](https://github.com/react-navigation/react-navigation/blob/7.x/packages/elements/src/Lazy.tsx) and [`ResourceSavingView`](https://github.com/react-navigation/react-navigation/blob/7.x/packages/elements/src/ResourceSavingView.tsx) if you need the same behavior.

- `MissingIcon`

  You can copy the implementation from the [source code](https://github.com/react-navigation/react-navigation/blob/main/packages/elements/src/MissingIcon.tsx) if you need a placeholder icon.

- `Assets`

  This was an array of assets to preload with `expo-asset`. However since the built-in icons now render [Material Symbols](https://fonts.google.com/icons) on Android and [SF Symbols](https://developer.apple.com/sf-symbols/) on iOS instead of images, this is no longer needed.

  If you were using this, you can remove it from your code:

  ```diff lang=js
  - import { Assets } from '@react-navigation/elements';
  - import { Asset } from 'expo-asset';
  -
  - Asset.loadAsync(Assets);
  ```

Some of these exports are still available and exported at `@react-navigation/elements/internal`, so you can continue using them if you really need. However, since they are not part of the public API, they don't follow semver and may change without warning in future releases.

#### The `getDefaultHeaderHeight` utility now accepts an object instead of positional arguments

The `getDefaultHeaderHeight` utility from `@react-navigation/elements` now accepts an object with named properties instead of positional arguments to improve readability:

```diff lang=js
- getDefaultHeaderHeight(layout, false, statusBarHeight);
+ getDefaultHeaderHeight({
+   landscape: false,
+   modalPresentation: false,
+   topInset: statusBarHeight
+ });
```

See [Elements docs](elements.md#getdefaultheaderheight) for more details.

#### Server rendering API has changed

The `ServerContainer` export has moved to `@react-navigation/native/server`, and the `location` prop now accepts a `URL` object. It no longer accepts a `ref` or exposes `getCurrentOptions`.

```diff lang=js
- import { ServerContainer } from '@react-navigation/native';
+ import { ServerContainer } from '@react-navigation/native/server';

- const ref = React.createRef();
+ const location = new URL(request.url, 'https://example.org/');

  const html = ReactDOMServer.renderToString(
-   <ServerContainer
-     ref={ref}
-     location={{ pathname: request.path, search: request.search }}
-   >
+   <ServerContainer location={location}>
      <App />
    </ServerContainer>
  );
-
- const options = ref.current?.getCurrentOptions();
```

For streaming SSR, wrap your app with `ServerContainer` inside `renderToPipeableStream`:

```js
import { ServerContainer } from '@react-navigation/native/server';
import { renderToPipeableStream } from 'react-dom/server';

const location = new URL(request.url, 'https://example.org/');

const { pipe } = renderToPipeableStream(
  <ServerContainer location={location}>
    <App />
  </ServerContainer>,
  {
    onShellReady() {
      response.statusCode = 200;
      response.setHeader('Content-Type', 'text/html');
      pipe(response);
    },
  }
);
```

The server rendering API no longer exposes the focused screen's options. To resolve document titles, meta tags, and status codes, etc., you can use [`getStateFromPath`](navigation-container.md#linkinggetstatefrompath) to parse the incoming URL and derive them from the route configuration on the server based on the parsed state.

See the [`server rendering guide`](server-rendering.md) for a detailed guide and examples.

## New features

### Navigations are now suspense compatible

This navigation state updates are now compatible with [concurrent rendering](https://react.dev/blog/2022/03/29/react-v18#what-is-concurrent-react) and navigation actions are wrapped in [transitions](https://react.dev/reference/react/startTransition) when possible.

Navigations using transitions:

- **Can be interrupted** - users can navigate away without waiting for the re-render to complete.
- **Avoid unwanted loading indicators** - if a navigation suspends, React can keep the currently shown UI visible instead of immediately replacing it with a fallback.
- **Wait for pending actions** - React can wait for pending transition actions to complete before showing the new screen.

User-initiated navigations using [`useNavigation`](use-navigation.md), [`useLinkProps`](use-link-props.md) or [`ref`](navigation-container.md#ref) always use transitions. Some navigations such as switching tabs in native tab navigators, the native back action in native stack, gesture-driven navigations, etc. don't use transitions. When writing a custom navigator, you can decide whether you use transitions for navigations initiated by your navigator.

### `createXScreen` let's you create screen config with proper types

One of the limitations of the static config API is that the type of `route` object can't be inferred in screen callback, listeners callback etc. This made it difficult to use route params in these callbacks.

To address this, we added a new `createXScreen` API for each navigator to create screen config with proper types:

```diff lang=js
const Stack = createStackNavigator({
  screens: {
-     Profile: {
-       screen: ProfileScreen,
-       options: ({ route }) => {
-         const userId = route.params.userId; // Don't know the type of route params
-
-         return { title: `User ${userId}` };
-       },
-     },
+     Profile: createStackScreen({
+       screen: ProfileScreen,
+       options: ({ route }) => {
+         const userId = route.params.userId; // Now correctly inferred
+
+         return { title: `User ${userId}` };
+       },
+     });
  }
});
```

When using the `createXScreen` API, the type of params are automatically inferred based on the type annotation for the component specified in `screen` (e.g. `(props: StaticScreenProps<ProfileParams>)`) and the path pattern specified in the linking config (e.g. `linking: 'profile/:userId'`).

Each navigator exports its own helper function, e.g. `createNativeStackScreen` for Native Stack Navigator, `createBottomTabScreen` for Bottom Tab Navigator, `createDrawerScreen` for Drawer Navigator etc.

This API has also been backported to React Navigation 7.

:::note

It's not required to use this API and your existing code will continue to work as before. You can incrementally adopt this API to get proper types for `route` object in various callbacks such as `options`, `listeners`, etc.

:::

### Static screen components can now be evaluated lazily

Static screen configuration now supports a getter for the `screen` property to specify the screen component.

This feature has also been backported to React Navigation 7.

The getter is evaluated only when the screen renders, which allows the screen module to be loaded lazily with [inline requires](https://reactnative.dev/docs/optimizing-javascript-loading#advanced-call-require-inline):

```js
const RootStack = createNativeStackNavigator({
  screens: {
    Profile: createNativeStackScreen({
      get screen() {
        return require('./ProfileScreen').default;
      },
    }),
  },
});
```

See [Screen](screen.md#component) for more details.

### Common hooks now accept name of the screen

The `useNavigation`, `useRoute`, and `useNavigationState` hooks can now optionally accept the name of the screen:

```js
const route = useRoute('Profile');
```

The name of the screen can be for the current screen or any of its parent screens. This makes it possible to get params and navigation state for a parent screen without needing to setup context to pass them down.

If the provided screen name does not exist in any of the parent screens, it will throw an error, so any mistakes are caught early.

When using static configuration, the types are automatically inferred based on the name of the screen.

It's still possible to use these hooks without passing the screen name, same as before, and it will return the navigation or route for the current screen.

See [`useNavigation`](use-navigation.md), [`useRoute`](use-route.md), and [`useNavigationState`](use-navigation-state.md) for more details.

### Links can target screens in the current or a parent navigator

The [`useLinkProps`](use-link-props.md), [`Link`](link.md), and [`Button`](elements.md#button) APIs now accept an [`in`](use-link-props.md#in) prop. It specifies the name of the current or parent screen whose navigator contains the target screen.

For example, a screen nested in the `Home` tab can link to the `Settings` tab in the parent tab navigator:

```js
<Link in="Home" screen="Settings">
  Go to Settings
</Link>
```

This is similar to how [typed hooks accept the name of the screen](#common-hooks-now-accept-name-of-the-screen). But unlike typed hooks, navigation from `Link` using the `screen` and `params` props doesn't bubble up to parent navigators.

### `@react-navigation/native` can be used without React Native for Web

The `@react-navigation/native` package can now be used in a regular React web app without installing or aliasing [`react-native-web`](https://github.com/necolas/react-native-web).

The built-in navigators render React Native components and still require React Native for Web. But if you are using a custom navigator that renders regular React components, you can use `@react-navigation/native` without React Native for Web.

See [React Navigation on Web](web-support.md) for more details.

### New entry can be added to history stack with `pushParams` action

The `pushParams` action updates the params and pushes a new entry to the history stack:

```js
navigation.pushParams({ filter: 'new' });
```

Unlike `setParams`, this does not merge the new params with the existing ones. Instead, it uses the new params object as-is.

The action works in all navigators, such as stack, tab, and drawer. This allows to add a new entry to the history stack without needing to push a new screen instance.

This can be useful in various scenario:

- A product listing page with filters, where changing filters should create a new history entry so that users can go back to previous filter states.
- A screen with a custom modal component, where the modal is not a separate screen in the navigator, but its state should be reflected in the URL and history.

See [`pushParams` docs](navigation-actions.md#pushparams) for more details.

### Themes now support `ColorValue` and CSS custom properties

Previously, theme colors only supported string values. In React Navigation 8, theme colors now support `PlatformColor`, `DynamicColorIOS` on native, and CSS custom properties on Web for more flexibility.

Example theme using `PlatformColor`:

```js
const MyTheme = {
  ...DefaultTheme,
  colors: Platform.select({
    ios: () => ({
      primary: PlatformColor('systemRed'),
      background: PlatformColor('systemGroupedBackground'),
      card: PlatformColor('tertiarySystemBackground'),
      text: PlatformColor('label'),
      border: PlatformColor('separator'),
      notification: PlatformColor('systemRed'),
    }),
    android: () => ({
      primary: PlatformColor('@android:color/system_primary_light'),
      background: PlatformColor(
        '@android:color/system_surface_container_light'
      ),
      card: PlatformColor('@android:color/system_background_light'),
      text: PlatformColor('@android:color/system_on_surface_light'),
      border: PlatformColor('@android:color/system_outline_variant_light'),
      notification: PlatformColor('@android:color/system_error_light'),
    }),
    default: () => DefaultTheme.colors,
  })(),
};
```

See [Themes](themes.md#using-platform-colors) for more details.

### Linking config now supports Standard Schema

The `parse` property in the linking config now accepts schemas from [Standard Schema](https://standardschema.dev/) compatible libraries such as [Zod](https://zod.dev/), [Valibot](https://valibot.dev/) or [ArkType](https://arktype.io/) in addition to parse functions:

```js
import { z } from 'zod';

const RootStack = createStackNavigator({
  screens: {
    Profile: {
      screen: ProfileScreen,
      linking: {
        path: 'user/:id',
        parse: {
          id: z.coerce.number(),
        },
      },
    },
  },
});
```

Compared to parse functions, schemas provide a few advantages:

- **Support for validation and fallback**: A parse function only parses the param. A schema can also validate the param. If the validation fails, the URL won't match the current screen and React Navigation will try the next matching config. Schemas are also called with `undefined` when a query param is missing, which lets them provide a fallback, while parse functions are not called when a query param is missing.
- **Better Query Param handling with TypeScript**: When using [Static Configuration](static-configuration.md), query params (e.g. `?foo=bar`) are always inferred as optional with `parse` functions. With schemas, you can specify whether a query param is required (e.g. `z.string()`) or optional (e.g. `z.string().optional()`).

See [Configuring links](configuring-links.md#using-standard-schema) and [TypeScript](typescript.md#parse-function-vs-standard-schema) for more details.

### Path params can match multiple segments

Linking path patterns now support repeated params. You can now use `+` to match one or more path segments and `*` to match zero or more path segments:

<ConfigTabs>
<TabItem value="static">

```js
const RootStack = createStackNavigator({
  screens: {
    Files: {
      screen: FilesScreen,
      // Matches /files/a and /files/a/b
      linking: 'files/:parts+',
    },
    OptionalFiles: {
      screen: OptionalFilesScreen,
      // Also matches /optional-files
      linking: 'optional-files/:parts*',
    },
  },
});
```

</TabItem>
<TabItem value="dynamic">

```js
const config = {
  screens: {
    // Matches /files/a and /files/a/b
    Files: 'files/:parts+',
    // Also matches /optional-files
    OptionalFiles: 'optional-files/:parts*',
  },
};
```

</TabItem>
</ConfigTabs>

See [Matching multiple path segments](configuring-links.md#matching-multiple-path-segments) for more details.

### Deep linking to screens behind conditional screens is now supported

Previously, if a screen was conditionally rendered based on some state (e.g. authentication status), deep linking to that screen wouldn't work since the screen wouldn't exist in the navigator when the app was opened via a deep link.

In React Navigation 7, we added an experimental `UNSTABLE_routeNamesChangeBehavior` option to enable remembering such unhandled actions and re-attempting them when the list of route names changed after the conditions changed by setting the option to `lastUnhandled`.

In React Navigation 8, we have dropped the `UNSTABLE_` prefix and made it a stable API.

```js static2dynamic
const RootStack = createNativeStackNavigator({
  // highlight-start
  routeNamesChangeBehavior: 'lastUnhandled',
  // highlight-end
  screens: {
    Home: HomeScreen,
    Profile: ProfileScreen,
  },
});
```

### Multiple screens can now share the same path pattern for deep linking

In React Navigation 7, each screen needed to have a unique path pattern for deep linking.

React Navigation 8, we now supported shared paths, which allows multiple screens to share the same path pattern. This is useful for cases where the same screen appears in multiple nested navigators, but you want them to use a single URL. e.g. each tab contains its own stack with a `Profile` screen, while both copies still use a single URL such as `/profile/jane`.

When using static configuration, this is detected automatically. It can also be explicitly specified with `shared: true` when using dynamic configuration, or when automatic detection won't detect this in static configuration:

```js
const config = {
  screens: {
    FeedTab: {
      screens: {
        Feed: '',
        Profile: {
          path: 'profile/:id',
          shared: true,
        },
      },
    },
    SearchTab: {
      screens: {
        Search: 'search',
        Profile: {
          path: 'profile/:id',
          shared: true,
        },
      },
    },
  },
};
```

When handling deep links that have shared paths, React Navigation will try to automatically select the correct navigator based on the current navigation state.

See [Shared paths](configuring-links.md#shared-paths) for more details.

### Navigators now accept a `router` prop

A router defines how the navigator updates its state based on navigation actions. Previously, custom routers could only be used by [creating a custom navigator](custom-navigators.md#extending-navigators).

We later added an experimental `UNSTABLE_router` prop to various navigators to customize the router without needing to create a custom navigator. In React Navigation 8, we have dropped the `UNSTABLE_` prefix and made it a stable API.

```js static2dynamic
const MyStack = createNativeStackNavigator({
  // highlight-start
  router: (original) => ({
    getStateForAction(state, action) {
      if (action.type === 'NAVIGATE') {
        // Custom logic for NAVIGATE action
      }

      // Fallback to original behavior
      return original.getStateForAction(state, action);
    },
  }),
  // highlight-end
  screens: {
    Home: HomeScreen,
    Profile: ProfileScreen,
  },
});
```

See [`Navigator` docs](navigator.md#router) for more details.

### State persistence is simplified with the `persistor` prop

Previously, state persistence could be implemented with `initialState` and `onStateChange` props, however it required some boilerplates and handling edge cases.

The new `persistor` prop simplifies state persistence by reducing the boilerplate code needed to persist and restore state:

<ConfigTabs>
<TabItem value="static">

```js
export default function App() {
  return (
    <Navigation
      persistor={{
        async persist(state) {
          if (state === undefined) {
            await AsyncStorage.removeItem('NAVIGATION_STATE_V1');
          } else {
            await AsyncStorage.setItem('NAVIGATION_STATE_V1', state);
          }
        },
        async restore() {
          const state = await AsyncStorage.getItem('NAVIGATION_STATE_V1');

          return state ?? undefined;
        },
      }}
    />
  );
}
```

</TabItem>
<TabItem value="dynamic">

```js
export default function App() {
  return (
    <NavigationContainer
      persistor={{
        async persist(state) {
          if (state === undefined) {
            await AsyncStorage.removeItem('NAVIGATION_STATE_V1');
          } else {
            await AsyncStorage.setItem('NAVIGATION_STATE_V1', state);
          }
        },
        async restore() {
          const state = await AsyncStorage.getItem('NAVIGATION_STATE_V1');

          return state ?? undefined;
        },
      }}
    >
      {/* ... */}
    </NavigationContainer>
  );
}
```

</TabItem>
</ConfigTabs>

The navigation state is serialized with `JSON.stringify` and parsed with `JSON.parse` by default. The `persistor` can provide `stringify` and `parse` functions to use a custom serialization format.

See [State persistence docs](state-persistence.md) for more details.

### Static navigators can pass dynamic props or be wrapped with `.with`

Static navigators now support a `.with` method to pass dynamic props to the navigator component or wrap it with additional providers or components:

```js
const MyDrawer = createDrawerNavigator({
  screenOptions: {
    headerTintColor: 'white',
    headerStyle: {
      backgroundColor: 'tomato',
    },
  },
  screens: {
    Home: HomeScreen,
  },
}).with(({ Navigator }) => {
  const isLargeScreen = useIsLargeScreen();

  return (
    <Navigator
      screenOptions={{
        drawerType: isLargeScreen ? 'permanent' : 'front',
      }}
    />
  );
});
```

The component passed to `.with` receives the `Navigator` component to render as a prop. It accepts any props supported by the navigator. If `screenOptions` or `screenListeners` are defined both in the static config and on the `Navigator` component, they will be shallow merged.

See [Passing dynamic props or wrapping the navigator](static-configuration.md#passing-dynamic-props-or-wrapping-the-navigator) for more details.

### `NavigationProvider` lets you provide `navigation` and `route` objects

Previously, to provide the `navigation` and `route` objects to your custom components, it was necessary to use `NavigationContext.Provider` and `NavigationRouteContext.Provider` respectively.

There is now a new `NavigationProvider` component that consolidates them, and adds support for [accessing route by screen name](#common-hooks-now-accept-name-of-the-screen) with `useRoute`:

```diff lang=js
- import { NavigationContext, NavigationRouteContext } from '@react-navigation/native';
+ import { NavigationProvider } from '@react-navigation/native';

// ...

- <NavigationContext.Provider value={navigation}>
-   <NavigationRouteContext.Provider value={route}>
-     {/* ... */}
-   </NavigationRouteContext.Provider>
- </NavigationContext.Provider>
+ <NavigationProvider navigation={navigation} route={route}>
+   {/* ... */}
+ </NavigationProvider>
```

This is only necessary if you have custom components rendered in a navigator, e.g. buttons in a custom tab bar. Components rendered as part of a screen will have access to the `navigation` and `route` objects without any additional setup.

### Stack and Native Stack Navigators now support retaining screens

Stack and Native Stack Navigators now support retaining screens after they are removed from the navigation history.

Retaining a screen keeps it in the navigation state and rendered in the background, so local component state is preserved. The screen can later be brought back into focus with `navigate`:

```js
navigation.retain(true);
```

To stop retaining the current screen, call `retain(false)`:

```js
navigation.retain(false);
```

This can be useful in various scenarios:

- Keeping a frequently used heavy screen in memory to avoid unmounting and remounting it for better performance when navigating back and forth.
- Keeping a screen with a video or audio player rendered to enable functionality such as background playback or picture-in-picture mode when the user navigates away from the screen.

See [`retain`](stack-actions.md#retain) for more details.

### Screens can now define a loader to fetch data on navigation

Screens can now define a loader that runs when you navigate to them, so you can start fetching data before the screen renders. This makes it possible to implement "render-as-you-fetch" patterns where the screen suspends while reading data that the loader started fetching:

```js
const RootStack = createNativeStackNavigator({
  screens: {
    Profile: createNativeStackScreen({
      screen: ProfileScreen,
      UNSTABLE_loader: async ({ params }) => {
        await queryClient.ensureQueryData(profileQuery(params.id));
      },
    }),
  },
});
```

This is an experimental feature and is only available with [static configuration](static-configuration.md).

See [Data loading](data-loading.md) for more details.

### Native Stack headers can opt out of Android window insets

Native Stack Navigator now supports an experimental `unstable_headerInsets` option on Android. Set an edge to `false` when the app handles that inset itself:

```js
screenOptions: {
  unstable_headerInsets: {
    top: false,
    bottom: false,
  },
}
```

Disabling an inset also disables it for nested headers. A nested header cannot re-enable an inset disabled by a parent header.

See [`unstable_headerInsets`](native-stack-navigator.md#unstable_headerinsets) for more details.

### Stack Navigator has new built-in animations

Stack Navigator now supports the `flip`, `ios_from_left`, and `ios_from_right` values for the `animation` option.

The following presets are also available from `TransitionPresets`:

- `DialogAndroid`
- `ModalFlipIOS`
- `CrossDissolveIOS`

See [Stack animations](stack-navigator.md#animations) for the full list.

### `Header` from `@react-navigation/elements` has been reworked

The `Header` component from `@react-navigation/elements` has been reworked with various improvements:

- It uses the new liquid glass effect on iOS 26
- It no longer needs the layout of the screen to render correctly
- It supports `ColorValue` and CSS custom properties for colors
- It supports `headerBlurEffect` on Web (previously only supported on iOS in Native Stack Navigator)
- It supports `headerLeftBackgroundVisible` and `headerRightBackgroundVisible` to control liquid glass backgrounds for header items on iOS 26+

To match the iOS 26 design, the back button title is no longer shown by default on iOS 26.

The `backImage` prop has been replaced with the `icon` prop that accepts an icon object similar to `tabBarIcon` in Bottom Tab Navigator. It now supports using [Material Symbols](https://fonts.google.com/icons) on Android and [SF Symbols](https://developer.apple.com/sf-symbols/) on iOS.

See [Elements](elements.md) for more details.

### Material Symbols & SF Symbols are now supported for icons

Various navigators and components now support using [Material Symbols](https://fonts.google.com/icons) on Android and [SF Symbols](https://developer.apple.com/sf-symbols/) on iOS for icons.

For example,

- [`tabBarIcon`](bottom-tab-navigator.md#tabbaricon) option in Bottom Tab Navigator
- [`tabBarIcon`](material-top-tab-navigator.md#tabbaricon) option in Material Top Tabs Navigator
- [`drawerIcon`](drawer-navigator.md#drawericon) option in Drawer Navigator
- [`icon`](drawer-navigator.md#draweritem) prop in `DrawerItem` component
- [`headerBackIcon`](native-stack-navigator.md#headerbackicon) option in Native Stack Navigator
- [`headerBackIcon`](stack-navigator.md#headerbackicon) option in Stack Navigator
- [`icon`](elements.md#headerbackbutton) prop in `HeaderBackButton` component
- [`icon`](drawer-navigator.md#headerleft) prop in `DrawerToggleButton` component
- [`icon`](native-stack-navigator.md#header-items) property in Native Stack header items (iOS only, `image` and `sfSymbol` only)

Usage:

```js
tabBarIcon: Platform.select({
  ios: {
    type: 'sfSymbol',
    name: 'house',
  },
  android: {
    type: 'materialSymbol',
    name: 'home',
  },
}),
```

In addition, new `SFSymbol` and `MaterialSymbol` components are exported from `@react-navigation/native` to render these icons directly.

SF Symbol names can also refer to custom symbols in the app's asset catalog. React Navigation uses a system symbol when the name matches one, then falls back to the custom symbol.

The new [`PlatformIcon`](elements.md#platformicon) component from `@react-navigation/elements` can render an icon object directly. It renders an image, SF Symbol, or Material Symbol based on the icon object:

```js
<PlatformIcon
  icon={Platform.select({
    ios: { type: 'sfSymbol', name: 'person' },
    android: { type: 'materialSymbol', name: 'person' },
    default: { type: 'image', source: require('./person.png') },
  })}
  color="tomato"
  size={24}
/>
```

See [Icons](icons.md) for more details.

### Drawer gestures now preview the drawer on long press

On iOS and Android, pressing and holding within the swipe edge briefly peeks the drawer before it can be dragged open. This behavior follows the existing `swipeEnabled` and `swipeEdgeWidth` options.

See [`swipeEnabled`](drawer-navigator.md#swipeenabled) for more details.

### `react-native-tab-view` now supports a `renderAdapter` prop for custom adapters

By default, `react-native-tab-view` uses [`react-native-pager-view`](https://github.com/callstack/react-native-pager-view) for rendering pages on Android and iOS. However, it may not be suitable for all use cases.

So it now supports a `renderAdapter` prop to provide a custom adapter for rendering pages. For example, you can use `ScrollViewAdapter` to use a `ScrollView` for rendering pages:

```js
import React from 'react';
import { TabView, ScrollViewAdapter } from 'react-native-tab-view';

export default function TabViewExample() {
  const [index, setIndex] = React.useState(0);

  return (
    <TabView
      navigationState={{ index, routes }}
      renderScene={renderScene}
      onIndexChange={setIndex}
      renderAdapter={(props) => <ScrollViewAdapter {...props} />}
    />
  );
}
```

`react-native-tab-view` exports the following adapters:

- `DefaultAdapter` - uses `PagerViewAdapter` on Android and iOS, and `PanResponderAdapter` on other platforms
- `PagerViewAdapter` - uses [`react-native-pager-view`](https://github.com/callstack/react-native-pager-view)
- `PanResponderAdapter` - uses React Native's `PanResponder`
- `ScrollViewAdapter` - uses React Native's `ScrollView`

You can also create your own custom adapter by implementing the required interface. See the [`react-native-tab-view` docs](tab-view.md) for more information.

### `Button` from `@react-navigation/elements` now supports more options

The [`Button`](elements.md#button) component now supports loading and disabled states. The `loading` prop shows a loading indicator in place of the icon and disables interaction:

```js
<Button loading={isLoading} onPress={submit}>
  Submit
</Button>
```

When the button navigates to a screen, it automatically shows the loading indicator while the navigation transition is pending. You can pass `loading={false}` to disable the automatic loading indicator.

The `disabled` prop disables interaction and applies a disabled style to the button:

```js
<Button disabled={isDisabled} onPress={submit}>
  Submit
</Button>
```

It also accepts an `icon` prop to show an icon alongside the button label:

```js
<Button
  icon={Platform.select({
    ios: {
      type: 'sfSymbol',
      name: 'person',
    },
    android: {
      type: 'materialSymbol',
      name: 'person',
    },
  })}
>
  Go to Profile
</Button>
```

See [Icons](icons.md) for more details on icon objects.

In addition, `Button` now accepts a React element as its children, as long as it can be nested inside a `Text` component.

### New built-in themes base on Material Design are now available

The `@react-navigation/native` package now exports 2 new built-in themes based on Material Design:

- `MaterialLightTheme`
- `MaterialDarkTheme`

These themes use platform colors to provide dynamic colors that adapt to the user's wallpaper and theme preferences.

See [Themes](themes.md#built-in-themes) for more details.

### `UNSTABLE_LayoutRegionView` component for iOS layout regions

A new `UNSTABLE_LayoutRegionView` component has been added to handle layout regions on iOS, such as safe areas, margins, readable content areas, and bars, based on UIKit's [`UIView.LayoutRegion`](https://developer.apple.com/documentation/uikit/uiview/layoutregion).

```js
import { UNSTABLE_LayoutRegionView } from '@react-navigation/native';

function MyHeader() {
  return (
    <UNSTABLE_LayoutRegionView
      region="safeArea"
      cornerAdaptation="horizontal"
      edges={{ start: 'additive', end: 'additive' }}
      style={{ flexDirection: 'row', alignItems: 'center' }}
    >
      {/* rest of your content */}
    </UNSTABLE_LayoutRegionView>
  );
}
```

This also handles the traffic light buttons (close, minimize, maximize) overlap in iPadOS windowed mode.

Built-in components such as [`Header`](elements.md#header) from `@react-navigation/elements` and [`DrawerContentScrollView`](drawer-navigator.md#providing-a-custom-drawercontent) use it internally.

### Navigation container ref now supports `__unsafe_event__`

The navigation container ref now supports a `__unsafe_event__` event to listen for events emitted by navigators:

```js
const unsubscribe = navigationRef.addListener('__unsafe_event__', (e) => {
  console.log(e.data.type);
  console.log(e.data.data);
  console.log(e.data.target);
  console.log(e.data.defaultPrevented);
});
```

This event is only intended for debugging purposes and shouldn't be used for app logic.

This API has also been backported to React Navigation 7.

See [NavigationContainer docs](navigation-container.md#__unsafe_event__) for more details.

### `useLogger` devtools now shows more information

Previously, the `useLogger` devtools only showed navigation actions. It now shows the following additional information:

- Deep link received by React Navigation
- Events emitted by navigators (e.g. `tabPress`)

This should help with debugging issues with more complex use cases.

See [Devtools docs](devtools.md#uselogger) for more details.
