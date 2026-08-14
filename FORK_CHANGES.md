# Fork changes

This repository ([scm2409/mcp-mealie](https://github.com/scm2409/mcp-mealie)) is a
fork of [mgummich/mcp-mealie](https://github.com/mgummich/mcp-mealie).

Live diff against upstream `main`:
[compare mgummich:main...scm2409:main](https://github.com/mgummich/mcp-mealie/compare/main...scm2409:mcp-mealie:main)

## What this fork adds

### Restricted mode (`MEALIE_RESTRICTED_MODE`)

A third write posture between fully writable and `MEALIE_READ_ONLY`, for
agents that should have *some* write access but must not be able to damage the
existing recipe collection. When `MEALIE_RESTRICTED_MODE=true`, the server
registers:

- all read tools;
- recipe **creation** — `create_recipe` and `import_recipe_from_url`;
- append-only notes — the new `add_recipe_note(slug, text, title=None)` tool,
  which adds one note to a recipe without editing or removing existing ones;
- the full meal-plan tools (read and write).

Everything that could edit, retag, re-image, or delete an *existing* recipe
(`update_recipe`, `set_recipe_image`, `upload_recipe_image`,
`bulk_tag_recipes`, `delete_recipe`), every cookbook write, and every
non-`list` taxonomy action are not registered at all — they are absent from
the tool list, not merely refused at call time. `MEALIE_READ_ONLY` takes
precedence when both flags are set.

`add_recipe_note` is also available in normal (fully writable) mode as a
convenience.

See [CHANGELOG.md](CHANGELOG.md) for details.
