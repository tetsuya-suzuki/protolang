# Proto Language Extension Specification

[Japanese](0_extension_spec.md)

## Notation for Abstract Syntax Trees

- *E*, *E1*, ..., *En* are AST subtrees of type `Expression`.
- *B*, *B1*, ..., *Bn* are AST subtrees of type `Block`.
- *a* and *b* are integer values, and the AST nodes representing them are written as `Number(a)` and `Number(b)`, respectively.

## Adding the Modulo Operation

- Lexical analysis
  - Recognize the string `%` as the constant `TokenKind.PERCENT`.
- Grammar

  Before

  ```bnf
  Term ::= Unary ( ("*" | "/") Unary )*
  ```

  After

  ```bnf
  Term ::= Unary ( ("*" | "/" | "%") Unary )*
  ```

- Semantic analysis of the AST node `BinaryOp(op=PERCENT, left=E1, right=E2)`
  - If *E1* is of integer type and *E2* is of integer type, the expression is of integer type.
  - Otherwise, report a type error.

- Virtual machine instruction to add
  - `IMOD`
    1. Let *b* be the integer value popped from the stack.
    2. Let *a* be the integer value popped from the stack.
    3. Push the integer value *a* % *b* onto the stack.

- Target code for the AST node `BinaryOp(op=PERCENT, left=E1, right=E2)`

```text
   Code for E1
   Code for E2
   IMOD
```

## Adding the do-while Statement

- Lexical analysis
  - Recognize the string `do` as the constant `TokenKind.DO`.
- Grammar

  Before

  ```bnf
  Statement ::= Block
            | IfStatement
            | WhileStatement
            | ReturnStatement
            | ExpressionStatement
  ```

  After

  ```bnf
  Statement ::= Block
            | IfStatement
            | WhileStatement
            | DoWhileStatement
            | ReturnStatement
            | ExpressionStatement

  DoWhileStatement ::= "do" Block "while" "(" Expression ")" ";"
  ```

- Semantic analysis of the AST node `DoWhileStatement(body=B, condition=E)`
  - Perform semantic analysis on *B*.
  - Perform semantic analysis on *E*.
  - If *E* is not of integer type, report a type error.

- Target code for the AST node `DoWhileStatement(body=B, condition=E)`

  ```text
  L1:
      Code for B
      Code for E
      JPZ L2
      JMP L1
  L2:
  ```

## Adding the repeat-until Statement

- Lexical analysis
  - Recognize the string `repeat` as the constant `TokenKind.REPEAT`.
  - Recognize the string `until` as the constant `TokenKind.UNTIL`.
- Grammar

  Before

  ```bnf
  Statement ::= Block
            | IfStatement
            | WhileStatement
            | ReturnStatement
            | ExpressionStatement
  ```

  After

  ```bnf
  Statement ::= Block
            | IfStatement
            | WhileStatement
            | RepeatUntilStatement
            | ReturnStatement
            | ExpressionStatement

  RepeatUntilStatement ::= "repeat" Block "until" "(" Expression ")" ";"
  ```

- Semantic analysis of the AST node `RepeatUntilStatement(body=B, condition=E)`
  - Perform semantic analysis on *B*.
  - Perform semantic analysis on *E*.
  - If *E* is not of integer type, report a type error.

- Target code for the AST node `RepeatUntilStatement(body=B, condition=E)`

  ```text
  L1:
      Code for B
      Code for E
      JPZ L1
  ```

## Omitting `else`

- Grammar

  Before

  ```bnf
  IfStatement ::= "if" "(" Expression ")" Block "else" (Block | IfStatement)
  ```

  After

  ```bnf
  IfStatement ::= "if" "(" Expression ")" Block ("else" (Block | IfStatement))?
  ```

- Semantic analysis of the AST node `IfStatement(condition=E, then_stmt=B1, else_stmt=B2)`
  - Perform semantic analysis on *E*.
  - If *E* is not of integer type, report a type error.
  - Perform semantic analysis on *B1*.
  - If *B2* is not `None`, perform semantic analysis on *B2*.

- Target code for the AST node `IfStatement(condition=E, then_stmt=B1, else_stmt=None)`

  ```text
      Code for E
      JPZ L1
      Code for B1
  L1:
  ```

- Target code for the AST node `IfStatement(condition=E, then_stmt=B1, else_stmt=B2)`. Here, *B2* is not `None`. *B2* may be an `IfStatement` rather than a `Block`, but it is denoted as *B2* for convenience.

  ```text
      Code for E
      JPZ L1
      Code for B1
      JMP L2
  L1:
      Code for B2
  L2:
  ```

## Logical Operators

- Lexical elements to add
  - Recognize the string `&&` as the constant `TokenKind.LAND`.
  - Recognize the string `||` as the constant `TokenKind.LOR`.
  - Recognize the string `!` as the constant `TokenKind.LNOT`.

- Grammar

  Before

  ```bnf
  Assignment ::= Equality ( "=" Assignment )?

  Unary ::= "-" Unary
          | Primary
  ```

  After

  ```bnf
  Assignment ::= LogicalOr ( "=" Assignment )?
  LogicalOr ::= LogicalAnd ( "||" LogicalAnd )*
  LogicalAnd ::= Equality ( "&&" Equality )*

  Unary ::= ( "-" | "!" ) Unary
          | Primary
  ```

- Semantic analysis of the AST node `UnaryOp(op=LNOT, expr=E)`
  - If *E* is of integer type, the expression is of integer type.
  - Otherwise, report a type error.

- Virtual machine instruction to add
  - `INOT`
    1. Let *a* be the integer value popped from the stack.
    2. If *a* is 0, push 1 onto the stack. If *a* is nonzero, push 0 onto the stack.

- Target code for the AST node `UnaryOp(op=LNOT, expr=E)`

  ```text
      Code for E
      INOT
  ```

- Semantic analysis of the AST node `LogicalAnd([E1, ..., En])`
  - If *E1*, ..., *En* are all of integer type, the entire expression is of integer type.
  - Otherwise, report a type error.

- Target code for the AST node `LogicalAnd([E1, ..., En])`

  ```text
      Code for E1
      JPZ Lfalse
      Code for E2
      JPZ Lfalse
      ...
      Code for En
      JPZ Lfalse
      IPUSH 1
      JMP Lend
  Lfalse:
      IPUSH 0
  Lend:
  ```

- Semantic analysis of the AST node `LogicalOr([E1, ..., En])`
  - If *E1*, ..., *En* are all of integer type, the entire expression is of integer type.
  - Otherwise, report a type error.

- Target code for the AST node `LogicalOr([E1, ..., En])`

  ```text
      Code for E1
      JPZ L1
      JMP Ltrue
  L1:
      Code for E2
      JPZ L2
      JMP Ltrue
  L2:
      ...
  Ln-1:
      Code for En
      JPZ Ln
      JMP Ltrue
  Ln:
      IPUSH 0
      JMP Lend
  Ltrue:
      IPUSH 1
  Lend:
  ```

## Optimization

- Notation and meaning of AST transformation rules
  - "AST subtree -> AST subtree" means that the AST subtree on the left-hand side is replaced with the AST subtree on the right-hand side.

- AST transformation rules for algebraic simplification
  - Binary operators
    - `BinaryOp(op=PLUS, left=Number(0), right=E)` -> `E`
    - `BinaryOp(op=PLUS, left=E, right=Number(0))` -> `E`
    - `BinaryOp(op=MINUS, left=Number(0), right=E)` -> `UnaryOp(op=MINUS, expr=E)`
    - `BinaryOp(op=MINUS, left=E, right=Number(0))` -> `E`
    - `BinaryOp(op=STAR, left=Number(1), right=E)` -> `E`
    - `BinaryOp(op=STAR, left=E, right=Number(1))` -> `E`
    - `BinaryOp(op=SLASH, left=E, right=Number(1))` -> `E`
  - Logical operators
    - `LogicalOr([E1, ..., Number(0), ..., En])` -> `LogicalOr([E1, ..., En])`
      - Remove `Number(0)`.
    - `LogicalOr([])` -> `Number(0)`
    - `LogicalAnd([E1, ..., Number(a), ..., En])` → `LogicalAnd([E1, ..., En])`    (*a* ≠ 0)
      - If *a* ≠ 0, remove `Number(a)`.
    - `LogicalAnd([])` -> `Number(1)`

- AST transformation rules for constant folding

  - `BinaryOp(op=PLUS, left=Number(a), right=Number(b))` -> `Number(a + b)`
  - `BinaryOp(op=MINUS, left=Number(a), right=Number(b))` -> `Number(a - b)`
  - `BinaryOp(op=STAR, left=Number(a), right=Number(b))` -> `Number(a * b)`
  - `BinaryOp(op=SLASH, left=Number(a), right=Number(b))` -> `Number(a // b)`    (*b* ≠ 0)
  - `BinaryOp(op=PERCENT, left=Number(a), right=Number(b))` -> `Number(a % b)`    (*b* ≠ 0)
  - `UnaryOp(op=MINUS, expr=Number(a))` -> `Number(-a)`
  - `UnaryOp(op=LNOT, expr=Number(0))` -> `Number(1)`
  - `UnaryOp(op=LNOT, expr=Number(a))` -> `Number(0)`    (*a* ≠ 0)

- AST transformation rules for simplification using short-circuit evaluation

  - `LogicalOr([E1, ..., Number(a), ..., En])` -> `LogicalOr([E1, ..., Number(a)])`    (*a* ≠ 0)
    - If *a* ≠ 0, remove the operands after `Number(a)`.
  - `LogicalAnd([E1, ..., Number(0), ..., En])` -> `LogicalAnd([E1, ..., Number(0)])`
    - Remove the operands after `Number(0)`.

- AST transformation rule for tail-recursion optimization

  - `ReturnStatement( Call(func_name=f, args=[E1, E2, ..., En]) )` -> `TailRecursiveCallStatement(args=[E1, E2, ..., En])` (`f` is the function currently being transformed)
    - `TailRecursiveCallStatement` is an internal node that does not exist in Proto and appears only in the optimized AST.

- Code generation for tail-recursion optimization

  Generate the following code for the AST subtree `TailRecursiveCallStatement(args=[E1, E2, ..., En])` in function `f`.
  Here, `func_start` is a label that refers to the instruction immediately after the `ALLOC` instruction that allocates space for the local variables of function `f`.

  ```text
             ALLOC m       ; allocate space for local variables
  func_start:
             ....
             POP           ; discard the result of the preceding expression statement
             Code for En
             ....
             Code for E2
             Code for E1
             STOREA 0
             STOREA 1
             ....
             STOREA n-1
             JMP func_start
  ```
