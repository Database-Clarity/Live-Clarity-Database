# Editor data

The authored data of the Clarity editor (v2). The editor's server and its
publishing Action write this branch. Do not edit it by hand unless you know what
you are doing.

**Never run the old migration (`scripts/migrate` in the editor repository) against
this branch.** It built the first version of this data from the old site. Running it
again would replace every tooltip written since then.

- `tooltips/<hash>.json`: one tooltip per item, 2-space JSON and a newline.
- `globals/`: shared texts and values that tooltips use, one file per entry.
- `config/`: permissions (roles by numeric GitHub user ID), alias groups, inactive
  items, entry marks, snippets, and shared Compendium decisions.
- `live/`: what was last published, used to find the changes still waiting.
- `exports/projects/`: the export settings of each partner project.
- `ai/style-guide.md`: the writing rules that AI drafts follow.
- `.publisher/` and `.github/workflows/`: the publishing Action. It is built and
  installed from the editor repository; do not change it here.

Every change here builds the data files the site downloads, on the separate
`editor-data-bundle` branch. Those files are generated: never edit them.

The code lives in https://github.com/Database-Clarity/Clarity-Control.
