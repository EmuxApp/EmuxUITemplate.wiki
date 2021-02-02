# About this feature
This feature allows us to have multiple screens in one app, in one HTML page ─ in most cases, index.html. This ensures that the loading of app features is done all at once, and app usage is smooth.

# Adding screens
Simply add the following to the `<body>` tag in your HTML (replace `screenId` with your screen's ID):

```html
<main hidden id="screenId">
    <!-- Code goes here... -->
</main>
```

Don't forget to follow the relevant TODOs regarding adding screen buttons to the sidebar and navigation bar if you want your screen to be top-level instead of only being accessible from another screen.

# Reference

## `screens.switch`
Instantly switch to a screen of a given ID, with no animations/screen transitions.

### Parameters
* `to` (string, default = `"home"`): The ID of the screen to switch to

### Example
```js
screens.switch("calendar"); // Switch to the `calendar` screen
```

## `screens.moveBack`
Switch to a screen of a given ID from a previous screen, with a transition on mobile to signify back navigation.

### Parameters
* `from` (string): The ID of the screen that you're navigating from
* `to` (string, default = `"home"`): The ID of the screen to switch to

### Example
```js
screens.moveBack("calendar", "home"); // Go back from the `calendar` screen to the `home` screen
```

## `screens.moveForward`
Switch to a screen of a given ID from a previous screen, with a transition on mobile to signify forward navigation.

### Parameters
* `from` (string): The ID of the screen that you're navigating from
* `to` (string, default = `"home"`): The ID of the screen to switch to

### Example
```js
screens.moveForward("home", "calendar"); // Go forward from the `home` screen to the `calendar` screen
```