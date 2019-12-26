## Background

Optional Chaining (`?.`) and Nullish Coalescing (`??`) are highly-anticipated JavaScript features that reached [stage 3 in July 2019](https://github.com/tc39/proposals/commit/25f8d6a4db03bcdd2cfd49bf32e312ce80e1c80e) and [stage 4 in December 2019](https://github.com/tc39/proposals/commit/34c4f061bc4d1ca143621aaec78fa7f8585241a7). Since the features reached stage 3, TypeScript and other tools have started officially supporting the syntax. This document outlines a plan for transpiling the syntax within Sucrase.

Currently, Sucrase's behavior is to *pass through* optional chaining syntax, so that the underlying JS engine (and other tools) needs to support it. Here's which JS engines support it as of December 2019:
* **Chrome:** Chrome stable (79) supports the syntax behind a flag and Chrome beta (80) supports the syntax by default.
* **Other browsers:** No support yet except Safari, which doesn't seem to have fully shipped it. Details at the [Chrome status page](https://www.chromestatus.com/feature/5748330720133120).
* **Node:** Node 13 supports it behind the `--harmony-optional-chaining` and `--harmony-nullish` flags. The upcoming Node 14 (scheduled for release in April 2020) will likely be the first version to support it by default. Node 12 may support it behind a flag if https://github.com/nodejs/node/pull/30109 is merged.

Sucrase's primary use case is to transpile typical modern source code to JavaScript that can be run in a typical professional dev environment. For optional chaining, it looks like the limiting factor is Node: the feature will be officially available in April 2020, then hit LTS in October 2020, and dev environments may often lag behind that. Getting it working in Sucrase now means that we can start using it now without the awkward tradeoff between compile speed and nice syntax, rather than having to wait a year.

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