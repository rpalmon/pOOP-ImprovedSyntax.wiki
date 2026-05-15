# pOOP Improved Syntax
pOOP is a Java-like language that compiles to JavaScript. Built to better understand how object oriented programing languages work under the hood. Features like intuitive non-S-expression syntax and a full static type checker

## Why this language, and why this language design?
We chose this in part because it was one of the easier languages from the list. The design seemed familiar and manageable. Also because we wanted to better understand how object oriented languages actually worked under the hood. We believe this language can compile and typecheck small programs that use classes, inheritance, fields, methods, constructor, arithmetic, booleans, strings, loops, conditionals and printing. It is not meant for exceptionally large programs. 	

## Code snippets in your langauge highlighting features and edge cases, along with relevant explanations. 
[Code Snippets Section](https://github.com/rpalmon/pOOP-ImprovedSyntax/wiki/Language-Features#code-snippets)

## Known limitations
[Known Limitations Section](https://github.com/rpalmon/pOOP-ImprovedSyntax/wiki/Known-Limitations)

## Knowing what you know now, what would you do differently?

* Would you design anything differently?
  * The first thing we would want to change would be to stay true to the idea instead of deviating from it as we did, which resulted in more needless work for us. To make our tests more in line with the proposal, we had to revisit them. 
* Would you choose a different development tool (e.g., editor, build environment, communication method, etc.)?
  * We wouldn’t change the IDE (VS Code) or collaboration tool (GitHub) as both were perfect tools for this project. 
* Would you choose a different target language?
  * Also, we probably would not have selected a different target language because this one allowed us to all work together without worrying about someone not being able to comprehend the language's intended meaning. 
* Would you change anything about how you communicated within the group?
  * Since the majority of contact was done via Discord messages, holding a weekly meeting via voice chat or in class would undoubtedly be a difference in communication. 

## How do I compile your compiler?
The compiler is written in JavaScript, so there’s no step to compile the compiler Setup Requirements (Install dependencies) - Inside the VS Code terminal run: `npm install`

## How do I run your compiler?
To run the program: `npm run start`
To test the program (Run all tests): npm test

## Formal syntax definition.

[Concrete Syntax Section](https://github.com/rpalmon/pOOP-ImprovedSyntax/wiki/Syntax-Reference#concrete-syntax)

[The Google Doc the original info came from ](https://docs.google.com/document/d/1mCTrC5lyUyUXn7cdCyEWkzDRRYeBYGiWy4-C0m4ZfRs/edit?tab=t.0)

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