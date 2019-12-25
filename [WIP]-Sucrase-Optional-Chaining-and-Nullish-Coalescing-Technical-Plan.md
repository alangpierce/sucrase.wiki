

## Nullish Coalescing

Current plan:
```js
a() ?? b()
```

becomes
```js
function __nullishCoalesce(lhs, rhsFn) {
  if (lhs != null) {
    return lhs;
  } else {
    return rhsFn();
  }
}

__nullishCoalesce(a(), () => b())
```

Babel output:
```js
var _a;

(_a = a()) !== null && _a !== void 0 ? _a : b();
```

TypeScript output:
```js
"use strict";
var _a;
_a = a(), (_a !== null && _a !== void 0 ? _a : b());
```

## Optional Chaining

Current plan:

```js
a()?.b()?.()?.[c()]
```

becomes
```js
function __optionalChain(lhs, rhsFn) {
  if (lhs != null) {
    return rhsFn(lhs);
  } else {
    return undefined;
  }
}

__optionalChain(a(), (_r1) => __optionalChain(_r1.b(), (_r2) => __optionalChain(_r2(), (_r3) => _r3[c()])))
```

Babel output:
```js
var _a, _a$b, _a$b2;

(_a = a()) === null || _a === void 0 ? void 0 : (_a$b = _a.b()) === null || _a$b === void 0 ? void 0 : (_a$b2 = _a$b()) === null || _a$b2 === void 0 ? void 0 : _a$b2[c()];
```

TypeScript output:
```js
"use strict";
var _a, _b, _c;
(_c = (_b = (_a = a()) === null || _a === void 0 ? void 0 : _a.b()) === null || _b === void 0 ? void 0 : _b()) === null || _c === void 0 ? void 0 : _c[c()];

```

## Test Plan

A worry is that there isn't much code in the wild using these new syntax features, so it's hard to get confidence that it's working correctly. Before releasing, the plan is to get tests working in a number of scenarios:

* The Babel project already uses the syntax, so I'll update it to latest and make sure everything works there.
* As always, there will be regular tests with the input and output code.
* There will also be some behavioral tests (`assertResult` and related functions in the test helpers).
  * Since the syntax is available behind a flag in Node 13, I'm hoping that all behavioral tests can be validated with the V8 behavior as well.
* The [test262](https://github.com/tc39/test262) suite has a number of tests that I could make use of.