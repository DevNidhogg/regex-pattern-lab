# Pattern Bench | Regular Expression Laboratory

A local tool for inspecting Java regular expressions against real text before putting a pattern into an application. The workspace exposes match positions, captured groups, a highlighted source and a separate replacement preview. It can be used for log cleanup, field extraction, text normalization and debugging parsing rules.

![Pattern Bench showing captured groups and replacement output](docs/media/screenshot.png)

## Usage

Open `run.bat` on Windows or `sh run.sh` on Linux. Java 17 or newer is required; no external dependency is needed. The JAR is compiled and included. Run `build.bat` or `sh build.sh` with a JDK to rebuild it.

Enter a Java regex and paste or import UTF-8 text. Enable case-insensitive, multiline or dot-all matching when appropriate. Click **Executar padrão**. Select a result to locate the exact match in the input. Enable replacement and supply a Java replacement expression such as `$1` or `${name}`; export the completed result as a new TXT file. The source is never overwritten. Existing result files are refused.

The default example uses named groups to find email-shaped strings and replace the at sign. This is an example of capture and replacement, not a complete email address validator.

## Implementation

The matching semantics are those of `java.util.regex.Pattern`, not JavaScript or PCRE. `Matcher.find()` enumerates non-overlapping matches. Each result includes its UTF-16 start/end offsets, a bounded display string and captured groups. Zero-length matches are reported without attempting to paint a zero-width highlight. `appendReplacement` and `appendTail` produce the separate result document using Java replacement semantics.

```java
Matcher m = Pattern.compile(pattern, flags).matcher(input);
while (m.find()) {
    // Record offsets and groups; bound the result count.
    if (replace) m.appendReplacement(output, replacement);
}
if (replace) m.appendTail(output);
```

The actual engine checks result and output limits around this loop. Invalid syntax and invalid replacement references are surfaced in the interface. A truncated match list cannot be exported as a supposedly complete replacement.

## Why a separate JVM?

Backtracking patterns can take exponential time for particular inputs. Cancelling a Java thread does not reliably interrupt a matcher in the middle of backtracking. Pattern Bench launches the engine in a separate JVM with a 128 MiB heap limit and a three-second wall-clock deadline. Input and output are encoded in length-prefixed UTF-8 records via temporary files. There is no shell interpolation. If the worker exceeds its deadline, the parent terminates it and keeps the interface responsive. This also isolates stack overflows and other worker failures from the editor process.

## Source structure

| File | Responsibility |
| :--- | :--- |
| `Engine.java` | Pattern compilation, match enumeration, captures, replacement, binary protocol |
| `Main.java` | Editor, highlighted matches, result table, process isolation and export |
| `Style.java` | Swing layout and common UI primitives |
| `dist/app.jar` | Java 17 executable and worker class |

Input is limited to 200,000 UTF-16 units; patterns and replacement strings to 4,000 units each. The engine retains at most 2,000 match records, displays up to 20 groups per record, and caps replacement output at one million characters. These are application bounds, not guarantees of linear runtime. Memory also depends on the regex implementation and the size of intermediate replacement strings. Temporary files contain the supplied text and are deleted after the worker completes normally or fails in a handled way; avoid highly sensitive data on machines where temporary storage is not trusted.

## Verification

Local checks covered named and numbered captures, zero-width matches, invalid regex syntax and replacement output. A deliberately expensive nested-quantifier expression was terminated by the three-second deadline. The running desktop interface was captured using the bundled demonstration on Linux. Native Windows execution remains unverified. Further reading: [Java Pattern](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/regex/Pattern.html) and [Java Matcher](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/regex/Matcher.html).
