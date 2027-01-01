# Config for Oberon

Config combines already parsed, typed configuration values. Callers provide file,
environment and argument inputs; this package does not read the OS, parse files,
or expand environment variables. Resolution validates every input, including
lower-priority values, before replacing the previous settings.

## Getting started

```sh
curl -fsSL https://get.gritpack.org/install/gritpack | sh
export PATH="$HOME/.frogfish/gritpack/bin:$PATH"
gritpack install oberon
oberon new demo
cd demo
gritpack add @oberon/config '=0.1.0'
gritpack add @oberon/stdlib '=1.0.0'
```

Put this in `src/main.ob`:

```oberon
(* SPDX-FileCopyrightText: Copyright (C) Alexander R. Croft *)
(* SPDX-License-Identifier: MIT *)
MODULE Main;
IMPORT Config, IO, Console := IO.Console, Text;
PROCEDURE main(): INTEGER;
VAR schema: Config.SchemaState; inputs: Config.InputState; settings: Config.ResultState;
  declarations, values, result, scratch: ARRAY 1 OF Config.Entry; seen: ARRAY 1 OF SET;
  issue: Config.Issue; port: INTEGER;
BEGIN
  ASSERT(Config.InitWith(schema, declarations)); ASSERT(Config.ClearWith(inputs, values));
  ASSERT(Config.ClearResultWith(settings, result));
  ASSERT(Config.IntegerWith(schema, declarations, "server.port", 8080, 1, 65535) = Config.Ok);
  ASSERT(Config.PutWith(inputs, values, Config.Environment, "server.port", Config.Int, 9000, 0) = Config.Ok);
  ASSERT(Config.ResolveWith(schema, declarations, inputs, values, settings, result, scratch, seen, issue) = Config.Ok);
  ASSERT(Config.GetIntWith(settings, result, "server.port", port));
  ASSERT(Console.PrintLine("port " + Text.FromInt(port)) = IO.Ok)
RETURN 0 END main;
END Main.
```

`oberon run` prints:

```text
port 9000
```

## Reference

`Schema`, `Inputs`, `Settings`, and `Issue` hold declarations, overlays, resolved
values, and error details. `Init` resets a schema; `Clear` resets inputs.
`Integer`, `Boolean`, and `String` declare defaults. Integers use inclusive
bounds. Keys are nonempty dotted paths with nonempty ASCII bare segments (letters, digits, `_`, or `-`), and a path cannot
also name an ancestor of another path. Duplicate or conflicting declarations
return `Duplicate`; malformed paths return `InvalidInput`.

`Put` adds an `Int` or `Bool` value (Boolean uses 0 or 1); `PutText` adds a
`Text` value. Their layer is `File`, `Environment`, or `Argument`, with a
caller-chosen nonnegative index recorded for diagnostics. A layer cannot repeat a key or
its ancestor. `Resolve` validates every entry against its schema and then
replaces settings atomically. Priority is `Argument`, `Environment`, `File`,
then `Default`, independent of insertion order. It returns `Ok`, `InvalidInput`
for unknown keys, `WrongType`, or `Range`. On failure `Issue` identifies code,
key, layer and index and the previous settings remain available. On success the
issue is cleared. `GetInt`, `GetBool`, `GetText`, and `Origin` return FALSE and
leave output arguments unchanged for a missing or wrong-type key.

`EnvironmentKey(schema, key, name)` binds an explicit environment name to a schema key. `Override(inputs, Environment, name, value, index)` supplies that variable; `Override` with `Argument` takes a schema key. No ambient environment is read. Integers accept an optional sign and decimal digits only, with signed 64-bit overflow rejected; booleans accept exactly `true` or `false`; text retains its contents, including empty text. Empty numeric or boolean overrides are invalid. Every supplied value is validated before precedence is applied. Duplicate values for the same setting in one layer are refused, including an alias and typed key.

`FileSource(inputs, key, name)` attaches or replaces a source filename on an already-added file entry identified by its schema key; its line index remains the index supplied with that entry. `OriginName(settings, key, name)` retrieves a winning file or environment source name, and preserves its output if none exists. `Origin` retains its existing layer and index API.

## Caller-owned storage

`SchemaState`, `InputState`, and `ResultState` bind separate arrays of opaque
`Entry` values with `InitWith`, `ClearWith`, and `ClearResultWith`. Each returns
FALSE on an array-length mismatch and leaves its state unchanged. Retain the
same array and its contents for each bound state; equal-sized replacement arrays
cannot be detected. Use disjoint schema, input, result, scratch, and seen arrays.
Do not copy a live state and mutate both copies against the same storage.

`IntegerWith`, `BooleanWith`, `StringWith`, and `EnvironmentKeyWith` take the
schema state and array before the same arguments as their legacy names.
`PutWith`, `PutTextWith`, `OverrideWith`, and `FileSourceWith` likewise take
the input state and array. `ResolveWith(schemaState, schemaEntries, inputState,
inputEntries, resultState, resultEntries, scratchEntries, seen, issue)` needs
result, scratch and seen capacities at least as large as the schema count. A
short or mismatched array returns `InvalidInput` without changing result or issue.
Validation errors update issue but preserve the entire previous result. Scratch
is temporary and its retained string references are released before return.
`GetIntWith`, `GetBoolWith`, `GetTextWith`, `OriginWith`, and `OriginNameWith`
take the result state and array, then the same arguments as their legacy names.
Reset releases retained strings; resolving a smaller schema releases old result
entries. Managed strings are retained by the entries, so the caller may reuse
its original string variables. String creation remains the caller's concern.

The caller-owned API has no fixed key or text length ceiling; available STRING
storage and entry arrays determine capacity. The legacy `Schema`, `Inputs`, and
`Settings` interfaces retain 64 settings, 256 inputs, 128-character keys and
256-character text for compatibility. See [LIMITS.md](LIMITS.md). Both paths
validate ASCII bare key segments and reject ambiguous dotted paths. Resolution
uses O(schema entries × input entries) comparisons; inserting entries also
checks existing keys. Strings are managed; this is not a heap-free library.

## Running the tests

```sh
git clone https://github.com/frogfishio/oberon-config
cd oberon-config
gritpack sync
oberon run --member tests
```

Success exits zero without output.

## Learn more

[oberonlang.org](https://oberonlang.org) documents the language; [gritpack.org](https://gritpack.org/install/) documents package installation.

## Licence

MIT, copyright Alexander R. Croft, published by Frogfish LLC. See [LICENSE](LICENSE).

## Supplying parsed TOML

A caller using a TOML parser can extract a typed integer from `server.port`
and explicitly pass it to `Put(inputs, Config.File, "server.port", Config.Int,
port, line)`. Check the parser result before inserting it. Config does not
depend on a TOML parser or read files itself.
