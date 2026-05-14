# Code Snippets

## [typechecker.js](https://github.com/rpalmon/pOOP-ImprovedSyntax/blob/main/src/typechecker.js)

### The only primitive types are Int, Boolean, String, and Void. There are no floats, arrays, or null literals. 
`lines 18-21`
```js
const INT    = "Int";
const BOOL   = "Boolean";
const STRING = "String";
const VOID   = "Void";
```
___
### The only operators are +, -, *, /, &&, <, ==. No OR (||) operator. 
`lines 325-354`
```js
// op ::= `+` | `-` | `*` | `/` | `&&`
  typecheckBinaryExp(exp, env, currentClass) {
    const leftType  = this.typecheckExp(exp.left,  env, currentClass);
    const rightType = this.typecheckExp(exp.right, env, currentClass);

    switch (exp.op) {
      case "+": case "-": case "*": case "/":
        if (leftType  !== INT) throw new TypeErrorException(`Operator '${exp.op}' requires Int on left, got '${leftType}'`);
        if (rightType !== INT) throw new TypeErrorException(`Operator '${exp.op}' requires Int on right, got '${rightType}'`);
        return INT;

      case "&&":
        if (leftType  !== BOOL) throw new TypeErrorException(`Operator '&&' requires Boolean on left, got '${leftType}'`);
        if (rightType !== BOOL) throw new TypeErrorException(`Operator '&&' requires Boolean on right, got '${rightType}'`);
        return BOOL;

      case "<":
        if (leftType !== INT) throw new TypeErrorException(`Operator '<' requires Int on left, got '${leftType}'`);
        if (rightType !== INT) throw new TypeErrorException(`Operator '<' requires Int on right, got '${rightType}'`);
        return BOOL;

      case "==":
        if (!this.isSubtype(leftType, rightType) && !this.isSubtype(rightType, leftType)) {
          throw new TypeErrorException(`Operator '==' requires compatible types, got '${leftType}' and '${rightType}'`);
        }
        return BOOL;

      default:
        throw new TypeErrorException(`Unknown operator: '${exp.op}'`);
    }
  }
```
___
### Return-path check is syntactic only. Non-Void methods must end with a return statement and **must ** return a value of the correct type.
`lines 185-193`
```js
 //non-void methods must end with a return
      if (method.returnType !== VOID) {
        const stmts = method.body.stmts;
        if(stmts.length === 0 || !(stmts[stmts.length-1] instanceof ReturnStmt)) {
          throw new TypeErrorException(
            `Method '${cls.name}.${method.name}' has non-void return type but does not end with a return statement`
          );
        }
      }
```
___
### Override checking - The checkOverrides method shows the three checks: return type match, param count match, and per-param type match.
`lines 459-489`
```js
  // makes sure subclass methods match the signatures of superclass methods they override
  checkOverrides() {
    for (const [className, entry] of this.classTable) {
      if (entry.superclass === null) continue;

      let parentName = entry.superclass;
      while (parentName !== null) {
        const parentEntry = this.classTable.get(parentName);

        for (const [methodName, childSig] of entry.methods) {
          if (parentEntry.methods.has(methodName)) {
            const parentSig = parentEntry.methods.get(methodName);

            if (childSig.returnType !== parentSig.returnType) {
              throw new TypeErrorException(`Overridden method '${className}.${methodName}' return type mismatch`);
            }

            if (childSig.paramTypes.length !== parentSig.paramTypes.length) {
              throw new TypeErrorException(`Overridden method '${className}.${methodName}' parameter count mismatch`);
            }
            for (let i = 0; i < childSig.paramTypes.length; i++) {
              if (childSig.paramTypes[i] !== parentSig.paramTypes[i]) {
                throw new TypeErrorException(`Overridden method '${className}.${methodName}' parameter type mismatch at arg ${i + 1}`);
              }
            }
          }
        }
        parentName = parentEntry.superclass;
      }
    }
  }
```





# Edge Cases