# About this feature
Emux UI supports dialogs which match the style of other UI elements. Dialogs can be created using `dialog.open`, and can be closed using `dialog.close`.

`window.alert`/`alert` is also mapped to `dialog.open`, but has the parameters `text` and `title` (which is defaulted as `"Information"`).

# Reference

## `dialog.open`
Create and open a new dialog.

### Parameters
* `title` (string): The title to show on the dialog
* `content` (string): The HTML contents of the dialog to show
* `buttons` (array = `[{text: "Close", onclick: "dialog.close();", type: "blue"}]`): The buttons to show on the dialog
* `allowEscape` (boolean = `true`): Whether the user is allowed to close the dialog by clicking off of it

### Example
```javascript
dialog.open("Welcome dialog", `
    <p>Hello, world!</p>
`);

dialog.open("Copy this file?", `Would you like to copy this file?`, [
    {text: "Yes", onclick: "copyFile();", type: "blue"},
    {text: "No", onclick: "dialog.close();"}
]);
```

## `dialog.close`
Close the currently-open dialog, or do nothing if no dialog is open.

### Example
```javascript
dialog.close();
```