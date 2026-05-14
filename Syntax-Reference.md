# Summary

### Concrete Syntax

**Metavariables**

| Name | Meaning |
|------|---------|
| `var` | a variable name |
| `classname` | the name of a class |
| `methodname` | the name of a method |
| `str` | a string literal |
| `i` | an integer literal |

```
type ::= Int | Boolean | Void         (built-in types)
       | classname                     (class type, e.g. String, Object)

comma_exp ::= [ exp (`,` exp)* ]

primary_exp ::=
    var                                (variable)
  | str                                (string literal)
  | i                                  (integer literal)
  | `(` exp `)`                        (parenthesized expression)
  | `this`                             (current instance)
  | `true` | `false`                   (boolean literals)
  | `println` `(` exp `)`              (print to terminal)
  | `new` classname `(` comma_exp `)`  (object instantiation)

call_exp ::= primary_exp (`.` methodname `(` comma_exp `)`)*

mult_exp ::= call_exp ((`*` | `/`) call_exp)*

add_exp  ::= mult_exp ((`+` | `-`) mult_exp)*

exp ::= add_exp

vardec ::= type var

stmt ::=
    exp `;`                              (expression statement)
  | vardec `;`                           (variable declaration)
  | var `=` exp `;`                      (assignment)
  | `while` `(` exp `)` stmt            (while loop)
  | `break` `;`                          (break)
  | `return` [ exp ] `;`                (return, possibly void)
  | `if` `(` exp `)` stmt               (if)
  | `if` `(` exp `)` stmt `else` stmt   (if/else)
  | `{` stmt* `}`                        (block)

comma_vardec ::= [ vardec (`,` vardec)* ]

methoddef ::= `method` methodname `(` comma_vardec `)` type `{`
                stmt*
              `}`

constructor ::= `init` `(` comma_vardec `)` `{`
                  [ `super` `(` comma_exp `)` `;` ]
                  stmt*
                `}`

classdef ::= `class` classname [ `extends` classname ] `{`
               (vardec `;`)*
               constructor
               methoddef*
             `}`

program ::= classdef* stmt+            (stmt+ is the entry point)
```


# Syntax Reference

Complete syntax definition for pOOP Improved Syntax.

---

## Types

```
type ::= Int
       | Boolean
       | String
       | Void
       | ClassName        (any user-defined class)
```

---

## Programs

A program is zero or more class definitions followed by one or more top-level statements. **All class definitions must come before any statements.**

```
program ::= classdef* stmt+
```

---

## Class Definitions

```
classdef ::= class ClassName [extends ClassName] {
               (type var ;)*
               constructor
               methoddef*
             }
```

### Fields

Fields are declared at the top of the class body, before `init`. Each field has a type and a name.

```
field ::= type var ;
        | type var = exp ;    (with initializer)
```

### Constructor

Every class must have exactly one constructor named `init`. If the class extends another, `super(...)` can be called to invoke the parent constructor.

```
constructor ::= init ( params ) {
                  [super ( args ) ;]
                  stmt*
                }
```

### Methods

```
methoddef ::= method methodname ( params ) type {
                stmt*
              }
```

### Parameters

```
params ::= type var (, type var)*
         | (empty)
```

---

## Statements

```
stmt ::= type var ;                          variable declaration
       | type var = exp ;                    declaration with initializer
       | let var = exp ;                     untyped declaration
       | var = exp ;                         assignment
       | this.field = exp ;                  field assignment
       | exp.field = exp ;                   field assignment on object
       | return ;                            void return
       | return exp ;                        return with value
       | println ( exp ) ;                   print to console
       | if ( exp ) { stmt* }                if
       | if ( exp ) { stmt* } else { stmt* } if / else
       | while ( exp ) { stmt* }             while loop
       | break ;                             exit loop
       | { stmt* }                           block
       | exp ;                               expression statement
```

---

## Expressions

Expressions are listed from **lowest to highest precedence**.

### Equality
```
equalityExp ::= comparisonExp (== comparisonExp)*
```

### Comparison
```
comparisonExp ::= andExp (< andExp)*
```

### Logical AND
```
andExp ::= addExp (&& addExp)*
```

### Addition / Subtraction
```
addExp ::= multExp ((+ | -) multExp)*
```

### Multiplication / Division
```
multExp ::= callExp ((* | /) callExp)*
```

### Method Calls & Field Access
```
callExp ::= primaryExp (. methodname ( args )
                       | . fieldname       )*
```

### Primary Expressions
```
primaryExp ::= INTEGER                        integer literal
             | STRING                         string literal
             | true | false                   boolean literal
             | var                            variable
             | ( exp )                        parenthesized expression
             | this                           current instance
             | super ( args )                 parent constructor call
             | super . methodname ( args )    parent method call
             | new ClassName ( args )         object instantiation
```

### Arguments
```
args ::= exp (, exp)*
       | (empty)
```

---

## Operator Precedence

From highest to lowest:

| Level | Operators | Example |
|-------|-----------|---------|
| 1 (highest) | `.` method call, `.` field access | `obj.method()`, `obj.field` |
| 2 | `*` `/` | `2 * 3` |
| 3 | `+` `-` | `1 + 2` |
| 4 | `&&` | `a && b` |
| 5 | `<` | `x < 10` |
| 6 (lowest) | `==` | `a == b` |

---

## Reserved Words

```
class    extends   init      method    new
this     super     return    println   if
else     while     break     true      false
Int      Boolean   String    Void      let
```

---

## Literals

| Kind | Examples |
|------|---------|
| Integer | `0`, `42`, `100` |
| String | `"hello"`, `"world"` |
| Boolean | `true`, `false` |

Strings may not contain unescaped `"` characters. There are no escape sequences.

---

## Identifiers

Variable names, class names, and method names follow the same rule:

```
IDENTIFIER ::= [a-zA-Z_][a-zA-Z0-9_]*
```

Reserved words may not be used as identifiers.

---

## Full Grammar (copy-pasteable)

```
program       ::= classdef* stmt+

classdef      ::= class IDENTIFIER [extends IDENTIFIER] {
                    field* constructor methoddef*
                  }

field         ::= type IDENTIFIER ;
                | type IDENTIFIER = exp ;

constructor   ::= init ( params ) { [super ( args ) ;] stmt* }

methoddef     ::= method IDENTIFIER ( params ) type { stmt* }

params        ::= (type IDENTIFIER (, type IDENTIFIER)*)?

type          ::= Int | Boolean | String | Void | IDENTIFIER

stmt          ::= type IDENTIFIER ;
                | type IDENTIFIER = exp ;
                | let IDENTIFIER = exp ;
                | IDENTIFIER = exp ;
                | exp . IDENTIFIER = exp ;
                | return [exp] ;
                | println ( exp ) ;
                | if ( exp ) { stmt* } [else { stmt* }]
                | while ( exp ) { stmt* }
                | break ;
                | { stmt* }
                | exp ;

exp           ::= equalityExp
equalityExp   ::= comparisonExp (== comparisonExp)*
comparisonExp ::= andExp (< andExp)*
andExp        ::= addExp (&& addExp)*
addExp        ::= multExp ((+ | -) multExp)*
multExp       ::= callExp ((* | /) callExp)*
callExp       ::= primaryExp (. IDENTIFIER (( args ))? )*

primaryExp    ::= INTEGER
                | STRING
                | true | false
                | IDENTIFIER
                | ( exp )
                | this
                | super ( args )
                | super . IDENTIFIER ( args )
                | new IDENTIFIER ( args )

args          ::= (exp (, exp)*)?
```
