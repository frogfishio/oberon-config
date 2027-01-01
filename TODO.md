# Config · typed overlays with source provenance

Phase 6 proposal. Depend on TOML and stdlib. Application policy lives in
a schema. Keep the core independent of the CLI package and process globals.
Provide an optional driver for files and Process.Environment.

## First use

```oberon
Config.Init(schema);
ASSERT(Config.Integer(schema, "server.port", 8080, 1, 65535) = Config.Ok);
ASSERT(Config.EnvironmentKey(schema, "server.port", "SERVICE_PORT") = Config.Ok);
status := Config.Resolve(schema, inputs, settings, issue);
IF status = Config.Ok THEN
  ASSERT(Config.GetInt(settings, "server.port", port));
  ASSERT(Config.Origin(settings, "server.port", source))
END
```

Inputs contain a parsed TOML snapshot and explicit environment and argument
overlays. A consumer can translate its CLI result into these overlays. No
ambient reading of every environment variable or command-line argument.

## Proposed surface

```oberon
PROCEDURE Override*(VAR inputs: Inputs; layer: INTEGER; key, value: STRING;
                    index: INTEGER): INTEGER;
PROCEDURE Resolve*(schema: Schema; inputs: Inputs; VAR result: Settings;
                   VAR issue: Issue): INTEGER;
PROCEDURE Origin*(settings: Settings; key: STRING; VAR source: Source): BOOLEAN;
PROCEDURE GetBool*(settings: Settings; key: STRING; VAR value: BOOLEAN): BOOLEAN;
PROCEDURE GetText*(settings: Settings; key: STRING; VAR value: STRING): BOOLEAN;
```

- Apply defaults, then TOML, then named environment variables, then explicit
  command-line values. A missing variable allows fallback. A present empty
  value must be validated. Reject duplicates within one layer. Reject unknown
  keys, ambiguous schema paths and type changes. Start with unquoted ASCII
  dotted paths and reserve quoted literal key support for a typed path API.
- Validate every supplied value even if a higher-priority layer overrides
  it. Distinguish Missing, Empty, Range, WrongType, InvalidInput and SourceError.
  Preserve the winning source with file path and line, environment name or
  zero-based argument index. Never include secret values in an Issue.
- Bound schema entries, file bytes, overlay count and text lengths. Build
  the new snapshot independently and publish only on complete success.
  Retain managed text or owned arena bytes across file close and parser reuse.
  Keep the previous snapshot available to a caller whose reload failed.
- Agree with TOML on source spans, duplicate diagnostics and typed values
  before wiring a production file provider. Keep synthetic overlays runnable
  before real filesystem and environment tests.

## Delivery checks

- [ ] Layer port values 8080, 9000, 9001 and 9002. Remove each winner and
  verify both the next value and its source.
- [ ] Reject an explicitly empty environment port, duplicate file key with
  both line numbers and an out-of-range argument. Preserve previous settings.
- [ ] Exercise a missing optional file separately from a denied file. Force
  a read failure and cleanup failure while retaining the primary diagnostic.
- [ ] Reload after reusing scratch, then confirm old and new managed strings
  remain independent. Redact a secret in every error and origin display.

## Oberon Patterns review

The bounded snapshot and explicit source inputs follow the ecosystem handbook: retain values independently of caller scratch, report failure without replacing committed output, and keep OS access at the boundary. Revisit when adding providers or borrowed storage.
