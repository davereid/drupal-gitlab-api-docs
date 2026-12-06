# Preferences

The choices `setup-docs` makes, which the user can set once instead of answering every time. Answers are saved in `~/.config/maintainer-skills/preferences.toml` (or under `$XDG_CONFIG_HOME`), a file other maintainer skills share:

- `scripts/prefs.py --project <id> get drupalorg.docs.mkdocs` prints the project's value if it has one, the user's otherwise, or `unset`. The project's id is its repository's host and path, from `git remote get-url origin`, e.g. `git.drupalcode.org/project/helper`. `scripts/prefs.py path` prints the file's path. Reading it needs Python 3.11 or later.
- To save an answer, edit the file, keeping its comments, and create it if it doesn't exist: `mkdocs = true` under `[drupalorg.docs]` for all projects, or under `[projects."<id>".drupalorg.docs]` for this project only. Then run `scripts/prefs.py show` to check it still parses. Saving for one project is how a project opts out of something the user otherwise wants.


## How to ask

- **A value:** use it without asking, and list it in what step 10 tells the user ("From your preferences: no API docs"), so it can be changed.
- **`ask`:** ask every time, with the recommended option first. Don't save the answer.
- **`unset`:** ask, with the recommended option first, then offer to save the answers for all projects or for this project only.

Ask these together with step 2's question, in one prompt where the agent has an interactive question tool, rather than one at a time.


## Keys

| Key | Question | Options (recommended first) |
|---|---|---|
| `drupalorg.docs.mkdocs` | Set up a docs site for this project? A `false` for one project stops the skill there, so set it per project. | `ask`: decide per project. `true`, `false` |
| `drupalorg.docs.api_docs` | Generate API docs from the code's docblocks (step 7)? Most projects don't need them, so this is usually saved per project. | `ask`, `true`, `false` |
| `drupalorg.docs.nav_file` | Offer a `docs/.nav.yml` to choose the top-level order and groups (step 4)? | `true`, `false` |
| `drupalorg.docs.preview_job` | Add the `mkdocs` job that builds the docs in merge requests from the project's own branches (step 6)? | `true`: a broken build fails the merge request. `false`: only issue fork merge requests get the templates' manual preview. |
