# yaml-rt

[![Crates.io](https://img.shields.io/crates/v/yaml-rt.svg)](https://crates.io/crates/yaml-rt)
[![docs.rs](https://docs.rs/yaml-rt/badge.svg)](https://docs.rs/yaml-rt/latest/yaml_rt/)
[![CI](https://github.com/hdevalke/yaml-rt/actions/workflows/ci.yml/badge.svg?branch=main&event=push)](https://github.com/hdevalke/yaml-rt/actions/workflows/ci.yml)
[![Playground](https://img.shields.io/badge/playground-try_it_online-blue)](https://hdevalke.github.io/yaml-rt/)

`yaml-rt` is a YAML 1.2.2 parser and editor for Rust that keeps the original
source text intact. It is designed for tools that need to change YAML without
reformatting everything around the change: comments, whitespace, line endings,
scalar styles, directives, tags, anchors, aliases, document markers, and
original spelling are retained where practical.

Untouched documents are emitted byte-for-byte. Edits are applied as localized
source patches, so a changed value normally produces only the diff you asked
for.

Version 0.3 is suitable for production use within the guarantees and
limitations documented below. Public APIs may still evolve between 0.x
releases.

Parsing uses conservative resource limits by default so YAML from untrusted
sources cannot grow parser state without bound. The defaults accept sources up
to 64 MiB, one million lines and CST nodes, collection nesting to 1,024 levels,
alias chains to 256 jumps, and one million expanded semantic nodes per
operation. Use `ResourceLimits` with `YamlDoc::parse_with_limits` to lower or
raise those bounds. `ResourceLimits::unbounded()` is intended only for trusted
inputs and still enforces the `u32` bounds used by source spans and node IDs.

## Playground

Try the [yaml-rt command playground](https://hdevalke.github.io/yaml-rt/) to
query and edit YAML directly in a browser. It showcases every CLI operation,
exact RFC 6901 JSON Pointer targets, multi-target RFC 9535 JSONPath selection,
and transactional YAML or JSON patches while displaying the minimally changed
document beside the original. Both editors show line numbers, changed output
lines are highlighted, and gutter markers identify source lines removed by an
edit. Source-aware failures use the same rustc-style diagnostics as the CLI.

The playground runs the Rust parser and editor locally through WebAssembly.
Documents are not uploaded to a server. Its interface is plain HTML, CSS, and
JavaScript with a pinned CodeMirror bundle built into the deployed site.
The theme selector offers System (the default), Light, and Dark, and remembers
the choice in the browser. Editors and controls follow the selected theme.
The browser bundle uses CodeMirror language highlighting and Lezer token tags
to match YAML colors to the page palette; these dependencies do not affect the
Rust crates.
The input and output panels each have an optional Schema tab. Enter a JSON or
YAML schema to validate every input document and the resulting YAML after a
command. Input schema failures do not stop edits, so a command can repair an
invalid document. For `get` and `query`, the output schema checks each returned
value; `test` has no YAML output to validate. Browser schemas are entered as
text, so references requiring separate files are unavailable. These two
playground checks are independent of the CLI command preview.
The playground's `schema` command generates a copyable JSON Schema from one
input document; Use as input schema places it in the Input Schema tab. Several
examples include input and output schemas, and each
example keeps schema edits when you switch away and back; Reset restores its
original schemas.
Export copies or downloads a versioned YAML scenario with the input YAML, both
schemas, the selected operation and document, and every command field. Import
accepts pasted YAML or a `.yaml` file and reruns the scenario, including inputs
that intentionally contain invalid YAML or schemas. These snapshots stay local
to the browser, so they can be attached to bug tickets without a URL size limit.

## When to use yaml-rt

Use `yaml-rt` when you are building a configuration editor, migration tool,
formatter-aware automation, or command-line utility where preserving a human's
YAML matters. For ordinary typed data interchange where presentation does not
matter, the optional Serde integration provides a more conventional conversion
API.

## Installation

The facade crate enables typed-overlay derives by default:

```toml
[dependencies]
yaml-rt = "0.3.2"
```

Choose features explicitly when needed:

```toml
[dependencies]
yaml-rt = { version = "0.3.2", default-features = false }
# or
yaml-rt = { version = "0.3.2", features = ["serde"] }
```

Install the command-line editor with:

```sh
cargo install yaml-rt-cli --locked
```

The installed binary is named `yaml-rt`.

## Lossless editing

Parse a document, queue an edit, and render the minimally changed source:

```rust
use yaml_rt::{YamlDoc, YamlError};

fn main() -> Result<(), YamlError> {
    let input = "\
# local development
server:
  host: \"localhost\"
  port: 8080 # keep this comment
";
    let mut doc = YamlDoc::parse(input)?;
    doc.set_scalar(&["server", "port"], "9090")?;

    assert_eq!(
        doc.to_string(),
        "\
# local development
server:
  host: \"localhost\"
  port: 9090 # keep this comment
"
    );
    Ok(())
}
```

`YamlDoc::to_string()` previews the source with pending patches applied.
`YamlDoc::commit_edits()` reparses that result and makes it the new baseline for
subsequent edits.

`YamlDoc::replace_many_at()` applies one fragment to several JSON Pointers in
one transaction. Independent plain scalar replacements can share one parse.
The CLI and WebAssembly JSONPath `replace` commands use this API.

Mapping keys can be renamed without moving or reconstructing their entries.
`YamlDoc::rename_key_at()` accepts a JSON Pointer to the member value, while
`YamlDoc::rename_keys_at()` applies one decoded destination name to several
members transactionally. Key quoting changes only when required to keep the
new name a YAML string; entry position, values, comments, tags, anchors, and
surrounding whitespace remain source-owned.

Sequences have a focused, transactional editor. Its callbacks receive lossless
node handles, so filtering can use semantic values without reparsing snippets:

```rust
use yaml_rt::{JsonPointer, YamlDoc, YamlEditError, YamlFragment};

# fn example() -> Result<(), YamlEditError> {
let mut doc = YamlDoc::parse("items: [keep, remove]\n")?;
let items = doc.resolve_pointer(0, &JsonPointer::parse("/items")?)?;
doc.sequence_editor(items)?.retain(|doc, item| {
    doc.scalar_value(item).is_ok_and(|value| value != "remove")
})?;
assert_eq!(doc.as_source(), "items: [keep]\n");
let items = doc.resolve_pointer(0, &JsonPointer::parse("/items")?)?;
doc.sequence_editor(items)?.insert(1, &YamlFragment::parse("added")?)?;
assert_eq!(doc.as_source(), "items: [keep, added]\n");
let items = doc.resolve_pointer(0, &JsonPointer::parse("/items")?)?;
doc.sequence_editor(items)?.move_item(1, 0)?;
assert_eq!(doc.as_source(), "items: [added, keep]\n");
let items = doc.resolve_pointer(0, &JsonPointer::parse("/items")?)?;
doc.sequence_editor(items)?.sort_by(|doc, left, right| {
    doc.scalar_value(left).unwrap().cmp(&doc.scalar_value(right).unwrap())
})?;
assert_eq!(doc.as_source(), "items: [added, keep]\n");
# Ok(())
# }
```

The lower-level API exposes the lossless concrete syntax tree, semantic node
metadata, JSON Pointer operations, fragments, diagnostics with spans, and
patch-oriented editing primitives.

Plain and quoted scalar CST spans end at the scalar spelling, before trailing
separation and comments. Node properties are included when they are part of the
node's syntax.
Flow entries end at their last child or indicator. Empty flow values have
zero-width spans, and flow collection spans include their closing delimiters.
Extraction supplies braces when a flow sequence uses single-pair mapping syntax.
Block entry and collection CST spans cover multiline child content and end
before the final line break; block scalars retain that break for chomping.
Decoded block scalar values normalize physical line breaks to LF. The CST
preserves the original spelling and line endings.
Collection spans may start after indentation that their entry wrappers include.
`extract_node()`
includes a terminal block scalar's owned line break so extracted and copied
values keep their scalar semantics, including keep chomping. When an insertion
must terminate an unterminated keep-chomp scalar, strip chomping preserves its
value without the newly required separator newline.

Structured replacement can fill omitted values in block and flow entries. When
a replacement supplies no root anchor, the editor keeps the target's anchor.
A replacement that would break a surviving alias fails transactionally.

## Typed round-trip overlays

`YamlRt` maps Rust configuration models onto YAML without turning the
Rust value into the source of truth. Reading does not discard syntax, and
writing patches only modeled values unless configured otherwise.

Typed string edits preserve the decoded value exactly. When a block scalar's
current spelling cannot represent the new value, the writer adjusts its
chomping indicator or uses double-quoted escapes.

```rust
use yaml_rt::{FromYamlDoc, ToYamlDoc, YamlDoc, YamlError, YamlRt};

#[derive(Debug, PartialEq, Eq, YamlRt)]
struct Config {
    host: String,

    #[yaml(default = 8080)]
    port: u16,

    #[yaml(rename = "log-level")]
    log_level: String,
}

fn main() -> Result<(), YamlError> {
    let input = "\
host: \"localhost\"
port: 3000 # selected by the user
log-level: info
extra: keep-me
";
    let mut doc = YamlDoc::parse(input)?;
    let mut config = Config::from_yaml_doc(&doc)?;

    config.port = 9090;
    config.apply_to_yaml_doc(&mut doc)?;

    assert_eq!(
        doc.to_string(),
        "\
host: \"localhost\"
port: 9090 # selected by the user
log-level: info
extra: keep-me
"
    );
    Ok(())
}
```

Supported field attributes are:

- `rename = "yaml-key"`
- `alias = "legacy-key"`
- `default` and `default = expression`
- `comment = "Comment for inserted entries."`
- `skip`
- `skip_serializing_if = "path::to::predicate"`
- `flatten`
- `with = "module::path"`

Rust doc comments become comments for newly inserted entries when no explicit
`comment` attribute is present. Struct-level policies control unknown fields
with `preserve_unknown_fields` or `prune_unknown_fields`, and insertion order
with `insert_order = "append"` or `insert_order = "struct"`. Struct-level
`rename_all` supports `lowercase`, `snake_case`, `kebab-case`,
`SCREAMING_SNAKE_CASE`, `camelCase`, and `PascalCase`; an explicit field
`rename` takes precedence.

`flatten` accepts both nested derived structs and one catch-all
`BTreeMap<String, T>` or `HashMap<String, T>` across the recursively flattened
field graph. The catch-all map reads every entry not claimed by a canonical
field name, alias, skipped field, or nested flattened struct. Applying the
overlay synchronizes those entries exactly: existing entries are patched in
place, missing map keys are removed from YAML, and new keys are inserted
deterministically. A catch-all entry that collides with a modeled key is
rejected before edits are queued.

Single-field tuple structs are transparent automatically. Their inner value is
represented directly, so `struct Port(u16)` reads and writes `8080`, not a
mapping or tag. Multi-field tuple structs use fixed-length YAML sequences, and
unit structs use YAML null. Unnamed fields may use `yaml(with = "module")`.
Existing tuple elements are patched positionally, preserving block or flow
style and element presentation.

Enums use the same YAML representation as `yaml-rt-serde`: unit variants are
strings, and variants with data use local tags.

```rust
# use yaml_rt::YamlRt;
#[derive(YamlRt)]
#[yaml(rename_all = "lowercase")]
enum Mode {
    A,                          // a
    Value(u16),                 // !value 42
    Pair(u8, bool),             // !pair [1, true]
    Server { host: String },    // !server {host: api}
}
```

Enum variants support `rename` and repeated `alias`, plus `rename_all` on a
named-field variant to transform its payload keys. Enum-level `rename_all`
accepts `lowercase`, `snake_case`, `kebab-case`, `SCREAMING_SNAKE_CASE`,
`camelCase`, and `PascalCase`, following Serde's transformations.
Aliases are accepted when reading; new values emit the canonical name. An
existing alias spelling is retained while the variant stays the same.

Same-variant writes patch newtype payloads, tuple elements, and struct fields
incrementally. That retains scalar spelling, collection style, comments,
anchors, and unknown struct-variant fields. Switching variants replaces the
enum node deterministically, retains its anchor and surrounding entry comment,
and removes comments owned by the old payload.

Common configuration shapes are supported directly:

| Shape | Coverage |
| --- | --- |
| Scalars | `String`, `bool`, `char`, all signed and unsigned integer widths including 128-bit values, `f32`, and `f64` |
| Wrappers | `Option<T>`, `Box<T>`, and fixed arrays `[T; N]` |
| Collections | `Vec<T>`, `BTreeMap<String, T>`, and `HashMap<String, T>` |
| Structs | Named mapping structs, transparent newtypes, positional tuple structs, and null-valued unit structs |
| Enums | Unit, newtype, tuple, and named-field variants; data variants use local YAML tags |
| Nested models | Derived structs, newtypes, and enums inside the wrappers and collections above |
| Generics | Type, lifetime, and const generics with inferred field bounds and retained user `where` clauses |
| Document roots | Typed scalar, sequence, mapping, newtype, and enum roots |
| Presentation | Existing block and flow collections are patched in their original style |

Sequence elements are matched positionally. Existing elements retain comments,
unknown nested keys, anchors, tags, spelling, and style; appended elements use
deterministic formatting. Typed maps synchronize modeled keys exactly while a
derived struct still preserves unknown fields by default. A semantically
unchanged scalar is not rewritten, so spellings such as `TRUE` and `0x10`
survive. Missing and explicit-null `Option<T>` fields both read as `None`;
writing `None` emits `null` unless `skip_serializing_if` omits the field.

Use `with` when a field has a configuration representation different from its
Rust type. The adapter module declares a supported YAML representation and two
conversions:

```rust
use std::time::Duration;
use yaml_rt::YamlError;

mod duration_seconds {
    use super::{Duration, YamlError};

    pub type Repr = u64;

    pub fn from_yaml(value: Repr) -> Result<Duration, YamlError> {
        Ok(Duration::from_secs(value))
    }

    pub fn to_yaml(value: &Duration) -> Result<Repr, YamlError> {
        Ok(value.as_secs())
    }
}

# use yaml_rt::YamlRt;
#[derive(YamlRt)]
struct Service {
    #[yaml(with = "duration_seconds", rename = "timeout-seconds")]
    timeout: Duration,
}
```

`Repr` must implement `YamlValue + ToYamlFragment` and can be a scalar or a
collection. `rename`, `alias`, `default`, `comment`, and
`skip_serializing_if` continue to apply around a named-field adapter. Adapters
also work on transparent newtype fields and unnamed enum payload fields. See the
[`config_models` example](crates/yaml-rt/examples/config_models.rs) for nested
struct sequences, a flow-style update, optional/null fields, generics, and the
duration adapter together, and the
[`enum_overlays` example](crates/yaml-rt/examples/enum_overlays.rs) for
transparent newtypes and tagged enums.

`YamlRt` is a lossless overlay, not a general-purpose Serde data-model
implementation: it reads from an existing `YamlDoc` and applies localized
patches back to that same source. Serde conversion creates ordinary Rust
values and deterministic YAML when retaining the original presentation is not
required.

## Serde conversion

Enable the `serde` feature when source presentation does not need to survive a
typed conversion:

```rust
use serde::{Deserialize, Serialize};

#[derive(Debug, PartialEq, Serialize, Deserialize)]
struct Service {
    name: String,
    replicas: u16,
}

fn main() -> Result<(), yaml_rt::Error> {
    let service: Service = yaml_rt::from_str("name: api\nreplicas: 3\n")?;
    assert_eq!(
        service,
        Service {
            name: "api".to_owned(),
            replicas: 3,
        }
    );

    assert_eq!(
        yaml_rt::to_string(&service)?,
        "name: api\nreplicas: 3\n"
    );
    Ok(())
}
```

For dynamic YAML, the same feature exposes a `yaml_serde`-compatible value
model with ordered mappings, local tags, indexing, typed conversion, and
explicit merge-key expansion:

```rust
use yaml_rt::{Value, from_str, from_value, to_value};

# fn main() -> Result<(), yaml_rt::Error> {
let mut value: Value = from_str("service: {name: api, replicas: 2}\n")?;
value["service"]["replicas"] = Value::from(3);
assert_eq!(value["service"]["name"], "api");

let replicas: u16 = from_value(value["service"]["replicas"].clone())?;
assert_eq!(replicas, 3);
assert_eq!(to_value(vec![1_u8, 2])?[0], 1);
# Ok(())
# }
```

`Value`, `Number`, `Sequence`, `Mapping`, `Index`, `to_value`, and
`from_value` are available from `yaml-rt-serde` directly and through the
facade. `Number` additionally retains `i128` and `u128` values. Value
conversion resolves aliases and intentionally discards comments, anchors,
styles, and original scalar spelling. YAML `<<` keys remain ordinary mapping
entries until `Value::apply_merge()` is called.

Serde serialization generates new YAML with deterministic formatting. For
example, a field containing `"hello\nworld"` is written as a literal block.

```yaml
message: |-
  hello
  world
```

The serializer preserves trailing newlines and uses double-quoted escapes
for multiline keys and values containing carriage returns. Use a
`YamlRt` overlay on a `YamlDoc` when editing existing YAML to preserve its
comments, whitespace, and scalar styles.

## Command-line query and editor

The CLI queries YAML with RFC 9535 JSONPath and applies JSON Pointer operations
while preserving the rest of the document:

Invalid YAML is reported with a source excerpt and an underline at the failing
span, including the file path (or `<stdin>`), line, and column. The binary uses
standard terminal colors when stderr is interactive, stays plain when output is
redirected, and honors `NO_COLOR`.

Resolution errors expose YAML source spans when they identify concrete syntax,
including unresolved aliases reached through JSON Pointer or JSONPath.

Library users can render the same dependency-free diagnostic format directly:

```rust
use yaml_rt_core::{DiagnosticColor, YamlDoc};

let input = "items: [a, , b]\n";
let error = YamlDoc::parse(input).unwrap_err();
let rendered = error
    .render(input)
    .with_source_name("config.yaml")
    .with_color(DiagnosticColor::Never)
    .to_string();
assert!(rendered.contains("--> config.yaml:1:"));
```

```sh
# Find every service port and print JSON Pointer/value pairs.
yaml-rt query '$.services[*].port' config.yaml

# Validate one file, or recursively validate a directory.
yaml-rt validate config.yaml

# Validate each YAML document against a JSON or YAML schema file.
yaml-rt validate --schema config.schema.json config.yaml

# Infer a permissive JSON Schema from one YAML document.
yaml-rt schema config.yaml --output config.schema.json

# Read a node.
yaml-rt get /server/port config.yaml

# Read every matching node as a YAML document stream.
yaml-rt get --query '$.services[*].port' config.yaml

# Replace a value and print the edited document.
yaml-rt replace /server/port --value 9090 config.yaml

# Replace every node selected by JSONPath.
yaml-rt replace --query '$.services[*].port' --value 9090 config.yaml

# Rename a mapping key without moving its entry.
yaml-rt rename-key /server/old-name --to new-name config.yaml

# Give every selected mapping member the same new key name.
yaml-rt rename-key --query '$.services[*].legacy-port' --to port config.yaml

# Edit a file atomically in place.
yaml-rt add /server/debug --value true --in-place config.yaml

# Copy a complete YAML node from a file.
yaml-rt add /server/tls --value-file tls.yaml config.yaml

# Select the second document in a YAML stream.
yaml-rt get /name --doc 1 stream.yaml

# Apply several changes transactionally from YAML or JSON.
yaml-rt patch --patch-file changes.yaml --in-place config.yaml

# Recursively edit every .yaml or .yml file under a directory.
yaml-rt replace /server/port --value 9090 --in-place configs/
```

Available operations are `validate`, `schema`, `query`, `get`, `add`, `remove`, `replace`,
`rename-key`, `move`, `copy`, `test`, and `patch`. Query results are emitted in
nodelist order as one compact JSON Pointer/value pair per line. JSONPath
evaluation uses the YAML 1.2 core schema and validates the entire selected
document for JSON compatibility before selecting nodes. Non-string or duplicate
mapping keys and non-finite numbers anywhere in that document cause an error,
even outside the query target. Use an exact JSON Pointer to access a known path
in YAML that contains such values.

Each operation has a short alias: `v` for `validate`, `q` for `query`, `g` for
`get`, `a` for `add`, `d` for `remove`, `r` for `replace`, `k` for
`rename-key`, `m` for `move`, `c` for `copy`, `t` for `test`, and `p` for
`patch`.

`get`, `add`, `remove`, `replace`, `rename-key`, and `test` also accept
`--query QUERY` in place of their positional JSON Pointer. `get --query` emits
each match as a separate `---` YAML document in nodelist order. Query-targeted
mutations apply to all matched nodes transactionally and duplicate targets are
edited once. Removal and value replacement normalize overlapping ancestor and
descendant selections; key rename resolves all owning mapping entries before
editing, so nested keys can be renamed together. A mutation or `test` fails
when the query matches nothing, while `get` succeeds with empty output.

`rename-key` takes the decoded destination name through `--to KEY`. Every
selected node must be a mapping member, and every affected mapping must retain
unique final string keys. Plain, single-quoted, and double-quoted keys are
supported in both implicit and explicit-key syntax. Block-scalar, alias, and
complex key occurrences are rejected transactionally.

`patch` accepts an RFC 6902-style operation sequence through either
`--patch YAML` or `--patch-file FILE`. JSON patch documents are valid because
JSON is a subset of YAML; YAML syntax additionally permits complete YAML nodes
as operation values. Operations run in order against the selected document,
and the entire patch is rolled back if any operation or `test` fails.

An input may be a single file, a directory, or `-` for standard input. Omitting
the input scans the current directory. Directory inputs are searched
recursively for `.yaml` and `.yml` files using case-insensitive extensions;
hidden paths are included, symbolic links are skipped, and files are processed
in sorted relative-path order. A directory with no matching files succeeds
without output.

`validate` parses the complete YAML stream and produces no output when it is
valid. Empty and multi-document streams are accepted. Directory validation
continues after failures and reports each invalid file in the batch summary.
With `--schema` (`-s`), every document is also checked against one compiled
JSON Schema. Schema files can be JSON or YAML. Local file references are read
relative to the schema file; references requiring a network fetch fail.
YAML values outside the JSON data model, including non-string mapping keys,
duplicate keys, non-finite numbers, and recursive aliases, fail validation.

`schema <FILE>` requires one YAML document and prints a deterministic,
pretty-printed JSON Schema. It infers types, properties, and array items while
leaving properties optional and objects open. Use `--output` to write a file.

Batch `query` and `get --query` output identifies each input containing a match
with an `==> relative/path.yaml <==` header and a blank line between files;
files without matches produce no section. Pointer-based batch `get` identifies
every successful input. The `--output` option writes the same combined stream
to one file. Batch mutations
require `--in-place`; each file is replaced atomically only after its operation
succeeds. Failures are reported with relative paths, processing continues for
the remaining files, and the command exits unsuccessfully if any file or
directory traversal failed.

Single-file mutations write to standard output unless `--output` or
`--in-place` is used. Values passed with `--value` or `--value-file` must be
complete YAML nodes. `--patch-file -` reads the patch from standard input only
when the target YAML does not also use `-`; both inputs cannot use standard
input at once.

Run `yaml-rt help <operation>` for operation-specific arguments.

## Crates and features

| Package | Purpose | Published |
| --- | --- | --- |
| [`yaml-rt-core`](crates/yaml-rt-core/README.md) | Dependency-free source model, parser, CST, semantic graph, diagnostics, editor, and emitter | Yes |
| [`yaml-rt-rfc9535`](crates/yaml-rt-rfc9535/README.md) | Native RFC 9535 JSONPath parsing and evaluation over `YamlDoc` | Yes |
| [`yaml-rt-schema`](crates/yaml-rt-schema/README.md) | JSON Schema validation and permissive inference over `YamlDoc` | Yes |
| [`yaml-rt-derive`](crates/yaml-rt-derive/README.md) | `YamlRt` procedural derive | Yes |
| [`yaml-rt-serde`](crates/yaml-rt-serde/README.md) | Serde serializer and deserializer | Yes |
| [`yaml-rt`](crates/yaml-rt/README.md) | Facade re-exporting the public APIs | Yes |
| [`yaml-rt-cli`](crates/yaml-rt-cli/README.md) | `yaml-rt` command-line editor | Yes |
| [`yaml-rt-wasm`](crates/yaml-rt-wasm/README.md) | Filesystem-free command engine and browser bindings for the GitHub Pages playground | No |
| [`yaml-rt-bench`](crates/yaml-rt-bench/README.md) | Local comparison benchmarks | No |
| `fuzz` | Separate cargo-fuzz workspace | No |

## Fuzzing

Parser fuzzing uses `cargo-fuzz` 0.13.2 and a nightly Rust toolchain. The target
accepts UTF-8 text, exercises `YamlDoc::parse`, and requires every successful
parse to emit byte-identically, reparse successfully, and retain the same YAML
Test Suite event stream.

The `edit_yaml` and `apply_patch` targets exercise source-preserving edits and
RFC 6902 patch transactions. Failed operations must leave the source unchanged;
successful operations must emit YAML that reparses to the same event stream.

Generate the reproducible YAML Test Suite and hand-written seeds separately
from libFuzzer's evolving corpus, then start a bounded local run:

```sh
fuzz/scripts/seed_parse_yaml_corpus.sh
fuzz/scripts/seed_edit_yaml_corpus.sh
fuzz/scripts/seed_apply_patch_corpus.sh
mkdir -p fuzz/corpus/parse_yaml
mkdir -p fuzz/corpus/edit_yaml fuzz/corpus/apply_patch
cd fuzz
LSAN_OPTIONS=detect_leaks=0 cargo +nightly fuzz run parse_yaml \
  corpus/parse_yaml corpus/seeds/parse_yaml -- \
  -dict=parse_yaml.dict -max_len=8192 -timeout=10 -rss_limit_mb=1024 \
  -max_total_time=300
LSAN_OPTIONS=detect_leaks=0 cargo +nightly fuzz run edit_yaml \
  corpus/edit_yaml corpus/seeds/edit_yaml -- \
  -dict=edit_yaml.dict -max_len=8192 -timeout=10 -rss_limit_mb=1024 \
  -max_total_time=300
LSAN_OPTIONS=detect_leaks=0 cargo +nightly fuzz run apply_patch \
  corpus/apply_patch corpus/seeds/apply_patch -- \
  -dict=apply_patch.dict -max_len=8192 -timeout=10 -rss_limit_mb=1024 \
  -max_total_time=300
```

New coverage inputs are written only to the target's learned corpus directory;
regenerating canonical seeds does not remove them. Periodically minimize a
learned corpus before longer runs:

```sh
cd fuzz
LSAN_OPTIONS=detect_leaks=0 cargo +nightly fuzz cmin parse_yaml \
  corpus/parse_yaml -- -dict=parse_yaml.dict -max_len=8192
```

Reproduce and minimize a crash with a backtrace, then copy the minimized input
under a descriptive name into `fuzz/regressions/parse_yaml/` so CI replays it:

```sh
cd fuzz
LSAN_OPTIONS=detect_leaks=0 RUST_BACKTRACE=1 \
  cargo +nightly fuzz run parse_yaml artifacts/parse_yaml/<crash-file>
LSAN_OPTIONS=detect_leaks=0 cargo +nightly fuzz tmin parse_yaml \
  artifacts/parse_yaml/<crash-file>
cp artifacts/parse_yaml/<crash-file> \
  regressions/parse_yaml/<descriptive-name>.yaml
```

CI replays committed regressions for every target, fuzzes each target for 30
seconds on pushes and pull requests, fuzzes each for five minutes on
scheduled/manual runs, and uploads failure artifacts for reproduction.

The facade features are:

| Feature | Default | Effect |
| --- | --- | --- |
| `derive` | Yes | Re-exports `yaml_rt_derive::YamlRt` |
| `serde` | No | Re-exports the `yaml-rt-serde` conversion API |

`yaml-rt-core` has no third-party dependencies and retains the foundational RFC
6901 `JsonPointer` API. Its `YamlPatch` and `YamlPatchOperation` APIs parse and
transactionally apply RFC 6902-style operation sequences with full YAML values.
The independently usable `yaml-rt-rfc9535` crate depends on `regex` for the
standard `match()` and `search()` functions. Its JSONPath parser, semantic
evaluator, compatibility validator, and pointer construction operate directly
on `YamlDoc` without a generic JSON value dependency. Compact JSON rendering
remains private to `yaml-rt-cli`; the RFC 9535 crate is not re-exported by the
`yaml-rt` facade.

The schema crate reuses `yaml-rt-core` for JSON and YAML parsing and writes JSON
through its own small value model. `Schema::validate_pointer` checks a selected
YAML value while retaining source locations for diagnostics. Exact decimal
arithmetic uses decimal digits. Bundled 2020-12 meta-schemas are parsed and
indexed once per process; validation resources and dynamic scope remain local
to each validation.
`regex` checks patterns, `url` resolves references, `iri-string` and `idna` check
internationalized formats, and `jiff` checks dates and times. These dependencies
do not enter the core parser. The official JSON Schema Test Suite is pinned at
`third_party/json-schema-test-suite` and runs in CI.

## YAML 1.2.2 conformance

The parser is tested against all 402 cases in the YAML Test Suite tag
`data-2022-01-17` with LF, CRLF, and bare CR inputs. The harness compares
semantic JSON where fixtures provide it. The expected-failure list is empty.

The conformance harness is opt-in for ordinary package tests. A complete local
run uses the pinned submodule:

```sh
YAML_TEST_SUITE_RUN_ALL=1 \
YAML_TEST_SUITE_CHECK_JSON=1 \
cargo test -p yaml-rt-core --test yaml_test_suite
```

## Guarantees

- Parsing and emitting an untouched valid document is byte-identical.
- Local edits retain unrelated source bytes and aim for the smallest practical
  diff.
- Batch patches are transactional; a failing operation leaves the target
  document unchanged.
- User-visible syntax and diagnostics carry source spans.
- YAML streams, directives, tags, anchors, aliases, explicit document markers,
  collection styles, scalar styles, comments, whitespace, and line endings are
  represented by the lossless model.
- Typed round-trip overlays preserve unknown fields by default.

## Current limitations

- This is a round-trip editor, not a canonical YAML formatter.
- Editing an anchored node does not propagate the edit through aliases; aliases
  continue to refer to the same anchor in the emitted YAML.
- CLI `copy` and `move` reject cases where anchor ownership would become
  ambiguous or invalid.
- JSON Pointer lookup reports duplicate mapping keys and cannot address
  non-string mapping keys.
- Mapping-key rename supports plain, single-quoted, and double-quoted string
  key occurrences; block-scalar, alias, and complex keys are not rewritten.
- CLI and patch `test` operations compare YAML values using the supported YAML
  1.2 core scalar and collection model; they are not a general tag-aware
  application schema.
- JSON Schema 2020-12 validation passes the selected official core and format
  assertion cases, plus unknown-format annotation cases. The harness distinguishes
  validation failures from execution errors. Remote fetches, custom vocabularies,
  and ECMAScript regex compatibility remain outside this release; see
  [`docs/json-schema-conformance.md`](docs/json-schema-conformance.md).
- Serde `Value` conversion does not preserve presentation metadata and only
  expands merge keys when `Value::apply_merge()` is requested.
- Typed-overlay `flatten` has intentionally conservative combinations with
  field and struct policies; unsupported combinations produce derive errors.
- Typed mappings use string keys. Borrowed overlay fields and full Serde
  attribute compatibility remain future work.
- Enum data variants use local tags only. Internally tagged, adjacently tagged,
  externally mapped, and untagged enum representations are not implemented.
- Collection identity is positional for sequences. Mapping insertion accepts
  string keys only; newly inserted `HashMap` keys are sorted for deterministic
  output while existing source order is retained.
- The default nesting limit counts up to 1,024 collections on a path,
  including the root collection, block and flow collections, and implicit flow
  mappings. Deeper input is rejected with a span-aware parser diagnostic.

These constraints are checked rather than silently producing lossy or
surprising output.

## Stability

The 0.3 line is production-usable for the documented behavior. Patch releases
will preserve source and semantic behavior unless fixing a correctness or
safety issue. Because the project is pre-1.0, public Rust APIs and CLI details
may change in minor releases; such changes are documented in the changelog and
follow Conventional Commits.

## Architecture

The lossless CST remains the source of truth. Semantic information and typed
Rust values are overlays that read from it and queue source patches.
Document clones and nested typed overlays share the source, line indexes,
CST and semantic metadata through `Arc`. Each overlay has its own edit queue.
Hiding a tag in a nested overlay uses copy-on-write for the semantic metadata.
See
[`docs/architecture.md`](docs/architecture.md) for the component boundaries and
data flow. Block parsing advances a sequential line cursor over compact entry
and collection frames in one iterative state machine. Flow collections are
parsed left-to-right with a bounded explicit frame stack. Both machines
register semantic metadata directly in CST nodes during recognition, so deeply
nested input does not rely on call-stack recursion, no completed-CST semantic
pass is required, and each CST node is attached in its grammatical context
exactly once. Successful parses compact the CST arena when unused capacity
accounts for at least 4 KiB and 50% of the arena, reducing retained memory for
inputs whose node count is poorly predicted by their line count.

## Roadmap

Near-term work focuses on expanding ergonomic edit operations, richer
schema-aware scalar handling, broader typed-overlay shapes, sustained fuzzing,
and performance profiling while retaining zero dependencies in the core crate.

## Development

The workspace requires Rust 1.96 or newer and tests the latest stable toolchain.
Useful release-readiness commands are:

```sh
cargo fmt --all -- --check
cargo test --workspace --all-features --locked
cargo clippy \
  -p yaml-rt-core -p yaml-rt-derive -p yaml-rt-serde \
  -p yaml-rt -p yaml-rt-cli -p yaml-rt-wasm \
  --all-targets --all-features --locked -- -D warnings
RUSTDOCFLAGS="-D warnings" \
  cargo doc --workspace --all-features --no-deps
```

Published crates are versioned independently. Developers review package versions
and per-package changelogs in Git; package-specific tags publish only the selected
crate. Only `yaml-rt-cli` releases produce standalone binaries. The root changelog
archives earlier synchronized releases. See [`RELEASING.md`](RELEASING.md) for
preparation, validation, tagging, and recovery commands. Use
`./scripts/release prepare-all auto --dry-run` to preview a batch of changed
packages with per-package Convco versions and automatically generated changelogs, and
`./scripts/release tag-all --dry-run` to preview sequential tagging
after preparing their versions and changelogs.

## License

Licensed under either the [Apache License, Version 2.0](LICENSE-APACHE) or the
[MIT license](LICENSE-MIT), at your option.
