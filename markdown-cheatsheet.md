# Markdown Cheatsheet

---

## Headings

```
# Heading 1
## Heading 2
### Heading 3
#### Heading 4
##### Heading 5
###### Heading 6
```

---

## Text Formatting

```
*italic* or _italic_
**bold** or __bold__
***bold italic*** or ___bold italic___
~~strikethrough~~
`inline code`
```

---

## Links

```
[Link Text](https://example.com)
[Link with Title](https://example.com "Hover Title")
[Reference Link][1]

[1]: https://example.com
```

---

## Images

```
![Alt Text](image.png)
![Alt Text](image.png "Optional Title")
[![Clickable Image](image.png)](https://example.com)
```

---

## Lists

### Unordered

```
- Item one
- Item two
  - Nested item
  - Another nested item
    - Deep nested
```

### Ordered

```
1. First
2. Second
3. Third
   1. Sub-item
   2. Sub-item
```

### Task Lists

```
- [x] Completed task
- [ ] Incomplete task
- [ ] Another task
```

---

## Blockquotes

```
> This is a blockquote.
>
> It can span multiple lines.
>
>> Nested blockquote.
```

---

## Code

### Inline Code

```
Use `backticks` for inline code.
```

### Code Blocks

````
```
Plain code block
```

```js
// With syntax highlighting
const greeting = "Hello, world!";
console.log(greeting);
```

```python
# Python example
def greet(name):
    return f"Hello, {name}!"
```
````

---

## Tables

```
| Left Aligned | Center Aligned | Right Aligned |
|:-------------|:--------------:|--------------:|
| cell 1       |     cell 2     |        cell 3 |
| cell 4       |     cell 5     |        cell 6 |
```

**Alignment:**

- `:---` → Left (default)
- `:---:` → Center
- `---:` → Right

---

## Horizontal Rules

```
---
***
___
```

Any of the above creates a horizontal line.

---

## Footnotes

```
Here is a sentence with a footnote.[^1]

[^1]: This is the footnote content.
```

---

## Definition Lists

```
Term
: Definition of the term.

Another Term
: Its definition.
```

---

## Escaping Special Characters

Use a backslash `\` before any special character:

```
\* \# \[ \] \( \) \_ \~ \` \| \- \. \! \>
```

---

## HTML in Markdown

Most Markdown renderers support inline HTML:

```
<details>
<summary>Click to expand</summary>

Hidden content here.

</details>

<kbd>Ctrl</kbd> + <kbd>C</kbd>

<sub>subscript</sub> and <sup>superscript</sup>

<mark>highlighted text</mark>
```

---

## Emojis (GitHub / some renderers)

```
:smile: :rocket: :fire: :thumbsup: :warning:
```

---

## Math (GitHub / some renderers)

### Inline

```
This is inline math: $E = mc^2$
```

### Block

```
$$
\sum_{i=1}^{n} x_i = x_1 + x_2 + \cdots + x_n
$$
```

---

## Tips

- **Newlines:** End a line with two spaces or use a blank line for a new paragraph.
- **Nesting:** Indent with 2–4 spaces to nest lists, blockquotes, or code inside lists.
- **Compatibility:** Not all features work in every renderer. GitHub, VS Code, and Obsidian each support slightly different extensions.
