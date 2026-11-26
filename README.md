# Style Guide Theme

A theme for single-page style guides written in AsciiDoc and rendered with
[Asciidoctor](https://asciidoctor.org), like the
[Clojure](https://guide.clojure.style) and [Ruby](https://rubystyle.guide)
style guides.

It replaces Asciidoctor's default stylesheet, while the guide itself stays a
plain `README.adoc` that still renders fine on GitHub.

- Light and dark mode. It follows the system setting, and readers can
  override it with a switch that remembers their choice.
- On small screens the table of contents lives in a drawer instead of sitting
  above the content.
- Code blocks scroll and never wrap, so the indentation in the examples
  survives on a phone.
- The table of contents highlights the section you're reading.
- System fonts only, no external requests. The output is a single
  self-contained HTML file.
- Each guide sets one accent color and the rest of the palette follows.

## Screenshots

The Clojure style guide, in light and dark mode:

<p>
  <img src="screenshots/desktop-light.png" alt="The guide on a desktop in light mode" width="49%">
  <img src="screenshots/desktop-dark.png" alt="The guide on a desktop in dark mode" width="49%">
</p>

And on a phone, with the table of contents closed and open:

<p>
  <img src="screenshots/mobile.png" alt="The guide on a phone" width="30%">
  <img src="screenshots/mobile-contents.png" alt="The table of contents drawer on a phone" width="30%">
</p>

## Usage

### GitHub Actions

```yaml
- uses: actions/checkout@v7
- uses: bbatsov/style-guide-theme@v1
  with:
    accent: '#5881d8'
    strict: true
- uses: actions/upload-pages-artifact@v5
  with:
    path: _build/html
```

| Input | Default | Description |
|---|---|---|
| `source` | `README.adoc` | The AsciiDoc file to build |
| `output` | `_build/html` | Directory the site is written to |
| `accent` | `#4f6fd0` | The guide's accent color, as any CSS color |
| `toclevels` | `2` | Depth of the table of contents |
| `strict` | `false` | Fail the build on Asciidoctor warnings |
| `ruby-version` | `ruby` | Ruby version used to run Asciidoctor |

### Anywhere else

Clone the repository and run the build script from the guide's directory. It
needs the `asciidoctor` and `rouge` gems.

```console
$ gem install asciidoctor rouge
$ path/to/style-guide-theme/bin/build-guide --accent '#cc342d' README.adoc
```

Run `bin/build-guide --help` for the options. That's also how you preview a
guide locally.

## How it works

`theme/guide.css` is the stylesheet and `theme/docinfo.html` adds the accent
color and a small script for the drawer, the theme switch and the current
section highlight. Without JavaScript the guide is still fully readable, the
table of contents simply stays at the top of the page.

The stylesheet relies on `light-dark()`, CSS nesting, cascade layers and
`color-mix()`, so it needs a browser from 2024 or later.

## Development

`test/sample.adoc` exercises every kind of block the guides use:

```console
$ bin/build-guide --strict test/sample.adoc
$ open _build/html/index.html
```

## License

Released under the [MIT license](LICENSE).
