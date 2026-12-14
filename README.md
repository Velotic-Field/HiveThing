# HiveThing

HiveThing connects ThingWorx to Apache HiveServer2 over JDBC. It exposes Hive table and column metadata, table reads, and SQL updates as ThingWorx services.

[Download HiveJDBC.zip](https://github.com/Velotic-Field/HiveThing/releases/download/v1.4.74/HiveJDBC.zip) from the [v1.4.74 release](https://github.com/Velotic-Field/HiveThing/releases/tag/v1.4.74). The package bundles Hive JDBC 3.1.1 and declares ThingWorx 8.0.0 as its minimum platform version. Compatibility with later ThingWorx versions has not been verified.

## Install and configure

1. Import `HiveJDBC.zip` as an extension in ThingWorx Composer.
2. Create a Thing from the `Hive` Thing Template.
3. Set the following fields in the Thing's `ConnectionInfo` configuration table and save the Thing.

| Field | What to set |
| --- | --- |
| `serverName` | Hostname or IP address of HiveServer2. |
| `serverPort` | HiveServer2 JDBC port, typically `10000`. Set it explicitly to match your server. |
| `dbName` | Hive database name, for example `default`. |
| `nosassl` | Set to `true` for a HiveServer2 endpoint configured for NOSASL. |
| `userName`, `password` | Credentials used by the metadata services when `nosassl` is false. See the release limitations below. |
| `timeout` | Keep this setting positive for the metadata services. The released implementation does not enforce it as a JDBC timeout. |

For a connection check, run `getTables` from the Thing's **Services** tab. See the [Apache HiveServer2 JDBC documentation](https://hive.apache.org/docs/latest/user/hiveserver2-clients/) for server-side connection details.

## Services

| Service | Purpose |
| --- | --- |
| `getTables` | Lists tables and views visible through the JDBC connection. |
| `getColumns` | Returns column names and ThingWorx base types for the specified table. |
| `getTable` | Experimental table read. The service attempts to convert a Hive result set into an InfoTable. |
| `executeUpdate` | Executes a Hive SQL update statement and returns the JDBC update count. |

In v1.4.74, the `maxItems` inputs do not enforce a row limit. The released table-read and update services do not pass the configured username and password to JDBC. The published package can log credentials when the metadata services use authenticated connections. Avoid using real credentials with that package.

## Build from source

The legacy build uses JDK 8 and the Gradle wrapper. With JDK 8 selected, run `./gradlew clean packageExtension` or `.\gradlew.bat clean packageExtension` on Windows. The package is written to `zip/HiveJDBC.zip`.

<!-- VELOTIC-LEGAL-START (INTERIM) -->
### Disclaimer
This sample code is not a Velotic product, is not supported by Velotic, and has not been reviewed for security. Velotic will not accept support cases for it and has no obligation to maintain, update or fix it. It was written for specific product versions at a specific point in time and may not work with other versions. You assume all risk of using it, including security risk.

### License
MIT License

Copyright (c) 2026 InnovatePro Management USA LLC d/b/a Velotic

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
<!-- VELOTIC-LEGAL-END -->

The Apache Hive [NOTICE](NOTICE) and [Apache 2.0 license text](licenses/Apache-2.0.txt) are retained for the existing third-party components.
