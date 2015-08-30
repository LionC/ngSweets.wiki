The `focus` directive is an attribute-directive that conditionally or unconditionally focusses the element it is attached to.

To focus an element as though as it is loaded just attach `focus`:
```html
<!-- This will be focussed on page load/when the element appears -->
<input focus type="text" length="35">
```
To conditionally focus and element, attach `focus` with an [angular-expression](https://docs.angularjs.org/guide/expression) as its value:
```html
<!-- Those will be focussed when the given focus expression becomes true -->
<input focus="someString.length > 5" type="text" length="35">
<input focus="someBooleanFunction()" type="text" length="35">
```