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

## Define

Used to define source clips (image, video or audio), allows the following parameters:

- **name**: name to assign to the clip to be used in other operations **[required]**
- **type**: type of the clip (video, audio, image) **[required]**
- **source**: absolute path to the source file **[required]**

The **video** type has an additional parameter available:

- **hasaudio**: whether the clip has audio or not

The **image** type has two additional parameters available:

- **duration**: duration of the clip in seconds
- **duration_from**: obtain a duration from an already defined video clip

Either of these should be present. Priority is given to `duration` if both are present.