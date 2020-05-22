*Faltu ka gyan | WIP*

# JS

[Ref](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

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