_If you use the `dev` branch from before [Feb 2014][], see the [[v0.9.x → v0.10.0 Migration Guide]]._

Since [Feb 2014][], the `dev` branch has featured a `MathQuill` global function much like the `jQuery` global function, which returns bona fide API objects with bona fide API methods. In v0.10.0, the most important API change from the `dev` branch is "interface versioning" ([#459][], [#495][]) so that the MathQuill API can maintain strict backwards compatibility while discouraging legacy/deprecated usage, without impairing usability of the API.

[Feb 2014]: https://github.com/mathquill/mathquill/pull/238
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

Interface version 1 should be bug-compatible with the `dev` branch; improvements are being made starting with interface version 2. Both will be supported on all v0.10.x releases; the v1.0.0 release onwards is expected to drop interface version 1, possibly more.