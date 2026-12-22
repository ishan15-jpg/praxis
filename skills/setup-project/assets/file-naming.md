# File naming conventions

- Follow language and tool naming and casing rules, then match nearby files and directories of the same kind. Use descriptive names and follow repo structure, extensions, and patterns for tests, migrations, config, and generated files.
- Keep names portable across supported platforms. Avoid case-only collisions and verify Git records intentional case-only renames.
- When moving or renaming a tracked file, update affected imports, links, config, and other references. Verify the path through normal entry points.
- Before deleting a file or directory, confirm scope, inspect directory contents, and check references. Update or remove affected references and run relevant checks.
- Use the doc paths in `AGENTS.md`. Follow existing ADR numbering and names. Default to `docs/adr/NNNN-short-title.md` when no ADR path is specified.
