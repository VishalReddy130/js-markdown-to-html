# Markdown → HTML Converter

A dependency-free Node.js script that converts a Markdown file into a standalone HTML document.

## Requirements

- Node.js 14+ (no npm packages needed)

## Usage

```bash
node convert.js input.md [output.html]
```

If no output path is given, it defaults to the input filename with a `.html` extension.

### Example

```bash
node convert.js sample.md
# -> Converted sample.md -> sample.html
```

## Supported Markdown

- Headings `#` through `######`
- **Bold** (`**text**` / `__text__`) and *italic* (`*text*` / `_text_`)
- `Inline code`
- Fenced code blocks (```` ``` ````), with optional language class
- Unordered lists (`-`, `*`, `+`) and ordered lists (`1.`, `2.`, ...)
- Blockquotes (`>`)
- Links `[text](url)` and images `![alt](url)`
- Horizontal rules (`---`, `***`, `___`)

## Try it

A `sample.md` file is included — run `node convert.js sample.md` to see it in action.

## Notes

This is a lightweight, from-scratch parser intended for learning/demo purposes — it covers the common Markdown syntax but isn't a full CommonMark implementation (e.g. nested lists and tables aren't supported).
