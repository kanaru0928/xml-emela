# xml-emela

Read XML strings in Emela.
The lexer uses [regex-emela v0.1.0](https://github.com/kanaru0928/regex-emela/tree/v0.1.0) to validate XML names and encoding names.
`Lib.parse` returns the root `Element` or raises `SyntaxError(message, offset)`.
The zero-based offset counts Unicode code points in the original string.

## Example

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

## Reading rules

- Pass a decoded string containing one root element.
  An initial BOM and an XML 1.0 declaration are optional.
  The encoding declaration does not trigger byte conversion.
- Children preserve document order and whitespace.
  CDATA contributes literal text.
  Comments and processing instructions are skipped and may separate adjacent text nodes.
- Decimal and hexadecimal character references and the five predefined XML entities are decoded.
  DTDs and custom entities are rejected.
- Names preserve prefixes such as `p:title`.
  Namespace declarations remain ordinary attributes and prefixes are not resolved to URIs.

The parser builds the entire tree in memory.
Serialization is planned.

## Development

Use Emela 0.29.2 and run `emela pome install`, `emela check`, `emela fmt --check src test` and `emela test`.
