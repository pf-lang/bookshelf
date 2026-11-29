## Introduction

So far, we haven't looked at evaluating expressions by rewriting them. Unlike everything else we've looked at so far, this is not usually a practical way of performing computation, but it *is* often a theoretically rewarding way of thinking about it.

As an introduction to it, let's think about how we might evaluate RPN arithmetic by rewriting. We won't actually implement this (we will implement something [much sillier](ROFL.md)) but we'll look at why it would work.

## Rewriting RPN

Instead of the stack machine we've been using to evaluate RPN arithmetic, consider the following strategy.

- Start with a well-formed RPN expression.
- Find anywhere in the expression where *n* numbers `N₁ ... Nₙ` are followed by an operator `O` of arity *n*, and replace `N₁ ... NₙO` with the number `X` you get by applying `O` to `N₁ ... Nₙ`.
- Repeat until the expression consists of a single number, which is your answer.

## Normalization and confluence

The things that we want to prove about this evaluation strategy are the sort of desirable properties that we usually want from a rewriting system.

- We want to show that it's **strongly normalizing**: that you can only apply the rewriting rules a finite number of times before there's nothing more to rewrite and you must stop. An expression reached this way is said to be *normalized*.
- We want to show that it's **confluent**: that making different choices about which rewriting rules to apply in which order doesn't really matter.

Formally, confluence is usually defined like this: if one sequence of rewrites can get you from `A` to `B`, and another from `A` to `C`, then there is also some `D` with a sequence of rewrites to get you from B to D, and another to get you from `C` to `D`. (One of these sequences may be empty, or indeed both in the case that `B` equals `C`.)

These properties combined mean that from the same starting expression you will always end up with the *same* normalized expression whatever sequence of rewrites you pick to get to one: for if you could end up at two different normalized expressions, then confluence implies that you can apply further rewriting rules to make them converge, in which case at least one of them wasn't, in fact, normalized.

## The proof

However, we want to show a little more than that in this particular case: we want to show that this method of evaluation gives the same result as the stack machine.

More formally, if `S(E)` is what we get by applying the stack machine to a well-formed expression `E`, and `R(E)` is what we get by rewriting it until we reach a normal form, then we want to show that `R(E)` is well-defined and equal to `S(E)` for any `E`.

This is clearly true in the base case. The minimal well-formed expression is a single number `M`: in the case of `S(M)` we push `M` onto the stack and declare it our answer; in the case of `R(M)` we note that no rewriting rules can be applied to `M` and declare it our answer.

Now suppose for an arbitrary well-formed `E` which isn't a single number, the desired result is true for every expression shorter than `E`, and proceed by induction.

`E` must contain at least one sequence that we can rewrite, because if it isn't a single number, it must contain at least one operator to be well-formed, and one of these operators must be the first in the expression, and the first operator in the expression must be preceeded by at least as many number as its arity, or the expression would not be well-formed, since it would underflow on evaluating the first operator.

So pick any such rewritable sequence in `E`, so that we can represent it as `HN₁ ... NₙOT`, where `H` and `T` are the (possibly empty) head and tail of the expression.

Applying the appropriate rewriting rule, we get `HXT`. Now `S(HXT)` must equal `S(HN₁ ... NₙOT)`. For consider running the two stack machines side by side. Obviously they will be in the same state after evaluating `H`. Then evaluating `X` will change the first one by pushing X onto the stack, whereas evaluating `N₁ ... NₙO` will change the state of the second one by pushing `N₁ ... Nₙ` onto the stack, popping them off, and pushing `X` on, leaving it in just the same state as the first stack machine. Then evaluating `T` will have the same effect on both of them.

It follows from this that `HXT` is a well-formed expression. It is shorter than the original expression `E` since we have removed one operator and at least one number, and replaced them with one number. So by the inductive hypothesis `R(HXT)` is well-defined and equals `S(HXT)` which equals `S(HN₁ ... NₙOT)` as we've just seen. This is true however we chose to factor `E` into `HN₁ ... NₙOT`, and so `R(E)` is well-defined and equal to `S(E)`. This completes the proof.