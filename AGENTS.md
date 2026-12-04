# AGENTS.md

Guidance for AI coding agents working in this repository.

## What this is

TRIMTools: John V. Cougar's collection of console tools built on the Content Manager / TRIM
.NET SDK (`HP.HPTRIM.SDK`). MIT licence (`LICENSE.md`). Upstream:
https://github.com/jvcougs/TRIMTools (default branch `master`).

| Folder | Tool | Version | Docs |
|---|---|---|---|
| `TRIMAuditExtract/` | Exports CM audit history (`History` objects) for a list of record URIs to CSV | 1.0.0.4 | `TRIMAuditExtract/README.md` |
| `TRIMRevisionExtract/` | Extracts containers, record metadata, documents/revisions and audit data from a saved search, plus "IA" analysis dumps (record types, ACLs, classifications, doc stores, revision histograms) | 1.0.2.22 | `TRIMRevisionExtract/TRIMRevisionExtract-Config_Doco.txt` |
| `Binaries/` | Zipped older TRIMRevisionExtract builds (1.0.2.13, for CM 9.4 and CM 10) | | |

## Ground rules

- **Not our repo.** `origin` is a public fork (https://github.com/jharvey-records/TRIMTools);
  `upstream` is the author's repo. The fork has one maintainer: commit and push straight to
  `master` on `origin`, with no feature branches. Changes worth sharing can be offered upstream
  as pull requests to `jvcougs/TRIMTools:master`, but only when asked. Do not copy the repo into
  RecordPoint's Azure DevOps (PS Tools) or anywhere else without the author's permission.
- **The fork is public.** Never commit customer-specific config, URIs, extracts or logs.
- **Content Manager is a records system.** Each tool only reads, but the SDK can write. Do not
  add code that saves, modifies or deletes CM objects. Treat anything that opens documents as
  possibly leaving audit events or changing "last updated"/"last action" dates, and say so.
- **No real data in git.** Input URI lists, extracts and logs (under `C:\Temp\Extracts` by
  default) hold customer data. Never commit them. Do not commit real usernames or passwords in
  `App.config`.

## Building

- .NET Framework 4.8, old-style `.csproj` with `packages.config`. Build with Visual Studio or
  `msbuild` after NuGet restore; `dotnet build` is not expected to work.
- `HP.HPTRIM.SDK.dll` is referenced from the CM install
  (`C:\Program Files\Micro Focus\Content Manager`) by a relative `HintPath`; it is not in the
  repo and must not be added (Micro Focus/OpenText licensed). Building needs a machine with the
  CM client installed, and should match the target CM version.
- Running needs a reachable CM dataset and workgroup server, so you cannot test the tools here.
  Say what was not verified.

## Code conventions

- Each tool is a single `internal partial class Program` split across files; settings are read
  from `appSettings` through `ConfigTools.GetAppSetting` (returns `"Not found"` for a missing key).
- Output is CSV written by hand with `StreamWriter` and `SanitiseFieldValue`. CsvHelper is
  referenced but not used in TRIMAuditExtract.
- Follow the existing style (static fields with `str`/`g` prefixes, `Console` plus
  `PerfAndLogOutfile` logging) rather than restructuring.
- When a setting is added or changed, update the tool's `App.config` and its docs together.
