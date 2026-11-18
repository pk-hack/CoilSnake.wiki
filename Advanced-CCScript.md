## Command macros

Commands are macros that can take arguments, for making it easier to reuse snippets of code when writing. You can create a command with the `command` keyword.
```
command mySuperCommand(foo, bar) {
  "@Argument identifiers can be used in here: {foo} {bar}."
}

MyText:
  window_open(1)
  mySuperCommand("for", "example") // --> "@Argument identifiers can be used in here: for example."
```

Under the hood this is how all of the standard library commands work, for example. It's important to note that **commands are not subroutines** and their content is fully expanded every time you use them, so this cannot be used to reduce output size.

Commands can include other commands in their body, but at no point can one command be nested within itself, even when passing it in as an argument.

If you have just one expression in the command, the curly braces are not needed. See the Blocks section below. Commands also do not need arguments; if they have none then omit the brackets.

## Constant definitions

You can use the `define` keyword to create constant values that can be reused anywhere else. The right-hand side can be any expression.
```
define FOO = 1
define BAR = "or text"
define BAZ = wait // or even commands, etc
```
This is useful for indicating meaning in values - for example you could write `define NESS = 1` and then use `NESS` everywhere you would have used Ness's character ID. Another good use case is labelling vanilla addresses when writing ASM. It's traditional to name them in ALLCAPS but in no way is it necessary.

## Blocks

Wrapping a sequence of expressions in curly braces turns it into a block. Any labels within the block can only be referred to within the same block, which gives CCScript some nice scoping capabilities.
```
MyTextBlock: {
  "@Is this flag set?" next
  goto_if_flag(123, _true)
  
  _false: "@No it isn't!" goto(_end)
  _true: "@Yes it is!
  
  _end:
  wait window_closeall eob
}
```

It's good practice to write scoped labels beginning with an underscore `_like_so` to indicate that they are "private", but it isn't enforced. Scoped labels will not be included in `summary.txt` which can be annoying for debugging, so feel free to remove them to help with that.

Blocks are also treated as a singular expression, which means you can pass blocks as arguments for commands. This is good for both defining commands with many expressions and passing many expressions as an argument.
```
command myWrapperCommand(block) {
  window_open(1)
  block
  wait window_closeall eob
}

MyText:
  myWrapperCommand({
    "@You can write a lot here!" next
    "@As many expressions as you'd like."
  })
```

## Expression array access

You can access individual `byte`s, `short`s, or `long`s from an expression by indexing the keyword like an array of values.
```
define FOO = 0x563412

byte[0] FOO // compiles to 0x12
byte[1] FOO // 0x34
byte[2] FOO // 0x56
byte[3] FOO // 0x00 -- out-of-bounds accesses are zero

short[0] FOO // 0x3412
long[0] FOO // 0x00563412
```
As you can see, expression array access is little-endian. This is particularly useful when used on labels. Here are some practical examples from `asm65816.ccs`.
```
// output a three-byte value
command adr24(a) "[{byte[0] a} {byte[1] a} {byte[2] a}]"

// Load an address into two direct-page variables at 0x0E and 0x10
command ASMLoadAddress0E(Address) {
	LDA_i	(short[0] Address)
	STA_d	(0x0E)
	LDA_i	(short[1] Address)
	STA_d	(0x10)
}
```