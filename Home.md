Welcome to the python-lua wiki!<br>
This page lists what the transpiler *does* and how you can use it to your advantage for maximum accuracy.

<details>
<summary> No condition replacements </summary>
These are things that get parsed with no condition required.<br>
Reading Format: <code>"trigger": "replacement"</code><br>
<code>trigger</code> is the thing written.<br>
Eg: <code>True</code> transpiles into `true` in all cases.
For example, <code>tTrue</code> becomes <code>ttrue</code><br>

<br>

```json
      "True": "true"
      "False": "false"
      "#end": "end"
      "#class": "}"
      "def": "local function"
      "None": "nil"
      "str(": "tostring("
      "int(": "tonumber("
      "!=": "~="
      "#": "--"
      "eval(": "loadstring("
      "exec(": "loadstring("
      " + ": " .. "
      "elif": "elseif"
      "time.sleep(": "wait("
      "random.randint(": "math.random("
      "random.randrange(": "math.random(",
      ".replace(": ":gsub(",
      ".format(": ":format("
```

</details>

<details>
<summary> Conditioned Replacements </summary>

These are replacements that have a condition, if a certain character/word is in a line.<br>
`Tab` = tab character.<br>
`indent` = 2 spaces, or more.<br>
If `trigger` in a line:<br>

`#exclude`: Remove line from the entire script. This doesn’t avoid parsing, it removes the line completely.<br>

`while`: Replaces `:` in current line with `do`.<br>

`if`: Replaces `:` in current line with `then`.<br>

`class `: Replaces `class` with `local`, replaces `:` with ` = {`<br>

` = ` and no `tab` or `indent`: Replaces entire line with `"local" + line`. Adds local to line start. Aim: first declaration of variable.<br>

`else:`: Removes `:` from `else`<br>

`max(` and `)`: Replaces `max(` with `math.max(`<br>

`min(` and `)`: Replaces `min(` with `math.min(`<br>

`for` and `:`: Replace `:` in line with ` do`