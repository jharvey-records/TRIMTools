# TRIMAuditExtract

Exports the audit history (Content Manager / TRIM `History` objects) for a list of records to a
CSV file. Built on the Content Manager .NET SDK (`HP.HPTRIM.SDK`), .NET Framework 4.8.

## What it does

1. Reads `App.config` (or `TRIMAuditExtract.exe.config` beside the built exe).
2. Loads the SDK from `TRIM Install Dir` and connects to the dataset `TRIM DBId` through the
   workgroup server `WGS` on port 1137 (hard-coded).
3. Reads `AuditInputfile` one line at a time. Each line is a record URI.
4. For each URI, runs a `History` search with the filter `InputFileFilterFormat + <uri>`
   (by default `object:record,<uri>`) and writes one CSV row per audit event to `AuditOutfile`.
5. Writes progress, errors and the elapsed time to `PerfAndLogOutfile`.
6. Waits for a key press before exiting, so it cannot run unattended as-is.

## Output columns

| Column | Source |
|---|---|
| `Event` | `History.EventDescription` (the same value as `EventDescription`) |
| `For Object Uri` | `History.ForObjectUri` |
| `Record Number` | the URI from the input line, **not** the CM record number |
| `Updated By` | `History.LastUpdatedBy.Name` |
| `Event Date` | `History.LastUpdatedOn`, in the machine's local date format |
| `EventDescription` | `History.EventDescription` |

Values are made CSV-safe by replacing `"` with `'`, quoting values that contain a comma and
replacing line breaks with spaces. A record with no events is logged, not written. An event
that throws writes the row `Exception caught, sorry!` and logs the URI.

## Configuration (`App.config` → `appSettings`)

| Key | Example | Notes |
|---|---|---|
| `TRIM DBId` | `45` | Dataset ID |
| `WGS` | `local` | Workgroup server name, or `local` on the WGS host |
| `TRIM Install Dir` | `C:\Program Files\Micro Focus\Content Manager` | Where the SDK binaries are loaded from |
| `LoginMethod` | `IntegratedWindows` | Or `ExplicitWindows` |
| `Username` / `Password` | (commented out) | If both are set, `ConnectAs` is used whatever `LoginMethod` says |
| `AuditInputfile` | `C:\Temp\Extracts\AuditUris.txt` | One record URI per line |
| `AuditOutfile` | `C:\Temp\Extracts\AuditOutfile.csv` | Its folder is created if missing |
| `PerfAndLogOutfile` | `C:\Temp\Extracts\PerfAndLogOutfile.txt` | Its folder must already exist |
| `InputFileFilterFormat` | `object:record,` | Prefix for the History search filter |
| `Debug` | `debug` | Only `debug2` changes anything (logs the event count per record) |
| `ExtractBaseDirectory`, `TrimExtractAuditOnly` | | Read but not used |

## Build

Open `TRIMAuditExtract.sln` in Visual Studio, restore NuGet packages and build (x64 matches
the released 1.0.0.4 build). The `HP.HPTRIM.SDK` reference points at
`C:\Program Files\Micro Focus\Content Manager\HP.HPTRIM.SDK.dll` through a relative
`HintPath`. If the solution sits elsewhere, or CM is installed somewhere else, fix the
reference. Build against the SDK of the CM version you will run it on.

### Without Visual Studio

The code sticks to C# 5, so it also builds with the compiler that ships with .NET Framework 4.x,
which is useful on a CM server that has no Visual Studio. None of the NuGet packages are needed.
From the `TRIMAuditExtract` folder in PowerShell:

```powershell
$cm = "C:\Program Files\Micro Focus\Content Manager"
& C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe /nologo /target:exe /platform:x64 `
  /out:bin\TRIMAuditExtract.exe /r:"$cm\HP.HPTRIM.SDK.dll" /r:System.Configuration.dll `
  Program.cs AuditHistory.cs ConfigTools.cs Properties\AssemblyInfo.cs
copy "$cm\HP.HPTRIM.SDK.dll" bin\
copy App.config bin\TRIMAuditExtract.exe.config
```

`HP.HPTRIM.SDK.dll` must sit beside the exe (it is not in the GAC), or the exe fails at start
with `FileNotFoundException`. Edit `bin\TRIMAuditExtract.exe.config` before running.

## Run

1. Put a list of record URIs in `AuditInputfile`. One way to get one is a CM search exported
   to a list of URIs.
2. Edit the `.exe.config` beside the exe.
3. Run `TRIMAuditExtract.exe` as an account that can see the records' audit history in CM.

Reading history should not add audit events, but test against a non-production dataset first.
