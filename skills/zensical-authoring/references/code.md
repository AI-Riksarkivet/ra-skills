# Code on a page

Options stand on the fence, after the language:

````markdown
``` py title="src/reader.py" linenums="1" hl_lines="1 3-4"
def read(page):
    lines = find_lines(page)
    for line in lines:
        yield transcribe(line)
```
````

- `hl_lines` counts from 1, whatever number `linenums` starts at.
- Classes need the other form, in which the language comes first and has a dot: `{ .py .no-copy }`. The classes are
  `.copy`, `.no-copy`, `.select`, `.no-select` and `.annotate`; a language is required (`.text` highlights nothing).
- The buttons for all blocks are the theme features `content.code.copy` and `content.code.select`.
- A fence that shows a fence has one backtick more than the one inside it.

## Notes on lines

A number in a comment of the block's language opens a note. The notes are a numbered list right after the block. The
theme feature `content.code.annotate` (or `.annotate` on the fence) turns it on.

````markdown
``` toml
[project.theme]
language = "sv" # (1)!
```

1.  The interface and the search are in Swedish; the text is as you write it.
````

- `(1)!` hides the comment sign, and a comment then holds one note only. `(1)` keeps the sign.
- JSON and others without comments take a note inside a string once the settings name it:
  `[project.extra.annotate]` with `json = [".s2"]`. The value is the Pygments class of the token.
- Any other block takes notes too: `{ .annotate }` on the line after a paragraph, or `!!! note annotate "Title"`, and
  the numbered list after it.

## Files from the repo

Show the real file instead of a copy that ages. This needs `pymdownx.snippets`, which is not in the default set.

````markdown
``` py title="src/reader.py"
--8<-- "src/reader.py"
```

``` py title="One function"
--8<-- "src/reader.py:read"
```

``` toml title="Lines 1 to 12"
--8<-- "zensical.toml:1:12"
```
````

A named part is marked in the file itself, and the marks are not shown:

```python
# --8<-- [start:read]
def read(page): ...
# --8<-- [end:read]
```

- **Turn on `pymdownx.snippets.check_paths = true`.** Without it a file or part that is gone leaves an empty block, and a
  strict build passes. Prefer a named part to line numbers: numbers past the end of the file, or the wrong ones after an
  edit, are never reported.
- **Paths count from the folder the command runs in**, unless `pymdownx.snippets.base_path` says otherwise. Run the
  build from the folder of `zensical.toml`.
- Outside a fence the file is rendered as part of the page, so `--8<-- "README.md"` puts the README on it.
- `;--8<--` shows the notation instead of the file.
