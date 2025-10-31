# Working with files
Kotlin relies on Java [File](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/io/File.html) class, but provides its own [extension functions to work with files](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.io/). 

## Reading from a file
There are multiple functions provided to read from a file. 

[useLines](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.io/use-lines.html) is handy to process a file without the need to open/close it:

```kotlin
fun <T> File.useLines(charset: Charset = Charsets.UTF_8, block: (Sequence<String>) -> T): T
```

Example:

```kotlin
val lines = File(fileName).useLines { it.toList() }
```

Of course, if you just want to get the lines, you can use [readLines](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.io/read-lines.html) directly.

For more efficient reading, you can get a [BufferedReader](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/io/BufferedReader.html) and use that instead (notice that many of the extension methods for files work as well for `Reader`s).

It also important to notice that many of the extension methods to read from files in Koltin internally use a `BufferedReader` e.g. check `useLines` [implementation](https://github.com/JetBrains/kotlin/blob/2.2.20/libraries/stdlib/jvm/src/kotlin/io/FileReadWrite.kt#L284).

