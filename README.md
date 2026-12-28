# Net.Code.Csv

[![CI](https://github.com/co-creative/netcsv/actions/workflows/ci.yml/badge.svg)](https://github.com/co-creative/netcsv/actions/workflows/ci.yml)
[![Docs](https://github.com/co-creative/netcsv/actions/workflows/pages.yml/badge.svg)](https://co-creative.github.io/netcsv/)
[![NuGet](https://img.shields.io/nuget/v/Net.Code.Csv.svg)](https://www.nuget.org/packages/Net.Code.Csv)
[![Downloads](https://img.shields.io/nuget/dt/Net.Code.Csv.svg)](https://www.nuget.org/packages/Net.Code.Csv)

A CSV reader and writer for .NET: read into an `IDataReader` or straight into your own types, and write them back. It started as a rewrite of the LumenWorks.Framework.IO parser, to read files with quotes inside quoted fields and to convert values to actual types in a more flexible way.

## Install

```sh
dotnet add package Net.Code.Csv              # the library
dotnet tool install -g Net.Code.Csv.Tool     # the netcsv command
```

## Example

Everything is in one namespace:

```csharp
using Net.Code.Csv;
```

### Reading with a DataReader

The static methods on `ReadCsv` return an `IDataReader`:

```csharp
using var reader = ReadCsv.FromFile("path/to/file.csv", hasHeaders: true);
while (reader.Read())
{
    var name = reader.GetString(reader.GetOrdinal("Name"));
    var birthDate = DateTime.Parse(reader.GetString(reader.GetOrdinal("BirthDate")));
}
```

You can also read from a stream (`ReadCsv.FromStream`) or a string (`ReadCsv.FromString`).

### Reading typed records

The generic overloads map each line to an instance of a type, using the property names
(or constructor parameter names) to find the matching columns:

```csharp
record Person(string Name, [CsvFormat("yyyyMMdd")] DateTime BirthDate, [CsvFormat("yes|no")] bool IsActive);

foreach (var person in ReadCsv.FromFile<Person>("path/to/file.csv", hasHeaders: true))
{
    Console.WriteLine(person);
}
```

`[CsvFormat]` is optional. It sets the format for dates, times and booleans
(for booleans, `"true|false"` form, e.g. `"yes|no"` or `"Y|N"`).

### Inspecting an unknown file

`CsvInspector` detects the delimiter, header, encoding, number and date formats and column
types of a file you have not seen before, says how sure it is, and lists the lines that do not fit.
Its dialect reads the file back:

```csharp
var inspection = CsvInspector.InspectFile("path/to/file.csv");
Console.Write(inspection);   // a short text report
foreach (var row in ReadCsv.FromFile<Row>(inspection.Dialect, "path/to/file.csv"))
{
    Console.WriteLine(row);
}
```

### Read reports

Pass a `CsvReadReport` to see what a read did: rows read and rejected, why, on which lines,
and the range of each column. With `InvalidRowAction.Skip` the reader leaves out bad rows
instead of throwing, and the report lists them:

```csharp
var report = new CsvReadReport();
var skip = CsvBehaviour.Default with { InvalidRowAction = InvalidRowAction.Skip };
var rows = ReadCsv.FromFile<Row>(inspection.Dialect, "path/to/file.csv", report, skip).ToList();
Console.Write(report);   // a short text report
```

### Writing

```csharp
WriteCsv.ToFile(people, "path/to/output.csv", hasHeaders: true);
var text = WriteCsv.ToString(people, hasHeaders: true);
```

### Options

The examples above assume common defaults for the CSV layout and behaviour; all of them
can be changed through optional parameters. Layout parameters include the encoding
(detected automatically when not given), the quote, delimiter, escape and comment characters,
and whether the file has a header line. Behaviour parameters control trimming, missing
fields, empty lines and quotes inside quoted fields. `CsvBehaviour.Strict()` and
`CsvBehaviour.Forgiving()` are ready-made presets.

### From the shell

The `netcsv` .NET tool runs the inspection from the shell, writes a JSON schema contract or a
C# record for a file, and validates a file against a contract (exit code 1 when rows do not fit).
`--json` gives machine-readable output for scripts and agents:

```sh
netcsv inspect path/to/file.csv
netcsv schema path/to/file.csv --out file.schema.json
netcsv schema path/to/file.csv --csharp Row
netcsv validate path/to/file.csv --schema file.schema.json
```

## Documentation

The documentation is at **[co-creative.github.io/netcsv](https://co-creative.github.io/netcsv/)**, with a [playground](https://co-creative.github.io/netcsv/playground/) that runs in the browser.

- [Quickstart](https://co-creative.github.io/netcsv/QUICKSTART.html): read and write a small file
- [Reading into your own types](https://co-creative.github.io/netcsv/TYPED_READING.html) and [writing](https://co-creative.github.io/netcsv/WRITING.html)
- [Layout and behaviour](https://co-creative.github.io/netcsv/OPTIONS.html): every option and its default
- [The netcsv command](https://co-creative.github.io/netcsv/CLI.html): inspect, describe and validate files from the shell
- [The playground](https://co-creative.github.io/netcsv/PLAYGROUND.html): open a CSV file in the browser, without uploading it
- [Release notes](https://co-creative.github.io/netcsv/RELEASE_NOTES.html)

Background on the design is in [docs/design](https://github.com/co-creative/netcsv/blob/master/docs/design/README.md).

## For coding agents

The [agent guide](https://co-creative.github.io/netcsv/FOR_AGENTS.html) gives the call for each task and the rules to follow. [llms.txt](https://co-creative.github.io/netcsv/llms.txt) lists every page of the documentation as Markdown. For hosts without a shell, [`netcsv mcp`](https://co-creative.github.io/netcsv/MCP.html) offers inspection, schema export, validation and a preview of the rows as read-only MCP tools, limited to the folders given with `--root`.

For Claude Code, install the guide as a skill ([other agents](https://co-creative.github.io/netcsv/AGENT_SKILL.html)):

```
/plugin marketplace add co-creative/plugins
/plugin install netcsv@co-creative
```

## Build

You need the .NET SDK that `global.json` names, and the co-creative package feed in `nuget.config` (see `RELEASING.md`, "Setup"). The shared build, site builder, workflows and release come from the co-creative library kit (`kit.json`).

- Build and test: `dotnet test --solution Net.Code.Csv.slnx -c Release`.
- Documentation site with the playground: `dotnet dnx CoCreative.LibraryKit --yes -- site _site`. The build fails on broken links and on pages missing from `docs/site.json`.

## Licence

MIT.
