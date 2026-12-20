# Third-Party Notices

The following third-party components are excluded from the MITNC-1.0
license in `LICENSE` and remain under their upstream licenses:

## KCP implementation

- `src/main/java/dev/kifuko/mctransport/kcp/KcpCore.java` (unchanged)

The retained source comment states: "Java port of KCP reliable transport
algorithm, adapted from skywind3000/kcp via l42111996/java-Kcp."

- [skywind3000/kcp](https://github.com/skywind3000/kcp) is MIT; the full
  license text and copyright notice are reproduced below.
- [l42111996/java-Kcp](https://github.com/l42111996/java-Kcp) is Apache-2.0;
  the full Apache License 2.0 text is reproduced below.

## Gradle wrapper

- `gradlew`
- `gradlew.bat`
- `gradle/wrapper/gradle-wrapper.jar`
- `gradle/wrapper/gradle-wrapper.properties`

The files are unchanged. The headers in `gradlew` and `gradlew.bat` state
`Copyright © 2015 the original authors.` and that the files are licensed
under the Apache License, Version 2.0 (`SPDX-License-Identifier:
Apache-2.0`). The full Apache License 2.0 text is reproduced below.

## External dependencies

Fabric Loader, Fabric API, Minecraft, JUnit, and other Gradle-resolved
dependencies are not vendored in this repository; their own licenses apply.

## MIT License (skywind3000/kcp)

```text
MIT License

Copyright (c) 2017 Lin Wei (skywind3000 at gmail.com)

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
```

## Apache License, Version 2.0

The full Apache License 2.0 text is included in `LICENSES/Apache-2.0.txt`.
