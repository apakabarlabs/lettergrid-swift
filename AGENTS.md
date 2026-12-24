# LetterGrid

Before the first action, open the development wiki through MCP and follow its reading procedure:
wikilayer://wikilayer.org/smee-again/codestyle
Read all common rules, scan the entire task outline, and read every section that could affect the work. Before the first edit, record what you read and why you skipped any top-level task branch.
Never rely on memory to save time. Before each new phase of work, open the wiki and reread each applicable section in full. If you're unsure whether a section applies, read it.

## Decisions that outlive the current code

- The library is public. Every release gets a tag, a GitHub release and a CHANGELOG entry,
  made by `make release`; apps take it by released version, and from a sibling directory
  only while checking changes not yet released.
- Only what any app with a letter grid needs lives here. A game's own rules — its levels,
  score, hints for points, clock — and what it shows around the board stay in that app.
- The grid, the round and the countdown are plain Swift and are tested on Linux in CI. The
  SwiftUI views sit in their own target behind `canImport(SwiftUI)`, and the colours come from
  the app's theme through `LetterGridStyle`.
