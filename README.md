# xml-emela

Read and write XML 1.0 strings in Emela.
The lexer uses [regex-emela v0.1.0](https://github.com/kanaru0928/regex-emela/tree/v0.1.0) to validate XML names and encoding names.
`Lib.parse` returns the root `Element` or raises `SyntaxError(message, offset)`.
The zero-based offset counts Unicode code points in the original string.

## Reading literal names

Run this example as a test in this repository with `emela test`.

```emela
import Lib.{Child, Text}
import Std.Map

@test
fn read_message() {
  root = Lib.parse("<p lang='en'>Hello <b>XML</b>!</p>")
  assert root.name == "p"
  assert Map.get(root.attributes, "lang") == Some("en")
  root.children match {
    [Text("Hello "), Child(element), Text("!")] -> assert element.name == "b"
    _ -> panic("unexpected message")
  }
}
```

Use `Lib.parse_with_limits(source, limits)` to apply limits to the same `Element` tree.
Both functions keep prefixes such as `p:title` and treat namespace declarations as ordinary attributes.
Use `parse_resolved` when prefixes must be declared and resolved.

## Reading and writing expanded names

`Lib.parse_resolved(source, limits)` returns a `ResolvedElement`.
Each `Name(uri, local)` compares by namespace URI and local name, so different prefixes bound to the same URI compare equal.
Use `""` for no namespace.
A default namespace applies to unprefixed element names only.
The reader rejects undeclared prefixes and duplicate expanded attribute names with `SyntaxError`.

```emela
import Lib.{Limits, Name, ResolvedElement, ResolvedText}
import Std.Map

@test
fn write_item() {
  limits = Limits(max_bytes: 16 * 1024 * 1024, max_depth: 128)
  item = ResolvedElement(
    name: Name("urn:shop", "Item"),
    attributes: Map.from_list([(Name("", "key"), "a&b")]),
    children: [ResolvedText("x<y")],
  )
  xml = Lib.write(item, limits)
  assert xml == "<ns1:Item xmlns:ns1=\"urn:shop\" key=\"a&amp;b\">x&lt;y</ns1:Item>"
  root = Lib.parse_resolved(xml, limits)
  assert root.name == Name("urn:shop", "Item")
  assert Map.get(root.attributes, Name("", "key")) == Some("a&b")
}
```

Use `ResolvedChild(element)` and `ResolvedText(value)` in document order for mixed content.
`Lib.write` escapes text and attribute values and raises `WriteError(message)` for invalid names, invalid XML characters or exceeded limits.
It generates namespace declarations as needed and reuses prefixes in scope.
The expanded tree discards original prefixes and declarations.
Text and attribute values such as `xsi:type="p:Item"` are plain strings, so a prefix used only in a value may lose its binding on serialization.

## Limits

`Limits(max_bytes, max_depth)` sets inclusive limits.
Only `Lib.parse(source)` has no caller-specified limits.
The example uses 16 MiB and 128 levels as caller choices.

- The reader checks the UTF-8 size of the original string, including any BOM, before lexing.
  It checks depth at each opening tag and reports limit violations as `SyntaxError`.
- The writer counts UTF-8 bytes after escaping, including markup and generated namespace declarations, before appending each part.
- The root has depth 1, including an empty root.
  `<r>本</r>` needs 10 bytes and `<r><a/></r>` needs depth 2.

## Reading rules

- Pass a decoded string containing one root element.
  An initial BOM and an XML 1.0 declaration are optional.
  The encoding declaration does not trigger byte conversion.
- Children preserve document order and whitespace.
  CDATA contributes literal text.
  Comments and processing instructions are skipped and may separate adjacent text nodes.
- Decimal and hexadecimal character references and the five predefined XML entities are decoded.
  DTDs and custom entities are rejected.

The parser builds the entire tree in memory.
The writer returns a complete string.

## Development

Use Emela 0.29.2 and run `emela pome install`, `emela check`, `emela fmt --check src test` and `emela test`.
