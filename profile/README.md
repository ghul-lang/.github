<img src="https://raw.githubusercontent.com/ghul-lang/ghul/main/images/ghul-logo-icon.png" alt="ghūl language logo" width="100"/>

# the ghūl programming language

ghūl is a general-purpose, statically typed language that targets native executables, WebAssembly and .NET: the same program can be built for all three. The language has classes and traits, unions with pattern matching, type inference, pipelines over lazy sequences, async and generators. The compiler is written in ghūl and builds itself on all three targets.

```
use default

union Shape is
    CIRCLE(radius: double);
    SQUARE(side: double);
si

area(s: Shape) -> double =>
    case s
    when c: Shape.CIRCLE then pi * c.radius ** 2.0
    when q: Shape.SQUARE then q.side ** 2.0
    esac

[Shape.CIRCLE(1.0), Shape.SQUARE(2.0)] |> map(area) |> sum() |> write_line()
```

- [try it in your browser](https://ghul.dev/playground/), with nothing to install, or in the [online REPL](https://ghul.dev/repl/)
- [get started](https://ghul.dev/getting-started): on Linux, one command installs the `ghul` tool
- [about 1,700 Rosetta Code solutions](https://rosettacode.org/wiki/Category:Ghul), each a tested project in [ghul-rosetta-code](https://github.com/ghul-lang/ghul-rosetta-code) and each runnable in the playground
- [ghul.dev](https://ghul.dev): the language documentation, with an editable example on every page

Blocks open with a keyword and close with its mirror: a class body runs `is` … `si`, a conditional `if` … `fi`, a loop `do` … `od`. On .NET a program can use any .NET library. On the native and WebAssembly targets it uses ghūl's own library, which has collections, regular expressions, files, processes and TCP networking but no HTTP client, and it calls C or JavaScript through `@extern`.

Issues for every repository here are tracked in [ghul](https://github.com/ghul-lang/ghul/issues).

## repositories

[![CI](https://img.shields.io/github/actions/workflow/status/ghul-lang/ghul/ci.yml?branch=main)](https://github.com/ghul-lang/ghul/actions/workflows/ci.yml?query=branch%3Amain)
[![NuGet version (ghul.compiler)](https://img.shields.io/nuget/v/ghul.compiler.svg)](https://www.nuget.org/packages/ghul.compiler/)
[![Release Date](https://img.shields.io/github/release-date/ghul-lang/ghul)](https://github.com/ghul-lang/ghul/releases)
[![License](https://img.shields.io/github/license/ghul-lang/ghul)](https://github.com/ghul-lang/ghul/blob/main/LICENSE)

| repository | what it is |
|---|---|
| [ghul](https://github.com/ghul-lang/ghul) | the compiler: about 200,000 lines of ghūl, with .NET, WebAssembly and LLVM back ends |
| [ghul-runtime](https://github.com/ghul-lang/ghul-runtime) | the standard library every program builds against, on every target |
| [ghul-core](https://github.com/ghul-lang/ghul-core) | the base library for the WebAssembly and native targets: strings, collections, exceptions and the console |
| [ghul-cli](https://github.com/ghul-lang/ghul-cli) | the `ghul` command: builds and runs projects and scripts, and starts a REPL; also a Jupyter kernel |
| [ghul-llvm](https://github.com/ghul-lang/ghul-llvm) | the assembler, optimizer and linker the compiler runs for a native build, built from LLVM and LLD |
| [ghul-vsce](https://github.com/ghul-lang/ghul-vsce) | the Visual Studio Code extension, and its language server, also on npm as `@ghul/language-server` |
| [ghul-debug](https://github.com/ghul-lang/ghul-debug) | an early debugger for .NET programs in Visual Studio Code |
| [ghul-mcp](https://github.com/ghul-lang/ghul-mcp) | an MCP server that answers questions about ghūl code, for AI coding agents |
| [ghul-test](https://github.com/ghul-lang/ghul-test) | a snapshot-based integration test runner |
| [ghul-testing](https://github.com/ghul-lang/ghul-testing) | a unit test runner and assertions |
| [ghul-raster](https://github.com/ghul-lang/ghul-raster) | draws PNG images from ghūl, with no native graphics library |
| [ghul-templates](https://github.com/ghul-lang/ghul-templates) | `dotnet new` templates for a console application or a class library |
| [ghul-repository-template](https://github.com/ghul-lang/ghul-repository-template) | a template for a new ghūl repository on GitHub, with a build, tests and a release workflow |
| [ghul-dev](https://github.com/ghul-lang/ghul-dev) | the [ghul.dev](https://ghul.dev) website, with every example compiled and run in CI |
| [ghul-playground](https://github.com/ghul-lang/ghul-playground) | the [browser playground](https://ghul.dev/playground/) and [REPL](https://ghul.dev/repl/) |
| [ghul-examples](https://github.com/ghul-lang/ghul-examples) | example programs, built and tested against every compiler release |
| [ghul-rosetta-code](https://github.com/ghul-lang/ghul-rosetta-code) | the ghūl solutions on Rosetta Code, each a project with a test that checks its output |
| [ghul-web-api](https://github.com/ghul-lang/ghul-web-api) | an [ASP.NET](https://dotnet.microsoft.com/en-us/apps/aspnet) web API written in ghūl |
| [ghul-scratchpad](https://github.com/ghul-lang/ghul-scratchpad) | a one-file project for trying ghūl in a Codespace |
| [ghul-agent-guide](https://github.com/ghul-lang/ghul-agent-guide) | the standards a change to any repository here is held to, written for coding agents |

<details>
<summary>keeping the repositories running</summary>

| repository | what it is |
|---|---|
| [ghul-coverage-report](https://github.com/ghul-lang/ghul-coverage-report) | a coverage report generator, and the [compiler's own coverage report](https://ghul-lang.github.io/ghul-coverage-report/) |
| [ghul-dashboard](https://github.com/ghul-lang/ghul-dashboard) | a terminal dashboard for test runs and open pull requests |
| [ghul-code-review](https://github.com/ghul-lang/ghul-code-review) | a GitHub Actions workflow that has a coding agent review each pull request |
| [ghul-renovate](https://github.com/ghul-lang/ghul-renovate) | keeps pinned versions current across the repositories here |
| [create-version](https://github.com/ghul-lang/create-version) | a GitHub Action that allocates the next release version |
| [ghul-wasmtime](https://github.com/ghul-lang/ghul-wasmtime) | a standalone wasmtime host for ghūl WebAssembly programs |

</details>
