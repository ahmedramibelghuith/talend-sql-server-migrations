# Talend SQL Server Migrations

A Talend Open Studio for Data Integration 8.0.1 demo that uses Liquibase 4.21.0 to apply a versioned data update to an existing SQL Server database.

## What the job does

1. In `demo/simple` version `0.1`, `tJava_1` opens a jTDS connection and calls Liquibase `update()` with `changelog.xml` from the Java classpath. This happens once during initialization, before the file reader starts.
2. `tFileInputDelimited_1` then tries to read a changelog from a hard-coded local path as semicolon-delimited text. It passes an empty row schema to `tLogRow_1`.
3. The separate `tDBConnection_1` subjob opens a second SQL Server connection as a connectivity check.

## Changelogs

Both changelogs update `Employes.salaire` for rows where `nom = 'Jane Smith'`. The `addColumn` block is commented out, so `Employes`, `nom`, and `salaire` must already exist.

| Changelog | Change-set ID | Salary set |
| --- | --- | ---: |
| [Maven source](src/main/resources/changelog.xml) | `matin` | `690.00` |
| [Expanded Talend export](src/simple/changelog.xml) | `sip` | `123.00` |

Use the same changelog for repeat runs. Liquibase tracks these as separate changes because their IDs differ.

## Run locally

1. In Talend Studio, open `demo/simple` from the [exported Talend items](src/main/items/simple_0_1/items/). Configure `tJava_1` and `tDBConnection_1` for a test SQL Server database with the existing `Employes` table. Both components use hard-coded connection settings in this export. The file reader also needs a valid local input path.
2. Re-export the configured job. Place the chosen `changelog.xml` next to the launchers so it is on the classpath. The checked-in ZIP archives omit this file. Keep the `lib` directory next to the job directory.
3. With Java on your `PATH`, run the launcher for your platform from the repository root.

   ```sh
   sh src/simple/simple_run.sh
   ```

   ```powershell
   .\src\simple\simple_run.ps1
   ```

Check the Liquibase output and the value in `Employes` after the run. The Java component logs migration exceptions and lets the job continue.

The generated [Maven POM](pom.xml) requires the Talend Studio `code.Master` parent POM.
