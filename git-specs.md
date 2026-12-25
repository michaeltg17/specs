# Git repository specs

Scope: repository-level git configuration — the files that make a clone's result independent of the machine that
cloned it. The canonical copy of the required file is [`.gitattributes`](.gitattributes) in this repository.

Every measurement below was taken on 2026-12-25: the warning quoted in §1 was printed by this repository itself
before it had a `.gitattributes`, and the table was produced by a probe repository carrying that file, with
`core.autocrlf` set both ways.

## 1. Every repository has a `.gitattributes` (required)

Line endings are a repository decision, recorded in the repository. `core.autocrlf` is a **per-machine** setting,
so relying on it means the checkout differs per machine: git stores LF inside the object either way, and what
each machine's setting changes is the file on disk. The symptom of not having the file is the warning itself —
`warning: in the working copy of 'dotnet-specs.md', LF will be replaced by CRLF the next time Git touches it` —
and after that, a commit whose only content is end-of-line changes.

What the file buys, measured in a probe repository with the canonical file in place (index/working columns from
`git ls-files --eol`):

| file | `core.autocrlf=true` | `core.autocrlf=false` | conclusion |
|---|---|---|---|
| `notes.md` | `i/lf` | `i/lf`, on disk after checkout: 0 CR | text is normalized to LF in the index either way |
| `Program.cs` | `i/lf` | `i/lf` | same |
| `build.sh` | `i/lf` | `i/lf`, on disk: 0 CR | shell stays LF |
| `App.sln` | `i/lf` | `i/lf`, on disk: 1 CR | the attribute, not the clone, decides CRLF on disk |
| `logo.png` | `i/-text` | `i/-text` | binary: no conversion, no diff, no merge attempt |

So the index is deterministic regardless of the machine, and the working-tree shape follows the attribute. That
is the whole point of the file.

Rules for the file itself:

- `* text=auto eol=lf` — text is detected and normalized, LF on disk. Windows-only exceptions are named
  individually, never by making the default CRLF.
- Pin CRLF **only** to formats whose tool has a known fixed habit: `.sln` (Visual Studio rewrites it), `.cmd`,
  `.bat`. Do not pin `.csproj`/`.vbproj` "because Visual Studio": an SDK-style project file is rewritten by
  whichever CLI touched it last, on whichever OS that ran on, so a pin there trades one flip for another.
- Every binary format used anywhere in the repo family is declared `binary`, so no merge driver ever tries to
  resolve one and `git diff` does not print bytes.
- Use the built-in userdiff drivers — `*.cs text diff=csharp`, `*.sh text diff=shell`. They are built into git
  (`git check-attr diff -- Program.cs` → `diff: csharp`), need no configuration, and make a hunk header name the
  class or function instead of starting at an arbitrary line.

Migrating a repository that already has mixed endings: one commit, containing only
`git add --renormalize .` (the working tree converges as files are next checked out or edited). Nothing else
goes in that commit — a diff that is nothing but line endings has to be reviewable as exactly that, and a
reviewer can only see it if it is alone.

Verify with either of these, and expect the stated output:

```powershell
git ls-files --eol                              # i/lf for text, i/-text for binaries
git check-attr text eol diff -- Program.cs      # text: set, eol: lf, diff: csharp
```

What does **not** fix this: setting `core.autocrlf` per machine (that is the cause, not the fix), or an
`.editorconfig` `end_of_line` entry. That one tells an editor what to insert; it changes nothing about what git
stores or checks out, and a repository with only that setting still has a per-machine checkout.
