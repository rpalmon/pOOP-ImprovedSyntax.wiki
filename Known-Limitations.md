# Summary

Since this can mainly handle small object-oriented programs, it is quite limited. The biggest limitation being that the language only supports a small set of types and expressions: Int, Boolean, String, Void and class types. It does not support arrays, lists, maps, floats, generics, interfaces, exceptions, lambdas, modules, or user-defined operators. Data-intensive programs become difficult or impossible as a result. Additionally, memory management is not included in the language design; the proposal clearly states that as the language is intended to be a learning compiler rather than an effective runtime system, there is no means to recover allocated memory and no optimization pass. Even simple tasks like storing a group of objects or iterating over a list would be challenging due to the language's lack of for loops, functions outside of classes, recursion-specific support, and collections. Lastly, because the language compiles to JavaScript, some behavior depends on JavaScript rather than a custom runtime, which makes implementation easier but also means the language inherits some limitations from the translation approach.

- `bguti1121`

# Known Limitations

pOOP is intentionally scoped to small object-oriented programs. This page documents what the language cannot do and why.

---

## Type System

pOOP supports only a fixed set of types: `Int`, `Boolean`, `String`, `Void`, and user-defined class types. There is no way to define new primitive types or extend the type system.

**Not supported:**
- Arrays, lists, maps, or any collection type
- Floats or other numeric types
- Generics or type parameters
- Union or intersection types
- Interfaces or abstract classes
- Null safety — uninitialized class variables silently become JavaScript `undefined` at runtime with no compile-time error

---

## Operators

Only a small set of operators are available.

| Supported | Not Supported |
|-----------|---------------|
| `+` `-` `*` `/` | Unary `-` (negation) |
| `&&` | `\|\|` (logical OR) |
| `<` `==` | `>` `>=` `<=` `!=` |

**Workaround for `\|\|`:** Use nested `if`/`else` instead:

```js
// No: if (a || b)
if (a) {
  // ...
} else {
  if (b) {
    // ...
  }
}
```

**Workaround for `!`:** Use an `if`/`else` to invert logic manually.

---

## Control Flow

- No `for` loops — use `while` with a manual counter
- No `do`/`while`
- No `switch`/`case`
- Non-void methods must end with a `return` as the **literal last statement** in the method body. Returning through `if`/`else` branches alone is not accepted by the type checker, even if all branches return:

```js
// This fails the type checker even though both branches return
method getValue() Int {
  if (condition) { return 1; } else { return 2; }
}

// Workaround: assign and return at the end
method getValue() Int {
  Int result;
  if (condition) { result = 1; } else { result = 2; }
  return result;
}
```

---

## Classes

- No method overloading — a class cannot have two methods with the same name
- No nested or anonymous classes — all classes must be defined at the top level of the file
- No interfaces or abstract methods
- All class definitions must appear **before** any top-level statements in the file
- Fields cannot be accessed or set outside of class methods and constructors except through method calls

---

## Strings

Strings can be stored and printed but nothing else:

- No concatenation
- No length, slicing, or indexing
- No comparison beyond `==` with another `String`

---

## Functions

- No standalone functions — all logic must live inside a class method
- No lambdas or first-class functions
- No closures

---

## Memory & Runtime

There is no way to reclaim allocated memory, either automatically (garbage collection beyond what JavaScript provides) or manually. There is also no optimization pass. The language is a learning compiler, not a production runtime.

Because pOOP compiles to JavaScript, some runtime behavior is inherited from JavaScript rather than controlled by pOOP itself. For example, integer overflow, `undefined` from uninitialized variables, and prototype chain behavior all come from the JavaScript runtime.

---

## Other

- `let` declarations bypass the type system entirely — prefer explicit typed declarations like `Int x;`
- No modules or imports — all code must be in a single file
- No exceptions or error handling
- No user-defined operators
