# 🌍 Hello, World! — The Universal Project

> A comprehensive collection of "Hello, World!" implementations across every major programming language, organized by paradigm and family.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg)](https://github.com/)

---

## 📖 Table of Contents

- [Overview](#overview)
- [Language Genealogy](#language-genealogy)
- [Paradigm Map](#paradigm-map)
- [Systems Programming](#%EF%B8%8F-systems-programming)
- [Object-Oriented](#%EF%B8%8F-object-oriented)
- [Scripting & Dynamic](#-scripting--dynamic)
- [Functional](#-functional)
- [Web & Markup](#-web--markup)
- [Scientific & Data](#-scientific--data)
- [Shell & Automation](#%EF%B8%8F-shell--automation)
- [Legacy & Historical](#-legacy--historical)
- [Esoteric & Fun](#-esoteric--fun)
- [Comparison Table](#-comparison-table)
- [Build & Run Flowchart](#-build--run-flowchart)
- [Language Timeline](#-language-timeline)
- [Resources](#-resources)
- [Contributing](#-contributing)

---

## Overview

This project demonstrates the most fundamental program — **Hello, World!** — in over 40 programming languages. It serves as:

- A **quick-reference** for syntax comparison
- A **starting point** for polyglot developers
- A **historical tour** of programming language evolution

---

## Language Genealogy

```mermaid
graph TD
    A[FORTRAN 1957] --> B[COBOL 1959]
    A --> C[ALGOL 1958]
    C --> D[Pascal 1970]
    C --> E[C 1972]
    E --> F[C++ 1985]
    E --> G[Objective-C 1984]
    F --> H[Java 1995]
    F --> I[C# 2000]
    F --> J[Rust 2010]
    E --> K[Go 2009]
    E --> L[Zig 2016]
    H --> M[Kotlin 2011]
    H --> N[Scala 2004]
    H --> O[Groovy 2003]
    G --> P[Swift 2014]
    D --> Q[Ada 1980]

    R[Lisp 1958] --> S[Scheme 1975]
    R --> T[Common Lisp 1984]
    R --> U[Clojure 2007]
    S --> V[Racket 1995]
    R --> W[Elixir 2011]

    X[ML 1973] --> Y[Haskell 1990]
    X --> Z[OCaml 1996]
    X --> AA[F# 2005]

    AB[Smalltalk 1972] --> AC[Ruby 1995]
    E --> AD[Perl 1987]
    AD --> AE[PHP 1995]
    AC --> AF[Crystal 2014]
    AD --> AG[Python 1991]
    AG --> AH[Julia 2012]

    AI[Prolog 1972]
    AJ[Erlang 1986] --> W
    AK[Lua 1993]
    AL[JavaScript 1995] --> AM[TypeScript 2012]
    AL --> AN[Dart 2011]
    E --> AO[Nim 2008]
    E --> AP[V 2019]

    style A fill:#f9f,stroke:#333
    style E fill:#ff9,stroke:#333
    style R fill:#9ff,stroke:#333
    style X fill:#9f9,stroke:#333
```

---

## Paradigm Map

```mermaid
flowchart LR
    subgraph Imperative
        C_lang[C]
        Go_lang[Go]
        Zig_lang[Zig]
        Fortran_lang[FORTRAN]
    end

    subgraph OOP[Object-Oriented]
        Java_lang[Java]
        CSharp_lang[C#]
        CPP_lang[C++]
        Kotlin_lang[Kotlin]
        Swift_lang[Swift]
        Ruby_lang[Ruby]
        Python_lang[Python]
    end

    subgraph Functional
        Haskell_lang[Haskell]
        Elixir_lang[Elixir]
        Clojure_lang[Clojure]
        FSharp_lang[F#]
        OCaml_lang[OCaml]
        Erlang_lang[Erlang]
    end

    subgraph Scripting
        JS_lang[JavaScript]
        PHP_lang[PHP]
        Perl_lang[Perl]
        Lua_lang[Lua]
        Bash_lang[Bash]
    end

    subgraph Logic
        Prolog_lang[Prolog]
    end

    subgraph Multi-Paradigm
        Scala_lang[Scala]
        Rust_lang[Rust]
        Julia_lang[Julia]
        TypeScript_lang[TypeScript]
        Dart_lang[Dart]
    end

    Imperative ---|"evolved into"| OOP
    OOP ---|"borrowed from"| Functional
    Scripting ---|"influenced by"| Imperative
    Multi-Paradigm ---|"combines"| OOP
    Multi-Paradigm ---|"combines"| Functional
```

---

## ⚙️ Systems Programming

### C

- **Year:** 1972 | **Creator:** Dennis Ritchie
- **Docs:** [cppreference.com](https://en.cppreference.com/w/c)

```c
#include <stdio.h>

int main(void) {
    printf("Hello, World!\n");
    return 0;
}
```

### C++

- **Year:** 1985 | **Creator:** Bjarne Stroustrup
- **Docs:** [cppreference.com](https://en.cppreference.com/w/)

```cpp
#include <iostream>

int main() {
    std::cout << "Hello, World!" << std::endl;
    return 0;
}
```

### Rust

- **Year:** 2010 | **Creator:** Graydon Hoare (Mozilla)
- **Docs:** [doc.rust-lang.org](https://doc.rust-lang.org/book/)

```rust
fn main() {
    println!("Hello, World!");
}
```

### Go

- **Year:** 2009 | **Creators:** Robert Griesemer, Rob Pike, Ken Thompson
- **Docs:** [go.dev/doc](https://go.dev/doc/)

```go
package main

import "fmt"

func main() {
    fmt.Println("Hello, World!")
}
```

### Zig

- **Year:** 2016 | **Creator:** Andrew Kelley
- **Docs:** [ziglang.org/documentation](https://ziglang.org/documentation/master/)

```zig
const std = @import("std");

pub fn main() void {
    std.debug.print("Hello, World!\n", .{});
}
```

### Nim

- **Year:** 2008 | **Creator:** Andreas Rumpf
- **Docs:** [nim-lang.org/documentation](https://nim-lang.org/documentation.html)

```nim
echo "Hello, World!"
```

### V

- **Year:** 2019 | **Creator:** Alexander Medvednikov
- **Docs:** [vlang.io/docs](https://vlang.io/docs)

```v
fn main() {
    println('Hello, World!')
}
```

---

## 🏛️ Object-Oriented

### Java

- **Year:** 1995 | **Creator:** James Gosling (Sun Microsystems)
- **Docs:** [docs.oracle.com/javase](https://docs.oracle.com/en/java/)

```java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, World!");
    }
}
```

### C\#

- **Year:** 2000 | **Creator:** Anders Hejlsberg (Microsoft)
- **Docs:** [learn.microsoft.com/dotnet/csharp](https://learn.microsoft.com/en-us/dotnet/csharp/)

```csharp
using System;

class HelloWorld {
    static void Main() {
        Console.WriteLine("Hello, World!");
    }
}
```

### Kotlin

- **Year:** 2011 | **Creator:** JetBrains
- **Docs:** [kotlinlang.org/docs](https://kotlinlang.org/docs/home.html)

```kotlin
fun main() {
    println("Hello, World!")
}
```

### Swift

- **Year:** 2014 | **Creator:** Chris Lattner (Apple)
- **Docs:** [swift.org/documentation](https://www.swift.org/documentation/)

```swift
print("Hello, World!")
```

### Objective-C

- **Year:** 1984 | **Creators:** Brad Cox, Tom Love
- **Docs:** [developer.apple.com](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/ProgrammingWithObjectiveC/)

```objectivec
#import <Foundation/Foundation.h>

int main(int argc, const char * argv[]) {
    @autoreleasepool {
        NSLog(@"Hello, World!");
    }
    return 0;
}
```

### Scala

- **Year:** 2004 | **Creator:** Martin Odersky
- **Docs:** [docs.scala-lang.org](https://docs.scala-lang.org/)

```scala
@main def hello(): Unit =
    println("Hello, World!")
```

### Groovy

- **Year:** 2003 | **Creator:** James Strachan
- **Docs:** [groovy-lang.org/documentation](https://groovy-lang.org/documentation.html)

```groovy
println "Hello, World!"
```

### Dart

- **Year:** 2011 | **Creator:** Lars Bak, Kasper Lund (Google)
- **Docs:** [dart.dev/guides](https://dart.dev/guides)

```dart
void main() {
    print('Hello, World!');
}
```

### Crystal

- **Year:** 2014 | **Creator:** Ary Borenszweig, Juan Wajnerman
- **Docs:** [crystal-lang.org/reference](https://crystal-lang.org/reference/)

```crystal
puts "Hello, World!"
```

---

## 🐍 Scripting & Dynamic

### Python

- **Year:** 1991 | **Creator:** Guido van Rossum
- **Docs:** [docs.python.org](https://docs.python.org/3/)

```python
print("Hello, World!")
```

### JavaScript

- **Year:** 1995 | **Creator:** Brendan Eich
- **Docs:** [developer.mozilla.org/JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

```javascript
console.log("Hello, World!");
```

### TypeScript

- **Year:** 2012 | **Creator:** Anders Hejlsberg (Microsoft)
- **Docs:** [typescriptlang.org/docs](https://www.typescriptlang.org/docs/)

```typescript
const message: string = "Hello, World!";
console.log(message);
```

### Ruby

- **Year:** 1995 | **Creator:** Yukihiro Matsumoto
- **Docs:** [ruby-doc.org](https://ruby-doc.org/)

```ruby
puts "Hello, World!"
```

### PHP

- **Year:** 1995 | **Creator:** Rasmus Lerdorf
- **Docs:** [php.net/docs](https://www.php.net/docs.php)

```php
<?php
echo "Hello, World!\n";
?>
```

### Perl

- **Year:** 1987 | **Creator:** Larry Wall
- **Docs:** [perldoc.perl.org](https://perldoc.perl.org/)

```perl
print "Hello, World!\n";
```

### Lua

- **Year:** 1993 | **Creators:** Roberto Ierusalimschy et al.
- **Docs:** [lua.org/manual](https://www.lua.org/manual/5.4/)

```lua
print("Hello, World!")
```

### R

- **Year:** 1993 | **Creators:** Ross Ihaka, Robert Gentleman
- **Docs:** [r-project.org/manuals](https://cran.r-project.org/manuals.html)

```r
cat("Hello, World!\n")
```

---

## λ Functional

### Haskell

- **Year:** 1990 | **Creator:** Committee
- **Docs:** [haskell.org/documentation](https://www.haskell.org/documentation/)

```haskell
main :: IO ()
main = putStrLn "Hello, World!"
```

### Elixir

- **Year:** 2011 | **Creator:** José Valim
- **Docs:** [elixir-lang.org/docs](https://elixir-lang.org/docs.html)

```elixir
IO.puts("Hello, World!")
```

### Erlang

- **Year:** 1986 | **Creator:** Joe Armstrong (Ericsson)
- **Docs:** [erlang.org/doc](https://www.erlang.org/doc/)

```erlang
-module(hello).
-export([world/0]).

world() ->
    io:fwrite("Hello, World!\n").
```

### Clojure

- **Year:** 2007 | **Creator:** Rich Hickey
- **Docs:** [clojure.org/reference](https://clojure.org/reference/reader)

```clojure
(println "Hello, World!")
```

### F\#

- **Year:** 2005 | **Creator:** Don Syme (Microsoft)
- **Docs:** [fsharp.org](https://fsharp.org/)

```fsharp
printfn "Hello, World!"
```

### OCaml

- **Year:** 1996 | **Creator:** Xavier Leroy (INRIA)
- **Docs:** [ocaml.org/docs](https://ocaml.org/docs)

```ocaml
print_endline "Hello, World!"
```

### Common Lisp

- **Year:** 1984 | **Creator:** ANSI Committee
- **Docs:** [lisp-lang.org](https://lisp-lang.org/)

```lisp
(format t "Hello, World!~%")
```

### Scheme

- **Year:** 1975 | **Creators:** Guy L. Steele, Gerald Jay Sussman
- **Docs:** [schemers.org](https://schemers.org/)

```scheme
(display "Hello, World!")
(newline)
```

### Racket

- **Year:** 1995 | **Creator:** PLT Inc.
- **Docs:** [docs.racket-lang.org](https://docs.racket-lang.org/)

```racket
#lang racket
(displayln "Hello, World!")
```

### Prolog

- **Year:** 1972 | **Creator:** Alain Colmerauer
- **Docs:** [swi-prolog.org](https://www.swi-prolog.org/pldoc/)

```prolog
:- initialization(main).

main :-
    write('Hello, World!'), nl.
```

---

## 🌐 Web & Markup

### HTML

- **Docs:** [developer.mozilla.org/HTML](https://developer.mozilla.org/en-US/docs/Web/HTML)

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Hello World</title>
</head>
<body>
    <h1>Hello, World!</h1>
</body>
</html>
```

### CSS (with content property)

- **Docs:** [developer.mozilla.org/CSS](https://developer.mozilla.org/en-US/docs/Web/CSS)

```css
body::before {
    content: "Hello, World!";
    font-size: 2rem;
    font-family: sans-serif;
}
```

### SQL

- **Docs:** [w3schools.com/sql](https://www.w3schools.com/sql/)

```sql
SELECT 'Hello, World!' AS message;
```

### GraphQL

- **Docs:** [graphql.org/learn](https://graphql.org/learn/)

```graphql
{
    hello
}
```

---

## 📊 Scientific & Data

### Julia

- **Year:** 2012 | **Creators:** Jeff Bezanson, Stefan Karpinski, Viral B. Shah, Alan Edelman
- **Docs:** [docs.julialang.org](https://docs.julialang.org/)

```julia
println("Hello, World!")
```

### MATLAB

- **Year:** 1984 | **Creator:** Cleve Moler
- **Docs:** [mathworks.com/help/matlab](https://www.mathworks.com/help/matlab/)

```matlab
disp('Hello, World!')
```

### Wolfram (Mathematica)

- **Year:** 1988 | **Creator:** Stephen Wolfram
- **Docs:** [reference.wolfram.com](https://reference.wolfram.com/language/)

```mathematica
Print["Hello, World!"]
```

---

## 🖥️ Shell & Automation

### Bash

- **Docs:** [gnu.org/software/bash/manual](https://www.gnu.org/software/bash/manual/)

```bash
#!/bin/bash
echo "Hello, World!"
```

### PowerShell

- **Docs:** [learn.microsoft.com/powershell](https://learn.microsoft.com/en-us/powershell/)

```powershell
Write-Host "Hello, World!"
```

### Fish

- **Docs:** [fishshell.com/docs](https://fishshell.com/docs/current/)

```fish
echo "Hello, World!"
```

### Zsh

- **Docs:** [zsh.sourceforge.io/Doc](https://zsh.sourceforge.io/Doc/)

```zsh
#!/bin/zsh
echo "Hello, World!"
```

---

## 📜 Legacy & Historical

### FORTRAN

- **Year:** 1957 | **Creator:** John Backus (IBM)
- **Docs:** [fortran-lang.org](https://fortran-lang.org/)

```fortran
program hello
    print *, "Hello, World!"
end program hello
```

### COBOL

- **Year:** 1959 | **Creator:** Grace Hopper et al.
- **Docs:** [gnucobol.sourceforge.io](https://gnucobol.sourceforge.io/)

```cobol
       IDENTIFICATION DIVISION.
       PROGRAM-ID. HELLO-WORLD.
       PROCEDURE DIVISION.
           DISPLAY "Hello, World!".
           STOP RUN.
```

### Pascal

- **Year:** 1970 | **Creator:** Niklaus Wirth
- **Docs:** [freepascal.org/docs](https://www.freepascal.org/docs.html)

```pascal
program HelloWorld;
begin
    WriteLn('Hello, World!');
end.
```

### Ada

- **Year:** 1980 | **Creator:** Jean Ichbiah (US DoD)
- **Docs:** [ada-lang.io](https://ada-lang.io/)

```ada
with Ada.Text_IO;

procedure Hello is
begin
    Ada.Text_IO.Put_Line("Hello, World!");
end Hello;
```

### BASIC

- **Year:** 1964 | **Creators:** John Kemeny, Thomas Kurtz

```basic
10 PRINT "Hello, World!"
20 END
```

### Assembly (x86-64 Linux NASM)

```asm
section .data
    msg db "Hello, World!", 10
    len equ $ - msg

section .text
    global _start

_start:
    mov rax, 1
    mov rdi, 1
    mov rsi, msg
    mov rdx, len
    syscall

    mov rax, 60
    xor rdi, rdi
    syscall
```

### LISP (Original 1958 Style)

```lisp
(PRINT "Hello, World!")
```

---

## 🤪 Esoteric & Fun

### Brainfuck

- **Docs:** [esolangs.org/wiki/Brainfuck](https://esolangs.org/wiki/Brainfuck)

```brainfuck
++++++++++[>+++++++>++++++++++>+++>+<<<<-]
>++.>+.+++++++..+++.>++.<<+++++++++++++++.
>.+++.------.--------.>+.>.
```

### LOLCODE

- **Docs:** [lolcode.org](http://www.lolcode.org/)

```lolcode
HAI 1.2
  VISIBLE "Hello, World!"
KTHXBYE
```

### Whitespace

- **Docs:** [esolangs.org/wiki/Whitespace](https://esolangs.org/wiki/Whitespace)

> The entire program consists of spaces, tabs, and newlines. It cannot be meaningfully displayed here.

### Arnold C

- **Docs:** [lhartikk.github.io/ArnoldC](https://lhartikk.github.io/ArnoldC/)

```arnoldc
IT'S SHOWTIME
TALK TO THE HAND "Hello, World!"
YOU HAVE BEEN TERMINATED
```

### Shakespeare

- **Docs:** [esolangs.org/wiki/Shakespeare](https://esolangs.org/wiki/Shakespeare)

```shakespeare
The Infamous Hello World Program.

Romeo, a young man with a remarkable patience.
Juliet, a likewise young woman of remarkable grace.

Act I: Hamlet's insults and calculation.
Scene I: The insulting of Romeo.

[Enter Romeo and Juliet]

Juliet:
 You lying stupid fatherless big smelly half-witted coward!
 You are as stupid as the difference between a handsome rich brave
 hero and thyself! Speak your mind!

[Exeunt]
```

---

## 📋 Comparison Table

| Language    | Typing  | Paradigm   | Compiled/Interpreted | First Appeared | LOC |
| ----------- | ------- | ---------- | -------------------- | -------------- | --- |
| C           | Static  | Imperative | Compiled             | 1972           | 6   |
| C++         | Static  | Multi      | Compiled             | 1985           | 6   |
| Rust        | Static  | Multi      | Compiled             | 2010           | 3   |
| Go          | Static  | Multi      | Compiled             | 2009           | 7   |
| Zig         | Static  | Imperative | Compiled             | 2016           | 4   |
| Nim         | Static  | Multi      | Compiled             | 2008           | 1   |
| V           | Static  | Multi      | Compiled             | 2019           | 3   |
| Java        | Static  | OOP        | Compiled (JVM)       | 1995           | 5   |
| C#          | Static  | OOP        | Compiled (CLR)       | 2000           | 7   |
| Kotlin      | Static  | Multi      | Compiled (JVM)       | 2011           | 3   |
| Swift       | Static  | Multi      | Compiled             | 2014           | 1   |
| Objective-C | Static  | OOP        | Compiled             | 1984           | 7   |
| Scala       | Static  | Multi      | Compiled (JVM)       | 2004           | 2   |
| Groovy      | Dynamic | OOP        | Compiled (JVM)       | 2003           | 1   |
| Dart        | Static  | OOP        | Compiled/JIT         | 2011           | 3   |
| Crystal     | Static  | OOP        | Compiled             | 2014           | 1   |
| Python      | Dynamic | Multi      | Interpreted          | 1991           | 1   |
| JavaScript  | Dynamic | Multi      | Interpreted          | 1995           | 1   |
| TypeScript  | Static  | Multi      | Transpiled           | 2012           | 2   |
| Ruby        | Dynamic | OOP        | Interpreted          | 1995           | 1   |
| PHP         | Dynamic | Multi      | Interpreted          | 1995           | 3   |
| Perl        | Dynamic | Multi      | Interpreted          | 1987           | 1   |
| Lua         | Dynamic | Multi      | Interpreted          | 1993           | 1   |
| R           | Dynamic | Multi      | Interpreted          | 1993           | 1   |
| Haskell     | Static  | Functional | Compiled             | 1990           | 2   |
| Elixir      | Dynamic | Functional | Compiled (BEAM)      | 2011           | 1   |
| Erlang      | Dynamic | Functional | Compiled (BEAM)      | 1986           | 5   |
| Clojure     | Dynamic | Functional | Compiled (JVM)       | 2007           | 1   |
| F#          | Static  | Functional | Compiled (CLR)       | 2005           | 1   |
| OCaml       | Static  | Functional | Compiled             | 1996           | 1   |
| Common Lisp | Dynamic | Functional | Compiled/Interpreted | 1984           | 1   |
| Scheme      | Dynamic | Functional | Interpreted          | 1975           | 2   |
| Racket      | Dynamic | Multi      | Interpreted          | 1995           | 2   |
| Prolog      | Dynamic | Logic      | Interpreted          | 1972           | 4   |
| Julia       | Dynamic | Multi      | JIT Compiled         | 2012           | 1   |
| MATLAB      | Dynamic | Multi      | Interpreted          | 1984           | 1   |
| Bash        | Dynamic | Imperative | Interpreted          | 1989           | 2   |
| PowerShell  | Dynamic | Multi      | Interpreted          | 2006           | 1   |
| FORTRAN     | Static  | Imperative | Compiled             | 1957           | 3   |
| COBOL       | Static  | Imperative | Compiled             | 1959           | 5   |
| Pascal      | Static  | Imperative | Compiled             | 1970           | 4   |
| Ada         | Static  | Multi      | Compiled             | 1980           | 5   |
| BASIC       | —       | Imperative | Interpreted          | 1964           | 2   |
| Assembly    | —       | Imperative | Assembled            | —              | 12  |

---

## 🔄 Build & Run Flowchart

```mermaid
flowchart TD
    START([Write Source Code]) --> LANG{Language Type?}

    LANG -->|Compiled| COMPILE[Compile to Binary]
    LANG -->|Interpreted| RUN_INT[Run with Interpreter]
    LANG -->|JVM / CLR / BEAM| COMPILE_VM[Compile to Bytecode]
    LANG -->|Transpiled| TRANSPILE[Transpile to Target Language]

    COMPILE --> LINK[Link Libraries]
    LINK --> EXEC[Execute Binary]

    RUN_INT --> OUTPUT

    COMPILE_VM --> VM[Run on Virtual Machine]
    VM --> OUTPUT

    TRANSPILE --> COMPILE_TARGET[Compile or Interpret Target]
    COMPILE_TARGET --> OUTPUT

    EXEC --> OUTPUT([💬 Hello, World!])

    style START fill:#4CAF50,color:#fff
    style OUTPUT fill:#2196F3,color:#fff
    style LANG fill:#FF9800,color:#fff
```

---

## 🕰️ Language Timeline

```mermaid
timeline
    title Programming Language Timeline
    1957 : FORTRAN
    1958 : ALGOL : Lisp
    1959 : COBOL
    1964 : BASIC
    1970 : Pascal
    1972 : C : Prolog : Smalltalk
    1975 : Scheme
    1980 : Ada
    1984 : Common Lisp : Objective-C : MATLAB
    1985 : C++
    1986 : Erlang
    1987 : Perl
    1988 : Mathematica
    1989 : Bash
    1990 : Haskell
    1991 : Python
    1993 : R : Lua
    1995 : Java : JavaScript : Ruby : PHP : Racket
    1996 : OCaml
    2000 : C#
    2003 : Groovy
    2004 : Scala
    2005 : F#
    2006 : PowerShell
    2007 : Clojure
    2008 : Nim
    2009 : Go
    2010 : Rust
    2011 : Kotlin : Elixir : Dart
    2012 : TypeScript : Julia
    2014 : Swift : Crystal
    2016 : Zig
    2019 : V
```

---

## 📚 Resources

### General References

- [Rosetta Code — Hello World](https://rosettacode.org/wiki/Hello_world/Text)
- [Learn X in Y Minutes](https://learnxinyminutes.com/)
- [Programming Language Benchmarks](https://programming-language-benchmarks.vercel.app/)
- [TIOBE Index](https://www.tiobe.com/tiobe-index/)
- [GitHub Linguist — Languages](https://github.com/github-linguist/linguist)
- [Stack Overflow Annual Survey](https://survey.stackoverflow.co/)
- [Wikipedia — List of Programming Languages](https://en.wikipedia.org/wiki/List_of_programming_languages)

### Online Playgrounds

| Language       | Playground                                                     |
| -------------- | -------------------------------------------------------------- |
| Multi-language | [replit.com](https://replit.com/)                              |
| Multi-language | [ideone.com](https://ideone.com/)                              |
| Multi-language | [tio.run](https://tio.run/)                                    |
| Rust           | [play.rust-lang.org](https://play.rust-lang.org/)              |
| Go             | [go.dev/play](https://go.dev/play/)                            |
| Kotlin         | [play.kotlinlang.org](https://play.kotlinlang.org/)            |
| TypeScript     | [typescriptlang.org/play](https://www.typescriptlang.org/play) |
| Haskell        | [play.haskell.org](https://play.haskell.org/)                  |
| Elixir         | [livebook.dev](https://livebook.dev/)                          |
| Dart           | [dartpad.dev](https://dartpad.dev/)                            |
| Swift          | [swiftfiddle.com](https://swiftfiddle.com/)                    |
| Scala          | [scastie.scala-lang.org](https://scastie.scala-lang.org/)      |

---

## 🤝 Contributing

1. Fork this repository
2. Add your language under the appropriate paradigm section
3. Follow the existing format:
   - Language name as `###` heading
   - Year, creator, and docs link as bullet points
   - Minimal Hello World implementation in a fenced code block
4. Update the Comparison Table
5. Submit a Pull Request

### Style Rules

- Keep Hello World implementations **minimal** — no extra features
- Use the **official/idiomatic** way to print to stdout
- Include a link to **official documentation** only
- Place the language in the **most accurate paradigm** section

---

> *"The only way to learn a new programming language is by writing programs in it."*
> — **Dennis Ritchie**

---

Made with ❤️ by polyglots, for polyglots.