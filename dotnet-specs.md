# .NET project specs

Rules that hold for the .NET repositories here, app or library. Each rule states the cost it accepts, because
a rule with no cost is a preference and gets re-litigated per project.

Provenance: the testing and visibility rules were decided on 2026-12-25 for `keepassxc-mcp` (issue #60) and are
recorded there as its SPEC.md invariant **INV-K**. The measurements below were taken in that repo and in a
scratch project carrying the same analyzer properties.

## 1. The API is the process boundary

For an executable, nothing is outside the program except a process boundary, and C# visibility follows that line
rather than leading it. The boundary has three surfaces:

- the **argv verbs** the operator or a script runs,
- the **protocol surface** — for an MCP server the tool list, for an HTTP service the endpoints — whatever
  answers from outside the process,
- the **keys a human types** at a console the program owns.

A type on none of those three is an implementation detail and is `internal`. A public type outside them is a
hole in this rule, not a style preference.

Library exception, stated so it is not guessed: for a NuGet library the public types **are** the contract, so
they stay public — this rule asks which surface is the contract, not that everything be hidden. Measured fact
that makes the two cases differ: **CA1515** ("types can be made internal") fires only in an application
assembly; a `Library` project reports nothing.

Measured, and worth knowing before arguing about it: making a type `internal` also silences **CA1062** ("in
externally visible method … validate parameter"), and `[assembly: InternalsVisibleTo("…")]` **does not bring
either rule back** — the analyzer still treats the type as not externally visible. So one visibility change
removes both finding families, and the argument for untestable null-guards on internal types disappears rather
than being exempted.

## 2. Tests are e2e: no mocks, no unit tests of internals, no `InternalsVisibleTo`

Behaviour is asserted **only** through the surfaces in §1 — a real process, real argv, real stdio JSON-RPC or
HTTP, real files on disk, a real database, real child processes. No mock or stub frameworks, no fake
repositories, no test that calls an internal method to check it.

**`InternalsVisibleTo` is forbidden.** It is the escape hatch that lets a unit test of an internal exist, which
is exactly what this rule excludes. If you reach for it, one of two things is true, and both are fixed in the
test: the assertion belongs on a surface a caller can reach, so move the test there; or it does not, and then it
is not a promise the program makes, so the test is deleted. If a type cannot be made internal because a test
needs it public, the test is wrong.

The API is read from the outside instead: tool call / HTTP call / verb as argv, then the child's exit code, its
stdout, and the real files it left behind.

What this costs, accepted on purpose:

- **The test project keeps its own small helpers** for what production code already does — invoking an external
  CLI, resolving a config path, parsing a command's output. That duplication is the price of not reaching into
  `src/`, and it is cheap.
- **Wire-format renames fail at runtime, not at build time.** A test that composes a JSON request instead of
  constructing the internal wire type discovers a renamed field as a refusal from the program, not as a compile
  error. Later and louder is acceptable; a compile error is not the only good answer.
- **A test that checks a limit checks the number a user sees**, not the code constant (`400`, not
  `Protocol.Limit`). Deliberate: a constant may change without a build failure, and what must not change silently
  is what the user observes.

One platform-bound fact, because it decides how a keystroke is tested: a child's `Console.IsInputRedirected`
follows its **real stdin handle**, so no in-process fake reaches a `Console.ReadKey` branch. A prompt a human
answers by typing is only testable through a real pseudo-terminal that launches the real executable. On a
Windows *desktop* host, writing 0x03 into a ConPTY may reach the child as neither a key nor a console signal
while a CI runner's ConPTY delivers it — so a skip of that kind names the **host**, never the platform.

## 3. Layout: `src/` and `tests/`

```
repo/
  .gitattributes                 # line endings decided by the repo, not by the clone (git-specs.md §1)
  Directory.Build.props          # shared compiler + analyzer settings, both projects
  Directory.Packages.props       # every package version, once
  global.json                    # SDK version pinned (rollForward: disable)
  src/
    <Project>/<Project>.csproj   # the product
  tests/
    <Project>.Tests/             # real-dependency tests only
```

`<Project>.Tests` is an ordinary project reference to the product assembly — the test project may *reference* it,
it just may not reach past its public surface. Anything a test needs that production code does not need (a CLI
invoker, a path resolver, a pseudo-terminal harness, a fixture builder) lives in `tests/`, not in `src/`.

## 4. `Directory.Build.props` — required

The compiler and analyzer stance for the whole tree, in one file, so no csproj carries its own version of it:

```xml
<Project>
  <PropertyGroup>
    <AnalysisLevel>latest</AnalysisLevel>
    <AnalysisMode>AllEnabledByDefault</AnalysisMode>
    <EnforceCodeAnalysisInBuild>true</EnforceCodeAnalysisInBuild>
    <EnforceCodeStyleInBuild>true</EnforceCodeStyleInBuild>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>
</Project>
```

Two rules about it:

- **Each finding is decided per rule id in `.editorconfig`, never by category.** Microsoft and third-party
  analyzer packages use the same category names (`Design`, `Usage`, `Style`, `Naming`), so a category switch
  silences both sets at once and hides the difference. Every exemption carries a one-line reason a reader can
  check.
- **`TreatWarningsAsErrors` is turned on only once the tree is clean, and "clean" is verified with a forced
  rebuild.** Measured: `dotnet build -c Release` on an up-to-date tree reports `0 Warning(s)` while
  `dotnet build -c Release -t:Rebuild` on the same tree reports the real count. Analyzers speak when a project
  compiles; CI compiles from scratch. Any claim that a tree is warning-free, and any verification step that says
  `dotnet build`, must say `-t:Rebuild` (or `dotnet clean` first).

## 5. `Directory.Packages.props` — required (central package management)

Package versions live here and nowhere else; a csproj never carries a `Version=` attribute:

```xml
<Project>
  <PropertyGroup>
    <ManagePackageVersionsCentrally>true</ManagePackageVersionsCentrally>
    <CentralPackageTransitivePinningEnabled>true</CentralPackageTransitivePinningEnabled>
  </PropertyGroup>
  <ItemGroup>
    <PackageVersion Include="Microsoft.NET.Test.Sdk" Version="18.12.0" />
    <PackageVersion Include="xunit.v3" Version="4.0.3" />
    <PackageVersion Include="AwesomeAssertions" Version="9.6.0" />
    <PackageVersion Include="ModelContextProtocol" Version="2.4.0" />
    <!-- an analyzer is a build-time dependency: the version lives here, PrivateAssets stays in the csproj -->
    <PackageVersion Include="Meziantou.Analyzer" Version="3.0.353" />
  </ItemGroup>
</Project>
```

One source of truth per number, same family as pinning the SDK in `global.json` with
`"rollForward": "disable"`: a version bump is one edit in one commit, and a machine missing that SDK fails
loudly instead of quietly compiling with a compiler no other leg of the build uses.
