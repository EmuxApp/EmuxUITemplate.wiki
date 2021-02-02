# About this feature
This feature contains some standard functions which are generally quite useful for web development.

# Reference

## `core.getURLParameter`
Gets the value of a specific URL parameter.

### Parameters
* `parameter` (string): The parameter to get the value of

### Example
If the URL is `index.html?param=value`:

```javascript
console.log(core.getURLParameter("param")); // Logs "value"
```

## `core.generateKey`
Randomly generates a unique string with a specified length and digits.

### Parameters
* `length` (integer, default = `16`): The length of the string to generate
* `digits` (string, default = `"ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789-_"`): the digits to use in the randomly-generated string

### Example
```javascript
console.log(core.generateKey()); // Logs something like "OfbK-fP7Oy9K9Lsc"
console.log(core.generateKey(10, "0123456789")); // Logs something like "0501833516"
```