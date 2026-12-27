# @oberon/config

Typed settings for a program. A value comes from its default, a TOML file, an environment variable or the command line.
The later one wins. Every value is checked, and every setting knows where its value came from.

```oberon
(* A service reads its settings: defaults, then service.toml if it exists,
   then environment variables, then what the command line said. *)
MODULE Main;
IMPORT Config, System := Config.System, Console := IO.Console;

PROCEDURE Declare(VAR c: Config.Schema);
BEGIN
  Config.Integer(c, "server.port", 8080, 1, 65535);  Config.Environment(c, "server.port", "SERVICE_PORT");
  Config.Text(c, "server.host", "localhost", 1, 253);
  Config.Real(c, "server.timeout", 30.0, 0.1, 600.0);   (* seconds *)
  Config.Choice(c, "log.level", "info", "debug|info|warning");
  Config.Text(c, "db.password", "", 0, 100);         Config.Environment(c, "db.password", "SERVICE_DB_PASSWORD");
  Config.Secret(c, "db.password")
END Declare;

(* The same without a file or an environment, as in a test. *)
PROCEDURE Offline;
VAR c: Config.Schema; in: Config.Inputs; settings: Config.Settings; err: Config.Error;
BEGIN
  Declare(c);
  Config.SetFile(in, "service.toml", """
    log.level = "debug"

    [server]
    port = 9000
    timeout = 2
    """);
  Config.AddVariable(in, "SERVICE_PORT", "9001");
  ASSERT(Config.Load(c, in, settings, err) = Config.Ok);
  ASSERT(Config.GetReal(settings, "server.timeout") = 2.0);
  ASSERT(Config.Origin(settings, "server.timeout") = "service.toml, line 5");
  ASSERT(Config.Origin(settings, "server.port") = "environment variable SERVICE_PORT")
END Offline;

PROCEDURE main(): INTEGER;
VAR schema: Config.Schema; line: Config.Inputs; settings: Config.Settings; err: Config.Error; exit: INTEGER;
BEGIN
  Offline; Declare(schema);
  Config.AddOverride(line, "server.port", "9002");   (* from --port 9002, say *)
  exit := 0;
  IF System.LoadOptional(schema, "service.toml", line, settings, err) # Config.Ok THEN
    exit := 1 + Console.ErrorLine(Config.Explain(err))
  ELSE
    ASSERT(Config.GetInt(settings, "server.port") = 9002);
    ASSERT(Config.Origin(settings, "server.port") = "the command line");
    ASSERT(Config.GetText(settings, "server.host") = "localhost");
    ASSERT(Console.PrintLine("listening on " + Config.GetText(settings, "server.host") + ":" +
                             Config.Show(settings, "server.port")) = 0);

    (* A failed reload changes nothing. *)
    Config.AddOverride(line, "log.level", "loud");
    ASSERT(System.LoadOptional(schema, "service.toml", line, settings, err) = Config.InvalidChoice);
    ASSERT(Config.Explain(err) =
           "log.level from the command line: must be one of debug, info, warning, not \"loud\"");
    ASSERT(Config.GetText(settings, "log.level") = "info")
  END
RETURN exit
END main;
END Main.
```

A wrong value gives one sentence that says what to repair:

```text
server.port from environment variable SERVICE_PORT: must be from 1 to 65535, not "70000"
server.prot from service.toml, line 3: there is no such setting
service.toml, line 5, column 1: the key server.port is already defined on line 3
```

## Install

The commands below use a Unix shell. Gritpack shows you the [Oberon](https://oberonlang.org) compiler licence and asks you to accept it.

```sh
curl -fsSL https://get.gritpack.org/install/gritpack | sh
export PATH="$HOME/.frogfish/gritpack/bin:$PATH"
gritpack install oberon
oberon new demo
cd demo
gritpack add @oberon/config 1.0.0
gritpack add @oberon/stdlib 1.0.0
gritpack add @oberon/toml 1.0.1
```

Then put the program above in `src/main.ob` and run it with `oberon run`.

## The file

The file is TOML 1.0 or 1.1, read by `@oberon/toml`. The key `server.port` is `port` in the table `server`, however that is written:

```toml
log.level = "debug"

[server]
port = 9000
timeout = 2          # a whole number is fine for a real setting
```

A dot inside quotes does not separate: `"server.port" = 9000` is one key with a dot in it, and is refused as unknown.
A setting cannot be a date. For arrays and tables of any names see [Sections](#sections). A table that holds no setting is
an error too, since its name is probably misspelt.

## Declaring settings

```oberon
PROCEDURE Integer*(VAR c: Schema; key: STRING; default, low, high: INTEGER);
PROCEDURE Real*(VAR c: Schema; key: STRING; default, low, high: REAL);
PROCEDURE Boolean*(VAR c: Schema; key: STRING; default: BOOLEAN);
PROCEDURE Text*(VAR c: Schema; key, default: STRING; shortest, longest: INTEGER);   (* in characters *)
PROCEDURE Choice*(VAR c: Schema; key, default, choices: STRING);                    (* "debug|info|warning" *)
PROCEDURE Section*(VAR c: Schema; key: STRING);                                     (* see Sections *)
PROCEDURE Environment*(VAR c: Schema; key, variable: STRING);
PROCEDURE Secret*(VAR c: Schema; key: STRING);
PROCEDURE Required*(VAR c: Schema; key: STRING);
PROCEDURE Check*(c: Schema; VAR err: Error): INTEGER;
```

These calls cannot fail on the spot, so none needs a check. The schema remembers the first mistake, such as a key declared
twice, an unknown key, or a default outside its limits. Every load then refuses with `InvalidSchema` and names it, before
it reads anything. `Check` asks the same question in a test.

A key is made of names joined by dots. A name has letters, digits, `-` and `_`. `server` and `server.port` cannot both be
settings. A `Required` setting must get a value from some layer. Its default is neither used nor checked.

## Loading

`Config.System` reads the real file and the variables that the schema names, and no others.

```oberon
PROCEDURE Load*(c: Schema; path: STRING; overrides: Inputs; VAR result: Settings; VAR err: Error): INTEGER;
PROCEDURE LoadOptional*(c: Schema; path: STRING; overrides: Inputs; VAR result: Settings; VAR err: Error): INTEGER;
PROCEDURE ReadFile*(VAR in: Inputs; path: STRING; VAR err: Error): INTEGER;
PROCEDURE ReadEnvironment*(c: Schema; VAR in: Inputs; VAR err: Error): INTEGER;
```

`Load` needs the file and gives `FileMissing` without it. `LoadOptional` goes on without it. A file that is there but
cannot be read, or is wrong, is an error for both.

`Config` itself touches no file and no environment. Hand it the inputs, in any order, for example in a test:

```oberon
Config.SetFile(in, "service.toml", "server.port = 9000");   (* SetFileBytes takes BYTES *)
Config.AddVariable(in, "SERVICE_PORT", "9001");
Config.AddOverride(in, "server.port", "9002");
status := Config.Load(schema, in, settings, err);
```

A load gives a whole new `Settings`, or leaves the old one as it was. Reload into the same variable. `Schema`, `Inputs` and
`Settings` are plain values: assign them, keep them, never close them. `Config.Reset(in)` empties the inputs.

- Every supplied value is checked, also one that a higher layer replaces.
- An unknown key in the file or in an override is an error. So is a value given twice in one layer.
- A variable that the schema does not name is ignored, because the environment is full of them.
- A variable that is set but empty is a value. Only a text whose shortest length is 0 accepts it.
- The first error is reported: declarations, then the file from top to bottom, the variables, the overrides, then required
  settings. A file that is not TOML gives that error before any other.

How a value is written in a variable or an override, without spaces around it:

| Type | Written as |
|---|---|
| Integer | Decimal digits with an optional sign: `9001`, `-5` |
| Real | `0.25`, `25e-2`, `3` |
| Boolean | `true`, `false`, `1` or `0`; upper and lower case are the same |
| Text | The characters themselves, without quotes |
| Choice | Exactly one of the choices |

In the file a type is never guessed: `"80"` is not a number and `1` is not `true`.

## Reading settings

```oberon
PROCEDURE GetInt*(s: Settings; key: STRING): INTEGER;      (* GetReal, GetBool; GetText for a text or a choice *)
PROCEDURE Origin*(s: Settings; key: STRING): STRING;       (* "service.toml, line 3" *)
PROCEDURE Show*(s: Settings; key: STRING): STRING;         (* for people; a secret is "(secret)" *)
PROCEDURE GetSource*(s: Settings; key: STRING; VAR source: Source);
PROCEDURE Has*(s: Settings; key: STRING): BOOLEAN;
PROCEDURE Count*(s: Settings): INTEGER;
PROCEDURE KeyAt*(s: Settings; index: INTEGER): STRING;
```

After a load every declared setting has a valid value, so these return it directly. **They stop the program** if the key
was never declared, has another type, or nothing was loaded: that is a mistake in the program. One line on stderr names the
key, for example `Config: the setting "server.prot" is not declared`. `KeyAt` also stops outside 0 to `Count - 1`. Use `Has` for a key that comes from
outside. With `Count`, `KeyAt`, `Show` and `Origin` a program can print all its settings.

Every call searches the settings by name. With 256 settings the last one took 30 microseconds with a short key and 200 with a key of
40 characters. So read a setting once into a variable, not in a loop.

`Source` has `layer` (`FromDefault`, `FromFile`, `FromEnvironment`, `FromCommandLine`), `name` (the file or the variable),
`line`, `column` (0 if not from the file), and `index` (which override, from 0, or -1).

## Sections

A section is a table, an array or an array of tables that the program reads itself, with `@oberon/toml`. Add that package to
your dependencies. This program refuses the second route:

```oberon
(* A list of routes in the file, which the program checks itself. *)
MODULE Main;
IMPORT Config, TOML, Console := IO.Console, Text;

CONST File = """
  [server]
  port = 9000

  [[routes]]
  path = "/"
  workers = 4

  [[routes]]
  path = "admin"
  """;

(* Every route needs a path from the root. workers is optional. *)
PROCEDURE CheckRoutes(s: Config.Settings; VAR err: Config.Error): INTEGER;
VAR routes, route, item: TOML.Value; path: STRING; workers, got, i, status: INTEGER;
BEGIN
  Config.GetSection(s, "routes", routes); status := Config.Ok; i := 0;
  WHILE (status = Config.Ok) & TOML.Next(routes, i, route) DO
    workers := 1; got := TOML.GetInt(route, "workers", workers);
    IF TOML.Get(route, "path", item) # TOML.Ok THEN status := Config.Reject(s, route, "needs a path", err)
    ELSIF TOML.GetText(item, "", path) # TOML.Ok THEN status := Config.Reject(s, item, "must be text in quotes", err)
    ELSIF ~Text.StartsWith(path, "/") THEN status := Config.Reject(s, item, "must start with /", err)
    ELSIF got = TOML.WrongType THEN status := Config.Reject(s, route, "needs a whole number of workers", err) END
  END
RETURN status
END CheckRoutes;

PROCEDURE main(): INTEGER;
VAR schema: Config.Schema; in: Config.Inputs; settings, next: Config.Settings; err: Config.Error; status: INTEGER;
BEGIN
  Config.Integer(schema, "server.port", 8080, 1, 65535);
  Config.Section(schema, "routes");
  Config.SetFile(in, "service.toml", File);      (* or Config.System.Load *)

  (* Load into next, and take it over only when the routes are right too. *)
  status := Config.Load(schema, in, next, err);
  IF status = Config.Ok THEN status := CheckRoutes(next, err) END;
  IF status = Config.Ok THEN settings := next
  ELSE ASSERT(Console.PrintLine(Config.Explain(err)) = 0) END;

  ASSERT(status = Config.Rejected);
  ASSERT(Config.Explain(err) = "routes[1].path from service.toml, line 9: must start with /");
  ASSERT(Config.Count(settings) = 0)
RETURN 0
END main;
END Main.
```

It prints:

```text
routes[1].path from service.toml, line 9: must start with /
```

```oberon
PROCEDURE GetSection*(s: Settings; key: STRING; VAR value: TOML.Value);
PROCEDURE Reject*(s: Settings; item: TOML.Value; reason: STRING; VAR err: Error): INTEGER;
```

- **Keys inside a section are not checked for spelling.** `pth = "/"` is no error unless the program looks for it. Nor are
  types or limits checked.
- `GetSection` gives an empty value if the file has no such section, so the loop does nothing. `Required` makes that an error.
- `Reject` fills `err` with the key, file and line of `item`, and gives the status `Rejected`. If something is missing, pass
  the table that should have it. It never repeats the value. Do not put the value in `reason` if it could be a secret.
- `Load` cannot know whether the contents are right. To keep the old settings after a bad reload, load into a second
  variable and assign it after your own check, as above.
- Only the file can hold a section. An override for it is refused, and an environment variable is a mistake in the schema.
- `Show` gives only the kind, such as `an array`, or `(secret)` after `Secret`.

## Errors

`Config.Explain(err)` is the sentence. `err` also has `code`, `key` and `source`. `Config.Describe(status)` is a general
text for a status. An error repeats at most 40 characters of a wrong value, with `?` for control characters and for marks that
change the direction of writing. The value of a setting declared `Secret` is never repeated. When the text is not TOML, the
sentence is that of `TOML.Explain`, which repeats no value either.

**A secret in the wrong place does appear.** Names are repeated, and the library cannot know that a name is a password. So do not
exchange the key and the value in `AddOverride`, or the name and the text in `SetFile`. A password that stands in the file where a
key belongs is reported as an unknown key.

A program that supplies inputs in its own way can report its failures with `Config.Fail`, and find the variables that a
schema wants with `Config.NextVariable`.

| Status | Meaning |
|---|---|
| Ok = 0 | It worked |
| InvalidSchema | The program declares its settings wrongly |
| UnknownKey | A value for a setting that is not declared |
| Duplicate | Two values for one setting in one layer |
| Missing | A required setting got no value |
| Empty | A value is present but empty |
| WrongType | Not a number, not true or false, and so on |
| InvalidRange | A number or a length outside its limits |
| InvalidChoice | Not one of the choices |
| Syntax | The file is not TOML |
| InvalidText | The file or a variable is not UTF-8 |
| TooLarge | Over one of the limits below |
| NoSpace | No memory to read the file |
| Rejected | The program refused something in a section |
| FileMissing, CannotRead | There is no such file; the file or a variable cannot be read |

## Limits

256 settings, 512 variables and overrides together, 256 characters in a key, 65536 characters in a variable, an override or
a text. The file: 16 MiB, and the default limits of `@oberon/toml` for depth and number of values.
[LIMITS.md](LIMITS.md) has the reasons.

## Not supported

Dates, arrays outside sections, several files, a variable for more than one setting, and reading the command line itself: give `AddOverride` what your
command-line parser found. Variables are not found by a prefix; each is named in the schema.

## Running the tests

```sh
git clone https://github.com/frogfishio/oberon-config.git
cd oberon-config
gritpack sync
oberon run --member tests
oberon run --member tests/layers
oberon run --member tests/system
oberon run --member examples
oberon run --member examples/routes
```

Exit status 0 means that every test passed. A failure names the line that failed. `tests/system` makes files in the current directory
and removes them at its end.

## Checked

On macOS arm64 and Linux x86-64 with Oberon 1.2.0, and on Linux with 1.3.1. `tests/layers` compares the library with two models:

- 1552 loads with the answers of a separate model in Python, which read the file text with `tomllib`. They are stored in
  `tests/layers/src/Cases.ob`.
- 3000 loads made from a seed. `tests/layers/src/Loads.ob` writes each file, variable and override together with the result
  that the layers must give, and shares no code with the library. The program takes another seed and count, `main 7 40000`.
  That was run with seed 5, and found no difference.

Not tested: a read that fails halfway, a file that fails to close, and a variable that is not UTF-8.
