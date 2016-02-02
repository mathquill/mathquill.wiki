_This is a DRAFT until v0.10.0 [ships](https://github.com/mathquill/mathquill/milestones/v0.10.0)._
***

_If you use the `.mathquill(...)` jQuery plugin from the `dev` branch before [Feb 2014][], see the [[v0.9.x → v0.10.0 Migration Guide]]._

[Feb 2014]: https://github.com/mathquill/mathquill/pull/238

Summary: should be **one small change** for you. Pains were taken to preserve bug-for-bug compatibility with the `dev` branch, with a few exceptions.

The one important API change from the `dev` branch to v0.10.0 is "interface versioning" ([#459][], [#495][]) so that the MathQuill API can maintain strict backwards compatibility while discouraging legacy/deprecated usage, without impairing usability of the API.
[#459]: https://github.com/mathquill/mathquill/pull/459
[#495]: https://github.com/mathquill/mathquill/pull/495

This should be an unobtrusive change for you. It just means that rather than:

```js
var newMathField = MathQuill.MathField($('#new-math-field')[0]);
var existingMathField = MathQuill($('#existing-math-field')[0]);
```
You are instead encouraged to do:
```js
var MQ = MathQuill.getInterface(1);
var newMathField = MQ.MathField($('#new-math-field')[0]);
var existingMathField = MQ($('#existing-math-field')[0]);
```
(Obviously, you can avoid even the rename by doing `MathQuill = MathQuill.getInterface(1);`.)

Once you've done so, you should find interface version 1 strictly backwards-compatible with the `dev` branch with 2 exceptions (noted below). Interface version 1 will be supported on all v0.10.x releases; the v1.0.0 release onwards will drop it, but hopefully you'll have already upgraded to take advantage of new features by then.

###### API objects not unique

One quirk is that there is no longer a unique API object for each actual, "physical" math field, but they do now have a unique `.id`:
```js
var existingMathField2 = MQ($('#existing-math-field')[0]);
existingMathField === existingMathField2 // => false
existingMathField.id === existingMathField2.id // => true
```
As a bonus, they're primitive values, so they can be hashmap keys:
```js
var setOfMathFields = {};
setOfMathFields[mathField.id] = mathField;
MQ(mathFieldSpan).id in setOfMathFields // => true
staticMath.id in setOfMathFields // => false
```

###### "Global Behavior Options"

If you use the `dev` branch from between Feb and Oct 2014 and call any of the 4 "Global Behavior Options" functions (`MathQuill.disableCharsWithoutOperand()`, `MathQuill.addCharsThatBreakOutOfSupSub()`, `MathQuill.addAutoCommands()`, or `MathQuill.overrideAutoUnitalicized()`), they have since been [reorganized](https://github.com/mathquill/mathquill/pull/336) into [configuration options](https://github.com/mathquill/mathquill/tree/dev#configuration-options).