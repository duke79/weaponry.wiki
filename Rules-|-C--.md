* `void main()` is `not standard` even if allowed by some compilers. 
[1](https://www.geeksforgeeks.org/fine-write-void-main-cc/)
* `C89` and `ARM C++` might allow to leave `type` out of `function declaration`, `ISO C++` and `C99` don't.
* Flowing off the end of a `non-void function` is undefined behavior, i.e. such function `must return a value`.
* **Primitive data types**
[1](https://www.geeksforgeeks.org/c-data-types/)
  * `int` 4 bytes
  * `char` 1 byte
  * `bool` 1 byte
  * `float` 4 bytes
  * `double` 8 bytes
  * `void` zero
[1](https://www.quora.com/Does-the-keyword-void-in-C-language-have-memory)
  * `w_char` 2 or 4 bytes
* **Data Type modifiers**
  * `signed`
  * `unsigned`
  * `short`
  * `long`