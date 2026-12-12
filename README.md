# JAVA

Core Java practice programs, written while learning from the JavaTpoint
tutorials. Each program is a small, runnable example of one concept.

## Topics

All sources are in `JAVATPOINT/src/`, one package per topic.

| Package | Covers | Files |
|---|---|---|
| `Array` | Arrays, copying arrays | 4 |
| `Code` | Basics: variables, boxing, call by value | 13 |
| `Collection` | ArrayList, LinkedList, HashSet, HashMap, TreeMap, sorting, Comparable/Comparator | 67 |
| `Constructor` | Default, parameterized and overloaded constructors | 6 |
| `ControlStatement` | if, if-else, else-if ladder, nested if, switch | 16 |
| `ExceptionHandling` | try/catch/finally, throw/throws, custom exceptions, final/finally/finalize | 44 |
| `IO` | File and data streams, serialization | 7 |
| `If_Statement` | Small programs: grade, even/odd, leap year, positive/negative | 7 |
| `InnerClass` | Member, local, anonymous and static nested classes | 9 |
| `Loop` | for, for-each, labeled loops, while, do-while | 7 |
| `Multithreading` | Threads, Runnable, sleep, join, priority, synchronization | 27 |
| `Oops` | Classes, objects, methods, abstract classes | 16 |
| `OopsPillars` | Inheritance, polymorphism, abstraction, encapsulation, aggregation | 21 |
| `Operators` | Arithmetic, unary, assignment, relational and logical operators | 12 |
| `String` | String immutability, StringBuffer, StringBuilder, StringTokenizer | 46 |
| `StringMethod` | String methods: charAt, compareTo, concat, split, substring and more | 59 |
| `keywords` | static, this, super, final | 9 |

## Run a program

Requires Java 8 or newer.

```bash
cd JAVATPOINT
javac -d out $(find src -name "*.java")
java -cp out Collection.ArrayList.ArrayList4
```

Use the package and class name of the program you want to run. You can also
import `JAVATPOINT` into Eclipse or IntelliJ as a plain Java project with
`src` as the source folder.

`Test.txt` and `testout.txt` in the repository root are sample files used by
the I/O examples.
