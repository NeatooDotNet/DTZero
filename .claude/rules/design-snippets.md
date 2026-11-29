---
paths:
  - "src/Design/**/*"
  - "docs/**/*.md"
  - "README.md"
  - "skills/DTZero/**/*"
---

- `src/Design/` (Design.Domain, Design.Tests, Design.Server, Design.Client.Blazor) is the single source of every C# snippet in `docs/`, `README.md` and `skills/DTZero/` (`docs/VisionAlignment.md` R-A). `src/docs/reference-app` and `src/docs/samples` are deleted (EXSET-012); add no second example set.
- Snippets are `#region name` ... `#endregion` blocks; keep a region tight around the code it shows. Every snippet's behaviour is pinned by a Design test on the real client/server containers.
- Region names are globally unique across the repository, because mdsnippets scans all of it: never a bare word (`src/Tests` and `src/Generator` already use `Fetch`, `Remote`, ...). Keep the topic prefixes (`operations-*`, `save-*`, `skill-*`, ...). A region moved between files keeps its name, and its old definition is deleted in the same change, or the page renders both copies.
- Code follows the doctrine in `docs/VisionAlignment.md` sections 0 and 2 and compiles. LazyLoad is excluded (R-K).
- Never hand-write C# in a markdown file; a short block labelled WRONG that shows a forbidden pattern is the only exception.
- Placeholders are written as a pair — the opening `snippet:` comment and its `endSnippet` comment — never the opening marker alone (see `CLAUDE.md`).
- After a change: build and test **both** `src/DTZero.sln` and `src/Design/Design.sln` with output to files; run `mdsnippets` with its log outside the repository; check `git diff --stat` for a file whose deletions exceed the edit, and for duplicate or missing snippets.
- Link to code; never name a Design file, type or member as plain text in `docs/` or `README.md`. If a docs page shows it, link to that embed's anchor on the page that explains it (`factory-operations.md#snippet-operations-insert`; mdsnippets writes the `snippet-<region>` anchor). If no page shows it, link to it on GitHub: `https://github.com/NeatooDotNet/DTZero/blob/main/<path>` for a file, `tree/main` for a folder. Never hand-write a line number: the snippet source links carry them, and mdsnippets keeps them current (`UrlPrefix` in `mdsnippets.json` makes them absolute, so they work on GitHub, the docs site and nuget.org). Name a path as plain text only when it is not in the repository, such as generated output. The skill links only inside its own directory; the snippet source links mdsnippets writes are the one exception.
