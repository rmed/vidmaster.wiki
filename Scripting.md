# Syntax

## Code blocks

Video scripts (usually with extension *.vidscript*) are parsed from top to bottom in order and block by block. Each block has a structure similar to:

```
#do operation
arg1 = val1
arg2 = val2
...
#end
```

Note that arguments do not need to be in order, as the whole block is parsed before applying the operation.

## Comments

The parser will omit every line that is either empty or begins with `//`, so if you want to add comments to a script, you may do so in an **independent line** by adding preceding `//`:

```
// Perform operation
#do operation
// Argument 1
arg1 = val1
// Argument 2
arg2 = val2
...
#end
// Finish operation
```

# Operations