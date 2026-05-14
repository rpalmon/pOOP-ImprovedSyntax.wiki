# pOOP Improved Syntax
pOOP is a Java-like language that compiles to JavaScript. Built to better understand how object oriented programing languages work under the hood. Features like intuitive non-S-expression syntax and a full static type checker

### Quick start
```
npm install
npm run start           # runs examples/test.poop.txt
npm test                # runs all tests
npm run run-example     # executes the code of examples/test.poop.txt
```
### What it supports
* Types: `Int`, `Boolean`, `String`, `Void`, class types
* Operators: `+`, `-`, `/`, `&&`, `<`, `==`
* OOP: classes, single inheritance, constructors (`init`), methods, `this`, `super`
* Control flow: `if/else`, `while`, `break`, `return`
* Type safety: 
  * subtyping, 
  * void-as-value detection
  * uninitialized variable checks,
  * non-void return enforcement
* Built-in `println()`

### Restrictions
No memory reclamation (automatic or manual) and no optimization pass. Not intended for large programs