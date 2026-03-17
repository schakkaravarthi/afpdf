# AFPDF - AFP to PDF Transformer

AFPDF converts IBM Advanced Function Presentation (AFP) data to Adobe Portable Document Format (PDF).

This program depends on [Alpheus AFP Parser](https://github.com/afpdev/alpern) and [iText PDF](https://itextpdf.com/) library.

It currently supports: 1-bit raw images, colored text, horizontal/vertical rules, embedded rasterized fonts.

Known issues include: incorrect code page mapping, incorrect medium mapping, text positioning issues.

## Building

### Prerequisites

- Java JDK 8 or later
- Apache Maven 3.6+

### Build the fat JAR and Windows executable (.exe)

```bash
mvn clean package -DskipTests
```

This produces:
- `target/afpdf-1.0.0.jar` - Fat JAR with all dependencies bundled
- `target/afpdf.exe` - Windows executable (requires JRE 1.8+ on the target machine)

The `.exe` is created automatically using [Launch4j](http://launch4j.sourceforge.net/).

## Usage

### Using the JAR

```bash
java -jar target/afpdf-1.0.0.jar <input.afp> <output.pdf>
```

### Using the EXE (Windows)

```cmd
afpdf.exe <input.afp> <output.pdf>
```

## License

Copyright (C) 2019 Sebis Direct, Inc.

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU Affero General Public License as
published by the Free Software Foundation, either version 3 of the
License, or (at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
GNU Affero General Public License for more details.

You should have received a copy of the GNU Affero General Public License
along with this program. If not, see <https://www.gnu.org/licenses/>.
