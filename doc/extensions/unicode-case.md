# Unicode case conversion for the CEL strings extension

**Status** — Proposal for review by the CEL Language Council.

## Motivation

An application that generates labels from city names can use
`city.upperAscii()` to turn `Paris` into `PARIS`. The same expression turns
`Zürich` into `ZüRICH` and leaves `Москва` unchanged. Today, applications
that need uppercase labels in multiple scripts have to preprocess the data
or register a custom function in each CEL environment.

We propose adding `lower()` and `upper()` in a new version of the opt-in
strings extension. Applications that already define these names can
pin the previous extension version to avoid a conflict. The behavior of
`lowerAscii()` and `upperAscii()` stays unchanged.

## Proposed behavior

| Signature | Overload ID | Unicode operation |
| --- | --- | --- |
| `string.lower() -> string` | `string_lower` | `toLowercase` (R2) |
| `string.upper() -> string` | `string_upper` | `toUppercase` (R1) |

Both methods must apply [Unicode 16.0.0 Default Case Conversion][unicode]
(Section 3.13.2) to the entire input string. They use full mappings and
evaluate context rules against the original input. The result must be
independent of the host locale. Neither method applies language-specific
tailoring, normalization or case folding.

The [Unicode 16.0.0 Character Database][ucd] determines both mappings and
character properties. A code point with no applicable mapping in the
requested direction passes through unchanged. This includes code points
unassigned in Unicode 16.0.0. Their Unicode 16.0.0 properties also apply
when evaluating the context of neighboring characters.

### Why full mappings?

A label such as `Straße` needs the expansion `ß` → `SS` to produce
`STRASSE`. Greek lowercase sigma depends on context. The same `Σ` becomes
`ς` in `ΟΣ` and `σ` in `ΟΣΑ`. Simple, one-to-one mappings cannot express
both behaviors.

Conversion can change `size()` and lose information. For example,
`'Straße'.upper().lower()` yields `'strasse'`. With Unicode 16.0.0, each
input code point produces at most three output code points. Evaluators
can use this bound when estimating result size.

## Portability and versioning

The [earlier CEL-Go discussion][discussion] raised concerns about
inconsistent results across implementations. A fixed locale alone is
insufficient. For example, Java's `String.toLowerCase(Locale.ROOT)` on
JDK 21 converts `A1Σ` to `a1ς`. Unicode's `Final_Sigma` rule (Table 3-17)
requires `a1σ` because the digit separates the sigma from the cased
letter. Upgrading a runtime can also change the Unicode data it uses.

The first version of the strings extension to offer these methods must
preserve Unicode 16.0.0 results across toolchain, library and operating
system upgrades. Adopting different mappings or context rules requires a
new extension version. Applications using the earlier version must retain
their original results.

### Implementation example using ICU 77.1

[ICU 77.1][icu] provides Unicode 16.0.0 data and supports Java 8. The
following whole-string APIs use the root locale and give implementations
a common way to check their results. Implementations may use any library
or algorithm that satisfies the behavior above.

| Runtime | Library | Root-locale calls |
| --- | --- | --- |
| Java | ICU4J 77.1 | `UCharacter.toLowerCase(Locale.ROOT, s)` and `UCharacter.toUpperCase(Locale.ROOT, s)` |
| C++ | ICU4C 77.1 | `s.toLower(icu::Locale::getRoot())` and `s.toUpper(icu::Locale::getRoot())` |
| Go | ICU4C 77.1 via its C API | Open a case mapper with `ucasemap_open("", 0, &status)` and call `ucasemap_utf8ToLower` or `ucasemap_utf8ToUpper` |

Package ICU 77.1 with its matching data and verify the loaded Unicode
version when registering the extension. ICU4J exposes this version through
`UCharacter.getUnicodeVersion()` and ICU4C through `u_getUnicodeVersion()`.
An implementation should decline to register these methods if it cannot
guarantee Unicode 16.0.0 results. Falling back to host case conversion
could silently change the result of a CEL expression.

ICU4J adds a dependency to the Java runtime. Go can use cgo or load ICU4C
dynamically with [purego][purego]. Both approaches require a native ICU
library. A Go implementation that needs a self-contained binary can use
the same Unicode rules and shared tests without depending on ICU.

## Proposed conformance cases

Each expression should evaluate to `true` in [cel-conformance][tests],
including on a host configured with a Turkish default locale.

```cel
'Zürich'.upperAscii() == 'ZüRICH'
'Zürich'.upper() == 'ZÜRICH'
'Москва'.upper() == 'МОСКВА'
'Hello, МИР! 😁'.lowerAscii() == 'hello, МИР! 😁'
'Hello, МИР! 😁'.lower() == 'hello, мир! 😁'
'ΟΣ'.lower() == 'ος'
'ΟΣΑ'.lower() == 'οσα'
'A1Σ'.lower() == 'a1σ'
'\u0345Σ'.lower() == '\u0345σ'
'Straße'.upper() == 'STRASSE'
'ﬃ'.upper() == 'FFI'
'I'.lower() == 'i'
'i'.upper() == 'I'
'İ'.lower() == 'i\u0307'
'E\u0301'.lower() == 'e\u0301'
''.lower() == ''
''.upper() == ''
```

These cases distinguish Unicode 16.0.0 from adjacent releases. Unicode 16.0
added the Cyrillic Tje pair. Unicode 17.0 added the uppercase mapping for
U+A7D3 and assigned U+A7CE, which affects the context of a following sigma.

```cel
'\u1C89'.lower() == '\u1C8A'
'\u1C8A'.upper() == '\u1C89'
'\uA7D3'.upper() == '\uA7D3'
'\uA7CEΣ'.lower() == '\uA7CEσ'
```

[unicode]: https://www.unicode.org/versions/Unicode16.0.0/core-spec/chapter-3/
[ucd]: https://www.unicode.org/Public/16.0.0/ucd/
[icu]: https://unicode-org.github.io/icu/download/77.html
[discussion]: https://github.com/cel-expr/cel-go/issues/370#issuecomment-649636575
[purego]: https://github.com/ebitengine/purego
[tests]: https://github.com/cel-expr/cel-conformance
