## Introducing Pipefish

In this book we will be implementing the various algorithms in the Pipefish programming language. Here is a sample of it: you should find it readable, and if you try it out in the TUI you will find that it responds as you would expect to inputs such as `greet "world"` and `5!`.

```pf-ide
./examples/
    first.pf
```

## Why Pipefish?

Pipefish brings various benefits to a project such as this:

- It comes very close to being "runnable pseudocode".
- It's very small.
- It's designed to be used interactively in a TUI like this.
- It is very easy to peek inside a Pipefish function and see what it's doing.

Here's an example, a little parity function that we've annotated with logging statements:

```pf-ide
./examples/
    parity.pf
```

If you try it out, you will see that the expressions in bars, such as `|i|` are evaluated when the logging takes place.

Very often, however, it's obvious what we want to log and the compiler will figure it out for us, and so as in the following example we can just write `\\\\` in the margin of our code and it will log the things we want to know.

```pf-ide
./examples/
    parityB.pf
```

Consequently, explicit logging statements are most useful when there's information you want to *suppress*, for example if you're logging a function call where the parameters might be lists with a thousand elements and you don't want to see all of them.

> [!TIP]
> By adding the line `var $_logTo = $_TERMINAL` to the code, you can make logging statements output to the console of your browser instead.