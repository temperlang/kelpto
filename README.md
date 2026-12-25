# Kelpto

Lossless Markdown and a WHATWG HTML parser, written once in Temper, for
every language Temper supports. Parse a document, change one part, and
write it back with everything else exactly as it was. Render it safely,
with raw HTML parsed as browsers parse it and every link checked.

**Status** (2026-11-04): all of CommonMark parses losslessly and
renders as every one of the spec's 652 examples expects, and so do
GitHub Flavored Markdown's extensions (tables, task list items,
strikethrough, extended autolinks, and the disallowed raw HTML filter),
as GFM's examples expect. On the HTML side, the WHATWG tokenizer is
done, lossless, passing html5lib-tests' tokenizer tests, and tree
construction builds whole documents as browsers do, passing all
1,761 of web-platform-tests' document tests, and fragments as
`innerHTML` does, passing all 206 fragment tests. Markdown and its raw
HTML parse into the one tree a browser builds from the rendering, as
every CommonMark and GFM example checks, and a sanitizer judges that
tree, so `renderSafe` is safe for Markdown from anyone.
The design is in [docs/design.md](docs/design.md) and the plan in
[docs/plan.md](docs/plan.md).

| Library | What it is |
|---|---|
| [kelpto-core](kelpto-core/README.md) | The lossless red-green tree both parsers share. |
| [kelpto-md](kelpto-md/README.md) | Markdown: parse, edit, print exactly, and render. |
| [kelpto-html](kelpto-html/README.md) | HTML: tokenize, edit, and print exactly; build the tree browsers build. |
| [kelpto](kelpto/README.md) | Both together: HTML inside Markdown, and safe rendering. |

kelpto-md never imports kelpto-html. It finds raw HTML by CommonMark's
rules and asks a `RawHtmlHandler` what goes inside, and a
`RawHtmlRenderer` how to render it; `kelpto` fills both in with
kelpto-html.

## Imagine using it

These run today, on every backend.

**Markdown alone,** in Temper:

```temper
let doc = parseMarkdown("# Old title\n\nSee <b>this</b>.\n\n```py\nx = 1\n```\n");
let title = doc.headings[0].text;           // "Old title"
let edited = doc.headings[0].withText("New title").asWritten; // "# New title\n\nSee <b>this</b>.\n…", the rest untouched
let html = doc.toHtml();                    // "…<p>See &lt;b&gt;this&lt;/b&gt;.</p>…", raw HTML escaped
let trusted = new MarkdownRenderer().withRawHtmlTrusted().render(doc); // "…<p>See <b>this</b>.</p>…"
let github = new MarkdownRenderer().withHeadingIds().withAlerts().render(doc); // "<h1 id=\"old-title\">Old title</h1>…", as on GitHub

let gfm = MarkdownParser.gfm.parse("| a | b |\n|---|--:|\n| ~~x~~ | www.example.com |\n\n- [ ] todo\n");
let alignment = gfm.tables[0].rows[0].cells[1].alignment; // "right"
let checked = gfm.taskListItems[0].withChecked(true).asWritten; // "…- [x] todo\n"
```

**HTML alone:**

```temper
let a = tokenizeHtml("<a href=\"/old\" class=x>Go</a>").startTags[0];
let name = a.name;                          // "a"
let moved = (a.attribute("href") as Attribute orelse panic()).withValue("/new").asWritten;
                                            // "<a href=\"/new\" class=x>Go</a>"
```

**Together:**

```temper
let doc = parseMarkdownWithHtml("Hi <b class=x>there</b><script>alert(1)</script>");
let tag = htmlOf(doc.rawHtml[0]).startTags[0].name; // "b": an HTML subtree in the Markdown tree
let safe = renderSafe(doc).html;            // "<p>Hi <b class=\"x\">there</b></p>\n"
```

The same in **Python**:

```python
from kelpto_md import parse_markdown, MarkdownRenderer
from kelpto_html import tokenize_html
from kelpto import parse_markdown_with_html, html_of, render_safe

doc = parse_markdown("# Old title\n\nSee <b>this</b>.\n\n```py\nx = 1\n```\n")
doc.headings[0].with_text("New title").as_written
doc.code_blocks[0].with_info("python").as_written  # "…```python\n…"
doc.to_html()

from kelpto_md import MarkdownParser
gfm = MarkdownParser.gfm.parse("| a | b |\n|---|--:|\n| x | www.example.com |\n")
gfm.tables[0].rows[0].cells[0].with_text("y").as_written

a = tokenize_html('<a href="/old" class=x>Go</a>').start_tags[0]
[(x.name, x.value) for x in a.attributes]          # [("href", "/old"), ("class", "x")]
a.attribute("href").with_value("/new").as_written

both = parse_markdown_with_html("Hi <b class=x>there</b><script>alert(1)</script>")
render_safe(both).html                             # '<p>Hi <b class="x">there</b></p>\n'
```

And **JavaScript**:

```js
import { parseMarkdown, MarkdownRenderer } from "kelpto-md";
import { tokenizeHtml } from "kelpto-html";
import { parseMarkdownWithHtml, htmlOf, renderSafe } from "kelpto";

const doc = parseMarkdown("# Old title\n\nSee <b>this</b>.\n");
doc.headings[0].withText("New title").asWritten;
new MarkdownRenderer().withRawHtmlTrusted().render(doc);

const a = tokenizeHtml('<a href="/old" class=x>Go</a>').startTags[0];
a.attribute("href").withValue("/new").asWritten;  // '<a href="/new" class=x>Go</a>'

const both = parseMarkdownWithHtml("Hi <b class=x>there</b><script>alert(1)</script>");
htmlOf(both.rawHtml[0]).startTags[0].name;        // "b"
renderSafe(both).html;
```

`renderSafe` sanitizes the tree a browser builds from the rendering,
Markdown and raw HTML together, keeping an allowlist and checking
every URL's scheme, and lists what it removed, each pointing back at
its source; see [kelpto/README.md](kelpto/README.md).

## Tests and licensing

Each library has its own tests. kelpto-md's tests against CommonMark's
spec examples are in [tests/commonmark](tests/commonmark/README.md),
and against GFM's, from cmark-gfm, in [tests/gfm](tests/gfm/README.md):
test-only libraries, since the examples are CC-BY-SA 4.0; see
[NOTICE](NOTICE). `scripts/commonmark_spec.py` and
`scripts/gfm_spec.py` (run with `uv run`) regenerate them. Real
documents (the CommonMark spec and some READMEs), with worked examples
walking and transforming them, are in
[tests/samples](tests/samples/README.md), and kelpto-md's linearity
tests on pathological inputs, which a loaded machine can push past a
timeout, in [tests/pathological](tests/pathological/README.md). The
HTML suites and the
sample documents are stored as text in string literals, parsed when
the tests start (`scripts/temper_data.py`), so each backend compiles
them quickly. Benchmarks against each language's usual Markdown
parsers, on those documents and on cmark's pathological inputs, are in
[bench](bench/README.md), with results in
[docs/benchmarks.md](docs/benchmarks.md).

## Building

One Temper worktree with a library in each directory. Libraries import
each other by path, as `import("../kelpto-core")`. Tests run in two
tiers, from the top:

    temper test -b js -ign tests/quick.temperignore   # quick: the four libraries' own tests
    temper test -b js                                 # full: the test libraries under tests/ too

On JavaScript, Lua, and Python, the quick tier takes seconds, and the
full suite up to a minute; the compiled backends spend most of either
building (C++ minutes). CI (`.github/workflows/test.yml`) runs the
quick tier on JavaScript, Lua, and Python for every push and pull
request, and the full suite on all seven backends nightly and when run
by hand.

Run the tour in every language against `temper.out/`, checking each
prints the same text (see [demos](demos/README.md)):

    temper build -b cpp -b csharp -b java -b js -b lua -b py -b rust
    uv run demos/run.py [LANGUAGE ...]

Build the site, with the JavaScript build, and serve it locally (see
[docs/site.md](docs/site.md)):

    temper build -b js
    uv run site/build.py
    python3 -m http.server --bind 127.0.0.1 -d site/build

## License

Apache-2.0 OR MIT, at your option, as Temper is; see [COPYRIGHT](COPYRIGHT). Third-party material, with its notices, is in [NOTICE](NOTICE). The CommonMark and GFM examples in [tests/commonmark](tests/commonmark/README.md) and [tests/gfm](tests/gfm/README.md) stay under CC-BY-SA 4.0, apart from the libraries' code, and aren't published.
