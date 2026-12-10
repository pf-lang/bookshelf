## The purpose of this book

This book demonstrates some key ideas in the theory, interpretation, and compilation of programming languages.

The various algorithms will be implemented in the Pipefish programming language, for reasons we will discuss [on the next page](Pipefish.md), and you will be able to run and/or modify the code in your browser.

## The readers of this book

It is supposed that the readers of this book will have programmed in at least one programming language, and that they therefore know what a programming language is and what it does. There are no other pre-requisites.

## The contents of this book

This book is a work in progress: chapters will be added showing how to implement a small Forth, a Lisp, a BASIC, a Z80 emulator, and a compiler targeting the emulator. (All of these have in fact already been implemented, but in earlier versions of Pipefish, and so are suffering from various forms of bitrot.)

In the meantime, besides some introductory material, we have a section on "Implementing a calculator six ways", where we show how to implement RPN and PEMDAS-style calculators, and introduce in toy form nearly everything one does while writing a compiler.

"ROFL" is an implementation of a small but working language in which you can write e.g. a factorial or Fibonacci function, which executes by rewriting its input until it turns into the correct output. Because we are a little bit silly, we are going to do this by having regexes rewriting strings, hence the name: **R**egex **O**riented **F**unctional **L**anguage.