# Walking and editing many nodes

Two things for working on a whole document, not one node at a time:

- **`descendants`:** every typed view inside a node, in document
  order, each before what it holds, as one flat list. Filter it with
  each language's own tools: a `for` loop and a type test, a list
  comprehension, streams, LINQ, or iterators. Each view's `parent` and
  `depth` say where it is.
- **`MarkdownEditor`:** collects edits to many nodes, then builds one
  new document from them all, copying each node on a path to an edit
  once, with every other byte as written.

A flat list rather than a visitor or callback: it reads the same in
every language, it can be filtered, indexed, and counted, and it
needs no closure that mutates captured state, which Rust's `Fn` and
Java's lambdas make awkward. It costs one view per node, which
walking makes anyway, and one list.

```temper inert
let doc = parseMarkdown("# Intro\n\nSee [a](a.md) and [b][].\n\n[b]: b.md\n");
let editor = doc.editor();
let all = doc.descendants;
for (var i = 0; i < all.length; i += 1) {
  let view = all[i];
  when (view) {
    is Heading -> editor.setLevel(view, view.level + 1) || panic();
    is Link -> if (view.style == "inline") {
      editor.setDestination(view, new LinkTarget("/docs/${view.destination?.url ?? ""}")) || panic();
    };
    is LinkReferenceDefinition -> editor.setDestination(view, new LinkTarget("/docs/${view.destination.url}")) || panic();
    else -> do {};
  }
}
(editor.toDocument() ?? panic()).asWritten; // "## Intro\n\nSee [a](/docs/a.md) and [b][].\n\n[b]: /docs/b.md\n"
```

## Walking

What a view holds, by kind: blocks in a document, block quote, list
item, or footnote definition; items and blank lines in a list; rows in
a table (the header first; the delimiter row is markup) and cells in a
row; inlines in a heading, paragraph, table cell, emphasis, strong,
strikethrough, link, or image. The rest hold no views: code, HTML,
autolinks, and the like. A reference link's definition is where it's
written, not under the link.

This makes views straight from the green children, without lists of
children along the way.

    let addDescendants(node: RedNode, out: ListBuilder<MarkdownNode>): Void {
      let id = node.green.kind.id;
      if (
        node.parent == null || id == blockQuoteKind.id || id == listItemKind.id ||
        id == footnoteDefinitionKind.id || id == listKind.id || id == tableKind.id ||
        id == tableHeaderRowKind.id || id == tableRowKind.id
      ) {
        addViews(node, id, false, out);
      } else if (
        id == headingKind.id || id == setextHeadingKind.id || id == paragraphKind.id ||
        id == tableCellKind.id
      ) {
        var at = node.offset;
        let kids = node.green.children;
        for (var i = 0; i < kids.length; i += 1) {
          let kid = kids[i];
          if (kid.kind.id == inlineContentKind.id) {
            if (kid is GreenNode) { addViews(new RedNode(kid, node, at, i), id, true, out); }
            break;
          }
          at += kid.width;
        }
      } else if (
        id == emphasisKind.id || id == strongKind.id || id == strikethroughKind.id ||
        id == linkKind.id || id == imageKind.id
      ) {
        addViews(node, id, true, out);
      }
    }

The views among `holder`'s children, inlines or else as `viewInside`
gives them, each followed by what it holds. No early returns here or
in `viewInside`, which some backends make costly.

    let addViews(holder: RedNode, id: Int, inlines: Boolean, out: ListBuilder<MarkdownNode>): Void {
      var at = holder.offset;
      let kids = holder.green.children;
      for (var i = 0; i < kids.length; i += 1) {
        let kid = kids[i];

A link's or image's text ends at its `]`; its label and title are
markup.

        if (inlines && kid.kind.id == linkCloseKind.id) { break; }
        if (kid is GreenNode) {
          let red = new RedNode(kid, holder, at, i);
          let view: MarkdownNode? = if (inlines) { inlineOf(red) } else { viewInside(id, red) };
          if (view != null) {
            out.add(view);
            addDescendants(red, out);
          }
        }
        at += kid.width;
      }
    }

The view of `child`, a node in a block container, list, table, or row
(`parentId` says which), or null for markup such as a table's
delimiter row.

    let viewInside(parentId: Int, child: RedNode): MarkdownNode? {
      if (parentId == listKind.id) {
        if (child.hasKind(listItemKind)) { new ListItem(child) } else { new BlankLine(child) }
      } else if (parentId == tableKind.id) {
        if (child.hasKind(tableHeaderRowKind) || child.hasKind(tableRowKind)) { new TableRow(child) } else { null }
      } else if (parentId == tableHeaderRowKind.id || parentId == tableRowKind.id) {
        new TableCell(child)
      } else {
        blockChildOf(child)
      }
    }

Only `InlineContent` nodes stand between a view and the view holding
it, so a view's parent is its nearest other ancestor, and its depth
counts the others.

    let parentViewOf(node: RedNode): MarkdownNode? {
      var up = node.parent;
      while (up != null) {
        let red = up as RedNode;
        if (red.parent == null) { return new MarkdownDocument(red); }
        if (!red.hasKind(inlineContentKind)) { return holderViewOf(red); }
        up = red.parent;
      }
      null
    }

    let depthOf(node: RedNode): Int {
      var depth = 0;
      var up = node.parent;
      while (up != null) {
        let red = up as RedNode;
        if (!red.hasKind(inlineContentKind)) { depth += 1; }
        up = red.parent;
      }
      depth
    }

The view of a node that holds views, below the root.

    let holderViewOf(node: RedNode): MarkdownNode {
      if (node.hasKind(listItemKind)) { return new ListItem(node); }
      if (node.hasKind(tableHeaderRowKind) || node.hasKind(tableRowKind)) { return new TableRow(node); }
      if (node.hasKind(tableCellKind)) { return new TableCell(node); }
      if (
        node.hasKind(emphasisKind) || node.hasKind(strongKind) || node.hasKind(strikethroughKind) ||
        node.hasKind(linkKind) || node.hasKind(imageKind)
      ) {
        return inlineOf(node);
      }
      blockChildOf(node)
    }

The view of `node`, any red node in a Markdown tree: the view it is,
or else the nearest view holding it, such as the `RawHtml` around an
HTML token, or the paragraph around its inline content; a document at
the root.

    export let viewOf(node: RedNode): MarkdownNode {
      var red = node;
      var view: MarkdownNode? = null;
      while (view == null) {
        let up = red.parent;
        let id = red.green.kind.id;
        if (up == null) {
          view = new MarkdownDocument(red);
        } else if (isBlockKind(id)) {
          view = blockChildOf(red);
        } else if (isInlineKind(id)) {
          view = inlineOf(red);
        } else if (
          id == listItemKind.id || id == tableHeaderRowKind.id || id == tableRowKind.id ||
          id == tableCellKind.id
        ) {
          view = holderViewOf(red);
        } else {
          red = up;
        }
      }
      view as MarkdownNode
    }

    let isBlockKind(id: Int): Boolean {
      id == headingKind.id || id == setextHeadingKind.id || id == paragraphKind.id ||
        id == codeBlockKind.id || id == indentedCodeKind.id || id == thematicBreakKind.id ||
        id == htmlBlockKind.id || id == linkReferenceDefinitionKind.id ||
        id == blockQuoteKind.id || id == listKind.id || id == tableKind.id ||
        id == footnoteDefinitionKind.id || id == blankLineKind.id
    }

    let isInlineKind(id: Int): Boolean {
      id == textKind.id || id == codeSpanKind.id || id == rawHtmlKind.id || id == emphasisKind.id ||
        id == strongKind.id || id == linkKind.id || id == imageKind.id ||
        id == strikethroughKind.id || id == autolinkKind.id || id == urlAutolinkKind.id ||
        id == wwwAutolinkKind.id || id == emailAutolinkKind.id || id == hardBreakKind.id ||
        id == characterReferenceKind.id || id == footnoteReferenceKind.id
    }

## Editing many nodes at once

Each `with…` edit on a view gives a new document at once, so a second
edit needs views of that new document, found again. An editor instead
takes many edits of views of one document, each worked out against
that document, and `toDocument()` builds the new one in one pass (see
kelpto-core's `editAll`). Its `set…` methods match the views' `with…`
edits, and give false where those give null (changing nothing), and
panic for a view that has no such edit.
Its block edits take what a `MarkdownBuilder` built, as the editor
finds it when the edit is made (see "Inserting, removing, and
replacing blocks").

An edit the document can't hold as asked, such as an empty paragraph,
a line break in a destination, or edits that overlap, gives null (or
false). Misuse, such as a view with no such edit, a level outside 1 to
6, or a view from another document, panics instead.

    export class MarkdownEditor {
      private root: RedNode;
      private edits: ListBuilder<Replacement>;
      private blockEdits: ListBuilder<BlockEdit>;

      public constructor(document: MarkdownDocument) {
        this.root = document.node;
        this.edits = new ListBuilder<Replacement>();
        this.blockEdits = new ListBuilder<BlockEdit>();
      }

How many edits it holds.

      public get length(): Int { edits.length + blockEdits.length }

As `withText` on a `Heading`, a `Paragraph`, or a `TableCell`.

      public setText(view: MarkdownNode, text: String): Boolean {
        when (view) {
          is Heading -> edits.add(headingTextEdit(view.node, text));
          is Paragraph -> edits.add(paragraphContentEdit(view.node, Inlines.empty.text(text)) ?? return false);
          is TableCell -> edits.add(cellTextEdit(view.node, text));
          else -> panic();
        }
        true
      }

As `withContent` on a `Heading`, a `Paragraph`, or a `TableCell`:
rich content, written as `MarkdownBuilder` writes it.

      public setContent(view: MarkdownNode, content: Inlines): Boolean {
        when (view) {
          is Heading -> edits.add(headingContentEdit(view.node, content));
          is Paragraph -> edits.add(paragraphContentEdit(view.node, content) ?? return false);
          is TableCell -> edits.add(cellContentEdit(view.node, content));
          else -> panic();
        }
        true
      }

As `Heading.withLevel`.

      public setLevel(heading: Heading, level: Int): Boolean {
        edits.add(headingLevelEdit(heading.node, level) ?? return false);
        true
      }

As `CodeBlock.withInfo`.

      public setInfo(block: CodeBlock, info: String): Boolean {
        edits.add(infoEdit(block.node, info) ?? return false);
        true
      }

As `withDestination` on a `Link`, an `Image`, or a
`LinkReferenceDefinition`.

      public setDestination(view: MarkdownNode, target: LinkTarget): Boolean {
        when (view) {
          is Link -> edits.add(linkDestinationEdit(view.node, target) ?? return false);
          is Image -> edits.add(linkDestinationEdit(view.node, target) ?? return false);
          is LinkReferenceDefinition -> edits.add(destinationEdit(view.node, target) ?? return false);
          else -> panic();
        }
        true
      }

As `TaskListItem.withChecked`; nothing if it already is.

      public setChecked(task: TaskListItem, checked: Boolean): Void {
        let edit = checkedEdit(task.node, checked);
        if (edit != null) { edits.add(edit); }
      }

As `withLabel` on a `FootnoteDefinition` or a `FootnoteReference`.

      public setLabel(view: MarkdownNode, label: String): Boolean {
        when (view) {
          is FootnoteDefinition -> edits.add(footnoteDefinitionLabelEdit(view.node, label) ?? return false);
          is FootnoteReference -> edits.add(footnoteReferenceLabelEdit(view.node, label) ?? return false);
          else -> panic();
        }
        true
      }

`content`'s blocks before or after `block`, a block in the document,
a block quote, a list item, or a footnote definition (not a blank
line, a list item, or an inline: those panic). Edits next to one
block go in the order they're made, before ones first.

      public insertBefore(block: MarkdownNode, content: MarkdownBuilder): Void {
        blockEdits.add(blockEditOf(insertBeforeEdit, block, content.copy()));
      }

      public insertAfter(block: MarkdownNode, content: MarkdownBuilder): Void {
        blockEdits.add(blockEditOf(insertAfterEdit, block, content.copy()));
      }

`content`'s blocks in place of `block`.

      public replace(block: MarkdownNode, content: MarkdownBuilder): Void {
        blockEdits.add(blockEditOf(replaceEdit, block, content.copy()));
      }

`block` gone, with the blank lines around it, but for one where its
neighbors would otherwise touch.

      public remove(block: MarkdownNode): Void {
        blockEdits.add(blockEditOf(removeEdit, block, null));
      }

The new document, with every edit made. The editor's document is
unchanged. Null if two edits overlap, such as
`setText` and `setLevel` on one heading, or `remove` and any other
edit of one block, or the same edit twice, and for block edits that
can't sit as asked (see "Inserting, removing, and replacing blocks").
Panics if a view came from another document.

      public toDocument(): MarkdownDocument? {
        let splices = blockSplices(root, blockEdits.toList()) ?? return null;
        new MarkdownDocument(editAll(root, edits.toList(), splices) ?? return null)
      }
    }

    let blockEditOf(kind: Int, view: MarkdownNode, content: MarkdownBuilder?): BlockEdit {
      let node = view.node;
      if (!isEditableBlock(node)) { panic(); }
      new BlockEdit(kind, node, content)
    }

## Tests

    let kindsOf(views: List<MarkdownNode>): String {
      views.join(" ") { (view: MarkdownNode): String =>
        let name = view.node.green.kind.name;
        "${view.depth.toString()}${name}"
      }
    }

    test("descendants: every view, in document order, with depths") {
      let doc = MarkdownParser.gfm.parse(
        "# A *b*\n\n> - x [l](/u)\n>\n>   ![i](/i)\n\n| c |\n|---|\n| **d** |\n\n[^n]: e\n",
      );
      let all = doc.descendants;
      let expected = [
        "1Heading 2Text 2Emphasis 3Text 1BlankLine 1BlockQuote 2List 3ListItem 4Paragraph",
        "5Text 5Link 6Text 4BlankLine 4Paragraph 5Image 6Text 1BlankLine 1Table 2TableHeaderRow",
        "3TableCell 4Text 2TableRow 3TableCell 4Strong 5Text 1BlankLine 1FootnoteDefinition",
        "2Paragraph 3Text",
      ].join(" ") { (s: String): String => s };
      assert(kindsOf(all) == expected) { kindsOf(all) };
      assert(doc.depth == 0 && doc.parent == null) { "the document" };
      for (var i = 0; i < all.length; i += 1) {
        let view = all[i];
        let parent = view.parent as MarkdownNode;
        assert(parent.depth == view.depth - 1) { view.asWritten };
        let span = view.span;
        assert(parent.span.start <= span.start && span.end <= parent.span.end) { view.asWritten };
        if (i > 0) { assert(all[i - 1].span.start <= span.start) { "in order" }; }
      }
      let link = all[10] as Link;
      assert(link.text == "l" && (link.parent as Paragraph).text == "x l") { link.text };
      assert(kindsOf(link.descendants) == "6Text") { kindsOf(link.descendants) };
      assert(doc.headings[0].descendants.length == 3) { "a heading's inlines" };
      assert(parseMarkdown("").descendants.isEmpty) { "an empty document" };
    }

    test("descendants: leaves hold nothing, and HTML stays HTML") {
      let doc = parseMarkdown("```\n# no\n```\n\n<div>\n*no*\n</div>\n\n`*no*` <b>*x*</b> <https://x.test>\n");
      let names = kindsOf(doc.descendants);
      let expected = "1CodeBlock 1BlankLine 1HtmlBlock 1BlankLine 1Paragraph 2CodeSpan 2Text 2RawHtml 2Emphasis 3Text 2RawHtml 2Text 2Autolink";
      assert(names == expected) { names };
    }

    test("MarkdownEditor makes many edits at once, changing only their bytes") { test =>
      let text = "# One\n\n- [ ] task [a](/a)\n\n| x |\n|---|\n| y |\n\nTwo\n===\n\n```js\nz\n```\n\n[r]: /r\nHi[^n].\n\n[^n]: Note.\n";
      let doc = MarkdownParser.gfm.parse(text);
      let editor = doc.editor();
      let headings = doc.headings;
      for (var i = 0; i < headings.length; i += 1) {
        assert(editor.setLevel(headings[i], headings[i].level + 1));
      }
      assert(editor.setDestination(doc.links[0], new LinkTarget("/b")));
      assert(editor.setDestination(doc.linkReferenceDefinitions[0], new LinkTarget("/s")));
      editor.setChecked(doc.taskListItems[0], false);
      editor.setChecked(doc.taskListItems[0], true);
      assert(editor.setText(doc.tables[0].rows[0].cells[0], "w|v"));
      assert(editor.setInfo(doc.codeBlocks[0], "ts"));
      assert(editor.setLabel(doc.footnoteDefinitions[0], "m"));
      assert(editor.setLabel(doc.footnoteReferences[0], "m"));
      assert(editor.length == 9) { editor.length.toString() };
      let edited = editor.toDocument() ?? panic();
      let expected = "## One\n\n- [x] task [a](/b)\n\n| x |\n|---|\n| w\\|v |\n\nTwo\n---\n\n```ts\nz\n```\n\n[r]: /s\nHi[^m].\n\n[^m]: Note.\n";
      assert(edited.asWritten == expected) { edited.asWritten };
      assert(doc.asWritten == text) { "the old document is unchanged" };
      assert(edited.footnoteReferences[0].definition?.label == "m") { "references follow" };
      assert(editor.setText(headings[0], "x"));
      assert(editor.toDocument() == null) { "setText and setLevel on one heading overlap" };
      test.assertPanics("a link has no setText") { ignore(editor.setText(doc.links[0], "x")); }
      let other = parseMarkdown("# One\n");
      let foreign = if (other.editor().setLevel(headings[1], 1)) { "accepted" } else { "refused" };
      assert(foreign == "accepted") { "setLevel alone can't tell" };
      let mixed = other.editor();
      assert(mixed.setLevel(headings[1], 1));
      test.assertPanics("toDocument checks views come from its document") { ignore(mixed.toDocument()); }
      assert((doc.editor().toDocument() ?? panic()).asWritten == text) { "no edits" };
    }

    test("the README's example: walk once, edit many, build once") {
      let doc = parseMarkdown("# Guide\n\nRead [this](start.md) and [that][t].\n\n[t]: /api\n");
      let editor = doc.editor();
      let all = doc.descendants;
      for (var i = 0; i < all.length; i += 1) {
        let view = all[i];
        when (view) {
          is Heading -> assert(editor.setLevel(view, view.level + 1));
          is Link -> if (view.style == "inline") {
            assert(editor.setDestination(view, new LinkTarget("https://x.test/${view.destination?.url ?? ""}")));
          };
          is LinkReferenceDefinition -> assert(editor.setDestination(view, new LinkTarget("https://x.test${view.destination.url}")));
          else -> do {};
        }
      }
      let written = (editor.toDocument() ?? panic()).asWritten;
      assert(written == "## Guide\n\nRead [this](https://x.test/start.md) and [that][t].\n\n[t]: https://x.test/api\n") { written };
    }
