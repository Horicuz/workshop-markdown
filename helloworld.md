## Helloworld Programs

# Hello, World!

We list below Helloworld programs for different programming languages, i.e., programs that print "Hello, World!". The specified compiler or interpreter is required for each programming languages.

The table below summarizes the programs:


| Language | Language (Spec) Site | Section | Build / Run Toolchain | Debian / Ubuntu Packages |
|---|---|---|---|---|
| C | [The Standard - C](#) | [C](#c) | GCC | `build-essential` |
| C++ | [The Standard - C++](#) | [C++](#cpp) | GCC / G++ | `build-essential`, `g++` |
| Dlang | [D Programming Language: Home](#) | [Dlang](#dlang) | GCC / GDC | `build-essential`, `gdc` |
| Go | [The Go Programming Language](#) | [Go](#go) | Go | `golang` |
| Rust | [Rust Programming Language](#) | [Rust](#rust) | Rust (Crate) | `rustlang` |
| Java | [Java Programming Language](#) | [Java](#java) | JDK | `openjdk-17-jdk` |
| x86_64 assembly | [x86 and amd64 instruction reference](#) | [x86_64 Assembly](#x86_64-assembly) | GCC / GAS | `build-essential` |
| ARM64 assembly | [Arm A64 Instruction Set Architecture](#) | [ARM64 Assembly](#arm64-assembly) | GCC / GAS (AArch64) | `build-essential` |
| Bash | [Bash Reference Manual](#) | [Bash](#bash) | Bash | `bash` |
| Python | [Welcome to Python.org](#) | [Python](#python) | Python | `python` |
| Ruby | [Ruby Programming Language](#) | [Ruby](#ruby) | Ruby | `ruby` |
| PHP | [PHP: Hypertext Preprocessor](#) | [PHP](#php) | PHP | `php` |
| Perl | [The Perl Programming Language](#) | [Perl](#perl) | Perl | `perl` |
| Lua | [The Programming Language Lua](#) | [Lua](#lua) | Lua | `lua` |


## C

```c
#include <stdio.h>

int main(void)
{
    puts("Hello, World!");
    return 0;
}
```

### Build with:

```shell
gcc -Wall -o helloworld helloworld.c
```

### Run with:

```shell
./helloworld
```

## C++

```cpp
#include <iostream>

int main()
{
    std::cout << "Hello, World!" << std::endl;
    return 0;
}
```

## Dlang

```d
import std.stdio;

void main()
{
    writeln("Hello, World!");
}
```

### Build with:

```shell
gdc -Wall -o helloworld helloworld.cpp
```

### Run with:

```shell
./helloworld
```

## Go

```go
package main

import "fmt"

func main() {
    fmt.Println("Hello, World!")
}
```

### Build and run with:

```shell
go run helloworld.go
```

## Rust

```rust
fn main() {
    println!("Hello, World!");
}
```

### Build with:

```shell
rustc hello.rs
```

### Run with:

```shell
./helloworld
```

## Java

```java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, World!");
    }
}
```

### Build with:

```shell
javac HelloWorld.java
```

### Run with:

```shell
java HelloWorld
```

## x86_64 Assembly

### Build with:

```shell
TODO
```

### Run with:

```shell

```

## ARM64 Assembly

### Build with:

```shell
TODO
```

### Run with:

```shell
./helloworld
```

## Bash

```shell
echo "Hello, World!"
```

### Run with:

```shell
bash helloworld.sh
```

## Python

```python
print("Hello, World!")
```

### Run with:

```shell
python helloworld.py
```

## Ruby

```ruby
puts "Hello, World!"
```

### Run with:

```shell
ruby helloworld.rb
```

## PHP

```php
<?php
echo "Hello, World!";
?>
```

### Run with:

```shell
./helloworld
```

## Perl

```perl
print("Hello, World!\n")
```

### Run with:

```shell
perl helloworld.pl
```

## Lua

```lua
print("Hello, World!")
```

### Run with:

```shell
lua helloworld.lua
```

