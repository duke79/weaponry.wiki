*Faltu ka gyan | WIP*

# JS

> [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

## [Just In Time compilation](https://en.wikipedia.org/wiki/Just-in-time_compilation)
> Deep dive -> [**Execution**](https://en.wikipedia.org/wiki/Execution_(computing))

AOT & Interpretation

dynamic compilation
* **adaptive optimization**
* **dynamic recompilation**
* **microarchitecture-specific speedups**

```
thus, in theory, JIT compilation can yield faster execution than static compilation.
```

* Interpretation and JIT compilation are particularly suited for **dynamic programming languages**
* as the runtime system can handle **late-bound data types** and enforce security guarantees

```
In a bytecode-compiled system, source code is translated to an intermediate representation known as bytecode. Bytecode is not the machine code for any particular computer, and may be portable among computer architectures. The bytecode may then be interpreted by, or run on a virtual machine. The JIT compiler reads the bytecodes in many sections (or in full, rarely) and compiles them dynamically into machine code so the program can run faster. This can be done per-file, per-function or even on any arbitrary code fragment; the code can be compiled when it is about to be executed (hence the name "just-in-time"), and then cached and reused later without needing to be recompiled.
```
* **bytecode**

## [First class functions](https://developer.mozilla.org/en-US/docs/Glossary/First-class_Function)
```
A programming language is said to have First-class functions when functions in that language are treated like any other variable. For example, in such a language, a function can be passed as an argument to other functions, can be returned by another function and can be assigned as a value to a variable.
```

meh!
```
function sayHello() {
   return function() {
      console.log("Hello!");
   }
}
sayHello()();
```

##  prototype-based
## multi-paradigm
## single-threaded
## dynamic language
## supporting object-oriented
## imperative
## declarative (e.g. functional programming) styles
## cross platform
## polyfill
## ECMAScript
```
The standard for JavaScript is ECMAScript. As of 2012, all modern browsers fully support ECMAScript 5.1. Older browsers support at least ECMAScript 3. On June 17, 2015, ECMA International published the sixth major version of ECMAScript, which is officially called ECMAScript 2015, and was initially referred to as ECMAScript 6 or ES6. Since then, ECMAScript standards are on yearly release cycles.
```

# dabalyan
## ES6
## Event Loop
## Inheritance, prototype, class

## Remember
* `function()` is an object
* "a" + "b" === "ab"