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

- `name`: name to assign to the clip to be used in other operations **[required]**
- `type`: type of the clip (video, audio, image) **[required]**
- `source`: absolute path to the source file **[required]**

---

The `video` type has an additional parameter available:

- `hasaudio`: whether the clip has audio or not

---

The `image` type has two additional parameters available:

- `duration`: duration of the clip in seconds
- `duration_from`: obtain a duration from an already defined video clip

Either of these should be present. Priority is given to `duration` if both are present.

## Effect

Used to define effects to apply to clips. Available effects are resize, position and margin.

- `clip`: clip name to apply the effect to (defined previously) **[required]**
- `type`: type of effect to apply (resize, position, margin) **[required]**
- `out`: resulting clip after the effect, may overwrite input **[required]**

---

The `resize` type requires two additional parameters:

- `height`: new height for the clip **[required]**
- `width`: new width for the clip **[required]**

---

The `position` type requires two additional parameters:

- `x`: new X position for the clip **[required]**
- `y`: new Y position for the clip **[required]**

Position (x=0, y=0) is equal to the top-left corner.

---

The `margin` type requires additional parameters:

- `size`: size of the margin in pixels **[required]**
- `opacity`: opacity of the margin (0 to 1) **[required]**
- `red`: amount of red for the margin (0 to 255) **[required]**
- `green`: amount of green for the margin (0 to 255) **[required]**
- `blue`: amount of blue for the margin (0 to 255) **[required]**

## Mix

Mixing of clips, including audio-video mixing, concatenation and composition

- `type`: type of mix to apply (concatenation, composition, audio) **[required]**
- `clips`: ordered list of affected clips. In the case of *concatenation*, represents the order of concatenation, while for composition represents the layers of the composition (base layer is leftmost clip)
- `out`: resulting clip after the mix, may overwrite input **[required]**

---

The `composition` type has two additional parameters:

- `height`: height of the final composition **[required]**
- `width`: width of the final composition **[required]**

---

The `audio` type has one additional parameter:

- `audio`: audio clip to use for the video **[required]**

## Export

Export a video file.

- `clip`: clip to export **[required]**
- `out`: absolute path for the output file **[required]**
- `fps`: frames per second value for the video **[required]**
- `codec`: codec to use for the final video (e.g. libx264) **[required]**
- `preset`: FFmpeg compression preset: ultrafast, superfast, fast, medium (default), slow, superslow
- `threads`: number of threads to use for exporting (does not affect frame reading on other clips)
- `params`: additional parameters for FFmpeg

## Subclip

Obtain a part of a clip

- `clip`: clip to extract a part from **[required]**
- `start`: timestamp indicating start of the subclip **[required]**
- `end`: timestamp indicating end of the subclip (if not specified, end of clip will be used)
- `out`: resulting clip, may overwrite input **[required]**

**Timestamps** have the format `hours:minutes:seconds` (e.g. `01:03:05`)