# Change Log

All notable changes to the "gruber-darker" extension will be documented in this file.

Check [Keep a Changelog](http://keepachangelog.com/) for recommendations on how to structure this file.

## [0.2.0] - 2026-10-11

### Changed
- Git status colors (`gitDecoration.*`) switched to VS Code's built-in
  Dark 2026 theme values; added the `renamed` and `submodule` keys.
- Editor gutter markers (`editorGutter.*`) aligned with Dark 2026; dropped
  the `*SecondaryBackground` overrides.
- Diff / merge editor colors (`diffEditor.*`, `merge.*`) aligned with
  Dark 2026.

## [0.1.0] - 2026-07-19

### Added
- Initial port of the Gruber Darker color theme from Emacs to VS Code.
- Workbench UI colors covering editor, activity bar, sidebar, status bar,
  tabs, panels, terminal (16 ANSI colors), Git decorations, diff editor,
  peek view, breadcrumbs, notifications, and command center.
- TextMate token colors mapped from Emacs `font-lock-*-face`:
  comment (brown), string/doc (green), keyword (yellow, bold), function
  (niagara), type/constant/preprocessor (quartz), number (wisteria),
  variable (fg+1), invalid (red), plus inferred mappings for tags,
  attributes, decorators, regex, and Markdown markup.
- `PLAN.md` documenting the full color palette and porting rationale.

[0.2.0]: https://github.com/Case3y/gruber-darker/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/Case3y/gruber-darker/releases/tag/v0.1.0
