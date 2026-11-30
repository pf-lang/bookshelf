We're going to begin by writing some **calculators**, algorithms which take arithmetic expressions such as `3! + 4 * (5 + 6)` and evaluate them. We will need some vocabulary.

`3`, `4`, `5`, `6` and `50` are all **values** in our little calculator languages, the things that it's *about*, the data that it manipulates.

Things such as `!` and `+` and `*` are **operators**. Each of them takes in one or more values and produces a value. `3!` *means* `6`; `5 + 6` *means* `11`.

The number of values required for an operator to make sense is called its **arity**. So `+` has arity 2, but `!` has arity 1. The values operated on by an operator are called its **operands**.

`+`, `-`, `*`, and `/` are **infix operators**: they come between their operands. When we use `-` to negate a number, as in `-5`, then it's a **prefix operator**, standing before its operand. And something like `!` which comes after its operand is a **suffix operator**.

`(` and `)` are neither operators nor operands: they are **punctuation**.

An **expression** is something built up out of the operators and operands and punctuation and whitespace, e.g. `3! + 4 * (5 + 6)`.

We know, informally, what it is to **evaluate** an expression. We think of it as having a *meaning*, in this case the value `50`, and we want to find out its meaning from the original expression.

An expression is **well-formed** if it makes sense in the context of the method we use to evaluate it: for example `3! + 4 * (5 + 6)` makes sense if we try to evaluate it using the rules of PEMDAS we learned in middle school; `* 5 6 - !` doesn't.