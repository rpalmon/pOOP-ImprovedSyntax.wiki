# pOOP Improved Syntax
pOOP is a Java-like language that compiles to JavaScript. Built to better understand how object oriented programing languages work under the hood. Features like intuitive non-S-expression syntax and a full static type checker

# Why this language, and why this language design?
We chose this in part because it was one of the easier languages from the list. The design seemed familiar and manageable. Also because we wanted to better understand how object oriented languages actually worked under the hood. We believe this language can compile and typecheck small programs that use classes, inheritance, fields, methods, constructor, arithmetic, booleans, strings, loops, conditionals and printing. It is not meant for exceptionally large programs. 	
___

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