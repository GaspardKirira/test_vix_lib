<h1 align="center">Vix.cpp</h1>

<p align="center">
  <strong>A C++ programming platform.</strong>
</p>

<p align="center">
  <a href="https://vixcpp.com">Website</a>
  ·
  <a href="https://vixcpp.com/docs">Documentation</a>
  ·
  <a href="https://registry.vixcpp.com">Registry</a>
  ·
  <a href="https://vixcpp.com/news">News</a>
  ·
  <a href="https://vixcpp.com/downloads">Downloads</a>
</p>

Vix provides libraries and a toolchain for native C++ development. Its libraries
share a programming model for system resources, operation results, errors, and
concurrent execution. Its toolchain supports project construction, testing,
dependency management, and distribution.

Vix works with existing C and C++ compilers and does not require a particular
application architecture.

## Architecture

The platform separates programming foundations, build infrastructure, and
package distribution.

```mermaid
flowchart TB
    subgraph development["Development infrastructure"]
        CLI["Vix CLI"]
        Registry["Registry"]
        Plugins["Executable plugins"]
        Engine["Engine"]
        Diagnostics["Diagnostics"]

        CLI --> Engine
        CLI --> Diagnostics
        CLI -->|Package operations| Registry
        CLI -->|Dispatch| Plugins
        Engine --> Diagnostics
    end

    subgraph programming["Programming foundations"]
        Domains["Domains: Files, Process, Network, Concurrency, TLS, HTTP"]
        Standard["Vix Standard"]

        Domains --> Standard
    end

    Compilers["C and C++ toolchains"]
    OS["Operating system interfaces"]

    Engine --> Compilers
    Domains --> OS
```

| Component                                  | Responsibility                                                           |
| ------------------------------------------ | ------------------------------------------------------------------------ |
| Standard                                   | Shared types and operation contracts.                                    |
| Domains                                    | Interfaces for system capabilities.                                      |
| [Engine](https://github.com/vixcpp/engine) | Native build planning, execution, and artifact management.               |
| Diagnostics                                | Structured compiler, linker, build, and runtime findings.                |
| [CLI](https://github.com/vixcpp/cli)       | Development workflows, dependency management, and terminal presentation. |
| [Registry](https://registry.vixcpp.com)    | Package discovery, publication, and distribution.                        |

The CLI uses Engine and Diagnostics to construct projects and present findings.
Both libraries can be consumed independently of the CLI.

This README describes the development branch. For released versions, refer to
the corresponding documentation and distribution requirements.

## Installation

Official distributions and platform requirements are available on the
[Downloads](https://vixcpp.com/downloads) page. See the
[documentation](https://vixcpp.com/docs) for installation and configuration.

## Programming model

### Standard

The Vix Standard defines common semantics for operation results, error
handling, resource ownership, cancellation, and timing constraints. It
provides the contracts that the Domains use to expose system capabilities.

### Domains

The Domains cover files, processes, networking, concurrency, TLS, and HTTP/1.1.
Each Domain has its own responsibilities and dependencies.

For example, the Files Domain allows a caller to specify a read limit and
handle failures explicitly:

```cpp
#include <vix/files/Files.hpp>
#include <vix/Print.hpp>

int main()
{
    using namespace vix::files;

    auto path = Path::from_utf8("message.txt");
    if (!path)
    {
        vix::print(path.error().message());
        return 1;
    }

    auto content = read_utf8(path.value(), ReadLimit{4096});
    if (!content)
    {
        vix::print(content.error().message());
        return 1;
    }

    return vix::print(content.value()) ? 0 : 1;
}
```

The caller controls the read limit and decides how to respond to failures.
The interface does not impose a program-wide error-handling policy.

## Toolchain

Vix can compile and execute a standalone translation unit without a project
manifest:

```sh
vix main.cpp
```

### Commands

#### Projects

| Command            | Description                                      |
| ------------------ | ------------------------------------------------ |
| `vix new <path>`   | Create a minimal native project.                 |
| `vix init`         | Adopt the current directory as a native project. |
| `vix build`        | Build project targets.                           |
| `vix run`          | Build and run the project.                       |
| `vix <source.cpp>` | Compile and execute a standalone source file.    |
| `vix test`         | Run registered project tests.                    |
| `vix fmt`          | Format C++ sources or check their formatting.    |
| `vix dev`          | Run while watching for changes.                  |

#### Packages

| Command                       | Description                           |
| ----------------------------- | ------------------------------------- |
| `vix add <package-or-url>`    | Add a package dependency.             |
| `vix remove <package-or-url>` | Remove a root package dependency.     |
| `vix update`                  | Update package dependencies.          |
| `vix install`                 | Install locked package dependencies.  |
| `vix publish`                 | Publish the current Registry package. |

#### System

| Command       | Description                          |
| ------------- | ------------------------------------ |
| `vix plugin`  | Manage installed executable plugins. |
| `vix upgrade` | Upgrade Vix (experimental).          |

Executable plugins extend the command interface through separately installed
programs. Plugin builds execute with the user's privileges.

Use `vix help <command>` for command-specific options. Global options include
`--verbose`, `-q` (`--quiet`), `-h` (`--help`), and `-v` (`--version`).
Use `--` to separate application arguments from Vix options.

### Native projects

For projects with multiple targets, `vix.toml` defines source files, usage
requirements, target relationships, and registered tests.

The following format-2 manifest defines a static library, an executable, and
a test target:

```toml
format = 2

[project]
name = "application"
cxx-standard = "c++20"

[[targets]]
name = "core"
kind = "static"
sources = ["src/core.cpp"]
includes = { public = ["include"] }

[[targets]]
name = "app"
kind = "executable"
sources = ["src/main.cpp"]
uses = { private = ["core"] }

[[targets]]
name = "core-tests"
kind = "executable"
sources = ["tests/core.cpp"]
uses = { private = ["core"] }
default-build = false

[[tests]]
name = "core"
target = "core-tests"
timeout-ms = 10000
expected-exit-code = 0
```

The build engine resolves the selected target's dependency graph and propagates
its declared usage requirements.

```sh
vix build app -r
vix run app -r
vix test -r
```

Native manifests also support shared and interface libraries, local workspaces,
conditional source groups, configured files, and generators, subject to the
capabilities of the selected backend.

### Compilation

Vix resolves build profiles, compiler and linker options, and sanitizer
requests into an effective compilation configuration. Cache reuse depends on
the configuration, input content, and toolchain identity.

The `--emit` (`-e`) option selects compiler-generated artifacts. Use
`--compiler` (`-c`) and `--linker` (`-l`) to pass explicit arguments
where supported. For example:

```sh
vix build main.cpp -e preprocessed,assembly,object
vix build main.cpp -c=-Wconversion
```

Compilation and linkage are tracked separately. Vix validates the inputs
associated with cached artifacts before reuse and publishes new artifacts
after successful construction.

### CMake interoperability

Vix can build, run, and test external CMake projects. CMake retains authority
over the project's configuration, compiler flags, and dependency integration.
Vix reuses compatible build contexts and keeps incompatible configurations
separate.

## Engine

[Vix Engine](https://github.com/vixcpp/engine) exposes native project
construction as a library. It handles manifest loading, target resolution,
build planning, scheduling, process execution, dependency tracking, caching,
and artifact publication.

The diagram shows how the native Engine constructs an artifact and decides
which work to reuse.

```mermaid
flowchart TB
    Manifest["vix.toml"]
    Validation["Manifest loading and validation"]
    Resolution["Target and dependency resolution"]
    Plan["Native build planning"]
    Cache["Validate reusable objects"]
    Hit["Reuse verified objects"]
    Miss["Schedule required compilation"]
    Objects["Resolved object inputs"]
    Final["Resolve archive and link actions"]
    Artifacts["Validate and publish artifacts"]

    Manifest --> Validation --> Resolution --> Plan --> Cache
    Cache -->|Compatible| Hit
    Cache -->|Missing or invalid| Miss
    Hit --> Objects
    Miss --> Objects
    Objects --> Final --> Artifacts
```

Cache hits do not establish that an existing linked artifact contains the
same objects. Engine validates archive and linkage inputs separately and
executes the actions required by the current build plan.

A frontend can build a local project without invoking the CLI:

```cpp
#include <vix/engine/Engine.hpp>

int main()
{
    vix::engine::Engine engine;

    vix::engine::NativeBuildRequest request;
    request.projectRoot = ".";
    request.profile = "release";
    request.target = "app";

    const auto result = engine.build(request);

    return result.success() ? 0 : 1;
}
```

The example links against `vix::engine`. The caller supplies dependency
resolution and acquisition results when required. The Engine does not require
a Registry connection for a local, package-free build.

Editors, notebooks, REPLs, and other development tools can use the same build
infrastructure while retaining control over their presentation and workflows.

## Diagnostics

Vix Diagnostics provides a structured model for compiler, linker, build, and
runtime findings. The model retains available severity, source locations,
related context, and backend evidence independently of terminal presentation.

The CLI uses this information to identify the primary failure and show its
technical context. Unknown diagnostic formats retain a generic fallback
rather than receiving a classification unsupported by the evidence.

### Compilation and runtime diagnostics

For example, the following program contains a compilation error:

```cpp
// missing.cpp
int main()
{
    return missing_value;
}
```

```sh
vix missing.cpp
```

Runtime diagnostics support corroborated reports from supported sanitizers.
The following program deliberately performs an invalid null-pointer access:

```cpp
// null_access.cpp
int main()
{
    int* pointer = nullptr;
    *pointer = 42;
}
```

```sh
vix null_access.cpp --ubsan
```

Diagnostic classification preserves the distinction between an instrumented
runtime finding, an ordinary exit status, and termination by a signal.
Application output alone does not establish a sanitizer finding.

### Diagnostics API

An independent client can analyze compiler output without invoking the CLI
or starting a compiler process:

```cpp
#include <vix/diagnostics/Diagnostics.hpp>

int main()
{
    const auto analysis =
        vix::diagnostics::analyze_compiler_output(
            "main.cpp:1:1: error: missing was not declared in this scope\n");

    return analysis.batch.findings.size() == 1 ? 0 : 1;
}
```

The example links against `vix::diagnostics`. Clients can consume the
structured findings and choose their own source mapping and presentation.

See the [diagnostic catalog](https://vixcpp.com/docs/diagnostics/) for the
meaning and contracts of individual diagnostic codes.

## Registry

The [Vix Registry](https://registry.vixcpp.com) distributes packages for native
projects. The toolchain also supports dependencies from Git repositories.

```sh
vix add publisher/package
vix add https://github.com/publisher/library.git
vix install
vix update
```

The project manifest declares dependency requirements. The lockfile,
`vix.lock`, records the resolved revisions and content identities.
Installation uses the locked dependency set; updates resolve dependencies
again.

Library authors can declare exported targets and publish packages with
`vix publish`. [Vix Libraries](https://github.com/vixcpp/libs) maintains
packaging recipes for upstream libraries.

## Platforms

Vix supports native development on Linux, Windows, and macOS. Its target scope
also includes Android components using the NDK and supported WebAssembly
configurations using WASI.

Availability varies by Domain, toolchain, target architecture, and runtime.
Cross-compilation requires a compatible target toolchain and does not imply
support for executing the resulting program on the host.

Consult the [documentation](https://vixcpp.com/docs) and the
[Engine repository](https://github.com/vixcpp/engine) for platform-specific
requirements and limitations.

## Engineering

Vix qualifies its libraries and toolchain through regression tests and
integration workloads. Native build validation covers dependency invalidation,
artifact reuse, toolchain selection, and package integrity.

Integration workloads include Ninja and Terminal++. Tests and measurements
are tied to specific configurations and source revisions rather than treated
as general performance claims.

See the [benchmark methodology](benchmarks/README.md) for measurement
procedures and the [project website](https://vixcpp.com) for engineering
publications.

## Documentation

The [official documentation](https://vixcpp.com/docs) covers the Standard,
Domain interfaces, toolchain, manifests, packages, and diagnostics.
Specifications define the corresponding contracts and guarantees.

## Building from source

The root repository contains the Standard, Domains, and distribution
infrastructure. Engine, CLI, and other modules are integrated as Git submodules.

See [CONTRIBUTING.md](CONTRIBUTING.md) for source build instructions,
development dependencies, and test procedures.

## Contributing

Contributions to Vix are welcome. Changes should preserve public contracts
and include validation appropriate to their effect on correctness,
compatibility, and resource usage.

Read the [contribution guidelines](CONTRIBUTING.md) and
[security policy](SECURITY.md) before contributing or reporting a vulnerability.

Vix is developed and maintained by [Softadastra](https://softadastra.com).

## License

Vix is distributed under the [MIT License](LICENSE).
