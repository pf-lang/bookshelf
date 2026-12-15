## The purpose of this book

This book demonstrates some key ideas in the theory, interpretation, and compilation of programming languages.

The various algorithms will be implemented in the Pipefish programming language, for reasons we will discuss [on the next page](Pipefish.md), and you will be able to run and/or modify the code in your browser.

## The readers of this book

It is supposed that the readers of this book will have programmed in at least one programming language, and that they therefore know what a programming language is and what it does. There are no other pre-requisites.

## Why you should read this book

Very few of the people reading this will go on to write a full-scale programming language. The rest of you are probably reading this out of curiosity about the tools you use to write code and how they actually work. That is certainly a good reason, but there is another: the techniques of language development can be used over and over to solve practical problems, once you are aware of them. This is because there is no hard line between writing a language and writing code to work with a custom textual data format. As soon as you do that, you are in fact lexing and parsing and interpreting, on however small a scale.

For example, you are reading this book courtesy of an algorithm which parses GitHub-flavored markdown into an "abstract syntax tree" using techniques just like those I would use on a full-scale language, and then renders it into HTML using an algorithm with the same basic structure as I'd use to write a compiler. The result is HTML that displays in a browser rather than bytecode that runs on a VM, and yet seen from a distance the process looks very much the same.

## The contents of this book

This book is a work in progress: chapters will be added showing how to implement a small Forth, a Lisp, a BASIC, a Z80 emulator, and a compiler targeting the emulator. (All of these have in fact already been implemented, but in earlier versions of Pipefish, and so are suffering from various forms of bitrot.)

In the meantime, besides some introductory material, we have a section on "Implementing a calculator six ways", where we show how to implement RPN and PEMDAS-style calculators, which introduces in toy form nearly everything one does while writing a compiler.

"ROFL" is an implementation of a small but working language in which you can write e.g. a factorial or Fibonacci function, which executes by rewriting its input until it turns into the correct output. Because we are a little bit silly, we are going to do this by having regexes rewriting strings, hence the name: **R**egex **O**riented **F**unctional **L**anguage.